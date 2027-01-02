# Custom Provider

A provider is a crate that adds a database. It needs only `wataridori-core`, and nothing in Wataridori has to know about it. The Firebird provider, in [`crates/firebird`](https://github.com/RiceaRaul/wataridori/tree/main/crates/firebird), is a complete example of about 700 lines.

## The Three Traits

| Trait | Job | Must write |
| --- | --- | --- |
| `Dialect` | turns operations into SQL, without I/O | type names, literals, placeholders, identity column, current time, and four queries on the catalog |
| `Connection` | one open session | `execute`, `query`, `begin`, `commit`, `rollback`, `lock`, `unlock`, `as_any` |
| `Provider` | holds the settings | `dialect`, `connect` |

Everything else in `Dialect` has a default in standard SQL. Override what the database does differently.

## Identify the Database

```rust
#[derive(Clone, Copy, Debug)]
pub struct Firebird;

impl From<Firebird> for DatabaseId {
    fn from(_: Firebird) -> Self {
        Self("firebird")
    }
}
```

Migrations can then use `schema.on(Firebird, |schema| ..)`.

## Dialect

- **`supports`** answers for each `Feature`. The default is yes for all of them. A migration that uses a missing
  feature is refused before anything runs, so answer honestly.
- **Small differences** have their own method, such as `rename_column` or `default_value`. The functions in
  `wataridori_core::standard` give the usual SQL, to change only a part of it.
- **An operation the database cannot do** is refused in `render`:

  ```rust
  fn render(&self, operation: &Operation, style: ValueStyle) -> Result<Vec<Step>, RenderError> {
      if let Operation::RenameTable { from, .. } = operation {
          return Err(RenderError(format!("Firebird cannot rename table {from}")));
      }

      standard::operation(self, operation, style)
  }
  ```

- **One statement at a time?** Then override `split_script`.
- **A change that has to read the database first** becomes `Step::Live(operation)`, and `Connection::change` performs
  it. SQLite rebuilds tables this way. `Provider::rehearse` finds the SQL of such a change for `script` and
  `--preview`. Prefer SQL that looks things up by itself, as MySQL and SQL Server do: it needs neither.
- **Descriptions of columns inside the definition?** Override `has_inline_comments` and `inline_comment`.

## Connection

- A statement without bound values may hold several commands, unless `split_script` splits them.
- Return column names in lower case if the database folds them to upper case.
- **`rollback` returns whether everything was undone.** Return `false` when the database has committed on its own.
  The migration is then recorded as failed instead of as never started, which is what makes `repair` possible.
- **The lock** must end with the session, also after a crash. If the database has no such lock, hold a row or a table
  locked in a second session.
- If the driver blocks, run it with `tokio::task::spawn_blocking`.

## Use It

```rust
wataridori::cli().provider("firebird", FirebirdProvider::new).run().await
```

The first argument is the scheme of the URL. From code: `Migrator::new(FirebirdProvider::new(url)?)`.

## Test It

Run it against a real server. `crates/firebird/tests/server` starts one in Docker and covers what usually breaks:
defaults, adding required columns to tables with rows, undoing, failures halfway, long text, binary data and two runs
at once.
