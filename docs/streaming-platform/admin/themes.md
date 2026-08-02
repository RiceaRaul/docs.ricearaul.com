# Themes

`/admin/settings/themes`. Two layers, both live-swapped without a restart:

1. **CSS-variable presets** — a fixed, code-defined list (`themes::VARIABLES`
   — colors, corner radius, one font). Edited inline in the admin UI,
   applied as a `<style>` block's custom properties. Never touch structural
   tokens (sidebar width) or status colors (ok/warn/danger) — those are
   documented as "never decoration" in `app.css`.
2. **Per-theme file overrides** — a directory under `Config::themes_dir()`
   with `templates/` (Tera template overrides, `__` stands in for `/` in
   filenames) and `static/` (`style.css`, `script.js`, served at
   `/theme-assets/{filename}`).

## The `default` theme

Recreated at every boot (`sync_builtins`), admin cannot delete it, starts
with empty `variables` (meaning "use the compiled `app.css` defaults") so
the shipped look never silently drifts. A theme with no custom
`style.css`/`script.js` gets a harmless empty response with the right
`Content-Type` at `/theme-assets/*` — not a 404 — because `base.html`
unconditionally links both tags.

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

`/theme-assets/{style.css,script.js}` sends `Cache-Control: no-cache` — the
active theme (and its files) can change at any time via admin
import/activation, with no cache-busting query/hash in the URL. Without
this, a CDN or browser serving a guessed default TTL will keep serving a
stale (or empty) response until a manual purge — this actually happened in
production behind Cloudflare before the header was added.

## Building a theme that renders correctly

The Docker image's frontend build stage must have `data/themes/` in its
build context — Tailwind's `@source` glob scans it for class names at
build time. A custom theme's override templates that use Tailwind classes
not already used anywhere in the base template set need a rebuild with
those files present, or the classes simply never get generated (silent
missing-CSS, not an error). Two ways around needing a rebuild per theme
change:

- Reuse Tailwind classes already present in the base templates.
- Put custom styling as plain CSS in the theme's own `static/style.css` —
  that file is served live from disk, no build step involved.
