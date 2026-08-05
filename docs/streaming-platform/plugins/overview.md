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
   sends outbound email via an arbitrary HTTP API, host-enforced allowlist
8. [Storage Provider Plugins](/streaming-platform/plugins/storage-providers) —
   backs native video upload with a plugin-signed object store; the guest
   never touches raw video bytes (see why, below)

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
| Provide a video storage backend | `[[storage_providers]]` | **yes** |

"Needs review" means: the install flow's review-and-approve screen is
mandatory, with no auto-approval path, for any manifest declaring one of
these. See [Security Model](/streaming-platform/plugins/security-model)
for exactly why each one crosses that line.

## Provider extension points

The platform has several "pick one of N backends" registries:

| Provider type | Extensible via plugin? | Adding a new one |
|---|---|---|
| Email (`EmailProvider`) | **Yes** | `[[email_providers]]` — see [Email Provider Plugins](/streaming-platform/plugins/email-providers) |
| Video storage (`StorageBackend`) | **Yes** | `[[storage_providers]]` — see [Storage Provider Plugins](/streaming-platform/plugins/storage-providers) |
| Embed hosts (mirror providers) | No | Add an entry to `sp_domain::embed_providers`'s built-in table (id, display name, URL template, `frame_origin` for CSP) — no manifest capability for this yet |

Storage was the harder of the two to make pluggable, for a real reason
worth understanding before writing one: the WIT contract
(`crates/sp-plugin-host/wit/plugin.wit`) is string-in/string-out only — no
binary/streaming primitive a guest could receive or return gigabyte-scale
video bytes through. The shape that ships is **URL indirection**: a
storage plugin's guest code never touches an object's bytes at all — it
only computes/returns a presigned upload or download URL (e.g. real AWS
SigV4, computed guest-side from credentials it holds in its own Postgres
schema), and the *host* streams the actual bytes directly to/from that URL
via `reqwest`. Deleting a rendition folder is the one operation that isn't
byte-shaped at all, so it works differently: the guest performs its own
small list+delete API calls (XML/JSON control-plane only) through a
second, separately-allowlisted network import, `http-request` — see
[Storage Provider Plugins](/streaming-platform/plugins/storage-providers)
for the full shape and a real worked example against S3.

## Three working examples ship in the repo

- `plugins/example-watch-party` — synchronized group-watch rooms. Uses
  jobs, a homepage slot, a public API route, a public page, and
  platform-table read access (`SELECT` on `media_items`).
- `plugins/example-sendgrid` — sends transactional email via SendGrid's
  HTTP API instead of SMTP. Uses `[[email_providers]]`, an admin settings
  page, and its own private table for config. The complete worked example
  for [Email Provider Plugins](/streaming-platform/plugins/email-providers).
- `plugins/example-s3-storage` — native video storage backed by a real S3
  bucket, hand-rolled AWS SigV4 (no SDK). Uses `[[storage_providers]]`, an
  admin settings page, and its own private table for credentials. The
  complete worked example for
  [Storage Provider Plugins](/streaming-platform/plugins/storage-providers).

## What a plugin looks like from the outside

Once installed and enabled, a plugin is indistinguishable from a built-in
feature almost everywhere it plugs in:

- Its jobs show up in `/admin/jobs`, same run-history UI, same manual
  trigger button, as any built-in job.
- Its email provider (if any) shows up in the `/admin/settings/email`
  provider picker, next to SMTP.
- Its storage provider (if any) shows up in `/admin/settings/storage`,
  next to the built-in filesystem/S3 rows — same "Activate" toggle, same
  per-upload picker on the episode edit row.
- Its public pages/API routes are mounted at `/plugins/{id}/...`.
- Its admin pages are mounted at `/admin/plugins/{id}/...`, nested under
  the admin sidebar's "Plugins" group.

## What's *not* built yet

- No plugin marketplace/registry — install is a manual `.zip` (`.splugin`)
  upload through the admin UI.
- No live reload for jobs/email-provider/storage-provider registrations —
  all three wire into their respective registries once, at boot, matching
  the existing job system's documented tradeoff. A plugin installed while
  the server is running needs a restart before its job/provider actually
  appears; slots, components, and pages *are* live (see
  `AppState::reload_plugins`). Storage-provider *rows* do refresh live on
  toggle/uninstall (`plugins_runtime::load` re-syncs them every call), only
  the actual `PluginHost` registration is boot-only.
- No plugin-to-plugin communication.
- No generic outbound-HTTP capability — only the two specific,
  allowlist-scoped imports that exist today: `http-post` (email providers)
  and `http-request` (storage providers' list/delete calls). A future
  capability needing different network access (e.g. a webhook receiver)
  would get its own scoped WIT import, not a blanket "give plugins the
  internet" toggle.
