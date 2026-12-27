# Changelog

While the version starts with `0.`, a new second number may break code that uses the library.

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
