# Upgrade Guide

This guide summarizes the changes to make when you upgrade a Quantum project. It has six parts: [3.1 to 3.2](#upgrading-from-31-to-32), [the update 3.2.2](#update-322), [the security update 3.0.5, 3.1.4 and 3.2.1](#security-update-305-314-and-321), [the security update 3.0.4 and 3.1.3](#security-update-304-and-313), [3.0 to 3.1](#upgrading-from-30-to-31) and [2.x to 3.0](#upgrading-from-2x-to-30).

## Upgrading from 3.1 to 3.2

3.2 raises the PHP minimum to 8.2 and moves the dependencies to their newest versions that run on it. Most applications only update `composer.json`; the sections below say where code or setup needs a change.

If you come from 3.1.2 or older, read [Security update: 3.0.4 and 3.1.3](#security-update-304-and-313) as well. 3.2 contains all of those changes, with one difference: `$csrfVerification = false` no longer works (see [section 23](#23-the-csrf-check-is-switched-off-on-the-route)).

### 1. Platform and dependencies

**PHP 8.2 or newer.** An application on PHP 8.1 stays on 3.1.x. Check `php -v`, the `php` constraint in your `composer.json` (`^8.2`) and the PHP versions your CI runs.

**The `gd` extension.** `gumlet/php-image-resize` 3, which `UploadedFile::modify()` uses, requires `ext-gd`, so Composer refuses to install the framework without it. `UploadedFile::modify()` itself works as before.

**Your `composer.json`.** Require the framework with `"quantum/framework": "^3.2.0"`. A project created from the starter project also requires `symfony/process` and `symfony/yaml`: raise both to `^7.4`, because the framework's `symfony/console` 7.4 refuses `symfony/process` below 6.4 and Composer reports a conflict.

```json
"require": {
    "php": "^8.2",
    "quantum/framework": "^3.2.0",
    "symfony/process": "^7.4",
    "symfony/yaml": "^7.4"
}
```

**Newer majors.** The framework requires `psr/log` 3, `firebase/php-jwt` 7 and the Symfony 7.4 line of `symfony/console`, `symfony/var-dumper` and `symfony/var-exporter`. If your `composer.json` pins one of them to an older major, for example `psr/log` `^2.0`, allow the newer one. Commands that extend `Quantum\Console\CliCommand` already have the signatures Symfony 7 expects.

**No action needed:** `Pipeline`, `MatchedRoute` and `RouteFinder` are `readonly` classes now; they are `final`, so nothing extends them.

**No action needed:** Composer loads the framework's helper functions, such as `config()` and `env()`, with `vendor/autoload.php` now, so they exist before the app boots. The boot still loads your `helpers` folder and the modules' `helpers` folders, after the framework's helpers. See [Web boot order](packages/app/architecture.md#web-boot-order).

### 2. The JWT key must be long enough

`firebase/php-jwt` 7 rejects a signing key that is shorter than the algorithm's hash: 32 bytes for `HS256`, the default of `Quantum\Jwt\JwtToken`. The JWT authentication signs with `APP_KEY`, so with a shorter key every sign-in fails with `Provided key is too short`.

Check the length of your `APP_KEY`. If it has fewer than 32 characters, generate a new one:

```bash
php qt core:key
```

The command asks before it replaces an existing key. Tokens issued with the old key no longer verify, so API clients must sign in again. See the [JWT overview](packages/jwt/overview.md) for the lengths of the other algorithms.

### 3. Cache keys are typed

The cache adapters implement `psr/simple-cache` 3 and declare its types, for example `get(string $key, mixed $default = null): mixed`.

- A key passed to `get()`, `set()`, `has()` or `delete()` must be a string: `cache()->get(42)` throws a `TypeError`, so write `cache()->get('42')`.
- `getMultiple()`, `setMultiple()` and `deleteMultiple()` accept any iterable, not only an array. They still accept numeric keys, and throw `Quantum\Cache\Exceptions\InvalidCacheKeyException` for a key that is neither a string nor an integer.
- A cache adapter of your own that implements `Psr\SimpleCache\CacheInterface`, or a class that extends one of the built-in adapters and overrides these methods, must declare the same types.

See the [cache contracts](packages/cache/contracts.md#key-contract) for the details.

### 4. Register console commands with `addCommand()`

Symfony 7.4 deprecates `Application::add()`, and the framework registers its commands with `Application::addCommand()`. Commands you register through the framework need no change. Code of your own that calls `add()` on the Symfony application logs a deprecation; switch it to `addCommand()`:

```php
// before: $application->add($command);
$application->addCommand($command);
```

### 5. Publish the debug toolbar files again

`php-debugbar/php-debugbar` 3 moved its browser files, and the toolbar loads the bundled `dist/debugbar.min.css` and `dist/debugbar.min.js`. A project that published the 2.x files shows the toolbar without its styles and scripts until you run:

```bash
php qt install:debugbar
```

The command copies the new files over the old ones and keeps your own files, such as `custom_debugbar.css`. See [`install:debugbar`](packages/console/built-in-commands.md#installdebugbar).

### 6. OpenAPI generation

`zircote/swagger-php` 7 removed the static `OpenApi\Generator::scan()`. `php qt install:openapi` needs no change, and the generated `spec.json` is the same. Code of your own that builds a spec calls the generator instead:

```php
use OpenApi\Generator;

$openApi = (new Generator())->generate([$path]);
```

### 7. Tests in a project created from the starter project

The starter project's tests run on PHPUnit 11.5. If your project keeps them, require `"phpunit/phpunit": "^11.5"` and `"mockery/mockery": "^1.6"` in `require-dev`, then:

- remove the `verbose="true"` attribute from `phpunit.xml`; PHPUnit 11 no longer knows it and reports the file as a deprecated configuration
- add a `<source>` section to `phpunit.xml` if you collect code coverage (`composer test` does); without it PHPUnit 11 does not process coverage and fails the run:

```xml
<source>
    <include>
        <directory suffix=".php">./shared</directory>
    </include>
</source>
```

- replace `@dataProvider` doc comments with the `#[DataProvider('...')]` attribute (`use PHPUnit\Framework\Attributes\DataProvider;`); PHPUnit 12 no longer reads doc comments.

### 8. Log lines carry the context

The `single` and `daily` log adapters write the context of a log call after the message, as one line of JSON; they ignored it before:

```text
[2026-11-23 14:02:11] Info: Order paid {"order":1042}
```

- A line without a context is unchanged. A tool that parses your log lines with a fixed pattern must allow the JSON at the end.
- Everything you pass in the context reaches the log file: check your log calls for passwords, tokens or full request payloads.
- The message stays text: `logger()->info([...])` throws a `TypeError`, as in 3.1. Put structured data in the context.
- A log adapter of your own that uses `Quantum\Logger\Traits\LoggerTrait` and passes an array to `formatMessage()` gets a `TypeError`: pass a string.

See [File output format](packages/logger/adapters.md#file-output-format).

### 9. `Setup` takes the module as its third argument

The hierarchy flag of `Quantum\Config\Setup`, deprecated in 3.1.2, is removed: the `$hierarchical` constructor argument, `setHierarchy()` and `getHierarchy()`. A module's config file that does not exist always falls back to `shared/config`.

The constructor is now `Setup($pathPrefix, $fileName, $module, $exceptionMessage)`, so the module and the exception message move up one position. Name the module instead of passing the flag:

```php
// before
new Setup('config', 'app', true, 'Admin');

// after
new Setup('config', 'app', module: 'Admin');
```

An old call does not always fail. In a file that declares `strict_types`, it throws a `TypeError`. Without it, PHP turns `true` into the module `1` and `false` into no module, which means the current request's module, and the module name becomes the exception message, so the config is read from `shared` or from the wrong module. Calls that pass only the first two arguments, or the module as a named argument, need no change.

### 10. Config readers and adapter settings

**`getBool()` and `getInt()` without a default require the key.** A key that is missing, `null` or empty text (such as `MAIL_PORT=` in `.env`) throws `ConfigException::missingKey()`; it gave `false` or `0`. Pass a default where a key is optional:

```php
// before
$beta = config()->getBool('features.beta');

// after
$beta = config()->getBool('features.beta', false);
```

The exact rules are in the [typed reader contract](packages/config/contracts.md#typed-reader-contract).

**`config()->all()` returns an array,** a copy, and `[]` when the config is empty. Code that called methods on the result, such as `config()->all()->get('app.name')`, uses `config()->get('app.name')`, and a check for `null` checks for `[]`.

**Adapters receive a `ConfigSection`.** The framework's factories pass it for you. Code that builds an adapter itself wraps its array:

```php
use Quantum\Config\ConfigSection;

// before: new RedisAdapter(['host' => '127.0.0.1', 'port' => 6379, 'ttl' => 60, 'prefix' => 'app']);
$cache = new RedisAdapter(new ConfigSection(['host' => '127.0.0.1', 'port' => 6379, 'ttl' => 60, 'prefix' => 'app']));
```

Ports, TTLs and lifetimes are read as whole numbers, so a typo such as `abc` now throws instead of becoming `0`, and a missing cache or rate limit `ttl` or `port` throws when the adapter is built. The auth adapters require their config again and read `two_fa`, `otp_expires` and `session.remember_lifetime` when they are built.

**Code of your own that uses the framework's traits:**

- `Quantum\Config\Traits\ValueTrait` is renamed `WriteTrait` and keeps `set()`, `delete()` and `flush()`; reading moved to `ReadTrait`. `ConfigFileTrait` is removed, its code is part of `Config`.
- A class that implements `ConfigInterface` adds `section(string $key): ConfigSection` and returns an array from `all()`.
- A log adapter that uses `LoggerTrait` declares `initialize(ConfigSection $config)`.
- An auth adapter that uses `AuthTrait` implements `readConfig(ConfigSection $config)`, see [When the settings are read](packages/auth/adapters.md#when-the-settings-are-read).

### 11. Empty `.env` values and the Environment traits

**An empty `.env` value gives the default.** `env_bool()` and `env_int()`, and `environment()->getBool()` and `getInt()`, treat `KEY=` and a `KEY` line without `=` as not set, the same as a missing key. `env_bool()` gave `false` and `env_int()` threw an `EnvException`. So a setting whose default is on, and whose line is empty, is now on. The auth config of the `DemoWeb` and `DemoApi` module templates reads `env_bool('TWO_FA', true)`, so an empty `TWO_FA=` leaves two-factor authentication on. Write the value you mean:

```bash
# before: turned two-factor authentication off
TWO_FA=

# after
TWO_FA=false
```

`env()` still returns the raw value. The config readers stay strict on purpose, see the [`.env` readers](packages/environment/contracts.md#typed-reader-contract).

**`updateRow()` finds the line as the file writes it,** quoted or without a value, and keeps a comment after the value, so `php qt core:key` now also replaces a quoted `APP_KEY="..."`. The forms it finds are listed under [Mutation model](packages/environment/architecture.md#mutation-model).

**Code of your own that uses the Environment traits:** `Quantum\Environment\Traits\ValueTrait` is renamed `ReadTrait`, `EnvFileTrait` is removed, and `updateRow()` is in the new `WriteTrait`. A class that uses them declares what they use, as `Environment` does: the properties `$loaded`, `$envContent`, `$isMutable` and `$appEnv`, and the methods `getEnvFilePath()` and `getEnvFileName()`.

### 12. Remember-me with two-factor sign-in

This section applies to the session auth adapter with `two_fa` on. Nothing changes with two-factor authentication off, or with the JWT adapter.

**The remember cookie is set when the OTP is verified.** `signin()` with "remember me" issued the remember token before the OTP step, so a browser that never entered the OTP could be signed in by its cookie later. `signin()` now only keeps the request in the browser's session, and `verifyOtp()` issues the token and cookie once the OTP is accepted. Call `verifyOtp()` in the same browser as `signin()`, as the starter project's verify page does. See [Remember-me behavior](packages/auth/adapters.md#remember-me-behavior).

**Sign remembered browsers out once.** Remember tokens issued before the upgrade are not revoked, and one from a sign-in whose OTP was never entered can still sign in. After upgrading, clear the field your `userSchema()` maps `rememberToken` to, for all users, in whatever storage your auth service uses. With the `users` table of the starter project's migration:

```sql
UPDATE users SET remember_token = NULL;
```

Remembered users then sign in once more, with their OTP.

**A new session ID after the sign-in.** `verifyOtp()` and a sign-in through the remember cookie give the session a new ID, as `signin()` without two-factor authentication already did. The session data is kept, so code that does not store the session ID itself needs no change.

### 13. Choose the environment with `APP_ENV`

3.2 chooses the environment from `--env` on a `php qt` command, then `APP_ENV` from the web server, the container or the shell, then `app_env` in `shared/config/env.php`, then `production`. See [Choosing the environment](advanced-features/environment.md#choosing-the-environment).

**Move away from `shared/config/env.php`.** The file still works, after `--env` and `APP_ENV`, but it is deprecated and will be removed in 3.3.0. In debug mode, while it exists, every request and every `php qt` command logs a deprecation warning. To move:

1. Delete `shared/config/env.php`. A project whose file says `production` needs nothing else: without `APP_ENV` the environment is `production` and `.env` is loaded.
2. Where the project runs in another environment, set `APP_ENV` there, see [Setting `APP_ENV` on a server](advanced-features/environment.md#setting-app_env-on-a-server). On your own machine, `--env` does the same for one command: `php qt serve --env=local`.
3. In a project created from the starter project, the tests chose `testing` through `tests/_root/shared/config/env.php`. Delete that file too and set `APP_ENV` in `phpunit.xml`:

```xml
<php>
    <env name="APP_ENV" value="testing" force="true"/>
</php>
```

`force="true"` keeps the tests on `testing` even when your shell sets another `APP_ENV`.

**Check whether `APP_ENV` is already set.** A web server, container or CI job that already sets `APP_ENV` for another tool now chooses the Quantum environment too: with `APP_ENV=prod`, the application looks for `.env.prod` and stops with "The file `.env.prod` not found." Remove the variable there, or set it to the environment the project should run in.

**`core:env` creates the file of the chosen environment.** It always created `.env`. In a project whose `shared/config/env.php` names `staging`, and without `APP_ENV`, `php qt core:env` now creates `.env.staging`. To create `.env`, delete `shared/config/env.php` first, or pass `--env=production`.

**Commands with their own `env` option.** `--env` is a global option of every `php qt` command. A command of your own that declares an `env` option with another definition stops with `An option named "env" already exists.` Rename that option.

### 14. Modules generated from the demo or Toolkit templates

A module generated from the `DemoWeb` or `Toolkit` template before 3.2 keeps its own copy of the routes and views, so it keeps deleting and signing out through `GET` links. In 3.2 these templates register those routes with `post()`, and the pages send a form instead of following a link. Bring an older module in line by hand, or move its own changes into a module generated from the 3.2 template.

Look in the `src/routes/routes.php` of each such module for `get()` routes that delete something or sign out.

In a `DemoWeb` module:

1. In `src/routes/routes.php`, register `my-posts/delete`, `my-posts/delete-image`, `comments/delete` and `signout` with `$route->post(...)`.
2. Turn the sign-out link in `src/Views/partials/navbar.php` and `src/Views/partials/sidebar.php`, and the "Yes" button of `src/Views/post/partials/modal.php`, into forms with `method="post"` that send the `csrf-token` field, as the other forms do:

   ```php
   <form method="post" action="<?php echo base_url(true) . '/' . current_lang() ?>/signout">
       <input type="hidden" name="csrf-token" value="<?php echo csrf_token() ?>"/>
       <button type="submit"><?php _t('auth.signout'); ?></button>
   </form>
   ```

3. In the module's `custom.js`, set the delete URL as the form's action: `$('#modal-confirm').attr('action', ...)` instead of `attr('href', ...)`.
4. The `Editor` middleware runs on the delete routes too, and validated the post form on every `POST` request, so it would reject a delete. In `src/Middlewares/Editor.php`, validate only for the create and amend actions:

   ```php
   if (in_array(current_action(), ['create', 'amend'], true)) {
   ```

In a `Toolkit` module, register `email/delete/[:any]` and `database/delete` with `$route->post(...)`, turn the "Delete" button of `src/Views/partials/delete-modal.php` into a form with `method="post"` and the `csrf-token` field, and set the form's action in the module's `toolkit.js`.

### 15. Packages bring their own config

In 3.2, eleven packages ship a default config file and use it when the application has none: `cache`, `captcha`, `cors`, `fs`, `lang`, `logging`, `mailer`, `rate_limit`, `session`, `view` and `view_cache`. See [Package Defaults](advanced-features/configuration.md#package-defaults). The `cors` file also takes new keys, see the next section.

**An existing application needs no change.** Its files in `shared/config` and in the modules are still read first, and a file of its own replaces the default as a whole. Only a module's `lang.php` is no longer read, see [section 24](#24-the-language-in-the-url-is-the-lang-token).

**Optional: delete the files you never changed.** A new project no longer carries these files, and yours can go too when its values match the framework's. Compare your file with the framework's default, for example `shared/config/session.php` with `vendor/quantum/framework/src/Session/config/session.php`, before you delete it.

When you need the file again, `php qt config:publish Session` copies the default back, see [Package config](cli/console-commands.md#package-config). Keep a file whose values you changed.

**Dropbox and Google Drive need their token service.** With `fs.default` set to `dropbox` or `gdrive`, the file system now stops with "Could not load config `fs.<adapter>.service` properly." when `fs.dropbox.service` or `fs.gdrive.service` is empty. Set it to the class of your token service; in a project created from the starter project, `shared/config/fs.php` already names one.

### 16. `cors.php` takes options instead of header names

In 3.2, CORS has its own [Cors package](packages/cors/overview.md), and `cors.php` takes options instead of header names as keys. A `cors.php` in the old format stops every request with:

```text
The CORS option `Access-Control-Allow-Origin` is not supported.
```

The files to change are `shared/config/cors.php` and the `config/cors.php` of a module. Modules generated from the `DefaultApi` or `DemoApi` template before 3.2 have one too.

**Delete a file that allowed every origin.** The `cors.php` of the starter project and of the API templates sent `*` for the origin, and the package default answers browsers the same way. A new project and the 3.2 API templates no longer create one.

**Otherwise move each header to its option:**

| Old key | Option |
| :--- | :--- |
| `Access-Control-Allow-Origin` | `allowed_origins`, a list: `['*']` or the origins |
| `Access-Control-Allow-Methods` | `allowed_methods`, a list |
| `Access-Control-Allow-Headers` | `allowed_headers`, a list |
| `Access-Control-Expose-Headers` | `exposed_headers`, a list |
| `Access-Control-Max-Age` | `max_age` |
| `Access-Control-Allow-Credentials` | `supports_credentials`, which needs a list of origins, not `*` |

For example:

```php
// Before
return [
    'Access-Control-Allow-Origin' => 'https://app.example.com',
    'Access-Control-Allow-Methods' => 'GET, POST',
    'Access-Control-Allow-Credentials' => true,
];

// After
return [
    'allowed_origins' => ['https://app.example.com'],
    'allowed_methods' => ['GET', 'POST'],
    'supports_credentials' => true,
];
```

Keep the file in `shared/config`: a module's `cors.php` is not used for preflights, which is where browsers read the allowed methods and headers. [Cors usage](packages/cors/usage.md) explains each option.

### 17. `php qt` commands exit with status 1 on errors

A command that reports an error with `error()` now exits with status `1`, so a deploy script or CI job stops where it used to carry on.

- In your own commands, use `comment()` for a message that should not fail the command.
- A script that must continue after a failed command has to allow the status.
- The built-in commands report these as errors, for example a failed task in `cron:run`, a failed `migration:migrate` run, or `install:debugbar` when the toolbar files are already published.
- "Nothing to migrate" and a cache directory that does not exist yet still exit with `0`.

See the [Exit status contract](packages/console/contracts.md#exit-status-contract).

### 18. Migrations on SQLite and PostgreSQL

`php qt migration:migrate` now creates tables on SQLite and PostgreSQL: the schema builder writes each database's own SQL. See [Databases](packages/database/schema-builder.md#databases) for what differs.

**Migrations need no change.** Only code that builds the schema SQL itself does:

- `Quantum\Database\Traits\TableTrait` is removed, with its methods such as `createTableSql()` and `composeColumn()`. A class that used it, or that extended `Table` to change its SQL, implements `Quantum\Database\Contracts\SchemaDialectInterface` or extends one of the dialects in `Quantum\Database\Schemas\Dialects` instead.
- `new Table($name)` still writes MySQL SQL. For another database, pass its dialect: `new Table($name, new SqliteDialect())`.
- `TableFactory` throws a `DatabaseException` when the connection's `driver` has no dialect; `mysql`, `sqlite` and `pgsql` have one.

**PostgreSQL connects with a `charset`.** It must be a PostgreSQL encoding name such as `utf8`; MySQL's `utf8mb4` is refused. See [Connection behavior](packages/database/adapters.md#connection-behavior).

### 19. Indexes and changing an existing table

Changing a table with `TableFactory::get()` now works on SQLite and PostgreSQL too; what each database does is in [Changing an existing table](packages/database/schema-builder.md#changing-an-existing-table). Check your migrations for these changes.

**Unnamed indexes have new names.** They are called `<table>_<column>_<type>` on every database. On MySQL they used to take the column name. Tables that already exist keep their index names, but a database built from scratch gets the new ones from your old migrations, so a `dropIndex('email')` written for the old name fails there. Give the index that name where it is created:

```php
// before: MySQL called this index "email"
$table->addColumn('email', 'varchar', 255)->index();

// after: the same name on old and new databases
$table->addColumn('email', 'varchar', 255)->index('email');
```

**`modifyColumn()->autoIncrement()` adds no primary key.** The column keeps the keys it has. MySQL requires an auto-increment column to be a key, so add `->primary()` where the column has none.

**`TableFactory` finds permanent tables only.** `get()`, `rename()` and `drop()` report a temporary table, a MariaDB system-versioned table or a PostgreSQL foreign table as missing. Change or drop those with `Database::execute()`.

**Keys moved from `Column` to `Table`.** Migrations call `primary()`, `index()` and the others as before. Only code that uses `Column` itself changes: its key methods, `Column::indexDrop()` and the `Column::ADD_INDEX` and `Column::DROP_INDEX` constants are removed. Read the keys with `Table::getIndexes()` and `Table::getDroppedIndexes()`.

**`addIndex()` takes a list and works in a new table.** It builds one index over one column or over a list of them, see [Index types](packages/database/schema-builder.md#index-types). A migration that calls `addIndex()` after `TableFactory::create()` now gets the index, where it was ignored, so check that you want it. An empty list, or a list that names a column twice, throws a `DatabaseException`. A class that extends `Table` and overrides `addIndex()` must widen its first parameter:

```php
public function addIndex(string|array $columns, Key $indexType, ?string $indexName = null): void
```

**On MySQL, dropping a column drops its indexes as a whole.** An index over several columns used to keep the remaining ones, so `UNIQUE (post_uuid, user_uuid)` became `UNIQUE (post_uuid)`. Now it is dropped, as on SQLite and PostgreSQL. Tables that already exist keep the indexes they have, but a database built from scratch runs your old migrations the new way. Where you need an index over the remaining columns, or a foreign key used the dropped index and the drop fails with "needed in a foreign key constraint", add the index in the same change, see [Dropping an indexed column](packages/database/schema-builder.md#dropping-an-indexed-column):

```php
$table = $tableFactory->get('comments');
$table->dropColumn('user_uuid');
$table->addIndex('post_uuid', Key::INDEX);
```

### 20. More constant classes are enums

3.2 turns more constant classes into PHP enums, with the same case names and values: `AppType`, `ExitCode`, `Env`, `PaginatorType`, `StatusCode`, `ContentType` and the adapter types `ArchiveType`, `AuthType`, `CacheType`, `CaptchaType`, `CryptorType`, `DatabaseType`, `FileSystemType`, `LangType`, `LoggerType`, `MailerType`, `RateLimitType`, `RendererType` and `SessionType`. **This is a breaking change**, but code that passes a case keeps working: `AppFactory::create(AppType::WEB, $baseDir)`, `logger(LoggerType::DAILY)`, `PaginatorFactory::create(PaginatorType::ARRAY, $params)` and `response()->json($data, StatusCode::NOT_FOUND)` are written as before.

As with the enums of 3.1, a case is not its value. Where you need the text or the number, read `->value`.

The adapter factories' `get()` and the helpers `auth()`, `cache()`, `captcha()`, `fs()`, `logger()`, `mailer()` and `session()`, and the type of `crypto_encode()` and `crypto_decode()`, take a case or the adapter name as text, so `logger(LoggerType::DAILY)` and `logger('daily')` give the same logger. A config file keeps the adapter name as text:

```php
// shared/config/cache.php
'default' => 'file',                 // works
'default' => CacheType::FILE->value, // works
'default' => CacheType::FILE,        // throws a TypeError
```

What to check:

- **A case used as an array key, compared with text, or passed to a `string` parameter** needs `->value`, for example `[CacheType::FILE->value => $settings]`.
- **`AppFactory::create()`, `AppFactory::destroy()` and `PaginatorFactory::create()`** take only a case. The type as text, such as `AppFactory::create('web', $baseDir)`, throws a `TypeError`. See [App contracts](packages/app/contracts.md) and [Paginator contracts](packages/paginator/contracts.md).
- **`AppContext::getType()`** returns an `AppType` case, so `getType() === 'web'` is never true. Use `is_web_app()` and `is_console_app()`, or compare with `AppType::WEB`.
- **`ExitCode`** is an int-backed enum, but `getExitCode()` and `setExitCode()` keep `int`: write `setExitCode(ExitCode::FAILURE->value)`. See [Exit codes](packages/app/contracts.md#exit-codes).
- **`Env`**: `getAppEnv()` still returns the name as text, because an application can name its own environments. Compare it with `Env::STAGING->value`, or use `isStaging()` and the other `is...()` checks. See [Supported environment names](packages/environment/overview.md#supported-environment-names).
- **`StatusCode` and `ContentType`**: the response methods and the redirect helpers take a case or the plain value, so `json($data, StatusCode::NOT_FOUND)`, `json($data, 404)` and `setContentType(ContentType::JSON)` all work. `getStatusCode()` and `getContentType()` return the plain value, so `getStatusCode() === StatusCode::NOT_FOUND` is never true: compare with `StatusCode::NOT_FOUND->value`. See [Status handling](packages/http/response.md#status-handling).
- **A parameter typed `int` with a `StatusCode` case as its default** throws a `TypeError`, because a case is not a number. A module generated from the `DemoApi` template before 3.2 has one in `Middlewares/BaseMiddleware.php`. Type the parameter `StatusCode|int`, or generate the module again:

  ```php
  protected function respondWithError(Request $request, $message, StatusCode|int $status = StatusCode::UNPROCESSABLE_ENTITY): Response
  ```

- **A subclass of a factory** that overrides `get()` or `resolve()` must declare the new parameter type, for example `LoggerType|string|null`, or `ArchiveType|string` for `ArchiveFactory`. The same goes for a subclass of `Response` that overrides a method taking a status or a content type: `StatusCode|int` or `ContentType|string`.

### 21. Dependency injection reads the whole parameter type

The container now fills union, intersection and DNF parameter types, see [Union and intersection types](packages/di/usage.md#union-and-intersection-types), and gives a route value or other manual argument only to a parameter it fits. Most code keeps working; these cases change. `ClockInterface`, `MailerInterface` and `NotifierInterface` stand for interfaces of your own, and `ReportBuilder` for a class of your own.

**A wrong binding fails when it is registered.** `Di::register($concrete, $abstract)` throws a `DiException` when the class is not an instance of the abstract, also for the bindings in a module's `config/dependencies.php`. Such a binding used to fail only when something asked for it; in `config/dependencies.php` it now stops the boot. Fix the pair or remove it.

**A required parameter that nothing fills throws a `DiException`.** It used to receive `null`, so the call failed with a PHP `TypeError`. An error handler that caught that `TypeError` needs to catch `Quantum\Di\Exceptions\DiException`. This also covers a controller hook such as `__before(int $id)` on a route without that value: give the parameter a default or allow `null`.

**A class parameter no longer takes a route value.** A parameter typed with an interface that has no binding, an abstract class or an enum takes a manual argument only when it is an object of that type. In `post(?ClockInterface $clock, string $postUuid)`, `$clock` is `null` and the route value goes to `$postUuid`; without the `?`, the call throws for `$clock`. An enum parameter takes a case, not its value as text, so take the route value as text and convert it:

```php
public function list(string $type)
{
    $cacheType = CacheType::from($type);
}
```

**A union parameter that allows `null` or has a default is filled.** Such a parameter used to receive its default or `null` without looking at its type, so `MailerInterface|NotifierInterface|null $sender = null` received `null`. It now receives the class the container can build when only one member can be built, and throws `DiException::ambiguousParameter()` when several can. Narrow the type to the class the code needs, or pass the object.

**A passed object wins over the container.** `Di::create(ReportBuilder::class, [$clock])` gives `$clock` to `__construct(ClockInterface $clock)` when it is a `ClockInterface`. In 3.1 the container's object was used, and `$clock` went to the next parameter or was dropped. A passed `null` does not replace the container's object. Route values are text, so controller actions and hooks are not affected.

### 22. The URI of a test request

Tests that build a request with `request()->create()` now get the same URI a real request has, with the leading slash and the query string. `setUri()` keeps the leading slash too. **This is a breaking change** for tests that compare `getUri()` or `route_uri()`:

```php
request()->create('GET', '/en/posts?q=php');

request()->getUri(); // 3.1: en/posts
                     // 3.2: /en/posts?q=php
```

Update the expected values in those tests. `getUri()` and `route_uri()` give the same values as before in real requests. `current_url()` is fixed there: it used to repeat the slash after the host and the query string. If your code works around that, remove the workaround. See [URI segments](packages/http/request.md#uri-segments).

### 23. The CSRF check is switched off on the route

The controller property `$csrfVerification` has no effect in 3.2. A controller with `public bool $csrfVerification = false;` is checked for a CSRF token like any other, so its `POST`, `PUT`, `PATCH` and `DELETE` requests fail with "CSRF Token is missing". API modules generated with 3.1.2 or older have this property.

Remove the property and switch the check off on the route or its group:

```php
$route->group('api', function ($route) {
    $route->post('posts', 'PostController', 'create');
})->csrf(false);
```

A controller with `public bool $csrfVerification = true;` only needs the property removed, because the check is on by default. See [Switch the check off for an API or a webhook](packages/csrf/usage.md#switch-the-check-off-for-an-api-or-a-webhook).

### 24. The language in the URL is the `@lang` token

3.2 reads the language from the `@lang` token of the matched route, see [The language in the URL](core-concepts/routing.md#the-language-in-the-url). The setting `lang.url_segment` is removed. Modules generated with 3.1 write the language as `[:alpha:2]?`. Such a route still matches, but `/es/posts` is then shown in the language of the browser or the default one, **without an error**.

An application whose URLs carry no language only needs steps 3 and 4.

**Step 1: write `@lang?` in the routes.**

```php
// before
$route->get('[:alpha:2]?', 'PageController', 'home')->name('home');
$route->get('[:alpha:2]?/post/[uuid=:any]', 'PostController', 'post');

// after
$route->get('@lang?', 'PageController', 'home')->name('home');
$route->get('@lang?/post/[uuid=:any]', 'PostController', 'post');
```

Do this in the `src/routes/routes.php` of every module: replace each `[:alpha:2]?` with `@lang?`. Check each line: a `[:alpha:2]?` that stands for something else than the language, such as a country code, must stay as it is. A named segment such as `[lang=:alpha:2]?` needs the same change by hand.

**Step 2: remove `$lang` from the actions of these routes.** The token is not passed to the action:

```php
// before
public function post(Request $request, ?string $lang, string $postUuid): Response
public function delete(?string $lang, string $postUuid): Response

// after
public function post(Request $request, string $postUuid): Response
public function delete(string $postUuid): Response
```

Where the action used `$lang`, call `current_lang()`:

```php
return redirect(base_url(true) . '/' . current_lang() . '/my-posts');
```

In an API module, remove `$lang` from the same methods in `src/Controllers/OpenApi` too.

Change a route and its action together. With only the route changed, the action stops with "The parameter `$postUuid` of `...` with the type `string` cannot be resolved." With only the action changed, there is no error: for `/es/post/abc`, `$postUuid` is `es`.

**Step 3: clean up `shared/config/lang.php`.** Delete `url_segment`, and check that `supported` lists every language your URLs use:

```php
// before
return [
    'supported' => ['en', 'es'],
    'default' => 'file',
    'default_locale' => 'en',
    'url_segment' => 1,
];

// after
return [
    'supported' => ['en', 'es'],
    'default' => 'file',
    'default_locale' => 'en',
];
```

A language that is not listed, such as `/fr/posts`, now gets the page not found response. It used to show the page in another language.

**Step 4: move a module's own `lang.php`.** A file such as `modules/Web/config/lang.php` is no longer read, because the languages are needed before a module is matched. Move its values to `shared/config/lang.php` and delete it. The translations in `modules/Web/resources/lang` stay where they are.

**Step 5: update the language switcher.** A project created from the starter project has its own copy of `url_with_lang()` in `helpers/functions.php`, which reads `url_segment`. Replace the function:

```php
function url_with_lang(string $lang): string
{
    if (!in_array($lang, (array) config()->get('lang.supported'))) {
        $lang = config()->get('lang.default_locale');
    }

    $uri = (string) route_uri();

    $langPosition = array_search('@lang', explode('/', str_replace('?', '', trim((string) current_route(), '/'))), true);

    if ($langPosition === false) {
        return base_url() . $uri;
    }

    $path = strtok($uri, '?');
    $query = substr($uri, strlen($path));

    $segments = array_filter(explode('/', $path), fn (string $segment): bool => $segment !== '');

    array_splice($segments, $langPosition, route_token('lang') === null ? 0 : 1, [$lang]);

    return base_url() . '/' . implode('/', $segments) . $query;
}
```

[Link to the same page in another language](packages/lang/usage.md#link-to-the-same-page-in-another-language) shows the links it builds.

**Two smaller changes:**

- **A page not found view that calls `t()`** takes its language from the query, the header or the default, because no route matched. For `/es/missing` it used to be Spanish.
- **A language without translation files** no longer throws "Translation files not found." on the first `t()`. The page shows the keys, such as `common.read_more`. `LangException::translationsNotFound()` is deprecated, so remove a `catch` that waits for it.

### 25. Column names in SQL criteria

This concerns models on the SQL adapter. Applications on SleekDB can skip it.

**OR groups in a query with a join.** A column without a table name now belongs to the model's own table, as it already did in `criteria()`. Give every column of the joined table its table name:

```php
// before
$eventModel
    ->joinTo($userEventModel)
    ->criterias([
        ['title', '=', 'Music'],
        ['user_id', '=', 1],
    ]);

// after
$eventModel
    ->joinTo($userEventModel)
    ->criterias([
        ['title', '=', 'Music'],
        ['user_events.user_id', '=', 1],
    ]);
```

A name you miss gives a database error such as `Unknown column`, not wrong rows. See [Joining related models](packages/database/usage.md#joining-related-models).

**Exact names on PostgreSQL.** The column names of a `#=#` criteria, and of a criteria with a `db()->expression()` value, are now quoted, and PostgreSQL reads a quoted name exactly as it is written. If the column in the database is `createdat`:

```php
// before
$eventModel->criteria('createdAt', '>=', db()->expression('NOW()'));

// after
$eventModel->criteria('createdat', '>=', db()->expression('NOW()'));
```

On every database, a word of SQL such as `CURRENT_DATE` is now read as a column name in these two places. Write it in the expression instead: `criteria('started_at', '<=', db()->expression('CURRENT_DATE'))`.

**Lists for `IN` and `NOT IN`.** A list with a nested array, such as `[1, [2, 3]]`, throws a `DatabaseException`. It used to search for the text `Array` without an error.

### 26. Query results on SleekDB

This concerns models on SleekDB, the default database of the starter project. Your code stays the same, but two kinds of queries return other rows than before.

**OR groups next to other conditions** can return fewer rows. Take this query:

```php
$eventModel->criterias(
    [
        ['title', '=', 'Music'],
        ['title', '=', 'Design'],
    ],
    ['country', '=', 'Ireland']
);
```

It used to return the music events of every country, because the last condition applied only to `Design`. Now it returns the music and design events in Ireland. On a model with `SoftDeletes`, such a search no longer returns deleted records.

**Values with special characters**, such as `john@example.com` or `What?`, are found by `criteria()` and `criterias()`. A dot or a question mark was enough to find nothing. In a `LIKE` value, write `\%` and `\_` to search for a real `%` and `_`.

The framework now requires `rakibtg/sleekdb` 2.14 or newer. This matters only when your own `composer.json` holds it at an older version.

### 27. The demo templates and `ModuleManager`

This concerns scripts and code that generate modules from the demo templates or use `ModuleManager` directly, and the `install:demo` command of a project created before 3.2. Modules you already generated keep working.

**The demo templates are renamed.** `DemoWeb` is now `DemoWebMulti` and `DemoApi` is now `DemoApiMulti`: the same blog, with several authors, sign-up and comments. The old names fail with "Template `DemoWeb` does not exist":

```bash
php qt module:generate Web --template=DemoWebMulti --with-assets --yes
```

New are `DemoWebSingle` and `DemoApiSingle`, the same blog with one author and without sign-up or comments; see [The demo project](getting-started/demo.md).

**`ModuleManager::create()` replaces `writeContents()` and `addModuleConfig()`,** which are removed, as is the `ModuleManager::DEFAULT_TEMPLATE` constant:

```php
// 3.1
$manager->writeContents();
$manager->addModuleConfig();

// 3.2
$manager->create();
```

`create()` never overwrites a module. A script that generated a module over a folder that was already there now stops with "The directory `<path>` already exists": remove the folder first. See the [`create()` contract](packages/module/contracts.md#create-void) for every refusal.

**`php qt install:demo` in a project created before 3.2** is the project's own command, in `shared/Commands/DemoCommand.php`, and still names the old templates. In that file:

1. Replace `'DemoApi'` with `'DemoApiMulti'` and `'DemoWeb'` with `'DemoWebMulti'`.
2. On MySQL, PostgreSQL or SQLite, add `'--yes' => true` to the `migration:migrate` call with `'direction' => 'down'`. Without it, the rollback waits for an answer to a question the demo's progress bar never shows.

The command then installs the same demo as before. The `--platform` and `--profile` options, and the single-author demo as the default, come with the files of the 3.2 starter project.

### 28. Check the upgrade

Update the dependencies and run the checks you already use:

```bash
composer update
vendor/bin/phpunit
composer phpstan
```

Each section above names what it replaces, so go through the ones that concern your application and look for those old names in your code. Two of them need a closer look:

- `criterias(` matters when the query has a join or, on SleekDB, when an OR group stands next to other conditions. `#=#` and `expression(` matter mostly on PostgreSQL.
- An empty value in `.env`, a key with nothing after the `=`, matters only when the key is read with `env_bool()` or `env_int()` and a default.

Finally, open a page with `app.debug` on to check the toolbar, sign in once if you use JWT, and run one `php qt` command.

## Update 3.2.2

3.2.2 changes how the View package escapes view params, so that each value is escaped once: a value a page passes on to a partial is no longer escaped a second time. See [Escaping boundary](packages/view/architecture.md#escaping-boundary). Most applications need no change.

### 1. Remove hand decoding from partials

**BREAKING:** if a partial decodes a value it got from the page, for example with `htmlspecialchars_decode()` or `html_entity_decode()`, to undo the double escaping, it now prints that value unescaped, and a script in it would run. Remove the decoding:

```php
// before
<?= htmlspecialchars_decode($post['title']) ?>

// after
<?= $post['title'] ?>
```

### 2. `raw_param()` around values passed on to a partial

Wrapping a value the page already has in `raw_param()` before passing it to a partial still works, and is no longer needed. Modules generated from `DemoWebSingle` or `DemoWebMulti` before 3.2.2 do this in their post views; you can pass the value directly:

```php
// before
<?= partial('post/partials/post-item', ['post' => raw_param($post)]) ?>

// after
<?= partial('post/partials/post-item', ['post' => $post]) ?>
```

### 3. Check the update

- open a page that shows a title with `'` or `&` in a partial, and check that it shows as typed
- run your tests and PHPStan

## Security update: 3.0.5, 3.1.4 and 3.2.1

These releases fix cross-site scripting in modules generated from the demo web templates and the `Toolkit` template, so update as soon as you can: to 3.0.5 on the 3.0 line, to 3.1.4 on the 3.1 line, or to 3.2.1 on the 3.2 line. The [security advisory GHSA-qjxr-4mpw-fvfw](https://github.com/quantum-php/framework/security/advisories/GHSA-qjxr-4mpw-fvfw) describes the problem.

Updating the framework fixes `old()`. The two template fixes reach only modules generated after the update, so make them by hand in the modules you already have.

### 1. `old()` returns its value escaped

`old()` returns what the visitor typed escaped for HTML, also the strings inside an array. Print it as it is: if a view escapes it again, for example with `htmlspecialchars(old('email'))`, or prints it in Twig with `autoescape` on, the visitor sees `&amp;` where they typed `&`. Remove that extra escaping, and in Twig print it with `|raw`. See [Old input helper](packages/http/helpers.md#old-input-helper).

### 2. The single post page of a demo web module

This applies to a module generated from `DemoWeb` (3.0 and 3.1) or from `DemoWebSingle` or `DemoWebMulti` (3.2). In `src/Controllers/PostController.php`, the `post()` action passes the whole post to the view unescaped. Pass only the content unescaped, so the title and the author name are escaped:

```php
// before
'post' => new RawParam(current($this->postService->transformData([$post]))),

// after: above setParams()
$postData = current($this->postService->transformData([$post]));
$postData['content'] = new RawParam($postData['content']);

// and in setParams()
'post' => $postData,
```

### 3. The database page of a Toolkit module

In `src/Views/partials/database-row.php`, escape each table cell, and encode the row id in the delete URL:

```php
// before
<td><?= $row->$column ?></td>

// after
<td><?= htmlspecialchars((string) $row->$column) ?></td>
```

```php
// before
'/database/delete?id=' . $row->id . '&tableName='

// after
'/database/delete?id=' . rawurlencode((string) $row->id) . '&tableName='
```

### 4. Check the update

- submit a form with a mistake in it, and check that what you typed comes back unchanged, with `&` and `"` shown as typed
- open a post whose title contains `<b>` and check that the tag is shown as text
- open a table on the Toolkit database page and delete a row

## Security update: 3.0.4 and 3.1.3

These two releases fix five security problems, so update as soon as you can: to 3.0.4 on the 3.0 line, or to 3.1.3 on the 3.1 line. The changes are the same in both. The [security advisories](https://github.com/quantum-php/framework/security/advisories) describe each problem.

Some fixes change how the framework behaves. Go through the points below before you deploy.

### 1. Write requests need a CSRF token

Every `POST`, `PUT`, `PATCH` and `DELETE` request is checked for a CSRF token, for controllers and closures. Before, a controller was checked only when it declared `$csrfVerification = true`, and a closure never was.

- **Forms** must send the token. The forms of the `DemoWeb` template already do; add `<input type="hidden" name="csrf-token" value="<?= csrf_token(); ?>">` to your own.
- **JavaScript requests** can send it in the `X-csrf-token` header.
- **APIs and webhooks** have no token. Add `->csrf(false)` to the route or its group, or their write requests fail with "CSRF Token is missing".
- **Controllers with `public bool $csrfVerification = false;`**, such as those of a generated API module, keep working. The property is deprecated, so move the setting to the route when you can. If a controller declares it as `protected` or `private`, remove it: its write requests fail with a PHP error.
- **Actions that call `csrf()->checkToken()`** must stop doing so, because the router has already used the token.

See [Csrf usage](packages/csrf/usage.md) for examples.

### 2. Remembered users sign in once more

Cookies are signed now, and a cookie set before the update has no signature. A user with a remember-me cookie signs in again.

For a cookie your own application set before the update, `cookie()->get()` returns the encrypted text, not `null` and not the old value. Check the value before you use it, and set the cookie again.

If you store an object in a cookie, store an array instead: an object comes back as `__PHP_Incomplete_Class`. See [Cookie usage](packages/cookie/usage.md).

### 3. Raw SQL in criteria uses `db()->expression()`

An array with an `fn` key is no longer written into the query as SQL. Search your code for `'fn'` and replace it:

```php
// before
$eventModel->criteria('started_at', '>=', ['fn' => 'NOW()']);

// after
$eventModel->criteria('started_at', '>=', db()->expression('NOW()'));
```

With an expression, with `#=#` and in an OR group, the column must be a plain `column` or `table.column`. Anything else, such as `DATE(created_at)`, throws a `DatabaseException`; write such a query with `Database::query()`. See [Compare with an SQL expression](packages/database/usage.md#compare-with-an-sql-expression).

### 4. JSONP callbacks must be function names

`response()->jsonp()` throws an `HttpException` when the callback is not a JavaScript function name, such as `handleData` or `app.handlers.done`.

### 5. Objects in asymmetric encryption

`crypto_decode()` with `CryptorType::ASYMMETRIC` no longer rebuilds objects. Encrypt an array instead. See [Data that comes from outside](packages/encryption/helpers.md#data-that-comes-from-outside).

### 6. Check the update

- submit a form, and send a write request to each API and webhook route
- sign in with "remember me", close the browser and open the site again
- search your code for `'fn'`, `#=#`, `jsonp(` and `checkToken(`

## Upgrading from 3.0 to 3.1

3.1 raises the PHP minimum, moves some dependencies to newer lines and reworks parts of the internals. Each section below says what changed, what to do about it, and where no action is needed.

### 1. Platform and dependencies

**PHP 8.1 or newer.** An application on PHP 8.0 stays on 3.0.x. Check `php -v`, the `php` constraint in your `composer.json` (`^8.1`) and the PHP versions your CI runs.

**Symfony 6.4.** `symfony/console`, `symfony/var-dumper` and `symfony/var-exporter` are on the `^6.4` line. Commands that extend `Quantum\Console\CliCommand` need no change. A class in your application that extends a Symfony class directly may need Symfony 6's stricter return types.

**`psr/log` 2 or 3.** The framework accepts both, so an application that uses `psr/log` 3 (for example through Monolog 3) can now install it. The nine PSR-3 methods of `Quantum\Logger\Logger` declare `string|Stringable $message`. A class that extends `Logger` and overrides them needs no change when its parameter has no type or is `string|Stringable`. PHP rejects an override that narrows the type, for example to `string`, and it did before as well.

**Return types.** `Quantum\HttpClient\ResponseHeaders` declares `offsetGet()`, `current()` and `key()` as `mixed`, and `Quantum\Session\Adapters\Database\DatabaseHandler::gc()` as `int|false`, because PHP 8.1 expects them. A subclass that overrides these methods must declare compatible return types. `gc()` also returns the number of deleted sessions now; it returned `0` after any successful delete.

**No action needed:** private properties that are only set in the constructor are `readonly` now, so subclasses are unaffected, and `ErrorHandler` registers closures instead of array callables. Only a test that reads the registered handler back from PHP sees the difference.

### 2. OpenAPI documentation is written as attributes

The `DefaultApi` and `DemoApi` module templates describe the API with PHP attributes (`#[OA\Get(...)]`) instead of `@OA\...` docblock annotations, and the framework no longer requires `doctrine/annotations`. Modules you generate from 3.1 on need nothing. See [OpenAPI resource generation](cli/code-generation.md#openapi-resource-generation) for what `install:openapi` produces.

An existing module still has `@OA` docblocks in `Controllers/OpenApi`. A `spec.json` that was already generated keeps being served. Generating a new one from those docblocks fails with `Required @OA\PathItem() not found`, because swagger-php reads docblock annotations only when `doctrine/annotations` is installed. Do one of these:

- convert the annotations to attributes, or
- keep them and run `composer require doctrine/annotations`.

Converting is mechanical. A nested annotation becomes a named argument of its parent, `{...}` becomes `[...]`, and `=` becomes `:`:

```php
// before
/**
 * @OA\Get(
 *     path="/api/status",
 *     summary="Get status",
 *     @OA\Response(response=200, description="Success")
 * )
 */
abstract public function status();

// after
use OpenApi\Attributes as OA;

#[OA\Get(
    path: '/api/status',
    summary: 'Get status',
    responses: [
        new OA\Response(response: 200, description: 'Success'),
    ]
)]
abstract public function status();
```

Several nested responses, parameters or properties go in one list (`responses: [...]`, `parameters: [...]`, `properties: [...]`). A single `@OA\JsonContent`, `@OA\Schema` or `@OA\RequestBody` is passed as one `new OA\...(...)` to `content`, `schema` or `requestBody`.

### 3. Deprecations are logged, not thrown

Quantum's error handler used to turn every reported PHP error into an `ErrorException`, deprecations too. On PHP 8.1 and newer, that meant a library calling a deprecated function could stop a request. Now a deprecation (`E_DEPRECATED` or `E_USER_DEPRECATED`) is logged as a warning, `<message> in <file>:<line>`, and the script goes on. Notices, warnings and other errors still throw.

You do not need to change anything, but check your log after the upgrade: deprecations from your own code and your dependencies show up there as warnings. A test that expects a deprecation to throw an `ErrorException` must be updated. The [Tracer contracts](packages/tracer/contracts.md#error-conversion-contract) describe the rule.

### 4. `Hook` is replaced by `Event`

If your code calls `hook()`, it needs three renames and a clean-up. The names changed, and so did a few rules:

```php
// before
hook()->on('user.registered', function ($args) {
    // ...
});
hook()->fire('user.registered', ['user' => $user]);

// after
event()->listen('user.registered', function (array $payload) {
    // ...
});
event()->dispatch('user.registered', ['user' => $user]);
```

- `hook()` is `event()`, `on()` is `listen()` and `fire()` is `dispatch()`. No aliases remain.
- Delete `shared/config/hooks.php`: event names no longer need to be registered, and the file is not read. Dispatching a name nobody listens to does nothing. An empty name throws `EventException`.
- A listener always receives one array, which is empty when `dispatch()` got no payload. A hook listener received `null` in that case.
- Listeners stay registered after `dispatch()` and run on every dispatch. A hook listener ran once and was removed. If a listener must run only once, guard it with a flag inside the listener.
- Register listeners in a `helpers/` file of the project or of a module, which loads early enough to catch the framework's own events. See [Event usage](packages/event/usage.md#where-to-register-listeners).
- The debugger constant `Debugger::HOOKS` is `Debugger::EVENTS`, the debugbar tab is `events` and lists only events that have listeners, and the unused `hooks_dir()` helper is gone.

### 5. `Quantum\Loader` is removed

`Setup` moved to the config package, and the loading itself moved to the packages that own it. The constructor of `Setup` is unchanged, so for most code the upgrade is one import:

```php
// before
use Quantum\Loader\Setup;

// after
use Quantum\Config\Setup;

config()->import(new Setup('config', 'payments'));
```

- A required config file that is missing throws `ConfigException` (there is no `LoaderException` any more). To load a file only when it exists, use `config()->importIfExists(new Setup(...))`, which returns `false` for a missing file.
- Config paths resolve from the application base directory, not from the working directory of the process, so a command run from another folder finds the same files.
- `Environment::load()` takes no argument. It reads `shared/config/env.php` and the matching `.env` file, and reports a missing file with `EnvException`. Remove a `new Setup(...)` argument if you call it yourself.
- No action needed for the helper files: the boot loads the component, app and module helpers directly.

See the [Config package](packages/config/overview.md) for the loading rules.

### 6. The app boots and runs through pipelines of stages

The web and the console app now run their boot and their runtime as a `Quantum\App\Pipeline` of stages. If your entry point goes through `AppFactory`, nothing changes:

```php
AppFactory::create(AppType::WEB, $baseDir)->start();
```

The sections below matter only if you create an adapter yourself, write your own boot stage, import one of the moved classes or build an `AppContext`. [App architecture](packages/app/architecture.md) explains the model.

**Boot is its own step.** The adapter constructors only store the context, and `AppFactory` calls `boot()` right after creating the adapter. When you create an adapter yourself, call `boot()` before `start()`:

```php
$adapter = new WebAppAdapter($context);
$adapter->boot();
$adapter->start();
```

**Moved and removed classes.** Update your imports:

| 3.0 | 3.1 |
| --- | --- |
| `Quantum\App\Adapters\WebAppAdapter` | `Quantum\App\Adapters\Web\WebAppAdapter` |
| `Quantum\App\Adapters\ConsoleAppAdapter` | `Quantum\App\Adapters\Console\ConsoleAppAdapter` |
| `Quantum\App\Stages\InitHttpStage`, `LoadModulesStage` | `Quantum\App\Adapters\Web\Stages\Boot\...` |
| `Quantum\App\Stages\LoadAppConfigStage`, `LoadEnvironmentStage`, `LoadHelpersStage`, `SetupErrorHandlerStage` | `Quantum\App\Stages\Boot\...` |
| `Quantum\App\BootPipeline` | `Quantum\App\Pipeline` |
| `Quantum\App\Contracts\BootStageInterface` | `Quantum\App\Contracts\StageInterface` |
| `AppAdapter`, `WebAppTrait`, `ConsoleAppTrait` | removed: the adapters implement `AppInterface` directly |

**Custom stages.** A stage implements `StageInterface` and names the context it works with in its class docblock. The type is checked by PHPStan only, so the method signature stays the same. `MyStage` stands for a stage of your own:

```php
// before
class MyStage implements BootStageInterface
{
    public function process(AppContext $context): void
    {
        // ...
    }
}

(new BootPipeline([new MyStage()]))->run($context);

// after
/**
 * @implements StageInterface<AppContext>
 */
class MyStage implements StageInterface
{
    public function process(AppContext $context): void
    {
        // ...
    }
}

(new Pipeline([new MyStage()]))->run($context);
```

A stage that calls `$context->stop()` ends the run, and an optional closing stage, the second argument of `Pipeline`, runs last.

**`AppContext`.**

- Its constructor takes the app type as a third, required argument: `new AppContext($baseDir, $container, AppType::WEB)`. `AppFactory` passes it for you.
- `getRequest()`, `getResponse()` and `getRoutes()` are gone from `AppContext`. In a web stage use `WebContext::getRequest()` and `WebContext::getRoutes()` (`WebContext::getResponse()` is the response about to be sent). Elsewhere use `request()` and `response()`.
- It gained `getType()`, `stop()`, `isStopped()`, `getExitCode()` and `setExitCode()`. To ask which app is running, use `is_web_app()` and `is_console_app()`.

### 7. The console boots in explicit steps

`php qt` boots as a pipeline now (see the previous section). Most commands run exactly as before. Check the cases below if you have your own commands in `shared/Commands` or you touched the console adapter.

**A command that changes `.env`.** The console no longer makes the environment writable for every command. A command that calls `environment()->updateRow()` must call `setMutable(true)` first, otherwise it throws `EnvException::environmentImmutable()`. `core:key` and the Toolkit installer already do it themselves.

```php
// before
public function exec(): void
{
    environment()->updateRow('FEATURE_X', 'on');
}

// after
public function exec(): void
{
    environment()->setMutable(true);
    environment()->updateRow('FEATURE_X', 'on');
}
```

**Getting the Symfony application.** `ConsoleAppAdapter::createApplication()` is gone. The boot registers the application in the container, so get it from there:

```php
use Symfony\Component\Console\Application;

$application = Di::get(Application::class);
```

**A broken `.env`.** The console no longer decides by the `core:env` command name. With a missing or malformed `.env`, the framework commands that set `$requiresEnvironment` to `false` (`core:env`) and Symfony's `list` and `help` still run, and every other command stops with the error of the environment file. Your own commands need no change and keep the default (`true`). With a valid `.env`, `core:env` now runs the full boot. [Commands without a working environment](cli/qt-command-line-tool.md#commands-without-a-working-environment) explains the rule.

**No action needed:** your commands are registered last, after the environment and the config load, so their constructors can use `env()` and `config()`.

### 8. The debug toolbar reads its data when it renders

Packages no longer write into the debugger while a request runs. The logger, the mailer, the database layer and the view each keep their own state, and the toolbar collects it when it renders. If you only use `debugbar()->addToStoreCell()` to add your own entries, nothing changes. Check the cases below if you wrote a custom mailer adapter, built a `View` yourself, or read the toolbar's tabs. [Debugger architecture](packages/debugger/architecture.md#where-each-tabs-data-comes-from) lists where each tab's data comes from.

**A custom mailer adapter.** `MailerInterface` gains `getTransportLog(): array`, which `MailerTrait` implements. An adapter that implements the interface without the trait must add the method:

```php
public function getTransportLog(): array
{
    return $this->transportLog;
}
```

See [Transport log](packages/mailer/contracts.md#transport-log) for what the log holds.

**The logger's `message` adapter.** In debug mode the web app's logger keeps its messages in memory (`getMessages()`) instead of writing them into the debugger store, and it ignores the `tab` key of the log context. A message logged with a tab is listed in the `messages` tab, and `debugbar()->getStoreCell('messages')` returns only what you wrote there directly.

**The `View` constructor.** `View::__construct()` no longer takes a `Debugger`. It is `(Renderer, AssetManager, ViewCache)`. Code that gets the view through `view()` or `ViewFactory` is unaffected. `View::getViewFile()` returns the last view rendered with `render()`.

**Tabs on first write.** `InitDebuggerStage` (`Quantum\App\Stages\InitDebuggerStage` in 3.0) is removed from the web boot, and the debugger store creates a tab on its first write. Remove the stage from a custom boot pipeline. Code that wants all the tabs up front calls `debugbar()->initStore()`. The `events` tab lists the listeners registered when the toolbar renders, so listeners added later in the request, for example in a controller, are listed too.

**New limits.** The `message` adapter keeps the last `logging.message.limit` messages, and a mailer cuts its transport log to the last `mailer.transport_log_limit` lines at the start of each send. Both default to `1000`, and `0` keeps everything. Add the keys to `shared/config/logging.php` and `shared/config/mailer.php` only if you want another value; see the [`message` adapter](packages/logger/adapters.md#message) and the [transport log](packages/mailer/contracts.md#transport-log).

**The console logs to files in debug mode.** The in-memory `message` adapter is used by the web app only. In debug mode the console logs to the adapter you configured, or the one you ask for, so a command's log lines are written instead of lost.

### 9. The Lang configuration selects an adapter

Lang can now translate through DeepL or Google Translate, so `default` in `shared/config/lang.php` selects the adapter, and the fallback locale moved to `default_locale`. The unused `enabled` toggle is gone:

```php
// before
return [
    'enabled' => true,
    'supported' => ['en', 'es'],
    'default' => 'en',
    'url_segment' => 1,
];

// after
return [
    'supported' => ['en', 'es'],
    'default' => 'file',
    'default_locale' => 'en',
    'url_segment' => 1,
];
```

- `default` is the adapter: `file` (translation files, the behavior you had), `deepl` or `google_translate`. A missing value throws a `LangException`.
- `default_locale` is the language used when none is detected. It holds what `default` held before.
- `url_segment` stays in 3.1. 3.2 removes it, see [The language in the URL is the `@lang` token](#24-the-language-in-the-url-is-the-lang-token).
- Remove `enabled`. `Lang::isEnabled()` is removed too, because it no longer affected anything; delete the calls.
- Translation files load on first use now, not during the web boot.

The starter project's `shared/config/lang.php` already has the new shape. For the DeepL and Google Translate sections, see [Translate with DeepL or Google Translate](packages/lang/usage.md#translate-with-deepl-or-google-translate).

### 10. Redirect back with `back()`

3.1.1 adds `back()`, which sends the visitor back to the page they came from. Nothing breaks and there is nothing to change. Where your code writes `redirect(get_referrer() ?? base_url())`, you can use `back()` instead: it also refuses a referrer from another site. Modules generated from 3.1.1 use it; modules you generated before keep their code.

See [Redirecting back](packages/http/response.md#redirecting-back).

### 11. Constant classes became enums

3.1.1 turns six constant classes into PHP enums: `ReservedKeys`, `AuthKeys`, `Pagination` and, in `Quantum\Database\Enums`, `Type`, `Key` and `Relation`. The table actions of `Table` move to a new `TableAction` enum. **This is a breaking change.** An application that only writes `Relation::BELONGS_TO`, `Type::INT` or `Key::INDEX` keeps working, because the case names and values are the same. Code that treats these names as plain text needs a small change.

An enum case is not its value. Where you need the text, read `->value`, and where text comes from outside, turn it into a case with `from()` or `tryFrom()`:

```php
$schema[AuthKeys::USERNAME->value];

$relation = Relation::tryFrom('hasOne');
```

What to check:

- **A case used as an array key, compared with text, or passed to a `string` parameter** needs `->value`. Code that reads the constants of `AuthKeys` with `ReflectionClass::getConstants()` uses `AuthKeys::cases()`.
- **`Table::setAction()` and `Table::addIndex()`** take only the enum, `TableAction` and `Key`. A number or text such as `addIndex('name', 'unique')` throws a `TypeError`; write `Key::UNIQUE`.
- **`Table::CREATE`, `Table::ALTER`, `Table::DROP` and `Table::RENAME`** are removed. Use `TableAction::CREATE`, `TableAction::ALTER`, `TableAction::DROP` and `TableAction::RENAME`, see [Supported table actions](packages/database/schema-builder.md#supported-table-actions).
- **The `type` of a model relation** must be a `Relation` case. `'type' => 'hasOne'` is rejected, see [the relation type contract](packages/model/contracts.md#the-relation-type-is-a-relation-case).
- **Column types need no change.** `addColumn()`, `modifyColumn()` and `Column` accept a `Type` case or the type as text, so `Type::INT` and `'integer'` both work, see [Column types](packages/database/schema-builder.md#column-types).
- **`Pagination`** keeps its four names (`PAGINATION_CLASS`, `PAGINATION_CLASS_ACTIVE`, `PER_PAGE`, `PAGE`), read with `->value`, for example `Pagination::PER_PAGE->value`. The numbers `FIRST_PAGE_NUMBER`, `MINIMUM_PAGE_ITEMS_COUNT` and `EDGE_PADDING` moved to `PaginationLimit`, where they are constants read without `->value`.
- **A subclass** that overrides `Table::setAction()` or `Table::addIndex()` must declare the enum types, and one that overrides `Table::addColumn()`, `Table::modifyColumn()` or the `Column` constructor must declare `Type|string`.

The adapter types, `StatusCode`, `ContentType`, `Env` and `ExitCode` stay constant classes in 3.1. 3.2 turns them into enums, see [More constant classes are enums](#20-more-constant-classes-are-enums).

### 12. Typed `.env` and config values

Everything in `.env` is text, so `'debug' => env('DEBUG', true)` stores the string `'false'` when `.env` says `DEBUG=false`. 3.1.2 adds readers that convert the value where you read it: `env_bool()` and `env_int()` for `.env`, and `config()->getBool()` and `config()->getInt()` for config values. Your config keeps working without them; use them in new config files. See [Reading booleans and numbers](packages/environment/usage.md#reading-booleans-and-numbers) for `.env` and [the same section for config](packages/config/usage.md#reading-booleans-and-numbers).

The framework itself now reads its own settings this way, which changes two cases:

- **A whole-number setting that is not a whole number throws.** `view_cache.ttl`, `mailer.transport_log_limit`, `lang.url_segment` and `logging.message.limit` used to turn text such as `abc` into `0`; now they throw a `ConfigException`. Fix the value in your config or `.env`.
- **A setting set to `null` gets its default.** `app.debug`, `resource_cache`, `view_cache.ttl`, `view_cache.minify`, `mailer.mail_trap`, `mailer.transport_log_limit`, `lang.url_segment` and `logging.message.limit` read `null` as missing, where it used to mean `0` or `false`.

The 3.1.2 starter project reads `debug`, `resource_cache` and the SMTP and Redis ports with `env_bool()` and `env_int()`. If you copy those lines into your project, `env_int()` rejects an empty value, so a `.env` with `MAIL_PORT=` empty throws when the mailer config loads: set it to a number, for example `MAIL_PORT=25`.

### 13. The hierarchy flag of `Setup` is deprecated

`Quantum\Config\Setup` always looks for a module's config file first and then falls back to `shared/config`. Turning that fallback off is deprecated and will be removed in 3.2.0: passing the third argument, `$hierarchical`, to the constructor, and calling `setHierarchy()`, raise `E_USER_DEPRECATED`, which is logged as described in [section 3](#3-deprecations-are-logged-not-thrown). Nothing changes in behavior.

If you passed the argument only to reach the `module` argument after it, name the module instead:

```php
// before
new Setup('config', 'app', true, 'Admin');

// after
new Setup('config', 'app', module: 'Admin');
```

See [Config Setup](advanced-features/configuration.md#config-setup).

### 14. `cacheable()` takes effect

`cacheable()` on a route or a group had no effect in 3.0 and 3.1.1: only the global `resource_cache` switch decided whether a page was cached. From 3.1.2 the route setting wins for its route. If your routes already call `cacheable()`, check that you still want it: `cacheable(true)` now caches the page even when `resource_cache` is off, and its TTL replaces `view_cache.ttl`. See [Per-route caching](packages/resourcecache/overview.md#per-route-caching).

### 15. Other changes in 3.1.2

- **Modules generated from 3.1.2 need the 3.1.2 starter project files.** The `DemoWeb` and `DemoApi` templates read their texts from topic files such as `auth.php` and `posts.php` in `shared/resources/lang/<lang>`, not only from `common.php`, and their config uses `env_bool()` and `env_int()`. Copy the lang files from the 3.1.2 starter project before you generate one of these modules. Modules you generated before keep their code and keep working.
- **A class that extends `LocalFileSystemAdapter` and overrides `glob()`** must declare its return type, `array|false`.
- **New:** `RouteBuilder::patch()` declares a `PATCH` route, next to `get()`, `post()`, `put()` and `delete()`. Nothing to change.

### 16. Check the upgrade

Update the dependencies and run the checks you already use:

```bash
composer update
vendor/bin/phpunit
composer phpstan
```

Each section above names what it replaces, so go through the ones that concern your application and look for those old names in your code.

Finally, smoke-test one web request and one `php qt` command, with `app.debug` on and off, and read your log for the deprecation warnings from [section 3](#3-deprecations-are-logged-not-thrown).

## Upgrading from 2.x to 3.0

This part summarizes the required changes when upgrading Quantum projects from 2.x to 3.0.

### 1. Platform Requirements

- Minimum PHP version is now `8.0`.
- PHP `7.4` and older are no longer supported.

If you are upgrading an early 3.0 project, re-check your runtime before troubleshooting application code. The current framework and starter project both target the PHP 8 runtime line.

### 1.1 Notes For 3.0.3

If you are already on an earlier `3.0.x` release and moving to `3.0.3`, the main upgrade checks are:

- verify the runtime is on PHP 8
- verify any Twig-based rendering setup still matches your installed Twig package, because Twig is now treated as an optional renderer dependency
- re-check local and CI environments if they were previously pinned around the older PHP 7.4 baseline

### 2. Route and Middleware Response Contract

3.0 enforces explicit `Quantum\Http\Response` returns.

- Route handlers must return `Response`.
- Middleware `apply()` must return `Response`.
- `redirect()` and `redirectWith()` now return `Response` and should be returned by caller.

Before:

```php
$route->get('home', function ($response) {
    $response->html('ok');
});
```

After:

```php
$route->get('home', function (): Quantum\Http\Response {
    return response()->html('ok');
});
```

### 3. Request and Response Access

`Request` and `Response` are now instance-based in runtime flow.

- Use `request()` and `response()` helpers.
- Remove assumptions based on static facade behavior.

### 4. Dependency Injection Is Stricter

- `Di::get()` no longer auto-registers dependencies.
- Dependencies must be explicitly registered before retrieval.

Typical pattern, where `SomeService` stands for a service of your own:

```php
if (!Di::isRegistered(SomeService::class)) {
    Di::register(SomeService::class);
}

$service = Di::get(SomeService::class);
```

### 5. Renamed Base Classes

Update references:

- `Quantum\Service\QtService` -> `Quantum\Service\Service`
- `Quantum\Middleware\QtMiddleware` -> `Quantum\Middleware\Middleware`
- `Quantum\Migration\QtMigration` -> `Quantum\Migration\Migration`
- `Quantum\Console\QtCommand` -> `Quantum\Console\CliCommand`

### 6. Environment API Changes

- `Environment` is no longer a static singleton.
- Use `environment()` helper and methods like `isProduction()`, `isTesting()`, `isStaging()`, `isDevelopment()`, `isLocal()`.

### 7. Model and DB Behavior Updates

- `DbModel` fetch methods now return new model instances instead of mutating current model.
- `create()` resets model state before insert flows.
- DB-generated primary keys are synced back after save.

### 8. Router and Execution Changes

- Middleware ordering is prepend-based (later middleware wraps earlier).
- Route name uniqueness is validated at build time.
- Legacy implicit controller resolution paths were removed.

### 9. Upgrade Verification Checklist

After code changes, run:

```bash
vendor/bin/phpunit
composer phpstan
composer cs:check
```

Then smoke-test:

- Authentication routes
- Redirect/error flows
- Middleware validation branches
- Pagination and model fetch flows
