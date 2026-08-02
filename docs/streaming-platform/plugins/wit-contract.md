# WIT Contract

Every plugin compiles against `wit/plugin.wit` — the [WebAssembly
Interface Types](https://component-model.bytecodealliance.org/design/wit.html)
world every guest component must satisfy. It lives at
`crates/sp-plugin-host/wit/plugin.wit`, and an **identical copy** must sit
alongside each plugin's own source (`plugins/<name>/wit/plugin.wit`) — the
guest's `cargo component build` generates bindings from its own local
copy, so the two must always agree.

**The core rule:** `export` = the host calls *into* the guest. `import` =
the guest calls *out* to the host. Anything not listed under `import` is
simply unreachable from inside the sandbox — there is no ambient
filesystem, environment, or network access at all.

```wit
package streaming:plugin@0.1.0;

world plugin {
  // — exports: host calls guest —
  export manifest: func() -> string;
  export run-job: func(job-id: string) -> result<string, string>;
  export render-slot: func(slot-name: string) -> string;
  export handle-request: func(method: string, path: string, query: string, body: string) -> tuple<u16, string>;
  export render-page: func(path: string) -> result<string, string>;
  export send-email: func(provider-id: string, to: string, subject: string, body-html: string) -> result<string, string>;

  // — imports: guest calls host —
  import log: func(level: string, msg: string);
  import http-post: func(url: string, headers: list<tuple<string, string>>, body: string) -> result<tuple<u16, string>, string>;
  import db-query: func(sql: string, params: list<string>) -> result<string, string>;
  import db-execute: func(sql: string, params: list<string>) -> result<u64, string>;
}
```

## Exports (every guest must implement all of them)

A WASM component that doesn't implement every export the world declares
fails to satisfy the world — it won't even instantiate. This has a real
consequence: **adding a new required export is a breaking change for every
existing plugin**, including ones that have no use for the new capability.
When `send-email` was added, `example-watch-party` needed a one-line stub:

```rust
fn send_email(_provider_id: String, _to: String, _subject: String, _body_html: String) -> Result<String, String> {
    Err("watch_party does not provide an email provider".to_string())
}
```

| Export | Called when | Notes |
|---|---|---|
| `manifest()` | (currently only the ignored integration test) | Meant to cross-check the guest's self-description against the packaged `manifest.toml` — not yet wired into the real install flow, which trusts the packaged TOML directly today. |
| `run-job(job-id)` | The scheduler fires a declared job, or an admin clicks "Run now" | `job-id` always matches a `[[jobs.job]]` entry |
| `render-slot(slot-name)` | A theme template calls `slot(name="...")` | `slot-name` always one of `sp_web::theme::SLOTS` |
| `handle-request(method, path, query, body)` | `/plugins/{id}/api/*` (public) or `/admin/plugins/{id}/api/*` (admin-gated) | Plugin fully owns status code and body; host does no interpretation beyond fuel/time limits |
| `render-page(path)` | `/plugins/{id}/{path}` or `/admin/plugins/{id}/{path}` | Returned HTML is real markup, not escaped |
| `send-email(provider-id, to, subject, body-html)` | An admin picked this plugin's provider id as the active email provider | `provider-id` matches one of possibly several `[[email_providers]]` entries |

## Imports (the guest's only reach beyond pure computation)

| Import | What it does | Constraint enforced by the host |
|---|---|---|
| `log(level, msg)` | Structured logging via `tracing`, tagged with the plugin id | None — this is the one import with no restriction, since it can't affect anything outside logs |
| `db-query(sql, params)` | Runs against a connection authenticated as this plugin's **own** Postgres role | Postgres's own GRANT system, not the host, decides what the SQL can touch — the plugin's schema, plus whatever `platform_access` was approved at install |
| `db-execute(sql, params)` | Same connection, for statements that don't return rows | Same as above |
| `http-post(url, headers, body)` | The **only** network reach any guest has | The target URL's host must match one of this plugin's manifest-declared `allowed_host` values, or the call is rejected before any request is made — see [Security Model](/streaming-platform/plugins/security-model) |

## Why params/results are strings almost everywhere

WIT has no dynamic/`any` type suitable for arbitrary SQL parameters or
JSON-shaped values. `db-query`/`db-execute` bind every param as `TEXT` and
leave casting to the plugin's own SQL; `db-query`'s result is a JSON array
of objects (column names as keys), built host-side from the row set,
values stringified except integers and booleans which stay typed. This is
the same tradeoff every text-protocol query interface makes — a plugin
author who wants typed values parses them guest-side.

## Regenerating bindings

`cargo component build` regenerates `src/bindings.rs` from the local
`wit/plugin.wit` on every build — never hand-edit that file. If you change
the WIT contract:

1. Edit `crates/sp-plugin-host/wit/plugin.wit`
2. Copy it verbatim to every plugin's own `wit/plugin.wit`
3. Implement the corresponding host-side function
   (`sp-plugin-host/src/lib.rs`, `impl PluginImports for GuestState`) for a
   new import, or a new `call_*` method on `PluginHost` for a new export
4. Rebuild every existing plugin — a new required export needs a stub, at
   minimum, in each one
