# Writing Migrations

A migration is a function with the `#[migration]` attribute. Every file starts with the same import:

```rust
use wataridori::prelude::*;
```

The examples in this documentation leave that line out.

## Two Kinds

| | Declarative | Async |
|---|---|---|
| Signature | `fn(schema: &mut Schema)` | `async fn(ctx: &mut Context) -> Result<()>` |
| Use it for | tables, columns, indexes, fixed data, SQL | reading rows, calling APIs, loops over data |
| Rollback | derived where possible | you write it |
| `script` command | yes | no |

Start with the declarative kind. Choose async only when the change depends on data that you have to read first.

```rust
#[migration(20261226_120000, "create countries")]
fn create_countries(schema: &mut Schema) {
    schema.create_table("countries", |table| {
        table.string("code", 2).primary_key();
        table.string("name", 100).not_null();
    });
}
```

```rust
#[migration(20261226_130000, "trim country names", down = keep_names)]
async fn trim_names(ctx: &mut Context) -> Result<()> {
    let rows: Vec<(String, String)> =
        ctx.query("select code, name from countries").fetch_all().await?;

    for (code, name) in rows {
        ctx.update("countries").set("name", name.trim()).where_eq("code", code).await?;
    }

    Ok(())
}

/// Nothing to undo: the trimmed names are still correct.
async fn keep_names(_ctx: &mut Context) -> Result<()> {
    Ok(())
}
```

## Versions

The first argument is the version. It identifies the migration and decides its place in the order. Underscores are ignored, so `20261226_120000` is the number `20261226120000`.

::: warning Keep one format
Versions are compared as numbers. `20261226_1200` has 12 digits and is therefore **smaller** than any version with 14 digits, even one from an earlier day. `add` writes date and time with seconds (14 digits), so use that everywhere.
:::

Two migrations with the same version, or the same `order`, fail `cargo build`. (`cargo check` does not notice them.) Another `scope` or `on` has versions of its own.

## Order

Migrations run from the lowest version to the highest. `order` puts some of them in front:

```rust
#[migration(20261226_150000, "enable extensions", order = 1)]
fn enable_extensions(schema: &mut Schema) {
    schema.execute("create extension if not exists pg_trgm").down("drop extension pg_trgm");
}
```

Migrations with an `order` run first, lowest number first. All the others follow by version. Most projects never need it.

## Options

Everything after the description is optional.

| Option | Effect |
|---|---|
| `down = function` | undoes the migration |
| `order = 1` | runs before migrations without an order |
| `transaction = false` | runs outside a transaction |
| `on = Postgres` | runs only on this database |
| `tags = ["eu"]`, `any_tag = [..]` | runs only when the tags are active |
| `scope = "billing"` | belongs to a module with its own history |
| `breaking = "reason"` | needs `--allow-breaking` |
| `forward_only` | is never rolled back |
| `prepare = function` | runs before the transaction, for slow calls |

The [attribute reference](/wataridori/reference/attributes) has an example of each.

## One Migration, Several Databases

Most of the API is portable. For the rest, `schema.on` limits a part to one database:

```rust
#[migration(20261226_160000, "create articles")]
fn create_articles(schema: &mut Schema) {
    schema.create_table("articles", |table| {
        table.id();
        table.text("title").not_null();
        table.text("body").not_null();
    });

    schema.on(Postgres, |schema| {
        schema
            .execute("create index articles_search on articles using gin (to_tsvector('english', body))")
            .down("drop index articles_search");
    });
}
```

The names are `Postgres`, `MySql`, `Sqlite`, `SqlServer` and `Oracle`.

## Files

`cargo run -- add "create users"` creates a file, names it after the current time in UTC, and adds it to `mod.rs`. A file may hold several migrations, but one per file is easier to find and to review.
