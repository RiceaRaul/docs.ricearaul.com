# Rollback

```bash
cargo run -- rollback              # the newest migration
cargo run -- rollback --steps 3    # the newest three
cargo run -- rollback --to 20261226120000   # everything after this version
cargo run -- rollback --all        # everything
```

Migrations are undone in the reverse of the order in which they were really applied.

## When It Is Refused

Before it changes anything, a rollback looks at all migrations it would undo. It refuses when one of them

- **was edited after it was applied.** It would undo something else than what was done. Restore the applied source. If both versions do the same, run [`repair --accept-checksum`](/wataridori/reference/cli#repair).
- **has other tags than those you gave with `--tag`.** A rollback follows the history and skips nothing, because later migrations may depend on earlier ones. Leave out `--tag`, or give the tags of the migration.
- **is still needed by an applied migration**, through `depends_on`. Roll that one back first, or both together: the one that needs the other goes first.
- **needs another one that needs it too**. This comes from dependencies that were turned around after the migrations were applied: the history keeps the earlier ones. Run `repair <version> --accept-checksum` for the migration that no longer has the dependency.
- **may be needed by another scope**: this program does not contain an applied migration, and the history does not say what it depends on. That happens for those applied before version 0.5.1 or with a script. Run `migrate` once with the program that has them.
- cannot be undone, or is not part of this program.

See it beforehand with [`rollback --preview`](/wataridori/reference/cli#rollback).

## What Is Undone Automatically

| Change | Automatic? | Undone by |
|---|---|---|
| `create_table` | ✅ | dropping it |
| adding a column | ✅ | dropping it |
| `create_index`, foreign key, named check | ✅ | dropping it |
| `rename_table`, `rename_column` | ✅ | renaming it back |
| `create_schema`, `create_sequence` | ✅ | dropping it |
| `insert` | ✅ | deleting exactly these rows, see [below](#inserted-rows) |
| `execute(..).down(..)` | ✅ | running the `down` SQL |
| `insert` with `now()` or `raw(..)` | ❌ | the value is not known afterwards, unless there is a `rollback_key` |
| `create_table(..).if_not_exists()` | ❌ | the table may be older than the migration |
| `drop_table`, `drop_column`, `drop_index`, `drop_constraint` | ❌ | the old definition is not known |
| `alter_column` | ❌ | the old form is not known |
| `update`, `delete` | ❌ | the old rows are not known |
| `execute` without `.down(..)` | ❌ | unknown SQL |
| adding a comment to an existing table | ❌ | the old text is not known |
| any async migration | ❌ | code cannot be reversed |

One ❌ is enough: the whole migration then needs its own `down`.

## Inserted Rows

The rollback looks for rows with exactly the inserted values, and counts them before it deletes. It stops with an error, and deletes nothing, when

- other rows have the same values, or
- the inserted rows were changed or deleted since.

If the rows have a key, name it. Then only the key counts, and later changes of the other columns do not matter:

```rust
#[migration(20261227_083000, "seed roles")]
fn seed_roles(schema: &mut Schema) {
    schema
        .insert("roles")
        .rows([row! { id: 100, name: "admin" }, row! { id: 101, name: "editor" }])
        .rollback_key(["id"]);
}
```

You can add `rollback_key` to a migration that is already applied: it does not change the checksum. It also allows `now()` and `raw(..)` in the other columns.

When the same migration creates the table, its rows simply go away with it.

## Write It Yourself

```rust
#[migration(20261227_090000, "drop nickname", down = restore_nickname)]
fn drop_nickname(schema: &mut Schema) {
    schema.alter_table("users", |table| table.drop_column("nickname"));
}

fn restore_nickname(schema: &mut Schema) {
    schema.alter_table("users", |table| {
        table.string("nickname", 80);
    });
}
```

`down` has the same kind of signature as the migration: declarative for declarative, async for async. It replaces the automatic rollback completely.

::: warning Structure comes back, data does not
`restore_nickname` creates an empty column. For data you may need again, copy it elsewhere first, or rely on a backup.
:::

## Refuse It

Mark a migration that must never be undone:

```rust
#[migration(20261227_100000, "anonymize deleted users", forward_only)]
fn anonymize(schema: &mut Schema) {
    schema.update("users").set("email", None::<String>).where_(col("deleted_at").is_not_null());
}
```

A rollback that reaches it stops with an error, before it changes anything.

## Find Gaps Early

`validate` lists every migration that can neither be undone nor is marked `forward_only`:

```
20261227090000 cannot be rolled back: dropping users.nickname cannot be undone; write a down with `down = function`
```

Run it in CI, and you learn this in review instead of during an incident.

## Rollback in Production

Going forward is usually safer: a new migration that repairs the problem is tested and recorded like any other. Rollback is most useful during development and right after a failed deploy.
