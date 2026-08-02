# Installation

## Requirements

- Rust (stable toolchain)
- Node.js 22+ (frontend build — Tailwind v4, htmx, Lit components)
- PostgreSQL 17 (via Docker Compose for local dev, or your own instance)
- `sqlx-cli` (optional, for manual migration control)

## Local development

```bash
cp .env.example .env
openssl rand -base64 24                        # POSTGRES_PASSWORD
cargo run --bin streaming-platform gen-key      # APP_SECRET_KEY

docker compose up -d postgres
cd frontend && npm install && npm run build && cd ..
cargo run
```

`docker compose up -d postgres` runs the database only — the app runs via
`cargo run` for the normal edit/rebuild loop. `docker compose --profile full
up -d` runs the database **and** app container together, for a self-hoster
deployment that doesn't want to build a Rust toolchain image locally.

Migrations apply automatically at boot (`sqlx::migrate!()` runs
`migrations/*.sql`, embedded at compile time). No manual schema step needed
beyond having a database and user for the app to connect as.

### Create the first account

```bash
SP_PASSWORD='at-least-ten-chars' cargo run -- create-user alice admin
```

Ten characters minimum — enforced by the app itself
(`hash_password`), not just a UI hint. A CLI/admin-created account is
trusted immediately (no email verification step); only self-registration
goes through activation.

### Roles

| Role | Grants |
|---|---|
| `viewer` | Browse, watch, mark watched, report dead links |
| `translator` | + submit/edit own subtitles, see drafts |
| `validator` | + moderate subtitles, edit content metadata, moderate comments |
| `encoder` | + manage embed links, manage pages (no subtitle moderation) |
| `admin` | Everything — users, jobs, rules, themes, settings, plugins |

Roles are a set, not a ladder: an account can hold more than one (e.g.
`translator,validator`) and gets the union of their permissions.

## Database user & roles (external / production Postgres)

`docker compose up -d postgres` provisions the app's user/database for you.
Against a Postgres instance you manage yourself, create both by hand:

```sql
CREATE USER streaming WITH PASSWORD 'change-me';
CREATE DATABASE streaming OWNER streaming
  TEMPLATE template0 ENCODING 'UTF8'
  LOCALE_PROVIDER icu ICU_LOCALE 'und-x-icu';
```

`TEMPLATE template0` is required alongside `ICU_LOCALE` — `template1` is a
live, connectable database, so Postgres refuses to change its locale on a
database cloned from it; `template0` is guaranteed empty/frozen and allows
it.

### Grants beyond normal CRUD

- **`CREATEROLE`** — the plugin system provisions one scoped Postgres role
  and schema per installed plugin, so the app's connecting role must be
  allowed to create roles:
  ```sql
  ALTER ROLE streaming CREATEROLE;
  ```
- **`createrole_self_grant`** — Postgres 16+ does not automatically grant a
  role membership in roles it creates, but `CREATE SCHEMA ... AUTHORIZATION`
  (used right after provisioning a plugin's role) requires exactly that.
  Without this, every plugin install fails with `must be able to SET ROLE
  "plugin_<id>"`:
  ```sql
  ALTER ROLE streaming SET createrole_self_grant = 'set,inherit';
  ```
  Skip this if you never plan to install plugins.

Neither grant is needed for the bundled Docker Compose Postgres — its
`POSTGRES_USER` is already a superuser there, which implies both.

## Compile-time query checking

sqlx verifies SQL against a live database at build time.

```bash
export DATABASE_URL=postgres://streaming:...@127.0.0.1:5432/streaming
cargo build
```

For CI/offline builds, the query cache is committed:

```bash
cargo sqlx prepare       # writes .sqlx/
```

Regenerate whenever a query changes, or CI fails with a stale-cache error.

## Development loop

```bash
cargo test --workspace
cargo clippy --workspace --all-targets
cd frontend && npm run dev      # rebuild on change
```

Adding a Tailwind class to a template requires a frontend rebuild — Tailwind
scans the Tera files (both `templates/` and `data/themes/**`) at build time,
and a missing class fails silently as broken layout, not an error.
