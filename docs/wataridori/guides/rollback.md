# Rollback

```bash
cargo run -- rollback              # the newest migration
cargo run -- rollback --steps 3    # the newest three
cargo run -- rollback --to 20261226120000   # everything after this version
cargo run -- rollback --all        # everything
```

Migrations are undone in the reverse of the order in which they were really applied.

## What Is Undone Automatically

| Change | Automatic? | Undone by |
|---|---|---|
| `create_table` | ✅ | dropping it |
| adding a column | ✅ | dropping it |
| `create_index`, foreign key, named check | ✅ | dropping it |
| `rename_table`, `rename_column` | ✅ | renaming it back |
| `create_schema`, `create_sequence` | ✅ | dropping it |
| `insert` | ✅ | deleting rows with exactly these values |
| `execute(..).down(..)` | ✅ | running the `down` SQL |
| `insert` with `now()` or `raw(..)` | ❌ | the value is not known afterwards |
| `create_table(..).if_not_exists()` | ❌ | the table may be older than the migration |
| `drop_table`, `drop_column`, `drop_index`, `drop_constraint` | ❌ | the old definition is not known |
| `alter_column` | ❌ | the old form is not known |
| `update`, `delete` | ❌ | the old rows are not known |
| `execute` without `.down(..)` | ❌ | unknown SQL |
| adding a comment to an existing table | ❌ | the old text is not known |
| any async migration | ❌ | code cannot be reversed |

One ❌ is enough: the whole migration then needs its own `down`.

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
