# Raw SQL & SQL Files

The fluent API covers everyday changes. For views, functions, triggers, policies and everything else, use SQL.

## One Script

```rust
#[migration(20261226_120000, "create active users view")]
fn create_view(schema: &mut Schema) {
    schema
        .execute("create view active_users as select * from users where is_active")
        .down("drop view active_users");
}
```

`.down(..)` holds the SQL for the rollback. Without it, the migration needs a `down = function` or `forward_only`.

The text is sent as it is, so it may hold several statements and function bodies:

```rust
#[migration(20261226_130000, "touch updated_at", on = Postgres)]
fn touch_updated_at(schema: &mut Schema) {
    schema
        .execute(
            "create function touch_updated_at() returns trigger language plpgsql as $$
             begin
                 new.updated_at = now();
                 return new;
             end $$;

             create trigger users_touch before update on users
             for each row execute function touch_updated_at();",
        )
        .down("drop trigger users_touch on users; drop function touch_updated_at();");
}
```

## Repeat SQL with a Function

When several tables need the same SQL, such as row level security on PostgreSQL, write it once as a normal function, together with its `down`:

```rust
/// Rows are visible only to the organization of the session.
fn isolate_tenants(schema: &mut Schema, table: &str) {
    schema
        .execute(format!(
            "alter table {table} enable row level security;
             create policy tenant_isolation on {table}
                 using (org_id = current_setting('app.org_id')::uuid)"
        ))
        .down(format!(
            "drop policy tenant_isolation on {table};
             alter table {table} disable row level security"
        ));
}

#[migration(20261227_093000, "create projects", on = Postgres)]
fn create_projects(schema: &mut Schema) {
    schema.create_table("projects", |table| {
        table.uuid("id").primary_key();
        table.uuid("org_id").not_null();
    });

    isolate_tenants(schema, "projects");
}
```

Editing such a function changes every migration that calls it, and the checksum reports them. When the SQL has to change, write a second function for new migrations.

## A Folder of SQL Files

Already have `.sql` files, or prefer them? Embed the folder:

```
migrations/
├── Cargo.toml
├── build.rs
├── sql/
│   ├── 0001_init.sql
│   ├── 0001_init.down.sql
│   └── 0002_add_index.sql
└── src/
```

```rust
// src/migrations/mod.rs
wataridori::embed_migrations!("sql");
```

```rust
// build.rs
fn main() {
    println!("cargo:rerun-if-changed=sql");
}
```

::: warning Do not skip `build.rs`
Without it, Cargo does not notice new `.sql` files, and they are missing from the program. `validate` and `migrate` warn about this when the folder is present.
:::

The files become part of the binary, so you do not deploy them separately.

### File Names

| File | Meaning |
|---|---|
| `0001_init.sql` or `0001_init.up.sql` | version 1, description "init" |
| `0001_init.down.sql` | its rollback, optional |

The path starts at the `Cargo.toml` of the crate. It can also name a single file. SQL files and Rust migrations share the same versions, so `0001` runs before `20261226_120000`.

`cargo run -- add "add index" --sql --folder sql` creates an empty file with the current time as its version.

### Options

```rust
wataridori::embed_migrations!("sql/postgres", on = Postgres);
wataridori::embed_migrations!("sql/mysql", on = MySql);
```

`on`, `tags`, `any_tag` and `scope` work as they do in `#[migration]`.

## Outside a Transaction

Some statements refuse to run in a transaction. In a SQL file, make this the **first line**:

```sql
-- wataridori: transaction = false
create index concurrently ix_users_email on users (email);
```

In Rust:

```rust
#[migration(20261227_090000, "index emails", transaction = false, on = Postgres)]
fn index_emails(schema: &mut Schema) {
    schema
        .execute("create index concurrently ix_users_email on users (email)")
        .down("drop index concurrently ix_users_email");
}
```

Keep such a migration to **one statement**. If it fails halfway, nothing can roll it back.

## Load a File into One Migration

```rust
#[migration(20261227_100000, "create reports")]
fn create_reports(schema: &mut Schema) {
    schema
        .execute(include_str!("../sql/reports.sql"))
        .down(include_str!("../sql/reports.down.sql"));
}
```

The checksum also covers the content of the file. In an async migration, name it in [`checksum_files`](/wataridori/reference/attributes#revision-and-checksum-files).
