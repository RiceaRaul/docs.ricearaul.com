# First Migration

This page goes from an empty folder to an applied migration, on SQLite, so there is no server to install.

## 1. Create the Project

```bash
cargo new migrations
cd migrations
```

```toml
# Cargo.toml
[dependencies]
wataridori = { path = "../wataridori/crates/wataridori", features = ["sqlite", "cli"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

Adjust the path to where your copy of Wataridori is.

## 2. Create a Migration File

First give the program its command line, in `src/main.rs`:

```rust
#[tokio::main]
async fn main() -> std::process::ExitCode {
    wataridori::cli().run().await
}
```

Then let it create the file:

```bash
cargo run -- add "create users"
```

This writes `src/migrations/m<date>_create_users.rs` and declares it in `src/migrations/mod.rs`. Add the module to `src/main.rs`, once:

```rust
mod migrations;

#[tokio::main]
async fn main() -> std::process::ExitCode {
    wataridori::cli().run().await
}
```

::: warning
Without `mod migrations;` the files are not compiled, and the runner answers `no migrations found`.
:::

## 3. Describe the Change

Open the new file and fill in the function. Keep the version that `add` wrote.

```rust
use wataridori::prelude::*;

#[migration(20261226_120000, "create users")]
fn create_users(schema: &mut Schema) {
    schema.create_table("users", |table| {
        table.id();
        table.string("email", 255).not_null().unique();
        table.string("name", 100);
        table.timestamps();
    });
}
```

## 4. Look Before You Run

```bash
export DATABASE_URL="sqlite://app.db?mode=rwc"

cargo run -- list                  # what is pending
cargo run -- show                  # the SQL of the last migration and of its rollback
cargo run -- migrate --preview     # the SQL of everything that is pending
```

## 5. Run It

```bash
cargo run -- migrate
```

```
 INFO applied 20261226120000 create users (549.2µs)
1 migration(s) applied
```

Run it again and it answers `0 migration(s) applied`. Applied migrations are recorded in the `migration_history` table.

## 6. Undo It

```bash
cargo run -- rollback
```

The table is gone, although you never wrote how to drop it. [Rollback](/wataridori/guides/rollback) explains when that works.

## Next Steps

- [Writing Migrations](/wataridori/guides/writing-migrations): versions, order and options
- [Tables & Columns](/wataridori/guides/tables-and-columns): all column types
- [Cookbook](/wataridori/cookbook): ready answers for common tasks
