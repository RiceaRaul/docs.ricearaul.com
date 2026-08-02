# Configuration

Everything below is read once, at boot, by `Config::from_env()`
(`crates/sp-core/src/config.rs`). Invalid combinations fail fast — the
process refuses to start rather than run in a half-correct state.

## Environment variables

| Variable | Required | Default | Notes |
|---|---|---|---|
| `DATABASE_URL` | yes | — | `postgres://user:pass@host:5432/db` |
| `APP_SECRET_KEY` | yes | — | 32-byte key, 64 hex characters. Encrypts provider credentials, SMTP password, plugin role secrets at rest (AES-256-GCM). Rotating it makes every stored secret undecryptable. |
| `APP_BIND` | no | `127.0.0.1:8080` | Listen address |
| `APP_BASE_URL` | no | `http://localhost:8080` | Used to build absolute links in emails (activation, invite) and for the CSP frame-src self-check |
| `APP_SECURE_COOKIES` | no | `false` | Must be `true` if `APP_BASE_URL` is `https://` — the app refuses to start otherwise. A cookie without `Secure` on an HTTPS deployment is sent in cleartext on any downgrade. |
| `APP_DATA_DIR` | no | `./data` | Themes, uploaded images, subtitles, plugin WASM files |
| `APP_DB_MAX_CONNECTIONS` | no | `16` | Postgres connection pool size |
| `APP_JOB_CONCURRENCY` | no | `4` | Max jobs running at once |
| `RUST_LOG` | no | `info,sqlx=warn` | Standard `tracing_subscriber` filter syntax |

## Generating `APP_SECRET_KEY`

```bash
cargo run --bin streaming-platform gen-key
```

or

```bash
openssl rand -hex 32
```

Must be exactly 64 hex characters (32 bytes) — `Cipher::from_hex_key`
rejects anything else as a hard error, not a silently-padded key.

## `APP_DATA_DIR` layout

```
data/
├── themes/<slug>/
│   ├── templates/   # Tera overrides, `__` stands in for `/` in filenames
│   └── static/      # style.css, script.js
├── images/          # uploaded posters/backdrops/covers/theme previews
├── subtitles/        # uploaded .vtt files
└── plugins/<id>/
    └── plugin.wasm   # written at install time
```

## Runtime settings (not environment variables)

Some configuration lives in the `settings` table instead, because it's
admin-editable at runtime and a new setting shouldn't need a redeploy:
active theme, active locale, homepage layout, registration mode,
allow-user-invites, SMTP/SendGrid configuration, email templates. See
[Admin](/streaming-platform/admin/themes) for what's editable where.
