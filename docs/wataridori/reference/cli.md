# Command Line

Your project builds its own program, so the commands run through it:

```bash
cargo run -p migrations -- migrate     # during development
./migrations migrate                   # a built program
```

## Commands

| Command | Does |
|---|---|
| [`migrate`](#migrate) | applies pending migrations |
| [`rollback`](#rollback) | undoes migrations, newest first |
| [`list`](#list) | shows applied and pending migrations |
| [`validate`](#validate) | finds problems |
| [`plan`](#plan) | tells what `migrate` would do, with risks |
| [`lint`](#lint) | finds changes that are risky for a database in use |
| [`snapshot`](#snapshot-and-drift) | prints the tables of the database |
| [`drift`](#snapshot-and-drift) | finds changes made without a migration |
| [`show`](#show) | prints the SQL of one migration and of its rollback |
| [`script`](#script) | prints the SQL without a connection |
| [`baseline`](#baseline) | records migrations without running them |
| [`repair`](#repair) | settles a migration that stopped halfway or was edited |
| [`add`](#add) | creates a migration file |

## Options for Every Command

| Option | Meaning |
|---|---|
| `--url <URL>` | database URL; the default is the variable `DATABASE_URL` |
| `--tag <TAG>` | includes migrations with this tag; may be repeated |
| `--scope <SCOPE>` | uses the migrations and history of this scope |
| `--dialect <NAME>` | for `show`, `script` and `lint`, instead of a URL: `postgres`, `mysql`, `sqlite`, `sqlserver`, `oracle` |
| `--json` | prints the result as JSON; not for `script`, `baseline`, `repair` and `add` |
| `--help` | explains a command |

## migrate

| Option | Meaning |
|---|---|
| `--to <VERSION>` | stops after this version |
| `--preview` | prints the SQL instead of running it |
| `--strict` | stops before any change when [`validate`](#validate) would report a problem |
| `--profile <NAME>` | also runs this profile; may be repeated |
| `--allow-breaking` | allows migrations marked as breaking |

```bash
migrations migrate
migrations migrate --to 20261226120000
migrations migrate --tag eu --profile development
```

## rollback

Undoes one migration, unless you say otherwise. Use only one of these:

| Option | Meaning |
|---|---|
| `--steps <N>` | undoes this many |
| `--to <VERSION>` | undoes everything after this version, which itself stays |
| `--all` | undoes everything |

It undoes all of them or refuses before it starts: see [When It Is Refused](/wataridori/guides/rollback#when-it-is-refused).

Add `--preview` to see first what would happen, without changing anything:

```sql
-- 20261226120000 add roles
-- applied 2026-12-26T12:00:03.120Z
-- NOT MET, found 2: must delete exactly 1 row(s) from roles
delete from "roles"
where "name" = 'admin';

-- 1 migration(s) to roll back
```

The SQL has the names from when the migration was applied. The rows are counted now, so steps before may still change them. It exits with 1 when the rollback would be refused or a check does not hold.

## list

Shows the version, the description and the state of each migration:

| State | Meaning |
|---|---|
| `pending` | not applied yet |
| `applied <time>` | done |
| `applied, but missing from this program` | this build does not contain it |
| `FAILED, needs repair` | stopped halfway |
| `RUNNING, needs repair unless a run is active` | running now, or its program crashed |

## validate

Changes nothing. Exits with 1 when it finds a migration that

- changed after it was applied
- is applied but missing from this program
- is pending although later ones are applied
- stopped halfway
- cannot be rolled back and is not marked `forward_only`
- is a `.sql` file that is not part of the build

## plan

Lists the pending migrations with their risks, and whether each can be rolled back. Changes nothing.

It also tells what would keep `migrate` from starting, such as a missing dependency or a migration that stopped halfway, and then exits with 1. A breaking migration counts too, unless you add `--allow-breaking`.

## lint

| Option | Meaning |
|---|---|
| `--after <VERSION>` | reports only later migrations |

Needs no database. Exits with 1 when it finds a risk. [Safe Changes](/wataridori/guides/safe-changes) lists the codes.

## snapshot and drift {#snapshot-and-drift}

`snapshot` prints tables, indexes and constraints, one per line. `drift` compares the database with what its migrations make of an empty one, and exits with 1 when they differ.

| Option | Meaning |
|---|---|
| `snapshot --save <FILE>` | writes a file for `drift --snapshot` |
| `drift --snapshot <FILE>` | compares with that file |
| `drift --empty-url <URL>` | an empty database to throw away; the default is the variable `EMPTY_DATABASE_URL` |

## show

```bash
migrations show                   # the last migration
migrations show 20261226120000    # this one
```

Prints what a migration will run, in both directions. Use it while you write one, before you commit:

```sql
-- 20261226120000 index orders by date

-- up
create index "ix_orders_created_at" on "orders" ("created_at" desc);

-- down
drop index "ix_orders_created_at";
```

It needs no database: `--dialect postgres` says which SQL to write. When a rollback is not possible, it says why. Of an async migration it can only show a note, because that is code and not SQL.

## script

Prints all migrations as SQL, including the history table. It does not connect. `--dialect` or the URL says which database to write for.

| Option | Meaning |
|---|---|
| `--after <VERSION>` | starts behind this version |
| `--down` | prints the rollback to `--after` instead |
| `--review` | writes checks as comments, for reading only |

```bash
migrations script > all.sql
migrations script --after 20261226120000 > release.sql
migrations script --after 20261226120000 --down > undo.sql
```

Profiles and maintenance are left out. Async migrations are not SQL, so the command fails when one is part of the script.

### Checks in Scripts

Some migrations look at the database first: `require`, `if_not_exists`, and undoing an insert, which must delete exactly the inserted rows. In a script for PostgreSQL and SQL Server, these checks are part of the SQL and stop it.

On other databases, or with `transaction = false`, a script could not stop in time, so the command fails. Run `migrate` or `rollback` instead. To only read the SQL, add `--review`: it writes the checks as comments.

::: danger Do not run a review script
Nothing enforces its comments. It can delete rows that `rollback` would refuse to delete.
:::

Let `psql` stop at the first error, or it goes on with the next migration: `psql -v ON_ERROR_STOP=1 -f release.sql`.

::: info SQLite
SQLite cannot change a column, so the script rebuilds the table. For that it has to know the table, which it learns from your earlier migrations. If one of those is async, use `migrate --preview` instead: it reads the tables from the database.
:::

## baseline

```bash
migrations baseline 20261226120000
```

Records every migration up to and including this version as applied. For a database that already has these changes.

## repair

```bash
migrations repair 20261226120000 --applied
migrations repair 20261226120000 --forget
migrations repair 20261226120000 --accept-checksum
```

| Option | For a migration that | Effect |
|---|---|---|
| `--applied` | stopped halfway | keeps it as done |
| `--forget` | stopped halfway | removes the record, so that it runs again |
| `--restart` | stopped halfway | the same, and [batches with a checkpoint](/wataridori/guides/async-migrations#continue-after-an-interruption) start over |
| `--accept-checksum` | was edited after it was applied | records the new checksum |

None of them changes your tables.

## add

```bash
migrations add "create users"
migrations add "add index" --sql --folder sql
```

| Option | Meaning |
|---|---|
| `--folder <PATH>` | where to create the file; the default is `src/migrations` |
| `--sql` | creates an empty `.sql` file for `embed_migrations!` |

Needs no database.

## Exit Codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | a migration failed, or `validate` found a problem |
| 2 | wrong usage, such as a missing URL |
| 3 | another run holds the lock |

Results go to standard output, progress and errors to standard error. An error never repeats the URL, because it may hold a password.
