# Architecture Overview

## Crate layout

A layered Cargo workspace — each crate depends only on the layers beneath
it. `sp-server` is the only crate that knows about every other crate (the
composition root).

```
sp-core       — config, crypto (AES-256-GCM for secrets at rest), permission
                model, shared types/errors. No I/O.
sp-db         — Postgres connection pool, migration runner
                (sqlx::migrate!() embeds migrations/*.sql at compile time)
sp-providers  — external network calls: embed-provider registry, metadata
                providers (TMDB/MAL/OMDb/AniList), link-health probing,
                outbound email (SMTP + plugin-provided)
sp-plugin-host — the WASM sandbox: wasmtime + Component Model, no
                filesystem/env/network by default
sp-domain     — business logic and transaction boundaries. Never depends on
                axum — routes call into here, never the reverse. "A mutation
                and its domain event commit together" lives here.
sp-jobs       — job scheduler + built-in jobs (link health, popularity,
                session cleanup, history pruning) + the PluginJob bridge
sp-rules      — a small rule engine (season/series auto-complete)
sp-web        — Axum routes, Tera rendering, auth/CSRF/CSP middleware,
                the plugin dispatch layer
sp-server     — composition root: wires config → db → registries → HTTP
                server. Owns main.rs.
```

## Request pipeline

Middleware order (outermost first) matters — each layer depends on state
the one before it set up:

```
security headers (CSP, etc.)
  → CSRF cookie issuance
    → themed 404 handler
      → CSRF check
        → route handler
```

CSP's `frame-src` allowlist is built from the *live* embed-provider
registry on every request — adding a custom embed provider extends what an
iframe is allowed to load from, which is why that capability is
admin-only, same trust tier as installing a theme.

## Live-swap vs boot-only state

Most admin-editable state lives behind `ArcSwap<T>` in `AppState`, so a
change takes effect on the next request:

- Active theme (`Tera` instance rebuilt off to the side, validated, then
  swapped — a broken theme fails *activation*, never brings down a running
  server)
- Active locale / translation strings
- Embed-provider list (feeds the CSP allowlist)
- Nav sections
- Theme CSS variables
- Plugin slots/components/admin-nav (rebuilt wholesale on
  install/toggle/uninstall via `AppState::reload_plugins`)

Two things are **boot-only**, by design, and this is documented rather than
accidental:

- **Job registry** — a plugin's declared jobs fold into `JobRegistry` once,
  at boot. `JobRegistry::register` panics on a duplicate id and there's no
  unregister path, so a plugin installed while the server is already
  running gets its job wired in on the next restart, not live.
- **Email provider registry** — same reasoning, same pattern. A plugin's
  `[[email_providers]]` only appears in the admin picker after a restart.

The plugin *host* itself (WASM instantiation, slots, components, pages) is
fully live — only the registries built once at process start have this
restart requirement.

## Where things live in code

| Concept | Crate / module |
|---|---|
| Permission model | `sp-core::permission` |
| Password hashing (argon2id) | `sp-domain::auth` |
| Session cookies, CSRF | `sp-web::auth` |
| Theme resolution/build | `sp-web::theme` |
| Job scheduler | `sp-jobs::scheduler`, `sp-jobs::registry` |
| Plugin sandbox | `sp-plugin-host` (wasmtime host implementation) |
| Plugin manifest parsing | `sp-domain::plugin_manifest` |
| Plugin ↔ platform bridge | `sp-web::plugins_runtime`, `sp-jobs::plugin_job`,
  `sp-providers::email::PluginEmailProvider` |
| Email sending | `sp-providers::email` (`EmailProvider` trait + registry) |
| Registration/invites | `sp-domain::registration`, `sp-domain::invites` |

See [Plugins](/streaming-platform/plugins/overview) for the sandbox in
depth — it's the part of this architecture most worth understanding in
detail if you're extending the platform.
