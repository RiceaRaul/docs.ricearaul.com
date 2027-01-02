# Changelog

While the version starts with `0.`, a new second number may break code that uses the library.

## 0.6.0 (2027-01-02)

The first version on [crates.io](https://crates.io/crates/wataridori). The library works as in 0.5.5, so there is
nothing to adapt.

### Added

- `cargo add wataridori` installs it. Firebird is added with `cargo add wataridori-firebird`.
- The API is on [docs.rs](https://docs.rs/wataridori), with the feature that each item needs.

## 0.5.5 (2027-01-02)

### Fixed

- A rollback, its preview, `drift` and `repair --accept-checksum` refuse two migrations with the same scope
  and version, as `migrate` does. A rollback used one of them, which could drop the wrong table. Only
  migrations that are passed with `Migrator::migrations` can get that far; the macro does not allow it.
- `drift` works after a dependency was declared that turns the order around. It applies the migrations in
  the order of the history, which is known to work.
- Migrations that need each other are reported in separate groups, without those that only lie between two
  groups.
- Snapshots and `drift` no longer leave out a table whose name is that of the history table with spaces
  around it.

## 0.5.4 (2026-12-28)

### Fixed

- A rollback refuses migrations that need each other, before it changes anything. That can happen when
  dependencies were turned around after the migrations were applied, because the history keeps the
  earlier ones. `repair <version> --accept-checksum` keeps only what is declared now.
- Snapshots and `drift` ask the database which tables belong to this library, instead of comparing names.
  Tables with the same name in another schema, or in other letters where the database tells them apart,
  are no longer left out. `drift` could write into a database that had only such tables.
- The preview of a rollback of many migrations is fast again. Version 0.5.3 made it slower with each
  migration.

### Added

- For providers: `Dialect::snapshot_table`. A dialect with schemas should have it.

## 0.5.3 (2026-12-28)

### Fixed

- A rollback refuses a migration that an earlier one of the same scope needs, when that was declared after
  both were applied. When both are rolled back, the one that needs the other goes first.
- `drift` refuses a database that has a table with the name of the checkpoint table. It left the table out
  and wrote into the database.
- On SQLite, snapshots tell a foreign key over several columns from several keys, and show the collation
  of an index. On Oracle and Firebird they show the columns that a foreign key refers to.
- A SQLite file with `mode=memory` or `:memory:` in its name is no longer taken for a database in memory,
  which ran without the lock.

### Changed

- Saved snapshots have format 4. Save earlier ones again; they are refused.

## 0.5.2 (2026-12-28)

### Fixed

- A dependency that is declared after a migration was applied reaches the history with the next `migrate`,
  so programs without that scope refuse the rollback too. One that is no longer declared stays in the
  history until `repair --accept-checksum`.
- Snapshots and `drift` left out every table whose name starts with `wataridori_lock`. `drift` could
  therefore write into a database that was not empty. Now they leave out only the lock table itself, on
  Oracle and Firebird.
- A check, computed column or index expression with a line break no longer shows as drift on SQLite after
  its snapshot was saved. Saved snapshots now have format 3. Earlier ones can still be used, unless they
  contain a backslash. Save those of SQLite with such a line break again.
- `drift`, `drift_from` and `save_snapshot` refuse a database in memory. They compared nothing before.

### Added

- For providers: `Dialect::lock_table` and `Connection::keeps_tables`.

## 0.5.1 (2026-12-27)

### Fixed

- A rollback finds out that another scope still needs a migration, even when the program does not contain
  that scope. The history table gets a column `depends_on` for it, and the next `migrate` fills it for
  earlier migrations. When the history does not say and the program does not contain the migration, the
  rollback and its preview refuse instead of guessing.
- `Event::RolledBack` also comes when a migration of a `single_transaction` run fails, and only after the
  database confirmed it. After a lost connection there is no such event.
- `drift` and `test_round_trips` refuse a database that starts empty for every connection, such as `sqlite::memory:`.
  They compared with nothing before.
- A snapshot tells a line break in a text from a backslash and a letter. Saved snapshots now have format
  2. Those of format 1 can still be used, unless they contain a backslash.

### Upgrading

- Programs with only some of the scopes: run `migrate` once with each program before you roll back.
  Migrations applied with a script are not recorded either until then.

## 0.5.0 (2026-12-27)

### Added

- `Batches::checkpoint("name")` remembers in the database how far it got. Each batch is committed
  together with its checkpoint, so a run that was interrupted continues behind the last finished batch
  and changes no row twice. The checkpoints are in a table next to the history, `migration_history_batches`.
- `repair --restart` and `Repair::Restart` run a migration again with its batches from the start.
- `Event::Batch` tells about each finished batch.

## 0.4.0 (2026-12-27)

### Added

- `rollback --preview` and `Migrator::plan_rollback` tell what a rollback would undo, without changing
  anything: the applied versions, the SQL with the names from when they were applied, the rows that its
  checks find now, and what would keep it from starting.
- `snapshot --save schema.snapshot` keeps the tables in a text file, and `drift --snapshot` compares a
  database with it. This needs no empty database and does not run async migrations again. The file names
  the applied migrations and what is not compared, and one that belongs to another state is refused.
- For providers: `Dialect::snapshot_gaps`.

### Changed

- A rollback refuses a migration that an applied one of another scope names in `depends_on`.

## 0.3.2 (2026-12-27)

### Fixed

- `drift` repeats exactly the applied migrations, in the order of the history, whatever the tags. All
  scopes of the history table take part, because they share the tables. It refuses a history with a
  migration that stopped halfway, before it touches the empty database.
- `drift`, `snapshot` and `test_round_trips` see checks, computed columns, collations and index
  expressions on SQLite, and spaces inside quoted text on every database.
- `migration_timeout` also covers `prepare`. Before, a call that hung kept the lock.
- `plan` tells what would keep the run from starting, such as a missing dependency or a migration that
  stopped halfway, and exits with 1. A breaking migration counts too, unless `--allow-breaking` is given.
- `migrate --preview` refuses when the run would refuse, except for breaking migrations.

### Added

- `Migrator::blockers`, and `blockers` in the JSON of `plan`.
- `Event::Committed` and `Event::RolledBack` for runs in a single transaction, whose migrations are only
  permanent after the commit.
- For providers: `Dialect::snapshot_lines`.

### Changed

- Comparing large snapshots takes linear time.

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
