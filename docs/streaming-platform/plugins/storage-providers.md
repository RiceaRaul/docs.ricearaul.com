# Storage Provider Plugins

Backs native video upload with an object store the platform has no
built-in support for (anything not S3-compatible, or S3 reached through
credentials/logic a plugin wants to own rather than hand to the platform).
The interesting part isn't the S3 API — it's how a WASM guest that can
only pass strings across its ABI ends up moving gigabytes of video without
ever touching the bytes.

## Why this needed a different shape than email

[Email Provider Plugins](/streaming-platform/plugins/email-providers)
reach the outside world through one host import, `http-post(url, headers,
body)` — fine for an email body, hopeless for a video file. Passing a
multi-gigabyte upload through `body: string` would mean holding the whole
thing in the guest's linear memory, well past this sandbox's fuel/time
budget, just to hand it straight back out again.

The fix is **URL indirection**: the guest never sees the bytes at all.

```
Admin uploads a video through the normal upload form
        │
        ▼
admin_video::episode_video_upload streams it to local scratch,
then to whichever StorageBackend is active
        │
        ▼
PluginStorageBackend::put_file(key, local_path)
        │
        ▼
host.call_presign_upload(plugin_id, provider_id, key)
        │
        ▼
Guest's presign-upload(provider-id, key) export runs
  — reads its own AWS credentials via db-query against its own schema
  — computes a real AWS SigV4 presigned PUT URL, pure HMAC-SHA256 math,
    no network call needed to produce it
  — returns the URL string, nothing else
        │
        ▼
Host receives the URL, checks its host against this provider's
declared allowed_host (defense in depth — a guest returning a URL on
some other host would otherwise get the host to PUT bytes anywhere)
        │
        ▼
Host opens the local file, streams it directly to that URL via
reqwest::Body::wrap_stream — the guest was never in this path
        │
        ▼
Bytes land in the real bucket
```

`presign-download` is the same shape in reverse (`get_reader`). Neither
export's return value is ever bigger than a URL.

## The one operation that doesn't fit that shape

Deleting a rendition folder (`delete_prefix`, called when re-transcoding
drops a rendition or an upload is deleted outright) isn't "one object, one
URL" — it's "however many segments happen to be in this folder," unknown
until something lists the bucket. A presigned URL can't cover an unknown
set of keys, so this one export works differently:

```wit
export delete-storage-prefix: func(provider-id: string, prefix: string) -> result<_, string>;

import http-request: func(
  method: string, url: string,
  headers: list<tuple<string, string>>, body: string,
) -> result<tuple<u16, string>, string>;
```

