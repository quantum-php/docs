# Database Adapters

Quantum ships two concrete database adapters behind the shared `DbalInterface` contract.

## `IdiormDbal`

`Quantum\Database\Adapters\Idiorm\IdiormDbal` is the relational adapter used for:

- MySQL
- SQLite
- PostgreSQL

### Connection behavior

`connect()` builds an Idiorm configuration array from the selected driver config and stores the active connection in a static `$connection` property.

Driver-specific behavior:

- `sqlite` uses `sqlite:<database>`
- `mysql` and `pgsql` use `host`, `dbname`, optional `port`, and optional `charset`
- MySQL takes `charset` in the connection string as `charset=<charset>`. PostgreSQL has no such option: it gets the charset as its client encoding, `options='--client_encoding=<charset>'`, so the value must be a PostgreSQL encoding name. `utf8`, the starter project's default, works; MySQL's `utf8mb4` does not, and the connection is refused
- MySQL and PostgreSQL also set `username`, `password`, and a `PDO::MYSQL_ATTR_INIT_COMMAND` driver option for `SET NAMES <charset>`, which only MySQL uses

Idiorm's `logging` option follows `is_debug_mode()`. In debug mode Idiorm keeps every query it runs, and that list is what `Database::lastQuery()`, `Database::queryLog()` and the debug toolbar's queries tab read. Outside debug mode it keeps none, so `lastQuery()` returns `null` and `queryLog()` returns `[]`. Since `is_debug_mode()` reads `app.debug` as a boolean, `DEBUG=false` from `.env` turns it off.

The list has no limit, so a long-running command in debug mode holds it in memory until the command ends.

### Query behavior

Idiorm-backed models execute directly against the underlying SQL database. The adapter supports:

- raw `execute()` and `query()`
- query log and last-statement inspection
- transactions
- joins, including patched left/right joins through `IdiormPatch`

### Criteria behavior

Supported operators are:

- `=` `!=` `>` `>=` `<` `<=`
- `IN` `NOT IN`
- `LIKE` `NOT LIKE`
- `NULL` `NOT NULL`
- `#=#`

Special cases:

- `#=#` compares two columns, such as `profiles.country = events.country`; both sides must be column names
- a value made with `db()->expression('...')` is written into the query as raw SQL instead of a bound parameter (see [Compare with an SQL expression](usage.md#compare-with-an-sql-expression))
- an array is accepted as a value only with `IN` and `NOT IN`, and each of its items must be a single value: text, a number, a boolean, `null` or an object with `__toString()`. Any other item, such as a nested array, throws a `DatabaseException`
- grouped OR conditions are built by passing nested criteria arrays to `criterias(...)`; they take every operator above, and the operator and the column of each condition are checked (see [Group conditions with OR](usage.md#group-conditions-with-or))

Where a column name is written into the SQL (`#=#`, expressions and OR groups), it must be `column` or `table.column`, made of letters, digits and `_`, and not starting with a digit. Any other name throws a `DatabaseException`.

Column names are quoted in every criteria, so a reserved word such as `order` works as a column name. On PostgreSQL a quoted name is case-sensitive: write it exactly as it is in the database.

In a query with a join, a column without a table name is handled by its operator, in `criteria()` and in OR groups alike:

| Operator | Column without a table name |
|---|---|
| `=` `!=` `>` `>=` `<` `<=` `LIKE` `NOT LIKE` | gets the name of the model's own table |
| `IN` `NOT IN` `NULL` `NOT NULL` `#=#`, and any operator with an expression | stays as it is, so the database rejects it as ambiguous when both tables have the column |

Writing the table name, as in `users.id`, works with all of them.

### Result behavior

- `get()` returns cloned adapter objects with each row bound to its own ORM model
- `findOne()`, `findOneBy()`, and `first()` mutate the current adapter instance with the resolved row
- `asArray()` removes hidden fields if the model declared them
- `truncate()` runs `DELETE FROM <table>` rather than `TRUNCATE TABLE`

## `SleekDbal`

`Quantum\Database\Adapters\Sleekdb\SleekDbal` is the non-relational adapter for SleekDB stores.

### Connection behavior

`connect()` only stores the provided config. The actual `SleekDB\Store` instance is created lazily per model when `getOrmModel()` is called.

Required config details:

- `database_dir` must be present
- `config.primary_key` is overwritten with the model's `$idColumn`

If `database_dir` is missing, the adapter throws `DatabaseException::incorrectConfig()`.

### Query behavior

SleekDB does not implement the relational static query contract. Instead, it builds stateful query objects and resolves them through `QueryBuilder`.

Supported criteria operators are:

- `=` `!=` `>` `>=` `<` `<=`
- `IN` `NOT IN`
- `LIKE` `NOT LIKE`
- `BETWEEN` `NOT BETWEEN`

String criteria values are sanitized for regex-sensitive characters before they are stored.

### Join behavior

`joinTo()` records relation joins and applies them later when the builder is executed.

Two join modes matter:

- `joinTo($model)` or `joinTo($model, true)` nests the next join under the joined model
- `joinTo($model, false)` keeps the next join at the same parent level

This is how the package supports both nested relation trees and sibling relations.

### Related-criteria caveats

SleekDB has extra logic for criteria on joined models such as `profiles.firstname` or `user_meetings.tickets.type`.

Current behavior:

- related criteria are separated from root criteria and applied on the matching join path
- parent rows without matching joined data are filtered out after fetch
- if a related filter needs a relation root that was not selected, the adapter auto-selects it temporarily and removes it from the final payload afterward
- OR combinations across root and related scopes are not supported yet and raise a runtime exception
- an invalid dotted relation path behaves like an unmatched filter and can produce zero results

### Result behavior

Unlike Idiorm, SleekDB resets its builder state after result operations such as `get()`, `first()`, `findOne()`, `findOneBy()`, and `count()`. That keeps one query chain from leaking into the next one on the same model instance.
