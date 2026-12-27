# Running from Code

The command line is optional. `Migrator` does the same from your program.

```rust
use wataridori::{Migrator, PostgresProvider};

async fn migrate(url: &str) -> std::result::Result<(), Box<dyn std::error::Error>> {
    let report = Migrator::new(PostgresProvider::new(url)?).up().await?;

    for migration in &report.finished {
        println!("{} took {:?}", migration.description, migration.duration);
    }

    Ok(())
}
```

`Migrator::new` finds every migration compiled into the program.

## Migrate at Startup

Call it before your application accepts requests. Several instances may start together: one migrates, the others wait up to a minute for the lock and then find nothing to do.

That is convenient for small services. For larger ones, run the migration binary as its own deploy step, so that the application does not need rights to change tables. See [Best Practices](/wataridori/best-practices#deploying).

## Methods

| Method | Same as |
|---|---|
| `up()`, `up_to(version)` | `migrate`, `migrate --to` |
| `plan_rollback(target)` | `rollback --preview` |
| `blockers()` | the last part of `plan` |
| `save_snapshot()`, `drift_from(saved)` | `snapshot --save`, `drift --snapshot` |
| `rollback(steps)`, `down_to(version)`, `down_all()` | `rollback` with `--steps`, `--to`, `--all` |
| `status()` | `list` |
| `validate()` | `validate` |
| `plan()` | `plan` |
| `lint(after)` | `lint` |
| `snapshot()`, `drift(empty)` | `snapshot`, `drift` |
| `test_round_trips()` | only for tests, see [Testing](/wataridori/guides/testing) |
| `show(version)` | `show` |
| `preview()` | `migrate --preview` |
| `script(after)`, `rollback_script(version)` | `script`, `script --down` |
| `baseline(version)` | `baseline` |
| `repair(version, Repair::MarkApplied)` | `repair --applied`; also `Forget`, `Restart` and `AcceptChecksum` |

## Options

Every option returns the migrator, so they can be chained:

```rust
use std::time::Duration;
use wataridori::{Migrator, PostgresProvider};

fn migrator(provider: PostgresProvider) -> Migrator {
    Migrator::new(provider)
        .tags(["eu"])
        .lock_wait(Duration::from_secs(30))
        .lock_timeout(Duration::from_secs(5))
        .statement_timeout(Duration::from_secs(300))
        .migration_timeout(Duration::from_secs(600))
}
```

| Option | Effect | Default |
|---|---|---|
| `lock_wait(time)` | how long to wait for another run | one minute |
| `lock_timeout(time)` | gives up on a statement that waits this long for a lock | none |
| `statement_timeout(time)` | gives up on a statement that runs this long; PostgreSQL and Firebird | none |
| `migration_timeout(time)` | gives up on a migration, with `prepare` and API calls | none |
| `single_transaction()` | applies all pending migrations or none | off |
| `history_table(name)` | name of the history table | `migration_history` |
| `strict()` | stops before any change when `validate` would report a problem | off |
| `naming(rule)` | names indexes and foreign keys | `ix_users_email` |
| `tags`, `scope`, `profile`, `allow_breaking` | as on the command line | |
| `on_event(function)` | calls it when a migration starts, finishes or fails | |
| `state(value)` | shares a value with async migrations | |

Asking for a timeout or a single transaction that the database cannot do is an error, not a silent no.

The command line takes the same options through `configure`:

```rust
use std::time::Duration;

#[tokio::main]
async fn main() -> std::process::ExitCode {
    wataridori::cli()
        .configure(|migrator| migrator.lock_timeout(Duration::from_secs(5)))
        .run()
        .await
}
```

## Events

For metrics or a progress bar:

```rust
use wataridori::{Event, Migrator, PostgresProvider};

fn migrator(provider: PostgresProvider) -> Migrator {
    Migrator::new(provider).on_event(|event| match event {
        Event::Started { version, .. } => println!("{version} started"),
        Event::Finished { migration, .. } => println!("took {:?}", migration.duration),
        _ => {}
    })
}
```

`Event::Batch` tells about each finished batch of a large table. With `single_transaction`, finished migrations are permanent only after `Event::Committed`; `Event::RolledBack` means that all of them were undone. A failed run without it may have lost its connection, so look at `status()`.

## Naming

```rust
use wataridori::{Migrator, NamedKind, PostgresProvider, Unnamed};

fn name(thing: &Unnamed<'_>) -> String {
    let prefix = match thing.kind {
        NamedKind::ForeignKey => "fk",
        NamedKind::Index => "idx",
        NamedKind::UniqueIndex => "unique",
    };

    format!("{prefix}__{}__{}", thing.table, thing.columns.join("__"))
}

fn migrator(provider: PostgresProvider) -> Migrator {
    Migrator::new(provider).naming(name)
}
```

For a PostgreSQL schema that started as SQL, `naming::postgres` gives the names PostgreSQL chooses itself, such as `items_org_id_fkey`:

```rust
use wataridori::{Migrator, PostgresProvider, naming};

fn migrator(provider: PostgresProvider) -> Migrator {
    Migrator::new(provider).naming(naming::postgres)
}
```

PostgreSQL adds a number when a name is taken. The rule does not, so give one of the two a name with `.name("..")`.

::: tip Changing the rule later
The history remembers the names each migration gave, so a rollback still finds them. Three things do not follow the rule: SQL and `drop_index` that spell out a name, databases that are changed by `script`, and `rollback_script`.
:::

## Many Databases

One database per customer? Reuse the options for each one:

```rust
use wataridori::{Migrator, PostgresProvider};

async fn migrate_all(urls: &[String]) -> std::result::Result<(), Box<dyn std::error::Error>> {
    let Some((first, rest)) = urls.split_first() else {
        return Ok(());
    };
    let migrator = Migrator::new(PostgresProvider::new(first)?).tags(["eu"]);

    migrator.up().await?;

    for url in rest {
        migrator.for_provider(PostgresProvider::new(url)?).up().await?;
    }

    Ok(())
}
```

## Passwords That Expire

Cloud databases often use short-lived tokens. `ProviderFactory` builds a new connection setup for every session:

```rust
use wataridori::{DatabaseError, Migrator, PostgresDialect, PostgresProvider, ProviderFactory};

async fn fresh_token() -> std::result::Result<String, DatabaseError> {
    // Ask your cloud provider here.
    Ok("token".into())
}

fn migrator() -> Migrator {
    Migrator::new(ProviderFactory::new(PostgresDialect, || async {
        let token = fresh_token().await?;

        PostgresProvider::new(&format!("postgres://app:{token}@db.example.com/app"))
    }))
}
```

For certificates and other driver settings, use `PostgresProvider::from_options` or `MysqlProvider::from_options`.
