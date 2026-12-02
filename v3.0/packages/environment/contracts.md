# Environment Contracts

`Quantum\Environment\Environment` implements `Quantum\Environment\Contracts\EnvironmentInterface`, which declares its public methods: `setMutable()`, `load()`, `getAppEnv()`, the five `is...()` checks, `getValue()`, `getBool()`, `getInt()`, `hasKey()`, `getRow()` and `updateRow()`. The `environment()` helper still returns the `Environment` class, which adds three public methods outside the interface: `setAppEnv()`, `resolveAppEnv()` and `getEnvFileName()`.

Beyond the interface, the package has a few strong code-level contracts.

## Load-before-read contract

`Environment::getValue()` throws `EnvException::environmentNotLoaded()` until `load()` has completed.

That means this is invalid:

```php
$value = env('APP_NAME');
```

unless the application bootstrap has already loaded the environment.

`hasKey()` and `getRow()` do not enforce the same guard. They read directly from the internal cache and simply behave as if the store is empty before load.

## Typed reader contract

`getBool()` and `getInt()` read through `getValue()`, so they throw `EnvException::environmentNotLoaded()` until `load()` has completed. For how to use them, see [Reading booleans and numbers](usage.md#reading-booleans-and-numbers).

```php
public function getBool(string $key, bool $default = false): bool;
public function getInt(string $key, int $default = 0): int;
```

- a key that is missing, empty (`KEY=`) or written without a value (`KEY` with no `=`) is not set and returns the default
- `getBool()` returns `true` for `true`, `1`, `on` and `yes`, ignoring letter case, and `false` for every other value, including `false`, `0`, `off` and `no`
- `getInt()` returns the number for whole-number text such as `587`, and throws `EnvException::invalidValue()` for any other text, such as `abc` or `1.5`
- `getValue()` and `env()` are not affected and keep returning the raw value

The `.env` readers and the config readers differ on purpose. A `.env` file is outside input and often incomplete, so `env_bool()` and `env_int()` are forgiving: a missing or empty value returns the default, or `false` and `0`. Config files belong to the application, so `config()->getBool()` and `config()->getInt()` without a default state a required key, and throw `ConfigException::missingKey()` when it is not set. See the [config readers](../config/contracts.md#typed-reader-contract).

## One-shot load contract

`Environment::load()` returns immediately when `$loaded` is already `true`.

This is not a reload API. It is a first-load-only initializer.

## Environment selection contract

The order in which `load()` chooses the environment name is explained in [Choosing the environment](../../advanced-features/environment.md#choosing-the-environment). Three methods let code take part in that choice:

```php
public function setAppEnv(string $appEnv): Environment;
public function resolveAppEnv(): string;
public function getEnvFileName(string $appEnv): string;
```

- `setAppEnv()` sets the name to load, ahead of `APP_ENV` and `shared/config/env.php`, `production` included. It must be called before `load()`; after `load()` it throws `EnvException::environmentAlreadyLoaded()`. The console boot calls it with the value of `--env`.
- `resolveAppEnv()` returns the name `load()` uses: the one given with `setAppEnv()`, else `APP_ENV`, else `app_env` in `shared/config/env.php`, else `production`. It neither loads nor checks the name. After `load()` it returns the loaded name.
- `getEnvFileName()` returns the file of a name: `.env` for `production`, `.env.<name>` otherwise. It throws `EnvException::invalidEnvironmentName()` for an empty name and for one that contains `/`, `\`, `..` or a null byte.

`php qt core:env` uses `resolveAppEnv()` and `getEnvFileName()` to create the file of the environment the application loads.

## File existence contract

After choosing the target file name, `Environment::load()` checks `file_exists(...)` on `App::getBaseDir() . DS . $envFile`.

If the file is missing, it throws `EnvException::fileNotFound($envFile)`. A missing `shared/config/env.php` is not an error: without it and without `APP_ENV`, the environment is `production`.

The package does not silently skip missing environment files.

## Mutability contract

`updateRow()` requires two preconditions:

- `setMutable(true)` must have been called
- the environment must already be loaded

If mutability is off, the method throws `EnvException::environmentImmutable()`.

If loading has not happened yet, it throws `EnvException::environmentNotLoaded()`.

For a key that exists, `updateRow()` replaces only the key and its value, keeps a comment after the value, and writes the new value as it is given. A line it cannot find in the form the value was read is left unchanged; the forms it finds are listed under [Mutation model](architecture.md#mutation-model). It never writes an empty file: when the replacement fails, it throws `EnvException::fileNotFound()`.

## Environment-name contract

The environment predicate helpers are exact string comparisons:

- `isProduction()` checks for `production`
- `isStaging()` checks for `staging`
- `isDevelopment()` checks for `development`
- `isTesting()` checks for `testing`
- `isLocal()` checks for `local`

Any other valid environment name is still accepted by `load()`, but all five helpers return `false`. Before `load()`, and while no name is set, they report `production`.

## `Server` accessor contracts

`Server` exposes convenience methods with fixed precedence and normalization rules.

### Protocol detection

`protocol()` returns `https` when either of these is true:

- `HTTPS` is present and not equal to `off` after lowercasing
- `SERVER_PORT == 443`

Otherwise it returns `http`.

### Content type parsing

`contentType()` returns raw `CONTENT_TYPE` by default.

`contentType(true)` strips everything after the first `;`, so:

```text
application/json; charset=UTF-8
```

becomes:

```text
application/json
```

### AJAX detection

`ajax()` returns `true` only when `HTTP_X_REQUESTED_WITH`, after lowercasing, is exactly `xmlhttprequest`.

### IP precedence

`ip()` resolves the first non-null value in this order:

1. `HTTP_CLIENT_IP`
2. `HTTP_X_FORWARDED_FOR`
3. `REMOTE_ADDR`

This is a simple precedence check. The method does not parse forwarded IP lists and does not validate trusted proxies.

### Accepted language parsing

`acceptedLang()` takes the first comma-separated entry from `HTTP_ACCEPT_LANGUAGE`, trims it, then returns the first two lowercase characters.

Examples:

- `en-US,en;q=0.9` -> `en`
- `fr` -> `fr`

## Error contract

The package defines five local exception factories in `EnvException`:

- `environmentImmutable()`
- `environmentNotLoaded()`
- `environmentAlreadyLoaded()`, raised by `setAppEnv()` after `load()`
- `invalidEnvironmentName()`, raised by `getEnvFileName()`, and so by `load()`, for a name that is not safe as part of a file name
- `invalidValue()`, raised by `getInt()` and `env_int()` for text that is not a whole number

It also calls `fileNotFound(...)`, inherited from the shared base exception layer, when the selected `.env` file is absent, and from `updateRow()` when the file cannot be read or the replacement fails.
