# nim-sqlite

[![CI](https://github.com/titanomachy/nim-sqlite/actions/workflows/main.yml/badge.svg)](https://github.com/titanomachy/nim-sqlite/actions/workflows/main.yml)
[![Code coverage](https://titanomachy.github.io/nim-sqlite/coverage.svg)](https://github.com/titanomachy/nim-sqlite/actions)

`nim-sqlite` is a type-safe SQLite library for Nim. Write SQL, pass Nim values
as parameters, and unpack query results into typed tuples.

SQLite compiles into your program through
[nim-sqlite3-abi](https://github.com/arnetheduck/nim-sqlite3-abi).
Your users don't need to install SQLite separately.

> The API may change before 1.0. Check the [changelog](CHANGELOG.md) before upgrading.

## Table of contents

<details open>
<summary><strong>Getting started</strong> <a href="#getting-started" aria-label="Jump to Getting started" title="Jump to section">↓</a></summary>

├── [Installation](#installation)<br>
└── [Quick start](#quick-start)

</details>

<details open>
<summary><strong>Queries and data types</strong> <a href="#queries-and-data-types" aria-label="Jump to Queries and data types" title="Jump to section">↓</a></summary>

├── [Binding values](#binding-values)<br>
├── [Reading rows](#reading-rows)<br>
└── [Values and custom types](#values-and-custom-types)

</details>

<details open>
<summary><strong>Transactions and statements</strong> <a href="#transactions-and-statements" aria-label="Jump to Transactions and statements" title="Jump to section">↓</a></summary>

├── [Transactions and bulk operations](#transactions-and-bulk-operations)<br>
└── [Prepared statements](#prepared-statements)

</details>

<details open>
<summary><strong>Database management</strong> <a href="#database-management" aria-label="Jump to Database management" title="Jump to section">↓</a></summary>

├── [Opening a connection](#opening-a-connection)<br>
├── [Handling errors](#handling-errors)<br>
└── [Deadlines and backups](#deadlines-and-backups)

</details>

<details open>
<summary><strong>Reference</strong> <a href="#reference" aria-label="Jump to Reference" title="Jump to section">↓</a></summary>

├── [Documentation](https://titanomachy.github.io/nim-sqlite/)<br>
├── [Examples](examples)<br>
└── [Safety and hardening](SAFETY.md)

</details>

<details open>
<summary><strong>Project</strong> <a href="#project" aria-label="Jump to Project" title="Jump to section">↓</a></summary>

├── [Development](#development)<br>
├── [Changelog](CHANGELOG.md)<br>
└── [MIT License](LICENSE)

</details>

## Getting started

### Installation

You'll need Nim 2.2.10 or newer and a C compiler supported by Nim.
Install the package with Nimble.

```sh
nimble install nim_sqlite
```

### Quick start

Save this as `people.nim` and run `nim r people.nim`. It creates an in-memory
database, inserts two people, and reads them back in ID order.

```nim
import std/options
import nim_sqlite

withDatabase(":memory:"):
  db.exec("""
    CREATE TABLE person (
      id   INTEGER PRIMARY KEY,
      name TEXT NOT NULL,
      age  INTEGER
    )
  """)

  db.exec("INSERT INTO person(name, age) VALUES(?, ?)", "Ada", 36)
  db.exec("INSERT INTO person(name, age) VALUES(?, ?)", "Grace", nil)

  for row in db.iterate("SELECT name, age FROM person ORDER BY id"):
    let (name, age) = row.unpack((string, Option[int]))
    echo name, ": ", age
```

```text
Ada: some(36)
Grace: none(int)
```

`withDatabase` opens a connection named `db` and closes it when the block
ends, even if an exception occurs. Passing `nil` stores Grace's age as SQL
`NULL`. Reading it as `Option[int]` gives you `none(int)`.

You can try the following query examples inside the same `withDatabase`
block, after the loop.

## Queries and data types

### Binding values

Use `db.exec` for a single statement when you don't need rows back. Pass
values separately from the SQL, in the same order as the `?` placeholders.

```nim
db.exec("UPDATE person SET age = ? WHERE name = ?", 37, "Ada")
```

For [named parameters](examples/named_parameters.nim), pass a named tuple.
Field order doesn't matter.

```nim
db.exec("UPDATE person SET age = :age WHERE name = :name",
        (name: "Ada", age: 37))
```

### Reading rows

| What you need | Call | Result |
| --- | --- | --- |
| One row at a time | `db.iterate` | Yields a `ResultRow` on each iteration |
| All rows in memory | `db.all` | `seq[ResultRow]` |
| The first row | `db.one` | `Option[ResultRow]` |
| The first column of the first row | `db.value` | `Option[DbValue]` |

Use `row.unpack` to read all columns in the order you selected them. To
read a single column, use its name or zero-based index and convert the
`DbValue` with `fromDb`.

```nim
let person = db.one("SELECT name, age FROM person WHERE id = ?", 2)
if person.isSome:
  let row = person.get()
  echo row["name"].fromDb(string)
  echo row[1].fromDb(Option[int])
```

Here, `person.isSome` is true because Grace exists, even though her age is
`none(int)`. If you query an unknown ID, `person.isNone` is true.

This `COUNT(*)` query returns exactly one row even if the table is empty,
so you can call `get()` directly.

```nim
let count = db.value("SELECT COUNT(*) FROM person").get().fromDb(int64)
echo count
```

For writes with `RETURNING`, a row can arrive before the write commits.
`one`, `value`, and an early exit from `iterate` can still raise `SqliteError`
when the statement resets.

### Values and custom types

| Nim value | SQLite storage class |
| --- | --- |
| Ordinal types such as `int`, `bool`, and enums | `INTEGER` |
| Floating-point types | `REAL` |
| `string` | `TEXT` |
| `seq[byte]` | `BLOB` |
| `some(value)` | Same as `value` |
| `none(T)` or `nil` | `NULL` |

Use `Option[T]` for nullable columns. The [BLOBs and NULLs example](examples/blobs_and_nulls.nim)
shows how to read binary data and optional text. Built-in conversions check
the SQLite storage class and integer range, raising `SqliteError` on a mismatch.

To bind and unpack your own types, define `toDb` and `fromDb` overloads.
The [custom types example](examples/custom_types.nim) stores a Nim `Time`
as a Unix timestamp.

## Transactions and statements

### Transactions and bulk operations

Use `db.transaction` when several changes must succeed together. The block
commits on success and rolls back if an exception escapes.

```nim
db.transaction:
  db.exec("ALTER TABLE person ADD COLUMN email TEXT")
  db.exec("UPDATE person SET email = ? WHERE id = ?", "ada@example.com", 1)
```

When only the values change, use `execMany` to run the same statement for
each set of parameters in one transaction.

```nim
let people = [
  (name: "Alan", age: 41),
  (name: "Barbara", age: 29)
]
db.execMany("INSERT INTO person(name, age) VALUES(:name, :age)", people)
```

For migrations with several SQL statements, use `execScript`. It manages
its own transaction and rejects transaction-control statements such as
`BEGIN` and `COMMIT`.

Nested `transaction` blocks, `execMany`, and `execScript` use savepoints
inside a transaction. If you catch an inner exception in the outer block,
only the inner changes roll back. If you started the outer transaction
with SQL, you must also commit or roll it back yourself.

The default mode is `TransactionMode.deferred`. To acquire the write lock
earlier, use `db.transaction(TransactionMode.immediate)` or
`db.transaction(TransactionMode.exclusive)` for the outermost block.
See the [transfer example](examples/transactions.nim) for a nested transaction.

### Prepared statements

The connection caches up to 100 statements by default. For explicit reuse,
`withStatement` prepares a statement once and finalizes it when the block ends.

```nim
withStatement(db, "SELECT name FROM person WHERE id = ?"):
  for id in [1, 2]:
    let name = statement.value(id)
    if name.isSome:
      echo name.get().fromDb(string)
```

Prepared statements support `exec`, `execMany`, `iterate`, `all`, `one`, and
`value`. Pass just the parameters on each call. If you create a statement
with `db.stmt` yourself, call `finalize()` in a `finally` block as shown in
[prepared statements](examples/prepared_statements.nim).

## Database management

### Opening a connection

To keep data between runs, use a file path in place of `":memory:"`.
By default, `withDatabase("app.sqlite")` opens the file or creates it.
To avoid creating an empty database if you mistype a path, require an
existing file.

```nim
var config = defaultOpenOptions
config.mode = OpenMode.readWriteExisting
config.busyTimeoutMs = 5_000

withDatabase("app.sqlite", config):
  echo db.value("SELECT sqlite_version()").get().fromDb(string)
```

Start with `defaultOpenOptions` and change only the settings you need.

| Setting | When to use it |
| --- | --- |
| `mode` | Choose `OpenMode.readOnly`, `OpenMode.readWriteExisting`, or the default `OpenMode.readWriteCreate`. |
| `busyTimeoutMs` | Let SQLite retry when a lock is busy. The default is zero. |
| `cacheSize` | Limit the number of cached statements or set it to zero to disable caching. |
| `uriFilename` | Enable SQLite URI handling when passing a `file:` URI. |
| `noFollow` | Reject database paths containing symbolic links. |
| `securityProfile` | Use `SecurityProfile.hardened` to enable defensive mode and disable trusted schema. |

If you manage the connection lifetime with `openDatabase`, call `db.close()`
in a `finally` block. Use each connection and its statements on the thread
that opened it.

To check file integrity, call `db.quickCheck()`. It returns an empty sequence
on success or a list of diagnostics. The hardened profile can reject schemas
that rely on application functions or virtual tables. Neither measure makes
SQLite a sandbox.

Enable `allowExtensions` only for trusted native extensions. `loadExtension`
enables loading for one call and disables it afterward.
See [Safety and hardening](SAFETY.md) for details.

### Handling errors

Catch `SqliteError` for SQLite failures, invalid input, and conversion errors.
Use `primaryCode` for the general category or `extendedCode` for a specific
failure. To handle a duplicate ID in the quick start, add the import below
at the top of the file and put the `try` block inside `withDatabase`.

```nim
from nim_sqlite/sqlite3_abi as sqlite import nil

try:
  db.exec("INSERT INTO person(id, name) VALUES(?, ?)", 1, "Lin")
except SqliteError as error:
  if error.extendedCode == int32(sqlite.SQLITE_CONSTRAINT_PRIMARYKEY):
    echo "That ID is already in use."
  else:
    raise
```

`error.operation` identifies the failed operation. For library validation
errors, both codes are zero and `sqliteMessage` is empty. The library omits
SQL text and bound values from exceptions, but SQLite's own diagnostics can
still name schema objects or SQL tokens.

Using a closed connection or a finalized statement raises `SqliteUsageError`.

### Deadlines and backups

Use `withDeadline` to set a time limit in milliseconds. SQLite checks progress at
intervals, so cancellation can take effect after the requested time.
Nested blocks use the earliest deadline.

```nim
withDeadline(db, 1_000):
  echo db.value("SELECT COUNT(*) FROM person").get().fromDb(int64)
```

To cancel work from another thread, call `interrupt(db)` and coordinate
with `close` so the connection stays open during the call. An interruption
raises `SqliteError` with primary code `SQLITE_INTERRUPT`. An interrupted
write may roll back the entire transaction.

Use `backupDatabase(destination, source)` to copy the main database between
two open connections, on disk or in memory. **The destination comes first.**
For a full copy, see the [backup example](examples/backup_and_deadline.nim).
For an incremental copy, use `withBackup` and choose the pages per step.

```nim
withBackup(destination, source):
  var status = backup.step(8)
  while status == BackupStep.more:
    status = backup.step(8)
  if status in {BackupStep.busy, BackupStep.locked}:
    echo "Backup incomplete. Retry after the lock clears."
```

The destination is unavailable for other operations until the block ends.
Use `backup.remainingPages` and `backup.totalPages` to track progress.

## Reference

Look up signatures in the [API documentation](https://titanomachy.github.io/nim-sqlite/),
browse the [examples](examples), or read about [safety and hardening](SAFETY.md).

## Project

### Development

From the repository root, run an individual example with
`nim r --path:src examples/basic.nim` or use the Nimble tasks below.

| Command | What it does |
| --- | --- |
| `nimble test -Y` | Run the test suite |
| `nimble examples -Y` | Compile and run all examples |
| `nimble docs` | Generate the API reference and check its Nim snippets |
| `nimble coverage` | Generate a coverage report with `lcov` and `genhtml` |

### License

`nim-sqlite` is released under the [MIT License](LICENSE).
