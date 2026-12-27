# Wataridori

Fluent, async database migrations for Rust. You describe a change once, in Rust, and run it on PostgreSQL, MySQL, MariaDB, SQLite, SQL Server or Oracle.

*Wataridori* (渡り鳥) is Japanese for a migratory bird: it leaves, and it finds the way back.

::: warning Not on crates.io yet
Wataridori is at version 0.5.4 and its repository is private for now. The API can still change. See [Installation](/wataridori/getting-started/installation) for how to add it.
:::

## Quick Example

```rust
#[migration(20261226_120000, "create users")]
fn create_users(schema: &mut Schema) {
    schema.create_table("users", |table| {
        table.id();
        table.string("email", 255).not_null().unique();
        table.timestamps();
    });

    schema.insert("users").row(row! { email: "ana@example.com" });
}
```

```bash
cargo run -p migrations -- migrate    # creates the table and inserts the row
cargo run -p migrations -- rollback   # deletes the row and drops the table
```

There is no list of migrations to maintain, and no rollback to write here. The runner finds the function by itself and works out how to undo it.

## What You Get

| Feature | What it means |
|---|---|
| Fluent API | Tables, columns, indexes, keys and data in Rust, with no SQL strings for everyday work |
| Automatic rollback | Derived wherever a change can be undone |
| Async migrations | Query, call an API, then write the result |
| Raw SQL | One statement, or whole folders of `.sql` files |
| Six databases | Each one is a Cargo feature, so you compile only what you use |
| Your own binary | Every project builds its own command line from one function call |
| Safe runs | A lock stops two runs at once, and checksums find edited migrations |

## Where to Go

| I want to... | Read |
|---|---|
| add it to my project | [Installation](/wataridori/getting-started/installation) |
| run my first migration | [First Migration](/wataridori/getting-started/first-migration) |
| find how to do one specific thing | [Cookbook](/wataridori/cookbook) |
| create or change a table | [Tables & Columns](/wataridori/guides/tables-and-columns) |
| insert or update rows | [Working with Data](/wataridori/guides/data) |
| use my own SQL | [Raw SQL & SQL Files](/wataridori/guides/sql) |
| call an API during a migration | [Async Migrations](/wataridori/guides/async-migrations) |
| undo a migration | [Rollback](/wataridori/guides/rollback) |
| deploy without surprises | [Best Practices](/wataridori/best-practices) |
| understand an error | [Troubleshooting](/wataridori/troubleshooting) |
| find risky changes | [Safe Changes](/wataridori/guides/safe-changes) |
| see what is new | [Changelog](/wataridori/changelog) |

## How a Run Works

1. The runner collects every migration compiled into the program and sorts them.
2. It turns all of them into SQL **before** touching the database. If one asks for something the database cannot do, nothing runs.
3. It takes a lock, so a second run waits.
4. It reads the `migration_history` table and skips what is already applied.
5. It runs each pending migration in its own transaction, and records it in that same transaction.

MySQL, MariaDB, Oracle and Firebird cannot undo table changes in a transaction. See [Databases](/wataridori/reference/databases#transactions) for what that means.
