# Jobs, Rules & Audit

## Jobs

`/admin/jobs`. The registry — not the database — is the source of truth for
which jobs exist: rows are upserted from code at boot, and rows with no
matching implementation are pruned so the admin UI never lists a job that
can never run.

Built-in jobs: link health checking, popularity scoring, session cleanup,
job/event/rule-fire history pruning, an outbox-drain job that dispatches
domain events to the rule engine.

- **Manual trigger** (`Run now`) and **enable/disable** per job.
- **Run history** (`/admin/jobs/{id}/runs`) — last 50 runs, outcome,
  timing, log, error detail.
- Concurrency is enforced by a partial unique Postgres index
  (`job_runs_one_active_idx`), not an application-level "is it already
  running?" check — the latter loses the race between a manual trigger and
  the scheduler firing at the same moment; the index cannot.
- A crash or restart leaves orphaned `running` rows reconciled to
  `interrupted` on the next boot, so a killed process doesn't permanently
  block that job's unique-index guard.

A plugin's declared jobs (`[[jobs.job]]` in its manifest) are
indistinguishable from built-in ones to the scheduler — same registry, same
`job_runs` history, same admin UI, same manual-trigger button. See
[Plugins](/streaming-platform/plugins/manifest-reference#jobs).

## Rules

`/admin/rules`. A small rule engine reacting to domain events (e.g.
"complete a season when its last episode airs and is published"). Fires
are logged to `rule_fires` for audit.

## Audit log

`/admin/audit`. Every entry attributes to a human **or** a rule — a
database `CHECK` constraint enforces one of the two is present, so an
unattributable audit entry is a schema violation, not a possible state.
Filterable by entity type, keyset-paginated (not offset — the table only
grows, so offsets drift as new rows land between page loads). Never
pruned — unlike job/event history, this is the record of who changed
what.
