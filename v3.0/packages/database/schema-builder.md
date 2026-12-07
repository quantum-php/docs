# Schema Builder

The Database package includes a small SQL schema builder used by migrations through `Quantum\Database\Factories\TableFactory` and `Quantum\Database\Schemas\Table`. It writes the SQL of the database you connect to: MySQL, SQLite or PostgreSQL (see [Databases](#databases)).

## `TableFactory`

`TableFactory` is a guard layer around `Table`. It also gives each `Table` the dialect of the active connection's `driver`.

It provides four operations:

- `create($name)`
- `get($name)`
- `rename($oldName, $newName)`
- `drop($name)`

Before acting, it checks table existence by running `Database::query('SELECT 1 FROM ' . $name)`.

That means:

- existence checks rely on the active relational adapter
- a failed probe is treated as "table does not exist"
- this factory is not intended for SleekDB stores

## `Table` lifecycle

A `Table` instance accumulates schema changes and executes them when the object is destroyed.

That is the most important behavior in this API: **SQL execution is destructor-driven**.

Typical flow:

1. `TableFactory` creates or resolves a `Table`
2. the table action is set to create, alter, rename, or drop
3. column and index operations are chained on the object
4. `Table::__destruct()` calls `save()`
5. `save()` builds the statements of the action and sends each one to `Database::execute(...)` on its own

If there is no statement, nothing is executed. `Table::getStatements()` returns the statements in the order they run, and `Table::getSql()` returns them joined into one string, for reading or logging.

## Supported table actions

The action of a `Table` is a case of the `Quantum\Database\Enums\TableAction` enum:

- `TableAction::CREATE`
- `TableAction::ALTER`
- `TableAction::DROP`
- `TableAction::RENAME`

`TableFactory` sets the action for you: `create()` sets `CREATE`, `get()` sets `ALTER`, `rename()` sets `RENAME` and `drop()` sets `DROP`. You only call `Table::setAction()` yourself when you build a `Table` by hand. It takes a `TableAction` case and nothing else: a number or text throws a `TypeError`.

The generated SQL differs by action:

- create → `CREATE TABLE ...`
- alter → `ALTER TABLE ...`
- rename → `RENAME TABLE ... TO ...` on MySQL, `ALTER TABLE ... RENAME TO ...` on SQLite and PostgreSQL
- drop → `DROP TABLE ...`

## Column operations

The fluent API can:

- `addColumn($name, $type, $constraint)`
- `modifyColumn($name, $type, $constraint)`
- `renameColumn($oldName, $newName)`
- `dropColumn($name)`
- `addIndex($columnName, $indexType, $indexName = null)`
- `dropIndex($indexName)`
- `after($columnName)`

### Column types

The `$type` of `addColumn()` and `modifyColumn()` is a case of the `Quantum\Database\Enums\Type` enum, or the type as text. The cases are `INT`, `TINYINT`, `FLOAT`, `DOUBLE`, `DECIMAL`, `BOOL`, `CHAR`, `VARCHAR`, `TEXT`, `BINARY`, `BLOB`, `ENUM`, `DATE`, `DATETIME`, `TIMESTAMP`, `JSON` and `GEOMETRY`.

Text is used as it is, in upper case, so any SQL type name works, including the ones `Type` has no case for:

```php
use Quantum\Database\Enums\Type;

$table->addColumn('id', Type::INT, 11);
$table->addColumn('views', 'bigint', 20);
```

### Index types

The `$indexType` of `addIndex()` is a case of the `Quantum\Database\Enums\Key` enum: `PRIMARY`, `INDEX`, `UNIQUE`, `FULLTEXT` or `SPATIAL`. Only the enum is accepted: text such as `'unique'` throws a `TypeError`.

`addIndex()` adds the index of an existing table, so it works on a table you got with `TableFactory::get()`:

```php
use Quantum\Database\Enums\Key;

$table = $tableFactory->get('users');
$table->addIndex('email', Key::UNIQUE, 'idx_email');
```

### Column modifiers

After adding or modifying a column, `Table::__call()` forwards column modifiers to `Quantum\Database\Schemas\Column`.

Supported column modifiers include:

- `autoIncrement()`
- `primary()`
- `index()`
- `unique()`
- `fulltext()`
- `spatial()`
- `nullable()`
- `default($value, $quoted = true)`
- `attribute($value)`
- `comment($value)`

## SQL generation details

A few implementation details matter when writing migrations:

- type names are uppercased by `Column`
- enum constraints become `ENUM('a', 'b', ...)`
- `autoIncrement()` also marks the column as a primary key
- default values are quoted unless `default(..., false)` is used
- rename and drop column actions intentionally omit unrelated column attributes
- on MySQL, indexes are written inside `CREATE TABLE` after the columns; SQLite and PostgreSQL get them as separate statements (see [Databases](#databases))
- dropped indexes are appended as `DROP INDEX ...`

## Databases

The same migration runs on MySQL, SQLite and PostgreSQL. Each database accepts different SQL, so the builder writes it through a dialect, one class per database in `Quantum\Database\Schemas\Dialects`. `TableFactory` picks it once, from the `driver` of the active connection:

| `driver` | Dialect |
|---|---|
| `mysql` | `MysqlDialect` |
| `sqlite` | `SqliteDialect` |
| `pgsql` | `PgsqlDialect` |

A connection without a `driver` gets MySQL. Any other driver makes `TableFactory` throw a `DatabaseException` ("The driver `<name>` is not supported."), before any SQL is built.

Take this migration:

```php
$table = $tableFactory->create('posts');
$table->addColumn('id', 'integer', 11)->autoIncrement();
$table->addColumn('user_uuid', 'char', 36)->index();
$table->addColumn('slug', 'varchar', 255)->unique()->comment('Part of the URL');
$table->addColumn('views', 'int', 11)->attribute('UNSIGNED')->default(0);
```

On MySQL it is one statement:

```sql
CREATE TABLE `posts` (`id` INTEGER(11) NOT NULL AUTO_INCREMENT, `user_uuid` CHAR(36) NOT NULL, `slug` VARCHAR(255) NOT NULL COMMENT 'Part of the URL', `views` INT(11) UNSIGNED NOT NULL DEFAULT '0', PRIMARY KEY (`id`), INDEX (`user_uuid`), UNIQUE (`slug`));
```

On SQLite the indexes become their own statements, and the column options SQLite does not have are left out:

```sql
CREATE TABLE `posts` (`id` INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT, `user_uuid` CHAR(36) NOT NULL, `slug` VARCHAR(255) NOT NULL, `views` INT(11) NOT NULL DEFAULT '0');
CREATE INDEX `posts_user_uuid_index` ON `posts` (`user_uuid`);
CREATE UNIQUE INDEX `posts_slug_unique` ON `posts` (`slug`);
```

On PostgreSQL the comment becomes a statement too:

```sql
CREATE TABLE "posts" ("id" INTEGER NOT NULL GENERATED BY DEFAULT AS IDENTITY, "user_uuid" CHAR(36) NOT NULL, "slug" VARCHAR(255) NOT NULL, "views" INT NOT NULL DEFAULT '0', PRIMARY KEY ("id"));
CREATE INDEX "posts_user_uuid_index" ON "posts" ("user_uuid");
CREATE UNIQUE INDEX "posts_slug_unique" ON "posts" ("slug");
COMMENT ON COLUMN "posts"."slug" IS 'Part of the URL';
```

### SQLite

- `autoIncrement()` writes `INTEGER PRIMARY KEY AUTOINCREMENT` in the column itself, without a size, because SQLite only increments such a column. The table gets no separate `PRIMARY KEY` for it.
- `index()` and `unique()` in a new table become `CREATE INDEX` and `CREATE UNIQUE INDEX` statements. Index names are shared by the whole database, so the default name includes the table: `<table>_<column>_index` or `<table>_<column>_unique`. A name you pass, as in `index('idx_title')`, is used as it is.
- `attribute()`, `comment()` and `after()` are left out: SQLite has no such column options.

### PostgreSQL

- Names are quoted with `"`.
- `autoIncrement()` writes `GENERATED BY DEFAULT AS IDENTITY`, and the table keeps its `PRIMARY KEY (...)`.
- Integer types (`smallint`, `int`, `integer`, `bigint`), `float`, `double`, `text` and binary data have no size, and `attribute()` is left out.
- MySQL type names PostgreSQL does not have are translated: `tinyint` to `SMALLINT`, `mediumint` to `INTEGER`, `double` to `DOUBLE PRECISION`, `datetime` to `TIMESTAMP`, `blob` and `binary` to `BYTEA`, and `tinytext`, `mediumtext` and `longtext` to `TEXT`. Other types, such as `decimal` with its size, are written as on MySQL.
- `index()` and `unique()` in a new table become separate statements, named as on SQLite.
- `comment()` becomes `COMMENT ON COLUMN ... IS '...'`.

PostgreSQL has no inline `ENUM` type: the database rejects such a column. Neither SQLite nor PostgreSQL has MySQL's `FULLTEXT` and `SPATIAL` keys: `fulltext()`, `spatial()` and `addIndex()` with `Key::FULLTEXT` or `Key::SPATIAL` throw a `DatabaseException` there before any SQL runs.

### Changing an existing table

A table you get with `TableFactory::get()` is still changed with MySQL's `ALTER TABLE` syntax on every database. What that means on the other two:

| Change | SQLite | PostgreSQL |
|---|---|---|
| `addColumn()`, one column | works | works |
| `addColumn()`, several columns | fails: one change per `ALTER TABLE` | works |
| `renameColumn()` | works | works |
| `dropColumn()` | works, unless an index uses the column | works |
| `modifyColumn()` | fails | fails |
| `addIndex()`, `dropIndex()`, `index()` on a new column | fail | fail |

On SQLite, add one column per `get()`. For the changes that fail, write the statement yourself with `Database::execute()`, for example `Database::execute('CREATE INDEX posts_title_index ON posts (title)')`.

### A `Table` built by hand

`Table`'s second constructor argument is the dialect. Without one it writes MySQL SQL:

```php
use Quantum\Database\Schemas\Dialects\SqliteDialect;
use Quantum\Database\Schemas\Table;

$table = new Table('posts', new SqliteDialect());
```

## Caveats

- Because execution happens in `__destruct()`, work is applied when the object goes out of scope, not when each fluent method is called.
- `rename()` and `drop()` on `TableFactory` return `true` after preparing the `Table`; the actual SQL is still performed by the temporary object's destructor.
- `Table::checkColumnExists()` exists internally but is not used to block duplicate or missing column operations.
- The builder writes SQL for relational databases only; it is not used for SleekDB stores.
