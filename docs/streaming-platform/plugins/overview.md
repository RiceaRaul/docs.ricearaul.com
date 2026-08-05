# Plugins

The plugin system is the platform's extension mechanism: third-party code
runs as a sandboxed WebAssembly component (wasmtime, the [Component
Model](https://component-model.bytecodealliance.org/)), with **no ambient
capability of any kind** — no filesystem, no environment variables, no
network. Everything a plugin can do beyond pure computation is an explicit,
host-implemented WIT `import`, and the host enforces every boundary in
Rust, never trusting the guest's own claims about what it's doing.

If you're building a plugin, read these pages in order:

1. **This page** — the mental model and what a plugin can currently do
2. [Manifest Reference](/streaming-platform/plugins/manifest-reference) —
   every `manifest.toml` field
3. [WIT Contract](/streaming-platform/plugins/wit-contract) — the exact
   exports/imports a guest compiles against
4. [Security Model](/streaming-platform/plugins/security-model) — the
   sandbox boundaries, in depth
5. [Building a Plugin](/streaming-platform/plugins/building-a-plugin) — a
   worked tutorial
6. [Styling a Plugin](/streaming-platform/plugins/styling) — Tailwind CSS
   inside a plugin's UI components
7. [Email Provider Plugins](/streaming-platform/plugins/email-providers) —
   the newest capability, and the most instructive example of how a new
   escape hatch gets added safely (host-enforced allowlist, not
   guest-trusted)

## What a plugin can declare

| Capability | Manifest section | Needs review? |
|---|---|---|
| Scheduled/manual jobs | `[[jobs.job]]` | no |
| Homepage/page slots | `[[slots]]` | only if `trusted_html = true` |
| Static JS/CSS components | `[assets]` | no |
| Public API routes | `[[api_routes]]` | **yes** |
| Public pages | `[[pages]]` | **yes** |
| Admin-only settings pages | `[[admin_pages]]` | no (already admin-gated) |
| Read/write specific platform tables | `[[database.platform_access]]` | **yes** |
| Send email via an arbitrary HTTP API | `[[email_providers]]` | **yes** |

"Needs review" means: the install flow's review-and-approve screen is
mandatory, with no auto-approval path, for any manifest declaring one of
these. See [Security Model](/streaming-platform/plugins/security-model)
for exactly why each one crosses that line.

## Provider extension points

The platform has several "pick one of N backends" registries. Only one is
currently plugin-extensible — the other two are compile-time Rust, not
something a `.splugin` upload can add to yet:

| Provider type | Extensible via plugin? | Adding a new one |
|---|---|---|
| Email (`EmailProvider`) | **Yes** | `[[email_providers]]` in a plugin manifest — see [Email Provider Plugins](/streaming-platform/plugins/email-providers) |
| Video storage (`StorageBackend`) | No | Implement the trait in `crates/sp-domain/src/storage/` (see `filesystem.rs`/`s3.rs`), register in `storage::resolve_provider`'s match arm |
| Embed hosts (mirror providers) | No | Add an entry to `sp_domain::embed_providers`'s built-in table (id, display name, URL template, `frame_origin` for CSP) |

Storage isn't pluggable today for a concrete reason, not an oversight: the
WIT contract (`crates/sp-plugin-host/wit/plugin.wit`) is string-in/
string-out only — no binary/streaming primitive a guest could receive or
return raw video bytes through. The forward-compatible path, if built, is
URL indirection: a plugin exports a function returning a presigned
upload/download URL, and the host streams bytes directly to/from that URL
via `reqwest` — the guest never touches the bytes. `StorageBackend`
(`crates/sp-domain/src/storage/mod.rs`) is already shaped so that addition
wouldn't change any existing caller of `resolve()`.

## Two working examples ship in the repo

- `plugins/example-watch-party` — synchronized group-watch rooms. Uses
  jobs, a homepage slot, a public API route, a public page, and
  platform-table read access (`SELECT` on `media_items`).
- `plugins/example-sendgrid` — sends transactional email via SendGrid's
  HTTP API instead of SMTP. Uses `[[email_providers]]`, an admin settings
  page, and its own private table for config. The complete worked example
  for [Email Provider Plugins](/streaming-platform/plugins/email-providers).

## What a plugin looks like from the outside

Once installed and enabled, a plugin is indistinguishable from a built-in
feature almost everywhere it plugs in:

- Its jobs show up in `/admin/jobs`, same run-history UI, same manual
  trigger button, as any built-in job.
- Its email provider (if any) shows up in the `/admin/settings/email`
  provider picker, next to SMTP.
- Its public pages/API routes are mounted at `/plugins/{id}/...`.
- Its admin pages are mounted at `/admin/plugins/{id}/...`, nested under
  the admin sidebar's "Plugins" group.

## What's *not* built yet

- No plugin marketplace/registry — install is a manual `.zip` (`.splugin`)
  upload through the admin UI.
- No live reload for jobs/email-provider registrations — both wire into
  their respective registries once, at boot, matching the existing job
  system's documented tradeoff. A plugin installed while the server is
  running needs a restart before its job/provider actually appears; slots,
  components, and pages *are* live (see `AppState::reload_plugins`).
- No plugin-to-plugin communication.
- No generic outbound-HTTP capability — only the specific,
  allowlist-scoped `http-post` import that backs email providers today. A
  future capability needing different network access (e.g. a webhook
  receiver, a different outbound API shape) would get its own scoped WIT
  import, not a blanket "give plugins the internet" toggle.
