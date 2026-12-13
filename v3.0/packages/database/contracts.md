# Database Contracts

The Database package exposes two main interfaces.

## `DbalInterface`

`Quantum\Database\Contracts\DbalInterface` defines the common model-facing API for both relational and SleekDB adapters.

### Connection methods

- `connect(array $config)`
- `getConnection(): ?array`
- `disconnect()`

These are static, because adapter connections are stored at adapter-class level.

### Query-building methods

- `select(...$columns)`
- `criteria(string $column, string $operator, $value = null)`
- `criterias(...$criterias)`
- `having(string $column, string $operator, ?string $value = null)`
- `groupBy(string $column)`
- `orderBy(string $column, string $direction)`
- `offset(int $offset)`
- `limit(int $limit)`
- `isNull(string $column)`
- `isNotNull(string $column)`

All of these return the same adapter instance for fluent chaining.

`offset()` is only useful when you also apply `limit()`. The interface documents it as a paged-result modifier rather than a standalone skip operation.

### Result methods

- `get(): array`
- `count(): int`
- `asArray(): array`
- `findOne(int $id)`
- `findOneBy(string $column, $value)`
- `first()`

`get()` returns a list of adapter/model objects, not plain arrays.

Lookup miss behavior matters when you reuse the same model instance:

- Idiorm leaves the current instance unchanged when `findOne()`, `findOneBy()`, or `first()` do not find a row.
- SleekDB resets the instance data to an empty payload on a miss.

If you are doing probe-style lookups, prefer a fresh model instance or explicitly inspect the result before reusing the object.

### Mutation methods

- `create()`
- `prop(string $key, $value = null)`
- `save(): bool`
- `delete(): bool`
- `truncate(): bool`
- `deleteMany(): bool`

`prop()` doubles as getter and setter.

### Relation method

- `joinTo(DbModel $model, bool $switch = true)`

`joinTo()` relies on the current model's relation metadata. If the relation type or keys are missing, model-level exceptions are thrown when the join is validated.

## `RelationalInterface`

`Quantum\Database\Contracts\RelationalInterface` is only for relational adapters.

### Static raw-query methods

- `execute(string $query, array $parameters = []): bool`
- `query(string $query, array $parameters = []): array`
- `lastQuery(): ?string`
- `lastStatement(): object`
- `queryLog(): array`

These methods power `Database::execute()`, `Database::query()`, and the schema builder.

### SQL join methods

- `join(string $table, array $constraint, ?string $tableAlias = null)`
- `innerJoin(string $table, array $constraint, ?string $tableAlias = null)`
- `leftJoin(string $table, array $constraint, ?string $tableAlias = null)`
- `rightJoin(string $table, array $constraint, ?string $tableAlias = null)`

## `SchemaDialectInterface`

`Quantum\Database\Contracts\SchemaDialectInterface` writes the SQL of a `Table` for one database. The framework's dialects are `MysqlDialect`, `SqliteDialect` and `PgsqlDialect` in `Quantum\Database\Schemas\Dialects`; see [Databases](schema-builder.md#databases).

- `createTable(Table $table): array`
- `alterTable(Table $table): array`
- `renameTable(Table $table): string`
- `dropTable(Table $table): string`
- `tableExistsSql(): string`
- `indexExistsSql(): ?string`
- `columnIndexesSql(): ?string`
- `columnChecksSql(): ?string`
- `supportsSchemaTransactions(): bool`

`createTable()` and `alterTable()` return the statements in the order they run, an empty array when there is nothing to do. `Table::save()` runs each statement on its own, because a prepared query runs only the first of several statements.

- `tableExistsSql()` is the query that finds a table, not a view, by its exact name, given as its only parameter.
- `indexExistsSql()` is the query that finds an index of a table, given the table and the index name as parameters. It is `null` when the statement that drops an index names its table, as on MySQL, so the database checks that itself.
- `columnIndexesSql()` is the query that finds the names (`name`) of the indexes that use a column, given the table and the column as parameters. `Table` drops them before the column. It is `null` when the database handles them itself, as PostgreSQL does. MySQL has a query too: it would keep an index over several columns on the remaining ones, so `Table` drops the whole index, as on SQLite. MySQL's query leaves out the primary key.
- `columnChecksSql()` is the query that finds the names (`name`) of the `enum_` checks the schema builder wrote on a column, given the table and the column as parameters. `Table` drops them when the column is modified, and `Table::getDroppedChecks()` returns their names after saving. Checks written by hand are not found. It is `null` when no such check outlives a change of the column: on MySQL, which has an `ENUM` type, and on SQLite, which cannot modify a column.
- `supportsSchemaTransactions()` tells whether schema changes can run in a transaction: `true` on SQLite and PostgreSQL, `false` on MySQL.

## Error surface

The package mostly raises `DatabaseException` for adapter/config/operator failures:

- unsupported adapter key
- unsupported query operator
- on the SQL adapter, a column name that is not `column` or `table.column`, where the name is written into the SQL
- on the SQL adapter, an array value with an operator other than `IN` or `NOT IN`
- an SQL expression as a criteria value on SleekDB
- missing or incorrect database config
- a `driver` without a schema dialect, when `TableFactory` builds a `Table`
- a `FULLTEXT` or `SPATIAL` key on SQLite or PostgreSQL, which have no such keys
- on SQLite, a primary key on an existing table, or a primary key over several columns with an `autoIncrement()` column
- on SQLite and PostgreSQL, `dropIndex()` with a name that is not an index of the table
- schema table existence failures
- missing transactional method on the active adapter

Relation validation failures come from the Model package, not from `DatabaseException`.
