# Changelog

While the version starts with `0.`, a new second number may break code that uses the library.

## 0.3.1 (2026-12-27)

Upgrade if you roll back migrations or export them as scripts: each fix prevents a loss of data.

### Fixed

- A rollback refuses migrations that were edited after they were applied. Before, it undid the new
  definition, which could drop a table that another migration made. It checks all of them before it
  changes anything. Restore the applied source, or use `repair --accept-checksum` if both do the same.
- A script enforces the checks of a migration instead of only describing them in comments: the number
  of rows that undoing an insert deletes, `require`, and `if_not_exists`. This works on PostgreSQL and
  SQL Server. On other databases, and outside a transaction, such a script is refused.
- `rollback --tag` refuses a migration with other tags. Before, it ignored the tags and undid it.

### Added

- `script --review` and `Migrator::for_review` write such a script with comments, for reading only.
- For providers: `Dialect::script_guard` and `script_end`.

## 0.3.0 (2026-12-27)

### Added

- `insert(..).on_conflict([..])` with `do_nothing()` or `do_update([..])`, on every database.
- `schema.require()` stops a migration with a clear message when a table or column is missing, or when
  there are nulls, repeated values or unwanted rows.
- `.concurrently()` builds an index without blocking writes on PostgreSQL, MySQL, SQL Server and Oracle.
  On PostgreSQL it also notices an invalid index that an earlier attempt left behind.
- `if_not_exists` for added columns and indexes, and `drop_column_if_exists` and `drop_index_if_exists`.
- `lint` finds changes that are risky for a database in use. A migration accepts a risk with
  `allow = ["drop-table"]`, a SQL file with the line `-- wataridori: allow = destructive-sql`.
- `plan` and `Migrator::plan` tell what the next run would do.
- `snapshot` and `drift` print the tables of a database and find changes made without a migration.
- `Migrator::test_round_trips` applies, undoes and applies each migration again, and compares the tables.
- `--json` for `migrate`, `rollback`, `list`, `validate`, `lint`, `plan`, `show`, `snapshot` and `drift`.
- `--dialect postgres` for `show`, `script` and `lint`, instead of a URL.
- `Batches` go through a large table in parts in an async migration.
- `depends_on = [("billing", 1)]` needs a migration of another scope.
- `revision = 2` and `checksum_files = [..]` tell that code called by an async migration changed.
- `Migrator::on_event` calls a function when a migration starts, finishes or fails.
- `Condition::and`.
- For providers: the crate `wataridori-conformance` checks a provider against a real database.

### Changed

- `if_not_exists` on a table with indexes works on every database.
- A SQL file with an unknown `-- wataridori:` option at the top fails the build.
- For providers: `Step::Check` and `Step::Guarded` are new, `Operation::DropColumn` and `DropIndex` have
  a field `if_exists`, and `Column`, `Index`, `InsertRows` and `Migration` have new fields.

### Fixed

- When the connection breaks during a commit, the error no longer says that everything was rolled back.

## 0.2.0 (2026-12-26)

### Changed

- The rollback of an `insert` counts the rows first. It stops when other rows have the same values,
  or when the inserted rows were changed. `rollback_key` finds rows by their key instead.
- Rows inserted into a table that the same migration creates are no longer deleted one by one.
- A rollback uses the index and key names of the time when the migration was applied. The history
  table gets a column `names` for them, and the next `migrate` fills it for earlier migrations.
- The checksum covers what a migration does, including functions it calls, and not its formatting or
  the names that a naming rule gives. Earlier checksums stay valid and are renewed by `migrate`.
- `Migrator::script` and `rollback_script` are async.
- For providers: `Step::Delete` is new, and `DeleteRows` and `InsertRows` have new fields.

### Added

- `show` prints the SQL of one migration and of its rollback, without a database.
- `migrate --strict` and `Migrator::strict` refuse to run when `validate` would report a problem.
- `repair --accept-checksum`.
- `.constraint()` and `.deferred()` for unique constraints, and tuples for indexes that mix columns
  and expressions.
- `naming::postgres`, the names that PostgreSQL chooses itself.
- The build fails when two migrations have the same version or the same order.
- Descriptions of columns on SQLite and MySQL.

### Fixed

- `.collation("C")` is quoted on PostgreSQL.

## 0.1.0 (2026-12-26)

First version: the fluent API, async migrations, SQL files, rollback, tags, scopes, profiles, the command
line, and providers for PostgreSQL, MySQL, MariaDB, SQLite, SQL Server, Oracle, Firebird and ODBC.
