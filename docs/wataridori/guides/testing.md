# Testing Migrations

The most useful test is short: apply everything, undo everything, apply it again. It finds broken SQL, missing rollbacks and rollbacks that forget something.

## Up, Down, Up

```rust
use wataridori::{Migrator, SqliteProvider};

#[tokio::test]
async fn migrations_run_both_ways() {
    let file = std::env::temp_dir().join(format!("migrations-{}.db", std::process::id()));
    let url = format!("sqlite://{}?mode=rwc", file.display());
    let migrator = Migrator::new(SqliteProvider::new(&url).unwrap());

    migrator.up().await.unwrap();
    migrator.down_all().await.unwrap();
    migrator.up().await.unwrap();

    std::fs::remove_file(file).unwrap();
}
```

This only shows that the SQL runs. `test_round_trips` also proves that each rollback leads back to where it started. It applies every migration, undoes it, applies it again and compares the tables:

```rust
use wataridori::{Migrator, SqliteProvider};

async fn check_rollbacks(empty: SqliteProvider) -> std::result::Result<(), wataridori::Error> {
    let problems = Migrator::new(empty).test_round_trips().await?;

    assert!(problems.is_empty(), "{problems:#?}");

    Ok(())
}
```

It needs an empty database and refuses any other. Migrations without a rollback are only applied.

Put the test in the crate that holds the migrations, so that they are part of the test program. If you have `forward_only` migrations, leave out `down_all`.

::: warning SQLite in memory does not work here
Each call opens a new session, and a database in memory starts empty every time. Use a file.
:::

## Test on the Real Database

SQLite is fast, but it is not PostgreSQL. Test on the database you use in production, for example with [testcontainers](https://crates.io/crates/testcontainers-modules), which starts one in Docker:

```toml
[dev-dependencies]
testcontainers-modules = { version = "0.16", features = ["postgres"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

```rust
use testcontainers_modules::postgres::Postgres as PostgresImage;
use testcontainers_modules::testcontainers::runners::AsyncRunner;
use wataridori::{Migrator, PostgresProvider};

#[tokio::test]
async fn migrations_run_on_postgres() {
    let server = PostgresImage::default().start().await.unwrap();
    let port = server.get_host_port_ipv4(5432).await.unwrap();
    let url = format!("postgres://postgres:postgres@127.0.0.1:{port}/postgres");

    Migrator::new(PostgresProvider::new(&url).unwrap()).up().await.unwrap();
}
```

## Test One Migration

Stop before it, insert rows as they looked back then, and go on:

```rust
use wataridori::{Migrator, SqliteProvider};

async fn check_one(provider: SqliteProvider) -> std::result::Result<(), Box<dyn std::error::Error>> {
    let migrator = Migrator::new(provider);

    migrator.up_to(20261226_120000).await?;
    // Insert old rows with your own database client.
    migrator.up_to(20261227_090000).await?;
    // Check how they look now.

    Ok(())
}
```

This matters most for migrations that change data: an empty test database hides their mistakes.

## In CI

```bash
cargo run -p migrations -- migrate     # on an empty database
cargo run -p migrations -- validate    # fails when something needs attention
```

`validate` exits with code 1 if it finds a problem, so the pipeline stops. [Best Practices](/wataridori/best-practices#continuous-integration) has a complete example.