The **guest** does the list+delete itself — real ListObjectsV2 and
Multi-Object-Delete calls against S3's actual XML API, entirely inside the
sandbox, via `http-request`. This is small, control-plane-only traffic
(XML request/response bytes, not video), so the string-in/string-out
boundary that ruled out `presign-upload`/`presign-download`'s bytes is
completely fine here. `http-request` is a generic-verb sibling of email's
`http-post` — same host-enforcement shape, checked against a *separate*
allowlist (`[[storage_providers]]`'s `allowed_host`, not
`[[email_providers]]`'s) so a plugin's storage reach and email reach never
share exposure.

## The manifest declaration

```toml
[[storage_providers]]
id = "s3"
name = "S3 (plugin)"
allowed_host = "s3.eu-north-1.amazonaws.com"
```

`allowed_host` is checked twice, at two different layers:

1. **Host-side, on every `http-request` call** — enforced in
   `sp_plugin_host`, identical mechanism to email's `http-post` allowlist.
2. **Host-side again, on every presigned URL the guest returns** — a
   second, independent check (`PluginStorageBackend::check_host` in
   `crates/sp-domain/src/storage/plugin.rs`) before the host will stream a
   single byte to or from it. A guest can't get either byte-transfer path
   to touch anywhere but its declared host, even though those two calls
   never go through `http-request` at all.

## Why path-style S3 addressing, not virtual-hosted

`allowed_host` is a fixed string, written into the manifest and reviewed
at **install** time. Which *bucket* to use is admin-configured *after*
install, through the plugin's own settings page — the manifest author
can't know it in advance. Virtual-hosted S3 addressing
(`{bucket}.s3.{region}.amazonaws.com`) would bake that not-yet-known
bucket name into the very host the allowlist has to match, so the example
plugin uses path-style instead (`s3.{region}.amazonaws.com/{bucket}/{key}`)
— the host stays fixed to a region only, and the admin's later bucket
choice lives in the path, where it can't break the manifest's own
declaration. One real consequence: **the plugin is region-locked at build
time**. An admin's configured region must match what's compiled into
`allowed_host`, or every presigned URL fails the host check — a
misconfiguration the platform catches loudly (a 500, not a silent wrong-
region request), not a bug to work around.

## Row shape: no secret half in the platform's own table

An S3 row (the built-in kind) stores its secret access key encrypted in
`storage_providers.secret_key_ciphertext/_nonce`, same AES-256-GCM scheme
used everywhere else in this codebase. A **plugin** storage row stores no
secret at all — `config` only ever holds `{plugin_id, provider_id,
allowed_host}`, all non-sensitive. Real credentials live in the plugin's
own Postgres schema, set through its own admin settings page, read back
through its own `db-query` calls — the exact same posture
[Email Provider Plugins](/streaming-platform/plugins/email-providers)
already established for its API key.

`storage_providers` rows for a plugin are synced automatically —
`plugins_runtime::load` disables every `kind = 'plugin'` row up front,
then re-enables (upserting id/display-name/config) one per
`[[storage_providers]]` entry, for whichever plugins actually load that
pass. A disabled or uninstalled plugin's row just doesn't get re-enabled;
no separate cleanup path, same "recompute from the manifest every time"
reasoning `sync_builtins` already uses for the filesystem row. A
`video_assets` row that already used a now-disabled provider keeps
resolving and playing fine — `resolve_provider` doesn't check `enabled`,
only the admin-facing upload pickers do.

## The complete worked example

`plugins/example-s3-storage` — real AWS SigV4, hand-rolled (no AWS SDK: a
guest has no ambient network beyond `http-request`, so there's nothing for
an SDK's own HTTP client to run on top of). `src/aws_sigv4.rs` is pure
HMAC-SHA256/SHA-256 computation (`hmac`+`sha2`, no OS calls), unit-tested
against AWS's own published presigned-URL structure. `src/time.rs` derives
`X-Amz-Date` from the guest's WASI wall clock — the same baseline
capability every `cargo component` guest already links for `getrandom`,
not something specific to this plugin.

```rust
// plugins/example-s3-storage/src/lib.rs
fn presign_upload(provider_id: String, key: String) -> Result<String, String> {
    if provider_id != "s3" { return Err(format!("unknown provider: {provider_id}")); }
    let cfg = get_config()?;                    // db-query against this plugin's own schema
    let now = time::now_utc();
    Ok(credentials(&cfg).presign("PUT", &key, 900, (&now.0, &now.1)))
}
```

`delete_storage_prefix` runs a real ListObjectsV2 (paginating on
`continuation-token`) then batches the results into 1000-key
Multi-Object-Delete POSTs — one rendition folder can hold hundreds of
segments, and this whole call has to finish inside the host's per-call
wall-clock limit, so it's one batched request, not one `DELETE` per key.

Verified against a real compiled component through actual wasmtime
instantiation (not a unit test bypassing the ABI): `manifest()` and
`presign_upload()` both called successfully through
`sp_plugin_host::PluginHost`, confirming the new WIT exports round-trip
correctly host↔guest.

## Building your own

- `[[storage_providers]]` in the manifest, one entry per provider id
- Implement `presign-upload`/`presign-download`, returning a URL on your
  declared `allowed_host` — signing logic is entirely your own choice,
  nothing host-side cares how the URL was produced as long as its host
  matches
- Implement `delete-storage-prefix` using `http-request` for whatever
  list+delete calls your backend needs — small control-plane payloads
  only, this is not where video bytes flow
- Store credentials via `db-execute` into your plugin's own schema —
  never in the manifest
- If admins need to configure something (bucket, region, keys), an
  `[[admin_pages]]` settings page saved through `[[api_routes]]`, same
  pattern as the SendGrid example
