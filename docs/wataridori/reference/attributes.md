# Attributes & Macros

All of them come with `use wataridori::prelude::*;`.

| Name | Used for |
|---|---|
| [`#[migration]`](#migration) | a migration |
| [`#[profile]`](#profile) | a task that runs when its profile is asked for |
| [`#[maintenance]`](#maintenance) | a task that runs on every `migrate` |
| [`embed_migrations!`](#embed-migrations) | a folder of SQL files |
| [`row!`](#row) | columns and values |
| [`#[derive(Row)]`](#derive-row) | a struct as a row |

## migration

`#[migration(version, "description", options..)]`

### down

Names the function that undoes it. Replaces the automatic rollback.

```rust
#[migration(20261226_120000, "drop fax", down = restore_fax)]
fn drop_fax(schema: &mut Schema) {
    schema.alter_table("users", |table| table.drop_column("fax"));
}

fn restore_fax(schema: &mut Schema) {
    schema.alter_table("users", |table| {
        table.string("fax", 30);
    });
}
```

### forward_only

Never rolled back. `validate` then stops asking for a `down`.

```rust
#[migration(20261226_130000, "delete spam", forward_only)]
fn delete_spam(schema: &mut Schema) {
    schema.delete("comments").where_eq("is_spam", true);
}
```

### order

Runs before all migrations without an order, lowest number first.

```rust
#[migration(20261226_140000, "create schemas", order = 1)]
fn create_schemas(schema: &mut Schema) {
    schema.create_schema("billing");
}
```

### transaction

`transaction = false` is for statements that refuse a transaction. Keep it to one statement.

```rust
#[migration(20261226_150000, "index comments", transaction = false, on = Postgres)]
fn index_comments(schema: &mut Schema) {
    schema
        .execute("create index concurrently ix_comments_post_id on comments (post_id)")
        .down("drop index concurrently ix_comments_post_id");
}
```

### on

One of `Postgres`, `MySql`, `Sqlite`, `SqlServer`, `Oracle`. On other databases, the migration does not exist. For a **part** of a migration, use `schema.on(Postgres, |schema| { .. })`.

### tags and any_tag

`tags = ["eu", "production"]` needs all of them, `any_tag = ["us", "ca"]` needs one. A single tag needs no brackets: `tags = "eu"`. See [Tags](/wataridori/guides/tags-profiles-maintenance#tags).

### scope

`scope = "billing"` gives the migration a separate history. See [Scopes](/wataridori/guides/tags-profiles-maintenance#scopes).

### breaking

Runs only with `--allow-breaking`. The text is shown to whoever runs it.

```rust
#[migration(20261226_160000, "drop legacy", breaking = "needs application 3.0", forward_only)]
fn drop_legacy(schema: &mut Schema) {
    schema.drop_table("legacy_orders");
}
```

### allow

Accepts risks that `lint` would report, by code: `allow = ["drop-table"]`. See [Safe Changes](/wataridori/guides/safe-changes).

### depends_on

Needs migrations of another scope, by scope and version. Otherwise the run stops before it changes anything.

```rust
#[migration(20261226_170000, "link invoices", scope = "shop", depends_on = [("billing", 1)])]
fn link_invoices(schema: &mut Schema) {
    schema.alter_table("orders", |table| {
        table.big_integer("invoice_id").references("invoices", "id");
    });
}
```

A rollback of the needed migration is refused as long as this one is applied. The history remembers it, also for programs without this scope. To drop a dependency of an applied migration, remove it here and run `repair <version> --accept-checksum`.

### revision and checksum_files

For async migrations. Their checksum covers the function, but not the code it calls. Tell when that changes:

```rust
#[migration(20261226_180000, "import countries", revision = 2, forward_only)]
async fn import_countries(ctx: &mut Context) -> Result<()> {
    ctx.insert("countries").row(row! { code: "RO", name: "Romania" }).await?;

    Ok(())
}
```

`checksum_files = ["src/countries.rs"]` does it by itself for whole files. Paths start at `Cargo.toml`.

### prepare

An async function that runs before the transaction. The migration takes its result with `ctx.prepared()`. See [Slow calls](/wataridori/guides/async-migrations#slow-calls-prepare).

## profile

`#[profile("name")]`, with the optional `transaction = false`. See [Profiles](/wataridori/guides/tags-profiles-maintenance#profiles).

## maintenance

`#[maintenance(Moment)]`, with the optional `transaction = false`. The moments are `BeforeAll`, `BeforeEach`, `AfterEach`, `BeforeProfiles` and `AfterAll`. Several tasks at the same moment run in the order of their function names. See [Maintenance](/wataridori/guides/tags-profiles-maintenance#maintenance).

## embed_migrations {#embed-migrations}

`embed_migrations!("folder", options..)`, with the options `on`, `tags`, `any_tag` and `scope`. The path starts at `Cargo.toml`. See [SQL files](/wataridori/guides/sql#a-folder-of-sql-files).

## row

`row! { column: value, "Column Name": value }`

Accepted by `insert`, `set_many` and `where_many`.

## derive(Row) {#derive-row}

Lets a struct be inserted, used in `set_many` and `where_many`, and read from a query.

| Attribute | On | Effect |
|---|---|---|
| `#[row(rename = "Full Name")]` | field | other column name |
| `#[row(skip_none)]` | struct | leaves out fields that are `None` |

A struct with borrowed fields, such as `&str`, can be written but not read.
