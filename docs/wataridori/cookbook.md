# Cookbook

Short, complete answers to "how do I...". Copy one, change the names, and set a new version.

## Tables

### Create a table with a foreign key

```rust
#[migration(20261226_120000, "create posts")]
fn create_posts(schema: &mut Schema) {
    schema.create_table("posts", |table| {
        table.id();
        table.big_integer("author_id").not_null().references("users", "id").on_delete(Cascade);
        table.string("title", 200).not_null();
        table.text("body").not_null();
        table.timestamps();
        table.index(["author_id"]);
    });
}
```

### Create a many-to-many table

```rust
#[migration(20261226_120100, "create post tags")]
fn create_post_tags(schema: &mut Schema) {
    schema.create_table("post_tags", |table| {
        table.big_integer("post_id").not_null().references("posts", "id").on_delete(Cascade);
        table.big_integer("tag_id").not_null().references("tags", "id").on_delete(Cascade);
        table.primary_key(["post_id", "tag_id"]);
        table.index(["tag_id"]);
    });
}
```

### Use a UUID as primary key

```rust
#[migration(20261226_120200, "create documents", on = Postgres)]
fn create_documents(schema: &mut Schema) {
    schema.create_table("documents", |table| {
        table.uuid("id").primary_key().default(raw("gen_random_uuid()"));
        table.text("title").not_null();
    });
}
```

`gen_random_uuid()` is PostgreSQL. Elsewhere, leave out the default and let the application create the value.

### Refer to the same table

```rust
#[migration(20261226_120300, "create categories")]
fn create_categories(schema: &mut Schema) {
    schema.create_table("categories", |table| {
        table.id();
        table.big_integer("parent_id").references("categories", "id");
        table.string("name", 100).not_null();
    });
}
```

## Columns

### Add a required column to a table with rows

```rust
#[migration(20261226_130000, "add country")]
fn add_country(schema: &mut Schema) {
    schema.alter_table("users", |table| {
        table.string("country", 2).not_null().fill("RO");
    });
}
```

Use `.default("RO")` instead of `.fill("RO")` if new rows should get the value too.

### Fill a new column from another one

```rust
#[migration(20261226_130100, "add display name")]
fn add_display_name(schema: &mut Schema) {
    schema.alter_table("users", |table| {
        table.string("display_name", 255).not_null().fill(raw("email"));
    });
}
```

### Make a column required

Replace the nulls first:

```rust
#[migration(20261226_130200, "require phone", down = allow_no_phone)]
fn require_phone(schema: &mut Schema) {
    schema.update("users").set("phone", "").where_(col("phone").is_null());
    schema.alter_table("users", |table| {
        table.alter_column("phone").not_null();
    });
}

fn allow_no_phone(schema: &mut Schema) {
    schema.alter_table("users", |table| {
        table.alter_column("phone").nullable();
    });
}
```

### Change the type of a column

```rust
#[migration(20261226_130300, "allow long titles", down = shorten_titles)]
fn lengthen_titles(schema: &mut Schema) {
    schema.alter_table("posts", |table| {
        table.alter_column("title").kind(ColumnType::String(500));
    });
}

fn shorten_titles(schema: &mut Schema) {
    schema.alter_table("posts", |table| {
        table.alter_column("title").kind(ColumnType::String(200));
    });
}
```

The rollback fails if a longer title exists by then, which is better than cutting it silently.

### Rename a column

```rust
#[migration(20261226_130400, "rename body")]
fn rename_body(schema: &mut Schema) {
    schema.alter_table("posts", |table| table.rename_column("body", "content"));
}
```

