# Tags, Profiles & Scopes

| You want | Use | Recorded in history |
|---|---|---|
| a migration only for some environments or customers | tags | yes, runs once |
| test data for development | profile | no, runs each time you ask |
| something on every run, such as refreshing views | maintenance | no, runs every time |
| several modules with separate histories | scope | yes, per scope |

## Tags

```rust
#[migration(20261226_120000, "vat rules", tags = ["eu", "production"])]
fn vat_rules(schema: &mut Schema) {
    schema.insert("tax_rules").row(row! { name: "vat" });
}

#[migration(20261226_130000, "regional taxes", any_tag = ["us", "ca"])]
fn regional_taxes(schema: &mut Schema) {
    schema.insert("tax_rules").row(row! { name: "sales tax" });
}
```

```bash
cargo run -- migrate --tag eu --tag production
```

- `tags` needs **all** of its tags to be active, `any_tag` needs **one**.
- Migrations without tags always run.
- `rollback` follows the history. With tags, it refuses a migration that has other ones.
- Use the same tags for `list`, `validate` and `script`, or they describe a different set.

## Profiles

A profile holds data for one kind of environment:

```rust
#[profile("development")]
fn test_users(schema: &mut Schema) {
    schema.delete("users").where_(col("email").like("%@test.local"));
    schema.insert("users").rows([
        row! { email: "ana@test.local" },
        row! { email: "ion@test.local" },
    ]);
}
```

```bash
cargo run -- migrate --profile development
```

It runs after the migrations, **every time** you ask for it. Write it so that it can run again: here it deletes its rows first.

A misspelled profile is an error, so a typo does not go unnoticed.

## Maintenance

```rust
#[maintenance(AfterAll)]
fn refresh_views(schema: &mut Schema) {
    schema.on(Postgres, |schema| {
        schema.execute("refresh materialized view sales_by_month");
    });
}
```

| Moment | Runs |
|---|---|
| `BeforeAll` | before the first migration |
| `BeforeEach` | before each migration that is applied |
| `AfterEach` | after each migration that is applied |
| `BeforeProfiles` | after the migrations, before the profiles |
| `AfterAll` | at the end |

`BeforeAll`, `BeforeProfiles` and `AfterAll` run on every `migrate`, even when nothing is pending. On a new database, `BeforeAll` runs before any table exists.

Profiles and maintenance accept async functions and `transaction = false`, just like migrations.

## Scopes

A scope is a separate set of migrations with its own versions and its own history. It fits a modular application or a library that brings its own tables.

```rust
#[migration(20261226_140000, "create invoices", scope = "billing")]
fn create_invoices(schema: &mut Schema) {
    schema.create_table("invoices", |table| {
        table.id();
    });
}
```

```bash
cargo run -- migrate                   # migrations without a scope
cargo run -- migrate --scope billing   # only billing
```

Each command works on one scope. Avoid foreign keys between scopes, because their order is not checked.
