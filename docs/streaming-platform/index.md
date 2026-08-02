# Streaming Platform

Self-hostable catalog and watch site for a small community. Video is **not
hosted here** — episodes point at third-party embed hosts, and the platform
owns the catalog, metadata, roles, link health, and automation around them.

**Stack:** Rust (Axum, sqlx) · PostgreSQL 17 · Tera · HTMX · Lit · Tailwind v4

Source: [github.com/RiceaRaul/streaming-platform](https://github.com/RiceaRaul/streaming-platform) (private).

## What this covers

- [Getting Started](/streaming-platform/getting-started/installation) — local dev setup, configuration, deployment
- [Architecture](/streaming-platform/architecture/overview) — crate layout, request pipeline, database, security model
- [Admin](/streaming-platform/admin/themes) — themes, automation/jobs, email & registration
- [Plugins](/streaming-platform/plugins/overview) — the WASM plugin system, manifest reference, building one from scratch, the email-provider capability specifically

## At a glance

| Area | What exists |
|---|---|
| Catalog | Series/seasons/episodes, movies, tags, custom metadata fields |
| Playback | Multi-provider embed links (not self-hosted video), per-viewer progress, subtitle upload/moderation |
| Community | Reviews, comments (threaded, one reply level), watchlist, watch history |
| Roles | `viewer` / `translator` / `validator` / `encoder` / `admin` — a set, not a ladder |
| Automation | Job scheduler (link health, popularity, session cleanup, history pruning), a small rule engine |
| Theming | CSS-variable presets + per-theme Tera template/static overrides, live-swapped without a restart |
| i18n | DB-backed translation strings, active-locale swap without a restart |
| Registration | Open / invite-only / disabled, email activation, SMTP or a plugin-provided provider |
| Plugins | Sandboxed WebAssembly components (wasmtime, Component Model) — jobs, homepage slots, pages, admin pages, scoped DB access, and (new) email providers |
| Deployment | Docker Compose (dev), Helm chart (production) — see [deployment](/streaming-platform/getting-started/deployment) |

## Design principles worth knowing before reading further

- **A mutation and its domain event commit together.** The domain layer
  (`sp-domain`) never leaves half-applied state visible; routes call into it,
  never the reverse.
- **Hiding something in a template is cosmetic, never the control.** Every
  sensitive route names a `Require<{ perm::X }>` extractor — that's the actual
  gate. A missing nav link is not a permission check.
- **Live-swap over restart, where it's cheap.** Active theme, translations,
  embed-provider list, nav sections — all behind `ArcSwap`, so an admin change
  takes effect on the next request, not the next deploy. Things that touch
  process-lifetime state (job registry, plugin WASM registration) are the
  documented exception: they wire in at boot only.
- **The plugin sandbox has no ambient anything.** No filesystem, no
  environment variables, no network — by default. Every escape hatch is an
  explicit, host-implemented WIT import, and the host — not the plugin — is
  what enforces the boundary. See [plugins](/streaming-platform/plugins/overview)
  for the concrete example (email providers' network allowlist).
