# Manifest Reference

`manifest.toml`, parsed by `sp_domain::plugin_manifest::Manifest`
(`crates/sp-domain/src/plugin_manifest.rs`). Validated at parse time —
invalid values are rejected before install, not discovered later.

## `[plugin]` — required

```toml
[plugin]
id = "watch_party"          # lowercase, becomes part of URLs and the composite job/provider id
name = "WatchParty"         # PascalCase — becomes the quoted Postgres schema name
version = "0.1.0"
description = "Synchronized group watch sessions with live chat."
```

`id` and `name` are both validated (`validate_plugin_id`,
`validate_plugin_name`) — `id` must be a valid URL path segment and job/DB
identifier component, `name` must be PascalCase because it's used verbatim
as a quoted Postgres schema name (`CREATE SCHEMA "WatchParty"
AUTHORIZATION ...`).

## `[database]` — optional

```toml
[database]
owns_tables = ["sessions", "chat_messages"]   # informational only

[[database.platform_access]]
table = "media_items"
operations = ["SELECT"]
reason = "Looks up titles to show how many are available to watch together."
```

`owns_tables` is documentation — a plugin's own schema is fully theirs
regardless of what's listed here (enforced by the Postgres role/schema
grant, not this list). `platform_access` is what actually matters: each
entry grants that plugin's Postgres role a specific operation on a
specific **platform** table outside its own schema. `operations` must be a
subset of the allowed set (`ALLOWED_OPERATIONS` — no `TRUNCATE`, no
`DROP`), and `reason` is required non-empty text — shown on the
review-and-approve screen, not just internal documentation. **Triggers
mandatory review.**

## `[assets]` — optional

```toml
[assets]
components = [
  { tag = "watch-party-badge", file = "assets/watch-party-badge.js" },
]
```

Every file listed here must actually be present in the `.splugin` package
under `assets/` — caught at parse time (`plugin_package::extract`), not
discovered as a 404 the first time a theme's `<script>` tag tries to load
it. Served at `/plugin-assets/{plugin_id}/{filename}`.

## `[[slots]]` — optional

```toml
[[slots]]
name = "episode:actions"
trusted_html = false
```

`name` must be one of the platform's fixed slot names (`sp_web::theme::SLOTS`
— the host never calls `render-slot` with a name a plugin didn't declare).
`trusted_html = false` (default) HTML-escapes the plugin's returned string
before concatenating it into the page. `trusted_html = true` skips
escaping — **triggers mandatory review**, since it's raw markup a visitor
will see.

## `[jobs]` — optional

```toml
[jobs]
[[jobs.job]]
id = "sync_watch_parties"
name = "Sync Watch Parties"
description = "Closes rooms whose last participant left over an hour ago."
schedule_seconds = 300      # omit for manual-trigger-only
```

`schedule_seconds`, if present, must be `>= 30` — the same floor the
`jobs` table's own `CHECK` constraint enforces, checked here too so a
violation produces a readable validation message instead of a raw
constraint error. Does not trigger review — a scheduled job running inside
its own sandbox is not new exposure by itself.

## `[[api_routes]]` — optional, **triggers review**

```toml
[[api_routes]]
method = "POST"
path = "/rooms/:id/join"
```

Mounted at `/plugins/{id}/api/{path}`, **publicly reachable, no
authentication** by the platform — a component's own client-side
`fetch()` needs to reach it unauthenticated. If a route needs to be
admin-only, don't declare it here; use `[[admin_pages]]` instead, which
mounts under `/admin/plugins/{id}/...` with `ManagePlugins` already
enforced by the route itself.

## `[[pages]]` — optional, **triggers review**

```toml
[[pages]]
path = "/rooms/:id"
title = "Watch Party Room"
```

Mounted at `/plugins/{id}/{path}`, wrapped in the site's normal viewer
layout. The returned HTML is real markup, not escaped — a plugin's page
render is trusted the same way `trusted_html` slots are, which is exactly
why declaring any page forces review.

## `[[admin_pages]]` — optional, does **not** trigger review

```toml
[[admin_pages]]
path = "/settings"
title = "WatchParty Settings"
```

Mounted at `/admin/plugins/{id}/{path}` (`GET`, `Require<ManagePlugins>`)
**and** `/admin/plugins/{id}/api/{path}` (any method, same
`Require<ManagePlugins>`, dispatches through the same `handle-request`
export as `[[api_routes]]` but reuses that same `api_routes` declaration
list — an admin page's own form needs a POST target it controls). Doesn't
trigger review: the audience is already the same trust tier that installed
the plugin in the first place, no new exposure.

## `[[email_providers]]` — optional, **triggers review**

```toml
[[email_providers]]
id = "sendgrid"
name = "SendGrid"
allowed_host = "api.sendgrid.com"
```

Full mechanism: [Email Provider Plugins](/streaming-platform/plugins/email-providers).
`allowed_host` is the *only* network destination this plugin's guest code
may reach — enforced host-side, not from anything the guest claims.
`allowed_host` must be non-empty (validated at parse time). A plugin can
declare more than one entry, each independently allowlisted and each
appearing as its own option in the admin email-provider picker.

## `needs_review()`

```rust
pub fn needs_review(&self) -> bool {
    !self.database.platform_access.is_empty()
        || self.slots.iter().any(|s| s.trusted_html)
        || !self.api_routes.is_empty()
        || !self.pages.is_empty()
        || !self.email_providers.is_empty()
}
```

If any of these are non-empty/true, the install flow's review-and-approve
screen is mandatory — there is no code path that skips it. Everything else
(jobs, non-trusted slots, assets, admin pages) installs without that gate.