If the application is running at the time, use [expand, migrate, contract](/wataridori/best-practices#expand-migrate-contract).

### Limit a column to some values

```rust
#[migration(20261226_130500, "add priority")]
fn add_priority(schema: &mut Schema) {
    schema.alter_table("tickets", |table| {
        table.string("priority", 10).not_null().default("normal").one_of(["low", "normal", "high"]);
    });
}
```

## Indexes

### Unique, ignoring upper and lower case

```rust
#[migration(20261226_140000, "unique email without case")]
fn unique_email(schema: &mut Schema) {
    schema.create_index("users", [raw("lower(email)")]).unique().name("uq_users_email_lower");
}
```

### Unique among rows that are not deleted

```rust
#[migration(20261226_140100, "unique active slug")]
fn unique_slug(schema: &mut Schema) {
    schema.create_index("posts", ["slug"]).unique().where_(raw("deleted_at is null"));
}
```

Not on MySQL, MariaDB and Oracle, which have no partial indexes.

### Search inside JSON

```rust
#[migration(20261226_140200, "index product details", on = Postgres)]
fn index_details(schema: &mut Schema) {
    schema.create_index("products", ["details"]).using("gin");
}
```

### Create an index without blocking writes

```rust
#[migration(20261226_140300, "index events", transaction = false, on = Postgres)]
fn index_events(schema: &mut Schema) {
    schema
        .execute("create index concurrently ix_events_user_id on events (user_id)")
        .down("drop index concurrently ix_events_user_id");
}
```

If it fails, PostgreSQL leaves an invalid index behind. Drop it, then run `repair <version> --forget` and `migrate` again.

## Data

### Insert starting data

```rust
#[migration(20261226_150000, "add roles")]
fn add_roles(schema: &mut Schema) {
    schema.insert("roles").rows([row! { name: "admin" }, row! { name: "member" }]);
}
```

### Insert rows with a foreign key

Look up the id instead of guessing it:

```rust
#[migration(20261226_150100, "add first post", forward_only)]
async fn add_first_post(ctx: &mut Context) -> Result<()> {
    let author: i64 =
        ctx.query("select id from users where email = 'ana@example.com'").fetch_one().await?;

    ctx.insert("posts").row(row! { author_id: author, title: "Hello", body: "First" }).await?;

    Ok(())
}
```

### Update a large table in batches

Each batch commits by itself, so locks stay short. It can stop and start again, because it only looks for rows that are not done.

```rust
const BATCH: &str = "update users set email_lower = lower(email)
    where id in (select id from users where email_lower is null and email is not null limit 5000)";

#[migration(20261226_150200, "fill email_lower", transaction = false, forward_only, on = Postgres)]
async fn fill_email_lower(ctx: &mut Context) -> Result<()> {
    while ctx.execute(BATCH).await? > 0 {}

    Ok(())
}
```

If it stops halfway, run `repair <version> --forget` and then `migrate`. It goes on where it stopped.

### Move data to a new table

```rust
#[migration(20261226_150300, "move addresses", forward_only)]
fn move_addresses(schema: &mut Schema) {
    schema.create_table("addresses", |table| {
        table.id();
        table.big_integer("user_id").not_null().references("users", "id").on_delete(Cascade);
        table.string("city", 100).not_null();
    });

    schema.execute(
        "insert into addresses (user_id, city)
         select id, city from users where city is not null",
    );
}
```

Drop the old column in a later migration, once nothing reads it.

### Anonymize personal data

```rust
#[migration(20261226_150400, "anonymize closed accounts", forward_only)]
fn anonymize(schema: &mut Schema) {
    schema
        .update("users")
        .set("name", "deleted")
        .set("email", raw("'user-' || id || '@example.invalid'"))
        .where_(col("closed_at").is_not_null());
}
```

`||` joins text on PostgreSQL, SQLite and Oracle. MySQL and SQL Server use `concat(..)`.

### Add test data for development only

```rust
#[profile("development")]
fn test_users(schema: &mut Schema) {
    schema.delete("users").where_(col("email").like("%@test.local"));
    schema.insert("users").row(row! { email: "ana@test.local" });
}
```

```bash
cargo run -- migrate --profile development
```

## SQL Objects

### Create a view

```rust
#[migration(20261226_160000, "create open tickets view")]
fn create_view(schema: &mut Schema) {
    schema
        .execute("create view open_tickets as select * from tickets where status = 'open'")
        .down("drop view open_tickets");
}
```

### Enable a PostgreSQL extension

```rust
#[migration(20261226_160100, "enable trigram search", on = Postgres)]
fn enable_trigram(schema: &mut Schema) {
    schema.execute("create extension if not exists pg_trgm").down("drop extension pg_trgm");
}
```

## Running

### Start using Wataridori on an existing database

1. Write migrations that create what the database already has. For a large one, export its structure as SQL and [embed the file](/wataridori/guides/sql#a-folder-of-sql-files).
2. On databases that already have it, record them without running them:

   ```bash
   cargo run -- baseline 20261226120000
   ```

3. From now on, run `migrate` everywhere. New databases run everything; old ones only what is new.

### Repair a migration that stopped halfway

```bash
cargo run -- list                               # shows FAILED or RUNNING
```

Look at the database, then choose one:

```bash
cargo run -- repair 20261226120000 --applied    # you finished its changes by hand
cargo run -- repair 20261226120000 --forget     # you removed its changes; run it again
```

`repair` changes only the history table.

### See the SQL without running it

```bash
cargo run -- migrate --preview    # what is pending on this database
cargo run -- script               # everything, without a connection
```
