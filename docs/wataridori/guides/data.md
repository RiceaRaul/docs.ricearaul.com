# Working with Data

## Insert

`row!` takes column names and values:

```rust
#[migration(20261226_120000, "add roles")]
fn add_roles(schema: &mut Schema) {
    schema.insert("roles").rows([
        row! { name: "admin", level: 10 },
        row! { name: "member", level: 1 },
    ]);
}
```

Use `.row(..)` for one row and `.rows([..])` for several. A column name that is not a valid Rust name goes in quotes: `row! { "Full Name": "Ana" }`.

Rolling this migration back deletes the same rows, found by all their values.

## Insert Rows That May Exist

```rust
#[migration(20261226_125000, "add base roles", forward_only)]
fn add_base_roles(schema: &mut Schema) {
    schema
        .insert("roles")
        .rows([row! { name: "admin", level: 10 }, row! { name: "guest", level: 0 }])
        .on_conflict(["name"])
        .do_update(["level"]);
}
```

`on_conflict` names the columns that identify a row. `.do_nothing()` keeps the existing row, `.do_update([..])` writes these columns into it. It works on every database. PostgreSQL and SQLite need a unique index on exactly these columns.

Afterwards nobody knows which rows were there before, so there is no automatic rollback: write `down`, or use `forward_only`.

::: info Other databases
MySQL, SQL Server, Oracle and Firebird do it with an update and an insert. If another program inserts the same row in between, the unique index refuses the second one and the migration fails.
:::

## Update

```rust
#[migration(20261226_130000, "rename role", down = rename_role_back)]
fn rename_role(schema: &mut Schema) {
    schema.update("roles").set("name", "owner").where_eq("name", "admin");
}

fn rename_role_back(schema: &mut Schema) {
    schema.update("roles").set("name", "admin").where_eq("name", "owner");
}
```

Set several columns with `set_many`:

```rust
#[migration(20261226_140000, "limit guests", forward_only)]
fn limit_guests(schema: &mut Schema) {
    schema
        .update("roles")
        .set_many(row! { level: 0, can_invite: false })
        .where_eq("name", "guest");
}
```

## Delete

```rust
#[migration(20261226_150000, "delete expired sessions", forward_only)]
fn delete_expired(schema: &mut Schema) {
    schema.delete("sessions").where_(raw("expires_at < current_timestamp"));
}
```

::: danger No accidental full-table changes
An update or delete without a condition is refused before the run. If you mean every row, say so with `.all_rows()`.
:::

## Conditions

| You write | Meaning |
|---|---|
| `.where_eq("status", "open")` | `status = 'open'` |
| `.where_eq("deleted_at", None::<String>)` | `deleted_at is null` |
| `.where_many(row! { status: "open", country: "RO" })` | both must match |
| `.where_(col("age").gte(18))` | `age >= 18` |
| `.where_(col("name").like("A%"))` | `name like 'A%'` |
| `.where_(col("status").in_list(["open", "paid"]))` | one of the values |
| `.where_(col("email").is_not_null())` | `email is not null` |
| `.where_(raw("lower(name) = 'ana'"))` | your own SQL |

`col` also has `eq`, `ne`, `lt`, `lte`, `gt` and `is_null`. Several conditions on one statement are joined with `and`. For `or`, combine them first:

```rust
#[migration(20261226_160000, "close old tickets", forward_only)]
fn close_old_tickets(schema: &mut Schema) {
    schema
        .update("tickets")
        .set("status", "closed")
        .where_(col("status").eq("solved").or(col("status").eq("rejected")))
        .where_(col("year").lt(2025));
}
```

## Values

Plain Rust values work directly: numbers, `bool`, text, `Vec<u8>` and `Option`. Two helpers cover the rest:

- `now()`: the current time of the database
- `raw("..")`: SQL, written as it is

Dates, UUIDs and JSON are given as text.

::: danger Never build `raw` from outside data
Text in `raw` is not escaped. Pass user or API data as a normal value.
:::

## Structs Instead of `row!`

Derive `Row` when several migrations or many rows share a shape:

```rust
#[derive(Row)]
struct Country {
    code: &'static str,
    name: &'static str,
    #[row(rename = "phone_prefix")]
    prefix: Option<&'static str>,
}

#[migration(20261226_170000, "add countries")]
fn add_countries(schema: &mut Schema) {
    schema.insert("countries").rows([
        Country { code: "RO", name: "Romania", prefix: Some("+40") },
        Country { code: "FR", name: "France", prefix: None },
    ]);
}
```

`#[row(skip_none)]` on the struct leaves out fields that are `None` instead of writing null. That is handy with `set_many`.

## Own Values for a Numbered Column

SQL Server refuses explicit values for `id()` columns unless you ask for it:

```rust
#[migration(20261226_180000, "add system user")]
fn add_system_user(schema: &mut Schema) {
    schema.insert("users").with_identity().row(row! { id: 1, email: "system@example.com" });
}
```

The other databases ignore `with_identity`.

## Large Amounts of Data

A migration runs in one transaction, so updating millions of rows holds locks for a long time. Work in batches instead: see [Large Tables](/wataridori/guides/async-migrations#large-tables).
