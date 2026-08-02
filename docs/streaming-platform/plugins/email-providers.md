# Email Provider Plugins

The newest plugin capability, and the best worked example of the general
pattern for safely giving a sandboxed plugin a new kind of reach: **the
host enforces the boundary from data it controls, never from anything the
guest asserts about itself.**

## Why this exists

The platform ships one built-in email provider (SMTP, via `lettre`). Not
every operator wants SMTP — some want SendGrid, Postmark, AWS SES, or
something else entirely. Rather than hard-coding a second, third, fourth
provider into the platform core, the extension point is a plugin
capability: anyone can write a plugin that sends email however they want,
without touching platform code.

## The end-to-end flow

```
Admin picks "SendGrid" in /admin/settings/email
        │
        ▼
Something calls state.send_email(message)
  (registration activation email, invite email, ...)
        │
        ▼
EmailProviderRegistry.get("sendgrid_email.sendgrid")
        │
        ▼
PluginEmailProvider::send()
  — checks host.is_registered(plugin_id) first; a disabled plugin
    fails loudly instead of silently succeeding against nothing
        │
        ▼
PluginHost::call_send_email(plugin_id, provider_id, to, subject, body_html)
  — spawn_blocking, fresh wasmtime Store, fuel + timeout limits
        │
        ▼
Guest's send-email(provider-id, to, subject, body-html) export runs
  — reads its own API key via db-query against its own Postgres schema
  — builds the SendGrid-specific JSON payload itself (the platform
    knows nothing about SendGrid's request shape)
        │
        ▼
Guest calls http-post(url, headers, body) import
        │
        ▼
Host's http_post() implementation:
  1. parses the URL, extracts the host
  2. checks it against email_allowed_hosts — populated ONCE, at
     PluginHost::register() time, from the manifest the installer
     already reviewed and approved
  3. only if it matches: makes the real reqwest::Client POST
        │
        ▼
Real HTTP request leaves the process, reaches SendGrid's actual API
```

## The manifest declaration

```toml
[[email_providers]]
id = "sendgrid"
name = "SendGrid"
allowed_host = "api.sendgrid.com"
```

A plugin can declare more than one entry — each gets its own id,
independently allowlisted, each appearing as its own option in the admin
picker. `allowed_host` must be non-empty; validated at manifest parse
time, before install.

## The host-side enforcement (the part that actually matters)

```rust
// crates/sp-plugin-host/src/lib.rs
fn http_post(&mut self, url: String, headers: Vec<(String, String)>, body: String)
    -> std::result::Result<(u16, String), String>
{
    let parsed = url::Url::parse(&url).map_err(|e| format!("invalid url: {e}"))?;
    let host = parsed.host_str().ok_or_else(|| "url has no host".to_string())?;
    if !self.email_allowed_hosts.values().any(|h| h == host) {
        return Err(format!(
            "host '{host}' is not in this plugin's declared allowed_host list"
        ));
    }

    self.db_handle.clone().block_on(async move {
        let client = reqwest::Client::new();
        let mut req = client.post(&url).body(body);
        for (k, v) in headers {
            req = req.header(k, v);
        }
        let res = req.send().await.map_err(|e| e.to_string())?;
        let status = res.status().as_u16();
        let text = res.text().await.map_err(|e| e.to_string())?;
        Ok((status, text))
    })
}
```

`email_allowed_hosts` (a `HashMap<provider_id, allowed_host>`) is set once
per plugin, at `PluginHost::register()`, sourced from the manifest — the
guest has no way to write to it, influence it, or query it. A plugin that
declared `allowed_host = "api.sendgrid.com"` and then tries to `http-post`
to `evil.example` gets a plain string error back from the import call,
before any real request happens.

## The Rust-side bridge

`PluginEmailProvider` (`crates/sp-providers/src/email.rs`) implements the
same `EmailProvider` trait as `SmtpProvider`, and mirrors `PluginJob`'s
shape exactly — including holding the *live* `ArcSwap<PluginHost>`, not a
frozen snapshot, so disabling the plugin stops it from being reachable
immediately, not just on the next restart:

```rust
pub struct PluginEmailProvider {
    id: &'static str,           // "{plugin_id}.{provider_id}", leaked once at registration
    name: &'static str,
    plugin_id: String,
    provider_id: String,
    host: Arc<ArcSwap<PluginHost>>,
}

#[async_trait]
impl EmailProvider for PluginEmailProvider {
    async fn send(&self, _settings: &EmailSettings, message: &EmailMessage) -> anyhow::Result<()> {
        let host = self.host.load_full();
        if !host.is_registered(&self.plugin_id).await {
            anyhow::bail!("plugin {} is disabled", self.plugin_id);
        }
        host.call_send_email(&self.plugin_id, &self.provider_id, &message.to, &message.subject, &message.body_html)
            .await?;
        Ok(())
    }
}
```

Note `_settings` is unused — a plugin provider gets no SMTP
host/port/credentials from the platform. Its own configuration (API key,
in the SendGrid example) lives in its own Postgres schema, set through its
own admin page, read through its own `db-query` calls. The platform's
`email_settings` table only ever holds SMTP fields and which provider id
is currently active.

## A gap found and fixed while building this

Admin pages (`/admin/plugins/{id}/*`) were **GET-only** — there was no
authenticated way for a plugin's own settings page to persist anything an
admin typed in (an API key, in this case), without routing the save
through `/plugins/{id}/api/*`, which is deliberately **public and
unauthenticated** (a component's own client-side `fetch()` needs to reach
it without a login). That would have meant anyone could overwrite a
plugin's stored API key.

Fixed by adding a mirror of the public API dispatch, gated the correct
way:

```rust
// crates/sp-web/src/routes/plugin_dispatch.rs
pub async fn plugin_admin_api(
    State(state): State<AppState>,
    Require(_admin_user): Require<{ perm::MANAGE_PLUGINS }>,
    Path((plugin_id, rest)): Path<(String, String)>,
    // ...
) -> Response {
    // identical dispatch to plugin_api, gated by ManagePlugins
}
```

mounted at `/admin/plugins/{plugin_id}/api/{*rest}` — same
`handle-request` export, same `[[api_routes]]` declarations, but only
reachable by someone who's already an admin.

## Verified, not theoretical

This flow was tested against a real running instance, through the actual
admin UI (not a unit test bypassing the layers):

1. Built `plugins/example-sendgrid` (`cargo component build --release`)
2. Packaged it, uploaded through `/admin/plugins/install`
3. Approved the review-and-approve screen (triggered because
   `email_providers` is non-empty)
4. Restarted (boot-only registry, see above)
5. Confirmed both `SMTP` and `SendGrid` appeared in the
   `/admin/settings/email` provider picker
6. Set SendGrid active, saved a (fake) API key through the plugin's own
   settings page
7. Triggered a real registration

Server log from that run:

```
INFO sp_plugin_host: sendgrid: sending to sgtest@example.com plugin=sendgrid_email
ERROR sp_web::routes::register: failed to send activation email
  error=plugin email provider sendgrid_email.sendgrid failed: plugin execution failed:
  SendGrid returned 401: {"errors":[{"message":"The provided authorization grant is
  invalid, expired, or revoked","field":null,"help":null}]}
```

The `401` is the proof, not a bug — it means the request genuinely left
the sandbox, passed the host's allowlist check, and reached SendGrid's
real API, which correctly rejected a fake key. Registration itself didn't
fail — a failed activation email is logged, not fatal to account creation,
by design.

## Building your own

The full `plugins/example-sendgrid` source is the reference
implementation — see [Building a Plugin](/streaming-platform/plugins/building-a-plugin)
for the general workflow. The email-provider-specific pieces are:

- `[[email_providers]]` in the manifest
- Implement `send_email` in the guest, matching on `provider_id` if you
  declared more than one
- Store any credentials via `db-execute` into your plugin's own schema —
  never in the manifest, never in a public-facing route
- Build the target API's exact request shape yourself; the platform only
  gives you `http-post(url, headers, body)` and enforces which `url` hosts
  you're allowed to hit
- If admins need to configure something (an API key), add an
  `[[admin_pages]]` entry with a form, saved through `[[api_routes]]`
  mounted under the **admin-gated** path
  (`/admin/plugins/{id}/api/{path}`), not the public one
