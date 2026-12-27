# Async Migrations

Use an async migration when the change depends on data you have to read, or on something outside the database.

```rust
#[migration(20261226_120000, "split names", down = clear_names)]
async fn split_names(ctx: &mut Context) -> Result<()> {
    let people: Vec<(i64, String)> =
        ctx.query("select id, full_name from people").fetch_all().await?;

    for (id, full_name) in people {
        let (first, last) = full_name.split_once(' ').unwrap_or((&full_name, ""));

        ctx.update("people")
            .set_many(row! { first_name: first, last_name: last })
            .where_eq("id", id)
            .await?;
    }

    Ok(())
}

async fn clear_names(ctx: &mut Context) -> Result<()> {
    ctx.update("people")
        .set_many(row! { first_name: None::<String>, last_name: None::<String> })
        .all_rows()
        .await?;

    Ok(())
}
```

The whole function runs in one transaction. An error, returned with `?`, rolls it back where the database allows it.

::: tip Forgot `.await`?
A change without `.await` never runs. Wataridori notices and fails the migration with `missing .await`, instead of recording it as applied.
:::

## Read Rows

| Method | Returns |
|---|---|
| `.fetch_all().await?` | `Vec<T>` |
| `.fetch_optional().await?` | `Option<T>` |
| `.fetch_one().await?` | `T`, or an error when there is no row |

`T` can be a single value, a tuple of up to six values, or a struct with `#[derive(Row)]`. A column that may be null needs an `Option`.

```rust
#[derive(Row)]
struct User {
    id: i64,
    email: String,
    phone: Option<String>,
}

#[migration(20261226_130000, "clean phones", forward_only)]
async fn clean_phones(ctx: &mut Context) -> Result<()> {
    let users: Vec<User> = ctx.query("select id, email, phone from users").fetch_all().await?;

    for user in users {
        let Some(phone) = user.phone else {
            continue;
        };

        if phone.trim().is_empty() {
            println!("{} has an empty phone number", user.email);
            ctx.update("users").set("phone", None::<String>).where_eq("id", user.id).await?;
        }
    }

    Ok(())
}
```

## Bind Values

Placeholders are those of your database. Never put values into the text yourself.

```rust
#[migration(20261226_140000, "close account", on = Postgres, forward_only)]
async fn close_account(ctx: &mut Context) -> Result<()> {
    let id: Option<i64> = ctx
        .query("select id from users where email = $1")
        .bind("old@example.com")
        .fetch_optional()
        .await?;

    if let Some(id) = id {
        ctx.execute("update accounts set closed = true where user_id = $1").bind(id).await?;
    }

    Ok(())
}
```

| Database | Placeholder |
|---|---|
| PostgreSQL | `$1`, `$2` |
| MySQL, MariaDB, Firebird | `?` |
| SQLite | `?1`, `?2` or `?` |
| SQL Server | `@P1`, `@P2` |
| Oracle | `:1`, `:2` |

`ctx.insert`, `ctx.update` and `ctx.delete` work the same on every database, and return the number of changed rows.

## Change Tables

`ctx.schema` gives you the whole fluent API:

```rust
#[migration(20261226_150000, "add slug", down = drop_slug)]
async fn add_slug(ctx: &mut Context) -> Result<()> {
    if !ctx.column_exists("posts", "slug").await? {
        ctx.schema(|schema| {
            schema.alter_table("posts", |table| {
                table.string("slug", 200);
            });
        })
        .await?;
    }

    Ok(())
}

async fn drop_slug(ctx: &mut Context) -> Result<()> {
    ctx.schema(|schema| {
        schema.alter_table("posts", |table| table.drop_column("slug"));
    })
    .await
}
```

There are four checks: `table_exists`, `column_exists`, `index_exists` and `constraint_exists`.

## Large Tables

`Batches` goes through a table in parts, by a unique column. With `transaction = false` each part is committed on its own, so locks stay short:

