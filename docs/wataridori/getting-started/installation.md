# Installation

## Requirements

- Rust **1.94** or newer
- [Tokio](https://tokio.rs/)

## Add the Crate

```bash
cargo add wataridori --features postgres,cli
cargo add tokio --features macros,rt-multi-thread
```

The crate is on [crates.io](https://crates.io/crates/wataridori), its API on [docs.rs](https://docs.rs/wataridori) and its code on [GitHub](https://github.com/RiceaRaul/wataridori).

## Choose Features

No database is enabled by default. Turn on only the ones you use.

| Feature | Database | URL |
|---|---|---|
| `postgres` | PostgreSQL | `postgres://user:password@host/app` |
| `mysql` | MySQL, MariaDB | `mysql://user:password@host/app` |
| `sqlite` | SQLite | `sqlite://app.db?mode=rwc` |
| `sqlserver` | SQL Server | `sqlserver://user:password@host/app` |
| `oracle` | Oracle | `oracle://user:password@host/SERVICE` |
| `cli` | adds the command line | |

`?mode=rwc` lets SQLite create the file when it is missing.

::: tip Oracle
Machines that run Oracle migrations need Oracle Instant Client, a free download from Oracle, where the system finds libraries.
:::

Firebird, and any database with an ODBC driver, come as separate crates. See [Databases](/wataridori/reference/databases#other-databases).

## Where to Put Migrations

Keep them in a small crate of their own, next to your application:

```
my-app/
├── Cargo.toml              workspace
├── app/                    your application
└── migrations/
    ├── Cargo.toml          depends on wataridori
    └── src/
        ├── main.rs         the command line
        └── migrations/
            ├── mod.rs      one `mod` line per migration
            └── m20261226120000_create_users.rs
```

Your application then stays free of migration code, and a deploy can run the migration binary on its own. If you prefer to migrate when the application starts, see [Running from Code](/wataridori/guides/running-from-code).

Next: [write and run your first migration](/wataridori/getting-started/first-migration).
