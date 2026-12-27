# Best Practices

Short rules first, reasons below.

| Do | Avoid |
|---|---|
| Add a new migration to fix an old one | Editing a migration that has already run |
| One purpose per migration | One migration that creates half the application |
| Write `down`, or say `forward_only` | Finding out during an incident |
| Read the SQL with `show` before you commit | Learning in review what a migration does |
| Preview the SQL before production | Trusting that it worked on your machine |
| Expand, migrate, contract | Renaming a column the running application still reads |
| Set a lock timeout in production | Blocking every request behind one `alter table` |
| Call APIs in `prepare` | Keeping a transaction open during a network call |
| Test on the database you deploy to | Testing only on SQLite |

## Writing

### Never edit an applied migration

Other databases have already run the old text and will not run it again, so they drift apart. Wataridori records a checksum of each migration: `migrate` warns and `validate` fails when one has changed.

Before a migration leaves your machine, editing is fine: `rollback`, edit, `migrate`.

::: info What counts as a change
The checksum covers what a migration **does**: its tables, columns, rows and SQL, also when they come from a function it calls. Formatting, comments, variable names and names given by a [naming rule](/wataridori/guides/running-from-code#naming) do not count.

An async migration cannot be judged without running it, so there the source of the `#[migration]` function counts, and changes in functions it calls are not noticed.

When an edit is harmless for databases that already ran it, [`repair --accept-checksum`](/wataridori/reference/cli#repair) records it.
:::

### Keep each migration small

"Create orders" and "add phone to users" are two migrations. Small ones are easier to review, to undo and to repair. On databases without transactional table changes, a small migration also leaves less behind when it fails.

### Separate structure from data

Put `create_table` in one migration and a large `update` in the next. The first is quick and locks briefly; the second may take minutes.

Small fixed data that belongs to the table, such as a list of roles, can stay with it.

### Do not use application code

A migration must do the same thing in two years. If it calls `User::default_role()`, it changes whenever your application does. Write the value into the migration.

The same goes for structs: define the `#[derive(Row)]` struct inside the migration file, not in your domain model.

### Name what you may drop later

Use `named_check` instead of `check`, and `.name(..)` for an index on an expression. Indexes and keys on plain columns get [predictable names](/wataridori/guides/indexes-and-keys#default-names) by themselves.

### Use one version format

Let `add` create the files. It writes 14 digits, and versions are compared as numbers, so a 12-digit version always runs before all of them.

### Merge carefully

Two branches can each add a migration, and the older version may be merged last. It still runs, but after newer ones. `validate` reports it as pending "although later migrations are applied". If the two do not touch the same tables, that is harmless. Otherwise, give the unmerged one a new version.

## Changing a Live Database

### Expand, migrate, contract

While you deploy, the old and the new version of your application run side by side. Every migration must work with **both**. Renaming a column breaks the old one at once, so do it in steps:

| Step | Migration | Application |
|---|---|---|
| 1. Expand | add `full_name`, accept null | still uses `name` |
| 2. | | writes both, reads `name` |
| 3. Migrate | copy `name` into `full_name` | |
| 4. | | reads and writes `full_name` |
| 5. Contract | drop `name` | |

The first and last migration look like this:

```rust
#[migration(20261226_120000, "add full name")]
fn add_full_name(schema: &mut Schema) {
    schema.alter_table("users", |table| {
        table.string("full_name", 200);
    });
}

#[migration(20270115_090000, "drop old name", breaking = "needs application 2.4", forward_only)]
fn drop_old_name(schema: &mut Schema) {
    schema.alter_table("users", |table| table.drop_column("name"));
}
```

`breaking` makes the last step deliberate: `migrate` refuses it until someone passes `--allow-breaking`.

If your application can be offline for a minute, a plain rename is fine.

### Do not wait forever for a lock

An `alter table` waits for running queries, and every new query then waits behind it. One slow report can stop the whole site. A timeout makes the migration give up instead, so you can try again:

```rust
use std::time::Duration;

#[tokio::main]
async fn main() -> std::process::ExitCode {
    wataridori::cli()
        .configure(|migrator| migrator.lock_timeout(Duration::from_secs(5)))
        .run()
        .await
}
```

### Create large indexes without blocking writes

On PostgreSQL, a normal `create index` blocks writes until it is done. Use [`.concurrently()`](/wataridori/guides/indexes-and-keys#without-blocking-writes) for large tables that are in use.

### Update large tables in batches

One `update` over millions of rows holds its locks until the end. See the [batch recipe](/wataridori/cookbook#update-a-large-table-in-batches).

## Deploying

A sequence that works for most projects:

1. **Back up** the database, or check that the automatic backup is recent.
2. `validate`: finds edited, missing and unfinished migrations.
3. `migrate --preview`: read the SQL that will run. Then `migrate --strict`: it refuses to run when something in the history does not fit.
4. `migrate`: check the exit code, and stop the deploy if it is not 0.
5. Start the new version of the application.

Also:

- **Run migrations once per deploy**, as their own step or job. The lock makes several runs safe, but one is easier to follow.
- **Use two database users.** The migration user may change tables, the application user may not.
- **Pass the URL through `DATABASE_URL`.** On the command line, `--url` shows the password in the process list.
- **Rehearse on a copy of production.** An empty database does not show how long an update takes, or that one row breaks the new rule.

### Databases changed by a DBA

If you may not run programs against production, generate a script:

```bash
migrations script --after 20261226120000 > release.sql
```

It also updates the history table, so a later `migrate` knows what was done. Async migrations [cannot be written as a script](/wataridori/reference/cli#script), and neither can some [checks](/wataridori/reference/cli#checks-in-scripts).

## Continuous Integration

```yaml
name: Migrations
on: [pull_request]

jobs:
  migrations:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_PASSWORD: postgres
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-retries 10
    env:
      DATABASE_URL: postgres://postgres:postgres@localhost:5432/postgres
    steps:
      - uses: actions/checkout@v4
      - run: cargo run -p migrations -- lint
      - run: cargo run -p migrations -- migrate
      - run: cargo run -p migrations -- validate
      - run: cargo run -p migrations -- rollback --all
      - run: cargo run -p migrations -- migrate
```

An existing project starts with `lint --after <VERSION>`. Leave out `rollback --all` if you have `forward_only` migrations. While the Wataridori repository is private, the job also needs access to it.

## Security

- **Bind values** with `.bind(..)` or pass them to `set` and `where_eq`. Never put outside data into `raw(..)` or into SQL text.
- **No secrets in migrations.** They stay in version control, and values can appear in error messages.
- **No real customer data in profiles.** Use made-up names and addresses.

## Review Checklist

- [ ] Does the running version of the application still work after this migration?
- [ ] Is there a `down`, or a reason for `forward_only`?
- [ ] Does each new required column have a `fill` or a `default`?
- [ ] Do new foreign keys have an index?
- [ ] How many rows does it touch in production, and for how long?
- [ ] Has it run on the same kind of database as production?