```rust
use std::time::Duration;

#[migration(20261226_155000, "fill display names", transaction = false, forward_only)]
async fn fill_display_names(ctx: &mut Context) -> Result<()> {
    let mut batches = Batches::new("users", "id")
        .size(5_000)
        .pause(Duration::from_millis(100))
        .where_(col("display_name").is_null());

    while let Some(batch) = batches.next(ctx).await? {
        ctx.update("users").set("display_name", raw("name")).where_(&batch).await?;
    }

    Ok(())
}
```

The condition leaves out rows that are done, so a run that was interrupted goes on where it stopped, after `repair <version> --forget`.

### Continue After an Interruption

Not every change leaves a trace that a condition can look for. `.checkpoint("name")` remembers in the database how far the batches got:

```rust
#[migration(20261226_155500, "raise prices", transaction = false, forward_only)]
async fn raise_prices(ctx: &mut Context) -> Result<()> {
    let mut batches = Batches::new("products", "id").size(5_000).checkpoint("prices");

    while let Some(batch) = batches.next(ctx).await? {
        ctx.update("products").set("price", raw("price * 1.1")).where_(&batch).await?;
    }

    Ok(())
}
```

Each batch and its checkpoint are committed together, so no row is changed twice. After a failure:

| Command | The next `migrate` |
|---|---|
| `repair <version> --forget` | continues behind the last finished batch |
| `repair <version> --restart` | starts over |

- It needs `transaction = false`, and a key that is an integer, text or binary.
- The name must be unique in the migration. Give each `Batches` its own, and go through one after the other.
- Rows that get a lower key in the meantime are missed.
- Only changes through `ctx` belong to the batch. A call to an API happens again for the batch that failed.

The checkpoints are in the table `migration_history_batches`, and are deleted when the migration is done.

### Read in Parts

To read a large table without loading all of it, ask the batch for its rows:

```rust
#[migration(20261226_156000, "check emails", forward_only)]
async fn check_emails(ctx: &mut Context) -> Result<()> {
    let mut batches = Batches::new("users", "id");

    while let Some(batch) = batches.next(ctx).await? {
        let users: Vec<(i64, String)> = batch.fetch(ctx, &["id", "email"]).await?;

        for (id, email) in users {
            if !email.contains('@') {
                return Err(format!("user {id} has no valid email").into());
            }
        }
    }

    Ok(())
}
```

## Call an API

Give the client to the command line with `state`, and ask for it by type:

```rust
struct CountryApi;

impl CountryApi {
    async fn country_name(&self, _code: &str) -> std::result::Result<String, std::io::Error> {
        Ok("Romania".into())
    }
}

#[migration(20261226_160000, "fill country names", forward_only)]
async fn fill_countries(ctx: &mut Context) -> Result<()> {
    let api = ctx.state::<CountryApi>()?;
    let codes: Vec<String> =
        ctx.query("select code from countries where name is null").fetch_all().await?;

    for code in codes {
        let name = api.country_name(&code).await?;

        ctx.update("countries").set("name", name).where_eq("code", code).await?;
    }

    Ok(())
}

#[tokio::main]
async fn main() -> std::process::ExitCode {
    wataridori::cli().state(CountryApi).run().await
}
```

Each type can be given once. Any type works that is `Send + Sync`: an HTTP client, a configuration, a cache.

## Slow Calls: `prepare`

An API call inside the migration keeps the transaction open, and with it the locks. Move slow work into `prepare`, which runs **before** the transaction starts:

```rust
#[migration(20261226_170000, "import rates", prepare = download_rates, forward_only)]
async fn import_rates(ctx: &mut Context) -> Result<()> {
    let rates: Vec<(String, f64)> = ctx.prepared()?;

    for (currency, rate) in rates {
        ctx.insert("rates").row(row! { currency: currency, rate: rate }).await?;
    }

    Ok(())
}

async fn download_rates(_ctx: &mut Context) -> Result<Vec<(String, f64)>> {
    // Call the API here.
    Ok(vec![("EUR".into(), 1.0), ("RON".into(), 4.97)])
}
```

If `prepare` fails, the migration never starts.

## Limits

- An async migration has no automatic rollback. Write `down`, or mark it `forward_only`. `down` must be async too.
- `script` cannot write it as SQL, and `migrate --preview` shows only a note.
