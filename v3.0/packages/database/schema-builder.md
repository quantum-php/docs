# Schema Builder

The Database package includes a small SQL schema builder used by migrations through `Quantum\Database\Factories\TableFactory` and `Quantum\Database\Schemas\Table`. It writes the SQL of the database you connect to: MySQL, SQLite or PostgreSQL (see [Databases](#databases)).

## `TableFactory`

`TableFactory` is a guard layer around `Table`. It also gives each `Table` the dialect of the active connection's `driver`.

It provides four operations:

- `create($name)`
- `get($name)`
- `rename($oldName, $newName)`
- `drop($name)`

Before acting, it looks the table up in the database's own list of tables, by its exact name. A mixed-case name such as `AuditLog` or a reserved word such as `order` is found, and a view does not count as a table.

It works with permanent tables only. A temporary table, a MariaDB system-versioned table or a PostgreSQL foreign table is reported as missing; change or drop those with `Database::execute()`.

This factory is not intended for SleekDB stores.

## `Table` lifecycle

A `Table` instance accumulates schema changes and executes them when the object is destroyed.

That is the most important behavior in this API: **SQL execution is destructor-driven**.

Typical flow:

1. `TableFactory` creates or resolves a `Table`
2. the table action is set to create, alter, rename, or drop
3. column and index operations are chained on the object
4. `Table::__destruct()` calls `save()`
5. `save()` builds the statements of the action and sends each one to `Database::execute(...)` on its own

On SQLite and PostgreSQL the statements of one table run in a transaction, so when one fails, none of them is kept. Inside a transaction you opened yourself, they become part of it. MySQL commits every schema change on its own, so the statements that ran before a failed one stay.

If there is no statement, nothing is executed. `Table::getStatements()` returns the statements in the order they run, and `Table::getSql()` returns them joined into one string, for reading or logging. On SQLite, neither shows the indexes that saving drops with a [dropped column](#dropping-an-indexed-column), and on PostgreSQL, neither shows the `enum` checks that saving drops with a [modified column](#modifying-an-enum-column).

## Supported table actions

The action of a `Table` is a case of the `Quantum\Database\Enums\TableAction` enum:

- `TableAction::CREATE`
- `TableAction::ALTER`
- `TableAction::DROP`
- `TableAction::RENAME`

`TableFactory` sets the action for you: `create()` sets `CREATE`, `get()` sets `ALTER`, `rename()` sets `RENAME` and `drop()` sets `DROP`. You only call `Table::setAction()` yourself when you build a `Table` by hand. It takes a `TableAction` case and nothing else: a number or text throws a `TypeError`.

The generated SQL differs by action:

- create → `CREATE TABLE ...`
- alter → `ALTER TABLE ...`, and on SQLite and PostgreSQL also `CREATE INDEX` and `DROP INDEX`
- rename → `RENAME TABLE ... TO ...` on MySQL, `ALTER TABLE ... RENAME TO ...` on SQLite and PostgreSQL
- drop → `DROP TABLE ...`

## Column operations

The fluent API can:

- `addColumn($name, $type, $constraint)`
- `modifyColumn($name, $type, $constraint)`
- `renameColumn($oldName, $newName)`
- `dropColumn($name)`
- `addIndex($columns, $indexType, $indexName = null)`
- `dropIndex($indexName)`
- `after($columnName)`

### Column types

The `$type` of `addColumn()` and `modifyColumn()` is a case of the `Quantum\Database\Enums\Type` enum, or the type as text. Write types with MySQL's names: the builder translates them for SQLite and PostgreSQL (see [Type names on each database](#type-names-on-each-database)), so the same migration runs on all three.

The `Type` cases are the names the builder translates:

- numbers: `TINYINT`, `SMALLINT`, `MEDIUMINT`, `INT`, `BIGINT`, `DECIMAL`, `FLOAT`, `DOUBLE`, `BOOL`
- text: `CHAR`, `VARCHAR`, `TINYTEXT`, `TEXT`, `MEDIUMTEXT`, `LONGTEXT`, `ENUM`, `JSON`
- binary data: `BINARY`, `VARBINARY`, `BLOB`
- dates and times: `DATE`, `DATETIME`, `TIME`, `TIMESTAMP`, `YEAR`
- `GEOMETRY`

Text works the same as the case: `'json'` and `Type::JSON` give the same column. A name `Type` has no case for is written as it is, in upper case, for a column meant for one database, such as PostgreSQL's `jsonb`:

```php
use Quantum\Database\Enums\Type;

$table->addColumn('id', Type::INT, 11);
$table->addColumn('views', 'bigint', 20);
$table->addColumn('settings', 'jsonb'); // PostgreSQL only
```

### Index types

The `$indexType` of `addIndex()` is a case of the `Quantum\Database\Enums\Key` enum: `PRIMARY`, `INDEX`, `UNIQUE`, `FULLTEXT` or `SPATIAL`. Only the enum is accepted: text such as `'unique'` throws a `TypeError`.

`index()`, `unique()` and the other key methods sit on a column and index only that column. `addIndex()` names its columns itself, so it is the way to one index over several columns. Picture comments where each user may comment on a post only once: that is `UNIQUE (post_uuid, user_uuid)`. Calling `unique()` on both columns would give two separate unique indexes, which allow only one comment per post and one comment per user.

```php
use Quantum\Database\Enums\Key;

$table = $tableFactory->create('comments');
$table->addColumn('uuid', 'char', 36)->primary();
$table->addColumn('post_uuid', 'char', 36);
$table->addColumn('user_uuid', 'char', 36);
$table->addColumn('content', 'text');
$table->addIndex(['post_uuid', 'user_uuid'], Key::UNIQUE);
```

`addIndex()` takes one column or a list, and builds one index over the columns in the order you list them. It is a line of its own after the columns, and works on a new table as well as on one you got with `TableFactory::get()`:

```php
$table = $tableFactory->get('users');
$table->addIndex('email', Key::UNIQUE, 'idx_email');
```

With `Key::PRIMARY`, the columns join the table's one primary key. An empty list, or a list that names a column twice, throws a `DatabaseException` before any SQL runs.

### Index names

An index you do not name is called `<table>_<columns>_<type>` on every database, with its columns in key order, for example `users_email_unique`, `posts_user_uuid_index` or `comments_post_uuid_user_uuid_unique`. This is the name `dropIndex()` takes:

```php
$table = $tableFactory->get('users');
$table->dropIndex('users_email_unique');
```

A default name longer than 63 bytes, PostgreSQL's limit, keeps its start and ends with a short hash of the full name. A name you pass is used as it is, and an empty one counts as no name.

A column can have several keys, as in `->unique()->index()`. Asking for the same key twice gives one index.

Calling `primary()` on several columns, or `addIndex()` with a list and `Key::PRIMARY`, makes one primary key over all of them. On SQLite that key cannot include an `autoIncrement()` column: a `DatabaseException` is thrown before any SQL runs.

### Column modifiers

After adding or modifying a column, you can chain modifiers that apply to it.

The key modifiers are methods of `Table`, which keeps the keys of the table:

- `autoIncrement()`
- `primary()`
- `index($name = null)`
- `unique($name = null)`
- `fulltext($name = null)`
- `spatial($name = null)`

`Table::getIndexes()` returns them as `Quantum\Database\Schemas\Index` objects, with `getType()`, `getColumns()` and `getName()`, and `Table::getDroppedIndexes()` returns the names given to `dropIndex()`.

`Table::__call()` forwards the other modifiers to `Quantum\Database\Schemas\Column`:

- `nullable()`
- `default($value, $quoted = true)`
- `attribute($value)`
- `comment($value)`

## SQL generation details

A few implementation details matter when writing migrations:

- type names are uppercased by `Column`
- the values of an `enum` become `ENUM('a', 'b', ...)` on MySQL, and a check on SQLite and PostgreSQL (see [Enum columns](#enum-columns))
- `autoIncrement()` also makes an added column the primary key; a modified column keeps the keys it has
- default values are quoted unless `default(..., false)` is used, and a `'` in a quoted default, a comment or an `ENUM` value is escaped (on MySQL also a `\`; with the `NO_BACKSLASH_ESCAPES` mode on, that stores the `\` twice)
- rename and drop column actions intentionally omit unrelated column attributes
- on MySQL, indexes are written inside `CREATE TABLE` after the columns; SQLite and PostgreSQL get them as separate statements (see [Databases](#databases))
- indexes are dropped before the other changes of the table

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
CREATE TABLE `posts` (`id` INTEGER(11) NOT NULL AUTO_INCREMENT, `user_uuid` CHAR(36) NOT NULL, `slug` VARCHAR(255) NOT NULL COMMENT 'Part of the URL', `views` INT(11) UNSIGNED NOT NULL DEFAULT '0', PRIMARY KEY (`id`), INDEX `posts_user_uuid_index` (`user_uuid`), UNIQUE `posts_slug_unique` (`slug`));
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
- `index()` and `unique()` become `CREATE INDEX` and `CREATE UNIQUE INDEX` statements. Index names are shared by the whole database, so a name you pass must not be used by another table.
- `attribute()`, `comment()` and `after()` are left out: SQLite has no such column options.

### PostgreSQL

- Names are quoted with `"`.
- `autoIncrement()` writes `GENERATED BY DEFAULT AS IDENTITY`, and the table keeps its `PRIMARY KEY (...)`.
- Integer types, `float`, `double`, `bool`, text and binary data have no size, and `attribute()` is left out.
- `index()` and `unique()` become separate statements, as on SQLite.
- `comment()` becomes `COMMENT ON COLUMN ... IS '...'`.

Neither SQLite nor PostgreSQL has MySQL's `FULLTEXT` and `SPATIAL` keys: `fulltext()`, `spatial()` and `addIndex()` with `Key::FULLTEXT` or `Key::SPATIAL` throw a `DatabaseException` there before any SQL runs.

### Type names on each database

MySQL gets every name as you wrote it. SQLite and PostgreSQL get a name of their own where theirs differs, so each column stores what it stores on MySQL:

| Name | SQLite | PostgreSQL |
|---|---|---|
| `tinyint`, `smallint`, `year` | as written | `SMALLINT` |
| `mediumint` | as written | `INTEGER` |
| `int`, `bigint`, `float` | as written | as written, without a size |
| `double` | as written | `DOUBLE PRECISION` |
| `bool` | as written | `BOOLEAN` |
| `decimal`, `char`, `varchar`, `date`, `time`, `timestamp` | as written | as written |
| `tinytext`, `text`, `mediumtext`, `longtext` | as written | `TEXT` |
| `binary`, `varbinary`, `blob` | `BLOB` | `BYTEA` |
| `datetime` | as written | `TIMESTAMP`, with its precision |
| `json` | `TEXT` | `JSON` |
| `enum` | `VARCHAR(255)` with a check | `VARCHAR(255)` with a check |
| `geometry` | as written | as written |

SQLite stores a value by the type name's affinity, so `json` and the binary types get names it reads as text and as binary data: under its own name, a JSON value such as `1.0` would be stored as the number `1`.

`geometry` needs the PostGIS extension on PostgreSQL. Without it, the database rejects the column as an unknown type.

### Enum columns

Only MySQL has an `ENUM` type. On SQLite and PostgreSQL an `enum` is a `VARCHAR(255)` with a check named `enum_<column>`, which takes only its values:

```php
$table = $tableFactory->create('posts');
$table->addColumn('status', 'enum', ['draft', 'live'])->default('draft');
```

```sql
-- MySQL
CREATE TABLE `posts` (`status` ENUM('draft', 'live') NOT NULL DEFAULT 'draft');
-- PostgreSQL
CREATE TABLE "posts" ("status" VARCHAR(255) NOT NULL DEFAULT 'draft' CONSTRAINT "enum_status" CHECK ("status" IN ('draft', 'live')));
```

An `enum` without values throws a `DatabaseException` on SQLite and PostgreSQL before any SQL runs, since its check would reject every value.

### Changing an existing table

A table you get with `TableFactory::get()` is changed with the SQL of the connected database too:

```php
$table = $tableFactory->get('posts');
$table->addColumn('summary', 'varchar', 500)->nullable()->index();
$table->renameColumn('slug', 'permalink');
$table->dropColumn('views');
$table->dropIndex('posts_user_uuid_index');
```

On MySQL it is one statement:

```sql
ALTER TABLE `posts` DROP INDEX `posts_user_uuid_index`, ADD COLUMN `summary` VARCHAR(500) NULL, RENAME COLUMN `slug` TO `permalink`, DROP COLUMN `views`, ADD INDEX `posts_summary_index` (`summary`);
```

SQLite gets one statement per change. PostgreSQL gets the same statements here, with names quoted by `"`:

```sql
DROP INDEX `posts_user_uuid_index`;
ALTER TABLE `posts` ADD COLUMN `summary` VARCHAR(500) NULL;
ALTER TABLE `posts` RENAME COLUMN `slug` TO `permalink`;
ALTER TABLE `posts` DROP COLUMN `views`;
CREATE INDEX `posts_summary_index` ON `posts` (`summary`);
```

Indexes are dropped first. On MySQL the drop is part of the same statement, so an index stays when another change fails.

`dropIndex()` takes the name of an index of that table. Any other name fails before anything changes; SQLite and PostgreSQL report it as ``Index on table posts `slug` not found.``

### Dropping an indexed column

`dropColumn()` also removes the column from the table's indexes:

```php
$table = $tableFactory->get('posts');
$table->dropColumn('user_uuid'); // its index goes with it
```

Every database drops each index that uses the column, an index over several columns as a whole, so the same migration gives the same table on MySQL, SQLite and PostgreSQL: `UNIQUE (post_uuid, user_uuid)` does not shrink to `UNIQUE (post_uuid)`, which would be another rule. To keep an index over the remaining columns, add it in the same change:

```php
$table = $tableFactory->get('comments');
$table->dropColumn('user_uuid');
$table->addIndex('post_uuid', Key::INDEX);
```

On MySQL, a foreign key can depend on such an index: MySQL serves a foreign key with an existing index that starts with its column. Dropping the index then fails with "needed in a foreign key constraint", and nothing changes. An index for the foreign key column, added in the same change as above, takes over, and the drop goes through. A primary key over several columns keeps its remaining columns on MySQL.

SQLite cannot drop a column while an index uses it, and MySQL would keep the index, so on both the framework drops those indexes first. It does not find a column that an index uses only in an expression or, on SQLite, in its `WHERE`, or a column you drop under a name it got in the same migration, such as one you renamed. The drop then fails and nothing changes. For such an index, call `dropIndex()` in the same change; for such a name, drop the column in a migration of its own.

### Modifying a column

`modifyColumn()` works on MySQL and PostgreSQL, and the two treat what you leave out differently:

```php
$table = $tableFactory->get('posts');
$table->modifyColumn('summary', 'varchar', 1000)->nullable()->default('No summary');
```

- **MySQL** replaces the column definition. What you do not repeat is removed, so write every `default()`, `autoIncrement()`, `nullable()` and `comment()` you want to keep.
- **PostgreSQL** changes the type, sets `NOT NULL` unless you call `nullable()`, and sets a default or comment only when you give one. It keeps the current default and the identity of an auto-increment column, and therefore refuses to make such a column nullable.

`autoIncrement()` on a modified column adds no primary key. MySQL requires an auto-increment column to be a key, so add `->primary()` when the column has none. PostgreSQL does not add auto-increment to a column that lacks it; write that statement yourself with `Database::execute()`.

#### Modifying an enum column

On PostgreSQL, the values of an `enum` live in its `enum_<column>` check (see [Enum columns](#enum-columns)), which a change of type does not touch. So `modifyColumn()` drops the column's `enum_` check, and adds the new one when the column is still an `enum`. This gives an `enum` a new value:

```php
$table = $tableFactory->get('posts');
$table->modifyColumn('status', 'enum', ['draft', 'live', 'archived'])->default('draft');
```

```sql
ALTER TABLE "posts" DROP CONSTRAINT "enum_status", ALTER COLUMN "status" TYPE VARCHAR(255), ALTER COLUMN "status" SET NOT NULL, ALTER COLUMN "status" SET DEFAULT 'draft', ADD CONSTRAINT "enum_status" CHECK ("status" IN ('draft', 'live', 'archived'));
```

A column changed from an `enum` to another type loses the check, and one changed to an `enum` gets it. Checks you wrote yourself, such as `CHECK (views >= 0)`, stay.

Two cases fail, and nothing changes:

- A column you rename or add in the same change cannot be modified there: saving the table throws a `DatabaseException` before any SQL runs. Modify it in a migration of its own.
- A check keeps its name when its column is renamed. A new `enum` column that takes the old name in the same table gets a check of the same name, and PostgreSQL rejects it as already existing. Give the new column another name.

### What does not work yet

| Change | MySQL | SQLite | PostgreSQL |
|---|---|---|---|
| `modifyColumn()` | works | fails | works |
| A primary key on an existing table | works | throws a `DatabaseException` | works |

On PostgreSQL, commenting a column and renaming it in the same change fails; do it in two migrations.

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
