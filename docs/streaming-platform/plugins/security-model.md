# Plugin Security Model

## The sandbox, concretely

Each plugin call runs in its own `wasmtime::Store`, inside
`tokio::task::spawn_blocking` (wasmtime's sync API blocks the calling
thread for the whole call, which must never be a tokio worker thread
driving other tasks). Per-call limits:

- **Fuel**: ~50,000,000 units, roughly one per bytecode instruction —
  generous for real work, still bounds a tight infinite loop to a fraction
  of a second even before the timeout below would catch it.
- **Wall-clock timeout**: 5 seconds, enforced by wasmtime's epoch
  interruption (a background ticker increments the engine's epoch every
  `CALL_TIMEOUT`; the store traps if it crosses a deadline).
- **WASI context**: `WasiCtxBuilder::new().build()` — its defaults are
  fully isolated, and nothing in this codebase adds anything back. No
  preopened directories, no environment variables, no ambient network.

If a plugin is toggled off or uninstalled, `PluginHost::unregister`
removes it from the live registry — any in-flight or future call for that
plugin id returns `NotFound`, not a call into stale state.

## Database isolation

At install time, the platform:

```sql
CREATE ROLE "plugin_<id>" LOGIN PASSWORD '<random>';
GRANT "plugin_<id>" TO CURRENT_USER;   -- needed since Postgres 16+
CREATE SCHEMA "<PluginName>" AUTHORIZATION "plugin_<id>";
ALTER ROLE "plugin_<id>" SET search_path = "<PluginName>";
```

The plugin's `db-query`/`db-execute` imports run against a connection pool
authenticated **as that role**. Authorization is Postgres's own GRANT
system — the host does no SQL-level checking at all. This is deliberate:
a permission bug in host code would be a much scarier failure mode than
letting Postgres, which has decades of hardening on exactly this problem,
be the actual boundary.

`platform_access` grants (declared in the manifest, approved at install)
are additional, narrow `GRANT` statements on specific platform tables —
never blanket access, never write access without an explicit, reviewed
reason.

## Network isolation

Before this session, plugins had **zero** network access — not
restricted, entirely absent. The `http-post` import changes that, but
narrowly:

```rust
fn http_post(&mut self, url: String, headers: Vec<(String, String)>, body: String)
    -> Result<(u16, String), String>
{
    let parsed = url::Url::parse(&url).map_err(|e| format!("invalid url: {e}"))?;
    let host = parsed.host_str().ok_or_else(|| "url has no host".to_string())?;
    if !self.email_allowed_hosts.values().any(|h| h == host) {
        return Err(format!("host '{host}' is not in this plugin's declared allowed_host list"));
    }
    // ... only then does an actual reqwest::Client make the request
}
```

`email_allowed_hosts` is populated **once**, at `PluginHost::register()`
time, from the manifest the installer already reviewed and approved — it
is never something the guest can influence at call time. A plugin cannot
declare `allowed_host = "api.sendgrid.com"` at install and then try to
`http-post` to `evil.example` at runtime and succeed; the check happens
host-side, in Rust, against data the guest has no write access to.

This is the general pattern for adding any new plugin capability that
reaches outside the sandbox: **the host enforces the boundary from data it
controls, never from anything the guest asserts about itself.** A future
capability needing different network shape (say, a webhook receiver, or a
GET instead of POST) should get its own scoped import with its own
host-side allowlist check — not a relaxation of `http-post` into a general
fetch.

## The review-and-approve gate

`Manifest::needs_review()` is the single source of truth for "must a human
look at this before it can install":

```rust
pub fn needs_review(&self) -> bool {
    !self.database.platform_access.is_empty()
        || self.slots.iter().any(|s| s.trusted_html)
        || !self.api_routes.is_empty()
        || !self.pages.is_empty()
        || !self.email_providers.is_empty()
}
```

No code path skips this screen when it returns `true` — there is no
auto-approval, no "trusted publisher" bypass. The screen exists because
each of these capabilities reaches beyond the plugin's own sandboxed
schema, or emits content a visitor will see unescaped. Everything else
(jobs, non-`trusted_html` slots, static assets, admin-only pages)
installs without it — the audience for an admin page is already the same
trust tier that approved the install in the first place, so there's no
*new* exposure to review there.

## What a compromised or malicious plugin can still do

Worth being honest about, not just what's prevented:

- **Exhaust its own fuel/time budget** repeatedly — a poorly-written
  (not malicious) plugin can make itself slow, but each call is bounded,
  so it can't hang the server.
- **Reach any host it declared and got approved for** — the allowlist
  stops *undeclared* reach, not misuse of a host an admin already signed
  off on. If you approve `allowed_host = "api.sendgrid.com"` for a
  provider, that plugin can send arbitrary requests to SendGrid's API for
  as long as it's installed — same trust level as giving it that
  provider's API key at all, which is exactly what's happening.
- **Read/write whatever `platform_access` was granted** — same reasoning;
  the review screen is where you decide whether the stated `reason` is
  worth the access, not a promise the plugin can't misuse a grant you
  approved.
- **Log arbitrary strings** — `log()` is unrestricted, tagged with the
  plugin id. Not a security boundary, just visibility.

The sandbox's job is to make the *declared* surface the *only* surface —
not to make a bad actor's declared surface harmless by itself. That
judgment call is what the review screen is for.
