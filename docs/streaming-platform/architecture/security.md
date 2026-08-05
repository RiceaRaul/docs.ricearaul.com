# Security Model

## Authentication

- Passwords: argon2id, 10-character minimum enforced app-wide
  (`hash_password`), no exception for demo/test accounts — a chart or
  script that tries to seed a literal `admin`/`viewer` password fails at
  this check, by design.
- Session tokens: stored only as SHA-256 hashes (`sessions.token_hash`) —
  the raw token exists only in the cookie and the moment it's issued.
- Login failure is a single, undifferentiated error for "no such user" and
  "wrong password" — the password hash is verified even when the user is
  missing (against a dummy hash), so response timing doesn't reveal which
  usernames exist. A pending (unactivated) self-registration reads the
  same way, for the same reason.

## Authorization

Five roles as a **set**, not a ladder — `translator,validator` gets the
union of both. Every sensitive handler names a `Require<{ perm::X }>`
extractor; that's the actual gate. A missing nav link in a template hides
a button, nothing more — the enforcement lives in the extractor a handler
is compiled against, so a route cannot be left ungated by omission the way
a forgotten `if user.can(...)` check could be.

## CSRF

A layer, accepting either a header (`x-csrf-token`, used by htmx requests)
or a form field — same double-submit-cookie pattern either way.

## Content Security Policy

`frame-src` is generated from the **live** embed-provider registry on
every request. A pasted embed URL is parsed down to an opaque
`external_id`; the iframe `src` is rebuilt server-side from the provider's
own template — the stored value never reaches the page as a URL a user
supplied. A custom embed provider may not declare its `frame_origin` as
this instance's own base URL — the one configuration that would make the
iframe sandbox escapable.

## Media playback

- **Native video is signed-in only.** `/media/videos/{asset_id}/{*path}`
  (the origin every HLS request goes through, regardless of storage
  backend) 401s for anonymous requests outright — a native upload has no
  third-party host standing between it and a visitor the way an embed
  does, so this route is the only thing gating it.
- **Short-lived signed tokens**, not DRM by themselves: minted fresh every
  time `watch.rs` renders the page (`sp_domain::media_token`, HMAC-SHA256,
  6-hour TTL), bound to the asset id. Every `.m3u8` response gets its
  referenced lines rewritten to carry the same token forward, so fetching
  the master playlist alone covers every variant playlist and segment it
  points at. This bounds how long a copied-out URL keeps working; it does
  not stop a signed-in viewer from saving the file while watching.
- **AES-128 content encryption** is the actual DRM layer, applied on top of
  the above. Each transcode job generates a fresh 16-byte key per asset and
  seals it with the same AES-256-GCM cipher (`APP_SECRET_KEY`-derived) used
  everywhere else in this codebase for secrets at rest — the raw key is
  never written to disk outside the transcode job's own scratch directory,
  and never uploaded to the storage backend. ffmpeg bakes it into every
  rendition via `-hls_key_info_file`; the resulting `#EXT-X-KEY` playlist
  line gets the same token-rewrite treatment as every segment URL.
- **The key itself never touches the storage backend.** Playback fetches it
  through the same token-gated proxy, `GET /media/videos/{id}/key`, which
  decrypts it from `video_assets.encryption_key_ciphertext/_nonce` on the
  fly and returns the raw bytes — S3/filesystem never see it, so a leaked
  bucket or disk yields only ciphertext segments.
- **Subtitles are gated the same way.** `GET /subtitles/{id}.vtt` requires
  a signed-in session and checks the parent episode's own published
  status, closing what was previously a fully public, unauthenticated
  route.
- **Scope**: this protects against casual link-sharing and bucket/disk
  disclosure, not a determined signed-in viewer with screen-capture
  tooling — the same honest boundary this doc draws for secrets at rest.
  Multi-DRM (Widevine/FairPlay/PlayReady via a hosted license-server
  vendor) was evaluated and explicitly ruled out of scope: it requires an
  external paid vendor account and can't be self-hosted from this
  codebase alone.

## Secrets at rest

AES-256-GCM, key held outside the database (`APP_SECRET_KEY`, never
stored). No route returns a stored secret — the admin UI shows only a
"configured / not configured" state plus (for provider API keys) a
4-character hint. Applies uniformly to: metadata-provider API keys, SMTP
password, plugin role passwords.

This protects against a database disclosure, not a compromised host —
anything that can read the process environment can decrypt. That's the
stated boundary, not an oversight.

## Plugin sandbox

The deepest security boundary in this codebase. Full detail on
[Plugins → Security Model](/streaming-platform/plugins/security-model);
summary:

- WASM components (wasmtime, Component Model) with **no ambient
  filesystem, environment, or network access** — everything not
  explicitly listed as a WIT `import` is simply unreachable from inside
  the guest.
- A dedicated Postgres role + schema per plugin — Postgres's own GRANT
  system is the actual authorization boundary for what a plugin's SQL can
  touch, not application-level checking.
- Any capability reaching beyond a plugin's own sandboxed schema (network
  egress, raw-HTML slots, public API routes, public pages, platform-table
  access) forces a mandatory install-time review-and-approve screen — no
  auto-approval path exists once a manifest declares any of these.
- Fuel-limited execution (~50M wasmtime fuel units per call) and a 5-second
  wall-clock timeout via epoch interruption — a hung or runaway plugin call
  is killed, not merely slow.

## Operational

- Unreachable embed hosts are refused at configuration time (a live probe
  runs before a custom provider is stored) — a broken link is caught
  before it's ever shown to a viewer, not discovered by them.
