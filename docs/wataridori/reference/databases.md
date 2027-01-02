# Databases

| Database | Feature | URL | Tested with |
|---|---|---|---|
| PostgreSQL | `postgres` | `postgres://user:password@host/app` | 17 |
| MySQL | `mysql` | `mysql://user:password@host/app` | 8.0 |
| MariaDB | `mysql` | `mariadb://user:password@host/app` | 11 |
| SQLite | `sqlite` | `sqlite://app.db?mode=rwc` | bundled version |
| SQL Server | `sqlserver` | `sqlserver://user:password@host/app` | 2022 |
| Oracle | `oracle` | `oracle://user:password@host/SERVICE` | 23 |
| Firebird | separate crate | `firebird://user:password@host/alias` | 5 |

`postgresql://` and `mssql://` work too.

## Transactions

| Database | Can undo table changes? |
|---|---|
| PostgreSQL, SQLite, SQL Server | ✅ yes |
| MySQL, MariaDB, Oracle, Firebird | ❌ no |

On the first group, a migration that fails leaves nothing behind.

On the second, the earlier steps of a failed migration may remain. Wataridori then marks it as failed and refuses to go on until you check the database and run [`repair`](/wataridori/cookbook#repair-a-migration-that-stopped-halfway). Migrations that only change rows are still rolled back completely.

This makes small migrations more important on these databases: with one table change each, there is nothing left halfway.

## What Each One Supports

| | PostgreSQL | MySQL, MariaDB | SQLite | SQL Server | Oracle | Firebird |
|---|---|---|---|---|---|---|
| Undo table changes | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ |
| Partial index, `where_` | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ |
| Index `include` | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| `concurrently` | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| Index method, `using` | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| `unique_nulls(false)` | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| `on_update` | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| Deferred keys | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ |
| Named unique constraint | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ |
| Deferred unique | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| `create_schema` | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| Sequences | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| `lock_timeout` | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| `statement_timeout` | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ |

`on_conflict`, `require` and `if_not_exists` work on all of them.

A migration that uses something its database lacks is refused **before** the run, so nothing is half done.

## Column Types

| Method | PostgreSQL | MySQL | SQLite | SQL Server | Oracle |
|---|---|---|---|---|---|
| `small_integer` | `smallint` | `smallint` | `integer` | `smallint` | `number(5)` |
| `integer` | `integer` | `int` | `integer` | `int` | `number(10)` |
| `big_integer` | `bigint` | `bigint` | `integer` | `bigint` | `number(19)` |
| `boolean` | `boolean` | `boolean` | `boolean` | `bit` | `number(1)` |
| `double` | `double precision` | `double` | `real` | `float(53)` | `binary_double` |
| `decimal(10, 2)` | `numeric(10, 2)` | `decimal(10, 2)` | `numeric(10, 2)` | `decimal(10, 2)` | `number(10, 2)` |
| `string(80)` | `varchar(80)` | `varchar(80)` | `varchar(80)` | `nvarchar(80)` | `varchar2(80 char)` |
| `text` | `text` | `longtext` | `text` | `nvarchar(max)` | `clob` |
| `binary` | `bytea` | `longblob` | `blob` | `varbinary(max)` | `blob` |
| `date` | `date` | `date` | `text` | `date` | `date` |
| `timestamp` | `timestamptz` | `datetime(6)` | `text` | `datetimeoffset` | `timestamp(6) with time zone` |
| `uuid` | `uuid` | `char(36)` | `text` | `uniqueidentifier` | `varchar2(36)` |
| `json` | `jsonb` | `json` | `text` | `nvarchar(max)` | `clob` |

Need another type? `table.custom("address", "inet")` writes any name as it is.

## Notes

- **SQLite** cannot change a column, so the table is rebuilt. Rows, indexes, triggers and references are kept. A file ending in `.lock-wataridori` keeps two runs apart.
- **SQLite** keeps descriptions as comments in the text of the table.
- **MariaDB** has no indexes on expressions.
- **Oracle** needs Oracle Instant Client on every machine that runs migrations. Names are written in upper case. Computed columns are always computed when read.
- **SQL Server** accepts one null in a unique index, unless you use `.unique_nulls(true)`.

## Other Databases

**Firebird** is its own crate, added with `cargo add wataridori-firebird`:

```rust
use wataridori_firebird::FirebirdProvider;

#[tokio::main]
async fn main() -> std::process::ExitCode {
    wataridori::cli().provider("firebird", FirebirdProvider::new).run().await
}
```

**ODBC**, in `extra/odbc`, reaches databases that only have an ODBC driver. It uses standard SQL, or a dialect of your own, and needs an ODBC manager such as unixODBC. It is tested with the PostgreSQL driver.

**Anything else** can be added without changing Wataridori: see [Custom Provider](/wataridori/reference/custom-provider).
