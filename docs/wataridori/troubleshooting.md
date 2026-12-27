# Troubleshooting

Search this page for the text of your error.

## Before the Run

These errors appear before anything is changed.

### `no migrations found; is the module or crate that holds them part of this program?`

- `mod migrations;` is missing in `main.rs`, or the file is missing in `migrations/mod.rs`.
- The migrations are in another crate that your program never mentions, so the linker leaves it out. Add `use my_migrations as _;`.
- You passed a `--scope` that has no migrations. Check the spelling.

### `symbol two_migrations_have_version_... is already defined`

The build stops because two migrations have the same version, or the same `order`, often after a merge. Give the one that has not run yet a new version. If they are in different crates, the linker reports it as `duplicate symbol`.

### `version ... is used by both ...`

The same mistake, found when the program starts. It gets past the build when one of the two has `on = ..` and the other has not.

### `set DATABASE_URL or pass --url`

```bash
export DATABASE_URL="postgres://user:password@localhost/app"
```

### `the database URL must start with one of: ...`

The program was built without this database. Add its [feature](/wataridori/getting-started/installation#choose-features) to `Cargo.toml`.

### `the update of ... has no condition; add one or call all_rows()`

The same check exists for `delete from`. Add a condition, or call `.all_rows()` if you mean every row.

### `... cannot be undone; write a down with down = function`

The rollback cannot be derived. Write a `down` function or mark the migration `forward_only`. See [Rollback](/wataridori/guides/rollback).

### `migration ... is breaking: ...`

It was marked with `breaking = ".."` on purpose. Read the reason, then run `migrate --allow-breaking`.

### ``an index is built concurrently, which needs `transaction = false` ``

An index with `.concurrently()` cannot be built inside a transaction on PostgreSQL. Add `transaction = false` to the migration.

### `migration ... needs ... of scope ..., which is not applied`

Run the other scope first: `migrate --scope <SCOPE>`.

### `there is no profile ...`

No `#[profile("..")]` has this name. Check the spelling, and that its module is compiled in.

## During the Run

### `migration ... failed at step 2 of 5`

The message shows the statement and the answer of the database, and with raw SQL often the line. The last sentence tells you what to do:

- **`Its changes were rolled back.`** Fix the migration and run `migrate` again.
- **`Earlier steps may remain...`** The database could not undo everything. Follow [Repair a migration](/wataridori/cookbook#repair-a-migration-that-stopped-halfway).

### `migration ... is marked failed after ... steps`

An earlier run stopped halfway, and nothing else runs until you settle it. See [Repair a migration](/wataridori/cookbook#repair-a-migration-that-stopped-halfway).

### ``missing `.await`, so this never ran: ...``

An `insert`, `update`, `delete` or `execute` in an async migration has no `.await?`. The message names it.

### `no ... was given to the runner; add it with state(..)`

`ctx.state::<T>()` found no value of this type. Pass it in `main`: `wataridori::cli().state(value)`. The type must be exactly the same.

### `requirement not met: ...`

`schema.require()` found something in the way, such as nulls or repeated values. Fix the rows, then run `migrate` again.

### `the connection was lost during the commit`

The database may have finished the migration, or not. `list` shows which one it was. Run `migrate` again if it is pending.

### Exit code 3

Another run holds the lock. It waits one minute by default. Look for a second deploy that is still running. If a run crashed, the lock ends with its database session.

### `it ran longer than ...`

The migration passed your `migration_timeout`. Raise it, or split the migration.

## Warnings

### `migration ... was changed after it was applied`

It now does something else than what ran. This also happens when it calls a function that was edited. Undo the edit and put the change into a new migration.

If the edit is harmless for this database, accept it:

```bash
cargo run -- repair 20261226120000 --accept-checksum
```

Do this on every database where the migration is applied.

### `migration ... is applied but not part of this program`

The database is ahead of this build. You are probably on an older branch, or a migration file was deleted. A rollback that reaches this migration fails.

### `... is not part of this program; build it again`

A `.sql` file was added after the build. Add the [`build.rs`](/wataridori/guides/sql#a-folder-of-sql-files), then build again.

## Databases

### A new migration does not run

Run `list`. If it does not appear at all:

- its module is not declared in `mod.rs`
- it has `on = ..` for another database, or a `scope`
- it has tags that you did not pass with `--tag`

### Oracle: the client library cannot be loaded

Install Oracle Instant Client and put it where the system looks for libraries, for example in `LD_LIBRARY_PATH` on Linux.

### SQLite: a `.lock-wataridori` file appears

It keeps two runs apart. It is safe to leave there. Add `*.lock-wataridori` to `.gitignore`.
