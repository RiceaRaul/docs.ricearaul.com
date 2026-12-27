# Indexes & Keys

## Indexes

Create them with the table, or later:

```rust
#[migration(20261226_120000, "create orders")]
fn create_orders(schema: &mut Schema) {
    schema.create_table("orders", |table| {
        table.id();
        table.string("number", 20).not_null();
        table.big_integer("customer_id").not_null();
        table.string("status", 20).not_null();
        table.timestamps();

        table.unique(["number"]);
        table.index(["customer_id", "status"]);
    });
}
```

```rust
#[migration(20261227_090000, "index orders by date")]
fn index_orders(schema: &mut Schema) {
    schema.create_index("orders", [desc("created_at")]);
}
```

### Index Options

| Method | Effect | Databases |
|---|---|---|
| `.name("..")` | own name instead of the default | all |
| `.unique()` | refuses repeated values | all |
| `.unique_nulls(true)` | unique, but accepts several nulls | see below |
| `.constraint()` | unique constraint instead of an index | all except SQLite |
| `.deferred()` | unique, checked at the end of the transaction | PostgreSQL, Oracle |
| `.where_(raw(".."))` | indexes only matching rows | PostgreSQL, SQLite, SQL Server, Firebird |
| `.include([..])` | stores more columns in the index | PostgreSQL, SQL Server |
| `.concurrently()` | builds it without blocking writes | PostgreSQL, MySQL, SQL Server, Oracle |
| `.if_not_exists()` | does nothing when it is there | all |
| `.using("gin")` | index method | PostgreSQL |

```rust
#[migration(20261227_100000, "index open orders", on = Postgres)]
fn index_open_orders(schema: &mut Schema) {
    schema
        .create_index("orders", ["customer_id"])
        .where_(raw("status = 'open'"))
        .include(["number"])
        .name("ix_orders_open");
}
```

### Without Blocking Writes

A normal index blocks writes to the table while it is built. `.concurrently()` does not:

```rust
#[migration(20261227_105000, "index order status", transaction = false)]
fn index_order_status(schema: &mut Schema) {
    schema.create_index("orders", ["status"]).concurrently();
}
```

PostgreSQL needs `transaction = false` for it, so keep such a migration to this one change. A build that fails there leaves an invalid index behind: drop it, then run `repair <version> --forget` and `migrate`. SQL Server and Oracle offer it only in some editions.

### Expressions

Use `raw` for an expression:

```rust
#[migration(20261227_110000, "unique email without case")]
fn unique_email(schema: &mut Schema) {
    schema.create_index("users", [raw("lower(email)")]).unique().name("uq_users_email_lower");
}
```

To mix columns, expressions and `desc`, use round brackets instead of square ones:

```rust
#[migration(20261227_111000, "index users by city")]
fn index_by_city(schema: &mut Schema) {
    schema
        .create_index("users", ("city", raw("lower(name)"), desc("id")))
        .name("ix_users_city_name");
}
```

MariaDB has no indexes on expressions.

### Nulls in Unique Indexes

SQL Server accepts only one null in a unique index. The other databases accept many. Say which one you want when it matters: `.unique_nulls(true)` accepts several nulls, `.unique_nulls(false)` accepts one. SQLite and MySQL cannot do the second.

### Unique Constraint or Unique Index

`table.unique([..])` makes a unique **index**. Both refuse repeated values, and a plain `on conflict (email)` works with both. Add `.constraint()` when SQL has to name the constraint, as in `on conflict on constraint uq_users_email`, or when the schema must match one written by hand:

```rust
#[migration(20261227_111500, "create accounts")]
fn create_accounts(schema: &mut Schema) {
    schema.create_table("accounts", |table| {
        table.id();
        table.string("email", 320).not_null();
        table.unique(["email"]).constraint();
    });
}
```

A constraint takes only plain columns. Drop it with `drop_constraint`.

### Unique at the End of the Transaction

Two rows cannot normally swap a unique value, because the first update already repeats it. `.deferred()` checks only at the end:

```rust
#[migration(20261227_112000, "unique positions", on = Postgres)]
fn unique_positions(schema: &mut Schema) {
    schema.create_table("steps", |table| {
        table.id();
        table.integer("position").not_null();
        table.unique(["position"]).deferred();
    });
}
```

This makes a unique **constraint** instead of an index, so drop it with `drop_constraint`. It takes only plain columns. On PostgreSQL, foreign keys and `on conflict` cannot use it.

## Foreign Keys

For one column, write it on the column:

```rust
#[migration(20261226_130000, "create invoices")]
fn create_invoices(schema: &mut Schema) {
    schema.create_table("invoices", |table| {
        table.id();
        table.big_integer("order_id").not_null().references("orders", "id").on_delete(Cascade);
        table.index(["order_id"]);
    });
}
```

For several columns, use `foreign_key`:

```rust
#[migration(20261226_140000, "create badges")]
fn create_badges(schema: &mut Schema) {
    schema.create_table("badges", |table| {
        table.id();
        table.big_integer("team_id").not_null();
        table.big_integer("user_id").not_null();
        table
            .foreign_key(["team_id", "user_id"])
            .references("members", ["team_id", "user_id"])
            .on_delete(Cascade);
    });
}
```

| Rule | When the referenced row goes away |
|---|---|
| `NoAction` | the delete is refused (default) |
| `Restrict` | the delete is refused |
| `Cascade` | this row is deleted too |
| `SetNull` | the column becomes null |

::: tip Index your foreign keys
Most databases do not index them for you, and deletes on the referenced table become slow without one.
:::

`foreign_key(..).deferred()` checks the key at the end of the transaction, for tables that refer to each other. PostgreSQL, SQLite and Oracle support it.

## Checks

```rust
#[migration(20261227_120000, "check prices")]
fn check_prices(schema: &mut Schema) {
    schema.alter_table("products", |table| {
        table.named_check("ck_products_price", raw("price >= 0"));
    });
}
```

In a new table there is also `table.check(raw(..))`, without a name. Prefer the name: you need it to drop the check later. For a fixed list of values, use `.one_of([..])` on the column.

## Drop

```rust
#[migration(20261228_090000, "drop price check", down = add_price_check)]
fn drop_price_check(schema: &mut Schema) {
    schema.alter_table("products", |table| {
        table.drop_constraint("ck_products_price");
    });
    schema.drop_index("orders", "ix_orders_created_at");
}

fn add_price_check(schema: &mut Schema) {
    schema.create_index("orders", [desc("created_at")]);
    schema.alter_table("products", |table| {
        table.named_check("ck_products_price", raw("price >= 0"));
    });
}
```

`drop_constraint` removes foreign keys and checks. `drop_index_if_exists` does nothing when the index is missing.

## Default Names

| Thing | Name | Example |
|---|---|---|
| Index | `ix_<table>_<columns>` | `ix_orders_customer_id_status` |
| Unique index | `uq_<table>_<columns>` | `uq_orders_number` |
| Foreign key | `fk_<table>_<columns>` | `fk_invoices_order_id` |

Names longer than 63 bytes are cut and end in a short hash. To use your own scheme, see [Naming](/wataridori/guides/running-from-code#naming).
