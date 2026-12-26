# Installation

## Requirements

- Rust **1.94** or newer
- [Tokio](https://tokio.rs/)

## Add the Crate

Wataridori is not on crates.io yet. Add it from a local copy or from Git.

::: code-group

```toml [Local copy]
[dependencies]
wataridori = { path = "../wataridori/crates/wataridori", features = ["postgres", "cli"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

```toml [Git]
[dependencies]
wataridori = { git = "ssh://git@github.com/RiceaRaul/wataridori.git", features = ["postgres", "cli"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

:::

The Git version needs access to the repository, which is private for now.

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
