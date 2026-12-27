# Tables & Columns

## Create a Table

```rust
#[migration(20261226_120000, "create products")]
fn create_products(schema: &mut Schema) {
    schema.create_table("products", |table| {
        table.id();
        table.string("sku", 40).not_null().unique();
        table.string("name", 200).not_null();
        table.decimal("price", 10, 2).not_null();
        table.string("status", 20).not_null().default("draft").one_of(["draft", "active"]);
        table.json("details");
        table.timestamps();
    });
}
```

::: tip Columns accept null by default
Call `.not_null()` on every column that must have a value.
:::

## Column Types

| Method | Holds |
|---|---|
| `id()` | `id`, a 64-bit primary key numbered by the database |
| `small_integer(name)` | 16-bit integer |
| `integer(name)` | 32-bit integer |
| `big_integer(name)` | 64-bit integer |
| `boolean(name)` | true or false |
| `double(name)` | floating-point number |
| `decimal(name, precision, scale)` | exact number, for money |
| `string(name, length)` | text with a maximum length |
| `text(name)` | text of any length |
| `binary(name)` | bytes |
| `date(name)` | date without a time |
| `timestamp(name)` | point in time |
| `uuid(name)` | UUID |
| `json(name)` | JSON document |
| `custom(name, "inet")` | any type name, written as it is |
| `timestamps()` | `created_at` and `updated_at`, set on insert |

`updated_at` gets the current time on insert only. Changing it on every update is the job of your application or of a trigger.

The [type table](/wataridori/reference/databases#column-types) shows what each one becomes in every database.

## Column Options

| Method | Effect |
|---|---|
| `.not_null()` | refuses null |
| `.unique()` | refuses repeated values |
| `.primary_key()` | makes this column the primary key |
| `.default(value)` | value for inserts that leave the column out |
| `.one_of([..])` | accepts only these values, through a check |
| `.references(table, column)` | foreign key |
| `.on_delete(rule)`, `.on_update(rule)` | rules of that foreign key |
| `.fill(value)` | value for rows that already exist, when adding a column |
| `.computed(raw(..))` | computed from other columns and stored |
| `.computed_on_read(raw(..))` | computed each time it is read |
| `.collation(name)` | how text is compared and sorted, such as `"C"` on PostgreSQL |
| `.comment(text)` | description |

Defaults can be plain values, `now()` or `raw(..)`:

```rust
#[migration(20261226_130000, "create sessions")]
fn create_sessions(schema: &mut Schema) {
    schema.create_table("sessions", |table| {
        table.uuid("id").primary_key();
        table.boolean("is_active").not_null().default(true);
        table.timestamp("started_at").not_null().default(now());
        table.integer("minutes").not_null();
        table.integer("seconds").computed(raw("minutes * 60"));
    });
}
```

## Primary Key of Several Columns

```rust
#[migration(20261226_140000, "create members")]
fn create_members(schema: &mut Schema) {
    schema.create_table("members", |table| {
        table.big_integer("team_id").not_null();
        table.big_integer("user_id").not_null();
        table.primary_key(["team_id", "user_id"]);
    });
}
```

## Add Columns

Inside `alter_table`, a column method adds a column:

```rust
#[migration(20261227_090000, "add phone and country")]
fn add_phone(schema: &mut Schema) {
    schema.alter_table("users", |table| {
        table.string("phone", 30);
        table.string("country", 2).not_null().fill("RO");
    });
}
```

A required column needs a value for the rows that already exist:

| You write | Existing rows get | New rows get |
|---|---|---|
| `.not_null().fill("RO")` | `RO` | must provide a value |
| `.not_null().default("RO")` | `RO` | `RO`, unless they provide one |

When some databases already have the column, add it with `.if_not_exists()`. `drop_column_if_exists` is the opposite. Such a migration needs its own `down`, because nobody knows what was there before.

## Change, Rename and Drop Columns

These lose information, so the rollback has to be written, except for a rename:

```rust
#[migration(20261227_100000, "tidy users", down = untidy_users)]
fn tidy_users(schema: &mut Schema) {
    schema.alter_table("users", |table| {
        table.drop_column("nickname");
        table.rename_column("name", "full_name");
        table.alter_column("phone").kind(ColumnType::String(50)).not_null();
    });
}

fn untidy_users(schema: &mut Schema) {
    schema.alter_table("users", |table| {
        table.rename_column("full_name", "name");
        table.alter_column("phone").kind(ColumnType::String(30)).nullable();
        table.string("nickname", 80);
    });
}
```

`alter_column` changes only what you call:

| Method | Effect |
|---|---|
| `.kind(ColumnType::..)` | new type |
| `.not_null()` / `.nullable()` | refuses or accepts null |
| `.default(value)` / `.drop_default()` | sets or removes the default |

::: info Order inside `alter_table`
Changes run in a fixed order, whatever order you write them in: drop, rename, add columns, change columns, then checks, foreign keys, indexes and comments. Use the **new** name in the same block after a rename.
:::

On SQLite, changing a column rebuilds the table. Rows, indexes, triggers and references are kept.

## Rename and Drop Tables

```rust
#[migration(20261227_110000, "rename people")]
fn rename_people(schema: &mut Schema) {
    schema.rename_table("users", "people");
}
```

```rust
#[migration(20261227_120000, "drop old logs", forward_only)]
fn drop_old_logs(schema: &mut Schema) {
    schema.drop_table("old_logs");
    schema.drop_table_if_exists("older_logs");
}
```

## Describe Tables and Columns

```rust
#[migration(20261227_125000, "create prices")]
fn create_prices(schema: &mut Schema) {
    schema
        .create_table("prices", |table| {
            table.id();
            table.decimal("amount", 10, 2).not_null().comment("Without tax");
        })
        .comment("Prices by product");
}
```

For a table that exists, use `table.comment(..)` and `table.comment_column(..)` inside `alter_table`. SQLite has no place for descriptions, so they are kept as comments in the text of the table, where `.schema` shows them.

## Schemas

Put the schema before a dot. Works on PostgreSQL, SQL Server and MySQL, where a schema is a database.

```rust
#[migration(20261227_130000, "create billing")]
fn create_billing(schema: &mut Schema) {
    schema.create_schema("billing");

    schema.create_table("billing.invoices", |table| {
        table.id();
        table.decimal("total", 12, 2).not_null();
    });
}
```

## Sequences

```rust
#[migration(20261227_140000, "create invoice numbers")]
fn create_invoice_numbers(schema: &mut Schema) {
    schema.create_sequence("invoice_numbers").start(1000).increment(1);
}
```

SQLite and MySQL have no sequences.
