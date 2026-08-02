# Database

PostgreSQL 17. Migrations are forward-only in production — down-migrations
exist only for local iteration, never rely on them against real data.
`schema.md` and `design.md` in the repo are the authoritative deep
reference; this page is the map, not the territory.

## Core entities

`media_items` is the shared playable unit — both an episode and a movie are
one row here, distinguished by `kind`. `episodes` and `movies` each hold a
1:1 extension row keyed by `media_item_id`, matching the `UNIQUE (id, kind)`
+ composite-FK pattern that keeps "an episode has a season, a movie has a
slug, neither has the other's fields" enforced at the schema level, not
just in application code.

```
media_items (id, kind, title, status, ...)
├── episodes (media_item_id, season_id, episode_number, slug*, ...)
└── movies   (media_item_id, slug, release_year, ...)

series → seasons → episodes
embed_links (media_item_id → provider_id, external_id, health)
watch_progress, watchlist, subtitles, embed link reports
```

`*` `media_items.slug` — added so `/watch/{slug}` never leaks a sequential
ID. Movies reuse their existing `movies.slug` verbatim; episodes derive
`{series-slug}-s{season}e{episode}`.

## Identity & registration

```
users (id, username, email, password_hash, is_active, activated_at, ...)
user_roles (user_id, role)   -- a set, see permission model
sessions (token_hash, user_id, expires_at)
invites (token, created_by, email?, used_by, used_at, expires_at)
```

`is_active` and `activated_at` are independent: `is_active` is the admin
kill-switch, `activated_at` is "has this address been verified". A
CLI/admin-created account is activated immediately; only self-registration
leaves it `NULL` until the emailed link is clicked. `auth::login` checks
both — a pending self-registration reads as a wrong password, not a
distinct error, so it can't be used as a username oracle.

## Automation

```
jobs (id, enabled, interval_s, last_run_at, next_run_at)
job_runs (job_id, trigger, outcome, started_at, finished_at, log, ...)
  -- job_runs_one_active_idx: a partial unique index is the actual
  -- concurrency guard, not an application-level "is it running?" check,
  -- which would lose the race between a manual trigger and the scheduler
rules (id, enabled), rule_fires (audit trail of rule invocations)
domain_events (outbox pattern — a mutation and its event commit together)
```

## Plugins

```
plugin_registry (id, name, version, manifest JSONB, pg_role,
                  pg_role_secret (sealed), enabled, granted_platform_access)
```

Each plugin gets its own Postgres role + schema at install time
(`CREATE ROLE ... ; CREATE SCHEMA ... AUTHORIZATION ...`). The role's
password is sealed with the same `Cipher`/`APP_SECRET_KEY` as everything
else stored encrypted. See [Plugins](/streaming-platform/plugins/overview)
for the full model.

## Email

```
email_settings (id BOOLEAN PRIMARY KEY DEFAULT TRUE — singleton row,
                 active_provider, smtp_*, smtp_password_ciphertext/nonce)
email_templates (id, subject, body_html, updated_at)
  -- code-default / DB-override, same shape as themes/embed_providers:
  -- sync_builtins() reinserts code defaults on every boot but never
  -- overwrites a row an admin already customized
```

## Secrets at rest

Everything encrypted (SMTP password, provider API keys, plugin role
passwords) uses the same primitive: `Sealed { ciphertext, nonce }`,
AES-256-GCM, key derived from `APP_SECRET_KEY`. A fresh nonce per
encryption — reuse under the same key is what breaks GCM. This protects
against a database disclosure (`pg_dump` yields ciphertext), not against a
compromised host — anything that can read the process environment can
decrypt. That's the stated, honest boundary of the design.

## Public URL identifiers

Two deliberate exceptions to "just use the primary key" in URLs:

- `media_items.slug` — `/watch/{slug}` (see above)
- `embed_links.public_id` (`UUID`) — `/api/links/{id}/report`,
  `/api/links/{id}/health`. A link row has no natural human-readable name to
  slug, so a random UUID is the right shape instead.

Both are purely a URL-boundary translation — internal joins/FKs are
untouched, and this only applies to public-facing routes. Admin routes
still use plain sequential IDs (auth-gated, no real benefit to hiding them
there, and it would be a much larger refactor for no security gain).
