# Themes

`/admin/settings/themes`. Two layers, both live-swapped without a restart:

1. **CSS-variable presets** — a fixed, code-defined list (`themes::VARIABLES`
   — colors, corner radius, one font). Edited inline in the admin UI,
   applied as a `<style>` block's custom properties. Never touch structural
   tokens (sidebar width) or status colors (ok/warn/danger) — those are
   documented as "never decoration" in `app.css`.
2. **Per-theme file overrides** — a directory under `Config::themes_dir()`
   with `templates/` (Tera template overrides, `__` stands in for `/` in
   filenames) and `static/` (`style.css`, `script.js`, plus an
   auto-generated `tailwind.css` — see below — all served at
   `/theme-assets/{filename}`).

## The `default` theme

Recreated at every boot (`sync_builtins`), admin cannot delete it, starts
with empty `variables` (meaning "use the compiled `app.css` defaults") so
the shipped look never silently drifts. A theme with no custom
`style.css`/`script.js`/`tailwind.css` gets a harmless empty response with
the right `Content-Type` at `/theme-assets/*` — not a 404 — because
`base.html` unconditionally links all three.

## Creating a theme

"Create blank" or "Copy" (clones another theme's variables **and** its
file overrides) or "Import" (a `.zip` exported from another instance).
Export/import round-trips template overrides, static assets, and
variables together.

## Editing template overrides

The admin file editor (`theme-code-editor` web component, syntax
highlighting) validates before writing — a broken template that would
fail to compile is never persisted, so a bad edit can't silently break the
live site. If a theme's files end up broken anyway (direct file edit, a
restored backup), boot falls back to the compiled-in defaults, loudly
logged, rather than failing the whole process over one theme.

## Cache header on theme assets

`/theme-assets/{style.css,script.js,tailwind.css}` sends
`Cache-Control: no-cache` — the active theme (and its files) can change at
any time via admin import/activation, with no cache-busting query/hash in
the URL. Without this, a CDN or browser serving a guessed default TTL will
keep serving a stale (or empty) response until a manual purge — this
actually happened in production behind Cloudflare before the header was
added.

## Building a theme that renders correctly

A theme's template overrides can use **any** Tailwind class, including
ones that appear nowhere in the base template set, with **no rebuild of
the app image** and no Node/npm needed on the deployed instance at all.

Every time an admin saves a template override (or imports a theme) through
`/admin/settings/themes`, the server itself shells out to a standalone
Tailwind CLI binary (`sp_domain::themes::build_css`), scanning that
theme's `templates/` directory for class names and writing
`data/themes/{slug}/static/tailwind.css`. It loads in `base.html` right
before the theme's own hand-written `style.css`, so hand-written rules
still win on conflict. This runs synchronously on save; a theme with no
`templates/` override yet, or a missing binary, is a silent no-op — it
never blocks the save itself.

Two config values control where the CLI and its token file live, and
**neither has to point inside the app's own image**:

- `TAILWINDCSS_BIN` (env var, default `bin/tailwindcss`) — the CLI binary.
- `THEME_TOKENS_CSS` (env var, default `static/theme-tokens.css`) — the
  `@theme` token block the CLI compiles against, so a theme's class output
  (colors, spacing, etc.) matches the main `app.css`.

The shipped `Dockerfile` bakes the binary into the runtime image via a
multi-stage `COPY --from=tailwindcss` build stage. An operator who wants
to bump the Tailwind version independent of app releases can instead mount
it — e.g. a Kubernetes init container (or sidecar) populating a shared
volume from a small `tailwindcss` image, with the app container mounting
that volume read-only and `TAILWINDCSS_BIN` pointed at it. Either way, the
binary just needs to be a readable, executable path at container startup.

Plain CSS in the theme's own `static/style.css` still works exactly as
before — served live from disk, no build step involved, useful for
anything Tailwind's utility classes don't cover.
