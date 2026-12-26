# Building a Plugin

Walks through the actual steps used to build and verify
`plugins/example-sendgrid` — every command here was run for real against a
live instance, not theoretical.

## Prerequisites

```bash
cargo install cargo-component
rustup target add wasm32-wasip1   # or wasm32-wasip2
```

## 1. Scaffold

```
plugins/my-plugin/
├── Cargo.toml
├── wit/
│   └── plugin.wit          # copied verbatim from crates/sp-plugin-host/wit/plugin.wit
├── src/
│   └── lib.rs               # your guest code — bindings.rs is generated, don't hand-write it
└── package/
    ├── manifest.toml
    └── migrations/
        └── 0001_init.sql    # only if your plugin owns tables
```

`Cargo.toml`:

```toml
[workspace]

[package]
name = "my-plugin"
version = "0.1.0"
edition = "2021"

[dependencies]
wit-bindgen-rt = { version = "0.44.0", features = ["bitflags"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"

[lib]
crate-type = ["cdylib"]

[package.metadata.component]
package = "component:my-plugin"
target = { world = "plugin", path = "wit/plugin.wit" }

[package.metadata.component.dependencies]

[profile.release]
lto = true
codegen-units = 1
strip = true
```

`[workspace]` as an empty table keeps this plugin's `Cargo.lock` isolated
from the platform's own workspace — it's a fully independent crate.

## 2. Write the manifest

```toml
[plugin]
id = "my_plugin"
name = "MyPlugin"           # PascalCase — becomes the Postgres schema name
version = "0.1.0"
description = "What it does."
```

Add sections for whatever capabilities you need — see the
[Manifest Reference](/streaming-platform/plugins/manifest-reference) for
every field and which ones trigger the mandatory review screen.

## 3. Implement the guest

```rust
#[allow(warnings)]
mod bindings;

use bindings::{db_execute, db_query, log, Guest};

struct Component;

const MANIFEST_JSON: &str = r#"{"plugin":{"id":"my_plugin","name":"MyPlugin","version":"0.1.0","description":"..."}}"#;

impl Guest for Component {
    fn manifest() -> String { MANIFEST_JSON.to_string() }

    fn run_job(job_id: String) -> Result<String, String> {
        Err(format!("unknown job: {job_id}"))   // stub if you declare none
    }

    fn send_email(_provider_id: String, _to: String, _subject: String, _body_html: String)
        -> Result<String, String>
    {
        Err("not an email provider".to_string())   // stub if you declare none
    }

    fn render_slot(_slot_name: String) -> String { String::new() }

    fn handle_request(_method: String, _path: String, _query: String, _body: String) -> (u16, String) {
        (404, "{\"error\":\"not found\"}".to_string())
    }

    fn render_page(path: String) -> Result<String, String> {
        Err(format!("no such page: {path}"))
    }
}

bindings::export!(Component with_types_in bindings);
```

**Every export must be implemented, even trivially, whether or not your
manifest declares that capability** — the world requires it. See
[WIT Contract](/streaming-platform/plugins/wit-contract) for why.

## 4. Build

```bash
cd plugins/my-plugin
cargo component build --release
```

**Use `--release`, not the debug default.** A debug build of even the
minimal example plugin was ~3.8MB — comfortably over axum's default 2MB
body limit on the install-upload route, and the upload failed with a
confusing "Error parsing `multipart/form-data` request" (the body gets
truncated mid-frame, which surfaces as a parse error, not a clean 413).
The same plugin built `--release` came in at ~95KB.

Output: `target/wasm32-wasip1/release/my_plugin.wasm` (or `wasip2`,
matching whichever target you added).

## 5. Package as `.splugin`

A `.splugin` is a zip with a fixed shape — `manifest.toml` and
`plugin.wasm` at the root, `migrations/*.sql` and `assets/*` in their own
directories:

```bash
mkdir -p /tmp/pkg/migrations
cp package/manifest.toml /tmp/pkg/
cp target/wasm32-wasip1/release/my_plugin.wasm /tmp/pkg/plugin.wasm
cp package/migrations/*.sql /tmp/pkg/migrations/ 2>/dev/null

cd /tmp/pkg
python3 -c "
import zipfile, os
with zipfile.ZipFile('my-plugin.splugin', 'w') as z:
    z.write('manifest.toml')
    z.write('plugin.wasm')
    for f in os.listdir('migrations'):
        z.write(f'migrations/{f}', f'migrations/{f}')
"
```

(No `zip` binary needed — Python's `zipfile` module produces the exact
same format `plugin_package::extract` expects.)

## 6. Install

Admin UI: `/admin/plugins/install`, upload the `.splugin`. If your
manifest declared anything that triggers review (see the reference table),
you land on a review-and-approve screen listing exactly what's being
granted — approve to actually install.

Via `curl`, for scripting/testing:

```bash
# upload
curl -b cookies.txt -X POST http://localhost:8080/admin/plugins/install \
  -H "x-csrf-token: $CSRF" \
  -F "package=@my-plugin.splugin;type=application/zip"
# → 200 with the review page, containing a confirm-install token in its action URL

# approve
curl -b cookies.txt -X POST "http://localhost:8080/admin/plugins/$TOKEN/confirm-install" \
  -H "x-csrf-token: $CSRF" -d "decision=approve"
```

## 7. Restart if the plugin declares jobs or email providers

Both wire into their registries once, at boot — see
[boot-only state](/streaming-platform/architecture/overview#live-swap-vs-boot-only-state).
Everything else (slots, pages, components, admin pages) is live
immediately after install, no restart needed.

## 8. Styling

If your plugin ships a UI component and wants Tailwind classes, see
[Styling a Plugin](/streaming-platform/plugins/styling) — short version:
compile with the standalone Tailwind CLI at your own build time and inline
the CSS into the component's shadow root via `adoptedStyleSheets`, since
(unlike themes) there's no automatic `<link>` wiring for plugin CSS.

## 9. Verify

Check `plugin_registry`:

```sql
SELECT id, name, enabled FROM plugin_registry;
```

Hit whatever surface your plugin exposes — a page at
`/plugins/{id}/{path}`, an admin page at `/admin/plugins/{id}/{path}`, a
job's manual-trigger button at `/admin/jobs`. Watch the server log —
everything the guest logs via its `log()` import shows up tagged with the
plugin id.
