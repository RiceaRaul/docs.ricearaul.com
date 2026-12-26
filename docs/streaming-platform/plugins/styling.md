# Styling a Plugin (Tailwind CSS)

Plugin UI is one or more custom elements loaded as ES modules — the host
injects `<script type="module" src="/plugin-assets/{id}/{file}">` for
every entry under `[[assets.components]]`, exactly like `stream-player.js`
or `toast-host.js` in the core app. This page covers how to get Tailwind
classes working inside that.

## There is no `<link>` auto-wiring for plugin CSS

[Themes](/streaming-platform/admin/themes#building-a-theme-that-renders-correctly)
get an automatically-generated `/theme-assets/tailwind.css`, rebuilt on
every admin save. Plugins don't get an equivalent — the host only ever
injects `<script type="module">` tags for manifest-declared components,
never a `<link rel="stylesheet">`.

You *can* list a `.css` file under `[[assets.components]]` and it will be
served correctly at `/plugin-assets/{id}/{file}` — `plugin_asset()` infers
`Content-Type: text/css` from the extension. But nothing on the page links
it in. Point a component's `tag`/`file` pair at a `.css` file and
`base.html`'s injection loop will still try to load it as a JS module —
the browser fetches it, fails to parse it as a module, and logs a console
error. Don't do that.

## The supported pattern: bundle compiled CSS into the JS

Run Tailwind at your plugin's own build time — before packaging the
`.splugin` — and inline the output into the component itself via the
shadow root's `adoptedStyleSheets`. The single `<script type="module">`
tag the manifest already declares then carries everything; there's
nothing extra to serve or wire up.

### 1. Generate the CSS

Use the same standalone Tailwind CLI the platform itself vendors for
runtime theme builds
([releases](https://github.com/tailwindlabs/tailwindcss/releases)) — pin
the same version the app's `Dockerfile` uses, so output stays consistent
if you're ever comparing against the platform's own classes:

```bash
tailwindcss --input src/styles-input.css --output dist/component.css --minify
```

`src/styles-input.css`:

```css
@import "tailwindcss";
```

A plugin's shadow root has no access to the app's `@theme` token block or
its `--color-*` custom properties unless you explicitly forward them.
Either hardcode plugin-local design tokens in your own `@theme` block, or
have the component read `getComputedStyle` on `:host` and copy the
values the active theme already exposes on `:root` into local CSS vars.

### 2. Inline it into the component

With esbuild's `--loader:.css=text` (or a bundler's `?raw`/CSS-module
import), the compiled CSS becomes a plain string at bundle time:

```js
// bundler resolves this to the built CSS as a string
import styles from "./component.css" with { type: "css" };

class MyPluginBadge extends HTMLElement {
  constructor() {
    super();
    const root = this.attachShadow({ mode: "open" });
    root.adoptedStyleSheets = [styles];
    root.innerHTML = `<span class="rounded-full bg-accent px-2 py-1 text-xs">Live</span>`;
  }
}
customElements.define("my-plugin-badge", MyPluginBadge);
```

If your bundler doesn't support `type: "css"` import assertions yet, do
it manually:

```js
const sheet = new CSSStyleSheet();
sheet.replaceSync(rawCssString); // the compiled CSS, inlined as a string constant
root.adoptedStyleSheets = [sheet];
```

### 3. Ship the bundled output

Point `[[assets.components]]` at the **bundled** JS file (CSS included),
not the raw source:

```toml
[assets]
components = [
  { tag = "my-plugin-badge", file = "assets/my-plugin-badge.js" },
]
```

Same as any other asset — see
[Building a Plugin](/streaming-platform/plugins/building-a-plugin) for the
`.splugin` packaging step.

## Why this differs from theme CSS

Theme templates are edited live, through the admin UI, on the deployed
instance — so the server itself can shell out to Tailwind on every save,
with no source tree or build tooling required from whoever's running the
instance. Plugin code is compiled and packaged **once, by the plugin
author, before distribution**; there's no "edit this file on the running
instance" story for plugin code the way there is for a theme template, so
there's no equivalent runtime build step to hook Tailwind into. It has to
run once, at your own build time, like any other frontend bundling step.
