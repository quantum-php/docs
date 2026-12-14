# Database Usage

This package is usually consumed indirectly through Quantum models, but the underlying API is available directly.

## Raw queries and transactions

```php
use Quantum\Database\Database;

$rows = Database::query(
    'SELECT * FROM profiles WHERE id = :id',
    ['id' => 1]
);

Database::transaction(function () {
    Database::execute(
        'INSERT INTO profiles (firstname, lastname, age, country) VALUES (:firstname, :lastname, :age, :country)',
        [
            'firstname' => 'John',
            'lastname' => 'Doe',
            'age' => 56,
            'country' => 'Spain',
        ]
    );
});
```

The transaction wrapper commits on success. On a thrown exception it rolls back, if the transaction is still open, and rethrows.

## Fluent model queries

The common adapter contract supports fluent reads such as:

```php
$users = $userModel
    ->criteria('email', 'LIKE', '%jane%')
    ->orderBy('id', 'desc')
    ->limit(10)
    ->get();
```

### Group conditions with OR

Conditions are joined with AND. To find events that match any of several conditions, nest them in an array inside `criterias(...)`:

```php
$events = $eventModel
    ->criterias(
        [
            ['title', '=', 'Music'],
            ['title', '=', 'Design'],
        ],
        ['country', '=', 'Ireland']
    )
    ->get();
```

The conditions in the nested array are joined with OR. On the SQL adapter the group is put in brackets and joined with the rest by AND, so this finds the music and design events in Ireland.

A group takes the same operators as `criteria()`, and they can be mixed:

```php
$events = $eventModel
    ->criterias([
        ['id', 'IN', [1, 4]],
        ['title', 'LIKE', '%Music%'],
        ['started_at', '>=', '2027-01-01'],
    ])
    ->get();
```

On the SQL adapter a group can also use `NULL`, `NOT NULL` and `#=#`, for example `['started_at', 'NULL']` for events without a date.

The keys of the group do not matter, so you can build it from optional filters and drop the empty ones with `array_filter()`. This finds the events that match at least one of the filters given:

```php
$filters = array_filter([
    'title' => $title ? ['title', 'LIKE', '%' . $title . '%'] : null,
    'country' => $country ? ['country', '=', $country] : null,
]);

if ($filters) {
    $eventModel->criterias($filters);
}

$events = $eventModel->get();
```

Keep the `if`: an empty group is an error.

### Limit the result

If you need paging, pair `offset()` with `limit()`. Quantum treats offset as part of a bounded result window rather than a standalone skip.

### Compare with an SQL expression

On the SQL adapter a criteria value is bound as a parameter, so request input is safe as a value. The exception is the `#=#` operator, whose value is a column name. Sometimes the value is not data but SQL, for example the database's own clock. Write it with `db()->expression()`:

```php
$events = $eventModel
    ->criteria('started_at', '>=', db()->expression('NOW()'))
    ->get();
```

The expression goes into the query exactly as you write it, so never put user input in it. The column must be a plain name, `column` or `table.column`. When the column itself needs SQL, such as `DATE(created_at)`, write the query with `Database::query()`.

Expressions work on the SQL adapter only. SleekDB has no SQL and throws a `DatabaseException`.

## Joining related models

`joinTo()` uses relation metadata defined on Quantum `DbModel` classes.

```php
$users = $userModel
    ->joinTo($profileModel)
    ->criteria('profiles.firstname', '=', 'Jane')
    ->get();
```

Both tables can have a column with the same name, such as `id`. On the SQL adapter, write the table name to say which one you mean, in `criteria()` and in an OR group alike:

```php
$users = $userModel
    ->joinTo($profileModel)
    ->criterias([
        ['users.id', 'IN', [1, 2]],
        ['profiles.country', '=', 'Ireland'],
    ])
    ->get();
```

Always write the table name for a column of the joined table. A plain name, as in `['country', '=', 'Ireland']`, is looked up in the model's own table, so here it fails with a database error because `users` has no `country`.

Backend-specific notes:

- on SQL adapters, `joinTo()` becomes a SQL join using relation keys
- on SleekDB, dotted criteria such as `profiles.firstname` are routed to the joined store and filtered again after fetch
- on SleekDB, mixing related-path filters with OR criteria is currently unsupported

## Working with records

```php
$user = $userModel->findOne(1);

$user->prop('firstname', 'Alice');
$user->save();

$data = $user->asArray();
```

Behavior differences to keep in mind:

- `findOne()`, `findOneBy()`, and `first()` mutate the current instance with the resolved row
- on Idiorm, a lookup miss leaves the instance unchanged; on SleekDB, a lookup miss clears the instance data
- `get()` returns cloned items for each result row
- hidden fields are removed only when you call `asArray()`

For predictable lookup code, avoid reusing an already-hydrated model instance for a second `findOne()` or `findOneBy()` call unless you handle the adapter-specific miss behavior.

## Building tables in migrations

```php
use Quantum\Database\Enums\Type;
use Quantum\Database\Factories\TableFactory;

$table = (new TableFactory())->create('profiles');
$table->addColumn('id', Type::INT, 11)->autoIncrement();
$table->addColumn('firstname', Type::VARCHAR, 255);
$table->addColumn('lastname', Type::VARCHAR, 255);
```

In this API, SQL is executed when the `Table` object is destroyed. Keep the table object alive until you finish describing the whole table change.

To change a table that already exists, get it instead of creating it:

```php
$table = (new TableFactory())->get('profiles');
$table->addColumn('nickname', Type::VARCHAR, 100)->nullable()->index();
```

See [Changing an existing table](schema-builder.md#changing-an-existing-table) for what each database does and what does not work yet.
