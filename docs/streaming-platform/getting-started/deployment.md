# Deployment

## Docker image

`Dockerfile` builds a fully static musl binary (`x86_64-unknown-linux-musl`)
running on a `scratch` base — no shell, no libc, ~75MB image. Chosen
specifically so the runtime image has no attack surface beyond the binary
itself: no shell to spawn even if something were compromised.

```
FROM node:22-alpine AS frontend   # Tailwind/htmx/Lit build
FROM rust:1.96-slim AS builder    # musl static build
FROM scratch                      # runtime — just the binary + templates + static assets
```

TLS is rustls throughout (SMTP via `lettre`'s `tokio1-rustls-tls`, outbound
HTTP via `reqwest`'s `rustls-tls`) — no OpenSSL dependency, which is what
makes the musl/scratch combination possible at all.

**Build gotcha:** `data/themes/` (custom theme template overrides) must be
present in the Docker build context — Tailwind's `@source` globs scan it at
build time. If you've created custom themes locally, `data/themes` needs to
exist (even as a placeholder — `.gitkeep`) so `COPY data/themes/
data/themes/` doesn't fail on a fresh checkout, and any theme you want its
Tailwind classes baked in for needs to actually be there when you build.

Runs as a fixed non-root UID (`10001`) — `scratch` has no `/etc/passwd`, but
a numeric UID needs no passwd entry to be enforced.

## Docker Compose (small/single-node)

```yaml
services:
  postgres: ...    # profile: default
  app: ...          # profile: full
```

```bash
docker compose --profile full up -d
```

## Helm chart (production)

Chart lives at `helm/streaming-platform/`. Covers:

- App `Deployment` + `Service`, with a `fix-data-ownership` initContainer
  (root, `chown -R 10001:10001 /data`) — `local-path-provisioner`'s hostPath
  volumes don't reliably honor `securityContext.fsGroup`, confirmed on a
  real cluster (theme/image uploads 500'd with `Permission denied` until
  this was added).
- Postgres: either **integrated** (a single-instance `StatefulSet` this
  chart manages) or **external** (point at a Postgres you already run —
  `postgres.external.host`, `sslmode`, etc.)
- Traefik `IngressRoute` with an OR'd multi-host `Host()` match — one
  service reachable at several hostnames (e.g. an internal `.lan` name and
  a public domain) from a single chart install.
- `imagePullSecrets` for a private GHCR (or any) registry.
- A **demo-mode CronJob**: drops the schema, restores a `pg_dump` export
  plus theme files/images (bundled as Secrets, not committed to git —
  they contain password hashes), reseeds two accounts via the app's own
  `create-user` CLI, then rolls the Deployment. Runs on a schedule and
  on-demand:
  ```bash
  kubectl create job --from=cronjob/<release>-streaming-platform-demo-reset manual-reset
  ```

### Key values

```yaml
image:
  repository: ghcr.io/you/streaming-platform
  tag: latest

imagePullSecrets:
  - name: ghcr-secret   # kubectl create secret docker-registry ghcr-secret ...

postgres:
  integrated:
    enabled: true        # or:
  external:
    enabled: false
    host: ""
    sslmode: require

ingress:
  hosts:
    - streaming.internal.example
    - streaming.example.com

demoMode:
  enabled: false
  schedule: "0 4 * * *"
  seedSecretName: streaming-platform-demo-seed
  filesSecretName: streaming-platform-demo-seed-files
```

### `streaming-platform migrate` CLI subcommand

Applies pending migrations and exits — no bind, no scheduler. Exists
specifically for the demo-reset CronJob, which drops the schema and needs a
run-to-completion command, not the server's block-forever main path, before
it can reseed:

```bash
streaming-platform migrate
```

### A note on public URLs

Sequential integer IDs are not exposed in shareable URLs — `/watch/{slug}`
(derived from series slug + season/episode number, or the movie's own slug),
and embed-link report/health endpoints use a random UUID (`public_id`), not
the row's primary key. This is a URL-boundary translation only; internal
joins/FKs are untouched. Admin routes still use plain sequential IDs
(auth-gated, no real benefit to hiding them there).
