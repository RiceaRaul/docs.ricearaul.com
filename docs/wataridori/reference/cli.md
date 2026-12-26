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
| `--help` | explains a command |

## migrate

| Option | Meaning |
|---|---|
| `--to <VERSION>` | stops after this version |
| `--preview` | prints the SQL instead of running it |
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

## script

Prints all migrations as SQL, including the history table. It needs the URL to know which database to write for, but does not connect.

| Option | Meaning |
|---|---|
| `--after <VERSION>` | starts behind this version |
| `--down` | prints the rollback to `--after` instead |

```bash
migrations script > all.sql
migrations script --after 20261226120000 > release.sql
migrations script --after 20261226120000 --down > undo.sql
```

Profiles and maintenance are left out. Async migrations are not SQL, so the command fails when one is part of the script.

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
