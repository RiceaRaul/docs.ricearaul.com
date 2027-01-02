# Safe Changes

Tools that find a risky change before your users do: `lint`, `plan`, requirements, and comparing a database with its migrations.

## Find Risks: `lint`

```bash
migrations lint --dialect postgres
```

```
20261227090000 blocking-index: ix_orders_status: writes wait while it is built; use `.concurrently()`
20261227100000 drop-column: users.fax: its data is lost; drop it only when no running program uses it
```

It needs no database, and exits with 1 when it finds something. Migrations are read in order, so a change of a table that the same migration creates is no risk.

| Code | Found when |
|---|---|
| `drop-table`, `drop-column` | data is lost |
| `rename` | running programs still use the old name |
| `change-type` | existing values may not fit; making a text longer is fine |
| `set-not-null` | the change fails when there are nulls |
| `add-not-null` | a required column has no `.default(..)` and no `.fill(..)` |
| `add-unique` | the change fails when values repeat |
| `blocking-index` | writes wait until the index is built |
| `unindexed-key` | a foreign key has no index |
| `all-rows` | `.all_rows()` changes every row at once |
| `destructive-sql` | raw SQL drops or truncates something |

A migration can accept a risk by its code. `breaking = ".."` already accepts those that lose or rename something.

```rust
#[migration(20261226_120000, "drop fax", forward_only, allow = ["drop-column"])]
fn drop_fax(schema: &mut Schema) {
    schema.alter_table("users", |table| table.drop_column("fax"));
}
```

In a SQL file, write it at the top: `-- wataridori: allow = destructive-sql`.

::: tip An existing project
Old migrations cannot be changed any more. Look only at new ones with `lint --after 20261226120000`.
:::

## Check Before You Change: `require`

`schema.require()` stops the migration with a message that says what is wrong, instead of an error of the database:

```rust
#[migration(20261226_130000, "one account per email")]
fn unique_emails(schema: &mut Schema) {
    schema
        .require()
        .no_nulls("accounts", "email")
        .no_duplicates("accounts", ["email"]);

    schema.create_index("accounts", ["email"]).unique();
}
```

```
migration 20261226130000 "one account per email" failed at step 2 of 3:
requirement not met: accounts must have no repeated email, but found 4
```

| Requirement | Holds when |
|---|---|
| `table_exists(table)` | the table is there |
| `column_exists(table, column)` | the column is there |
| `no_nulls(table, column)` | the column has no null |
| `no_duplicates(table, [columns])` | no two rows have the same values; rows with a null do not count |
| `no_rows(table, condition)` | no row matches, as in `no_rows("orders", col("total").lt(0))` |

`lint` knows them: after `no_duplicates`, the unique index is no longer a risk.

## See What Will Run: `plan`

```bash
migrations plan
```

Lists the pending migrations with their risks, and whether each can be rolled back, and what would keep the run from starting. It reads the history and changes nothing. For the SQL, use `migrate --preview`.

## Find Changes Made by Hand: `drift`

```bash
migrations drift --empty-url postgres://localhost/scratch
```

Applies the migrations of your database to an empty one, then compares the two. It prints what is missing with `-` and what should not be there with `+`, and exits with 1:

```
+ CREATE INDEX by_hand ON public.players USING btree (goals)
```

The empty database keeps the tables, so use one that you can throw away. Both databases must keep them between connections: `sqlite::memory:` is refused, so take a temporary file. All scopes in the history take part, in the order they were applied, whatever the tags. Async migrations run there too, with their API calls.

### Without a Second Database

Save what the tables should look like, and compare with the file later:

```bash
migrations snapshot --save schema.snapshot      # a test database, after `migrate`
migrations drift --snapshot schema.snapshot     # production
```

This does not run any migration, which suits async ones that call an API. Keep the file in Git, and a review shows what a migration does to the tables. It names the applied migrations: a file from another state is refused, so save it again with each new migration. Use the same version of the database for both.

`migrations snapshot` alone prints the lines.

### What Is Compared

Tables, columns, indexes, foreign keys, checks, views, triggers and sequences. Names that the database made up are left out. Not compared:

| Database | Not compared |
|---|---|
| all | descriptions, privileges |
| PostgreSQL | custom types |
| MySQL, MariaDB | expressions of indexes, collations |
| SQLite | deferred foreign keys, autoincrement |
| SQL Server | collations |
| Oracle | expressions of indexes, collations |
| Firebird | collations, functions |

ODBC databases have no snapshot.

## In CI

```bash
migrations lint --dialect postgres --after 20261226120000 --json
```

With `--json` the result is easy to read for another program. See [Test the Rollback](/wataridori/guides/testing#up-down-up) for checking that each migration can be undone.
