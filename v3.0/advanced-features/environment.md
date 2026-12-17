# Environment Management

The Quantum PHP Framework uses an environment-based configuration system to manage settings for different stages of the application lifecycle (e.g., development, production, testing).

## Choosing the environment

Picture the same code deployed twice: once on a staging server, once in production. Each server needs its own database, keys and debug setting, but the code must not change between them. So the server tells the application which environment it is in, and the application loads the matching `.env` file.

The environment name comes from the first of these that is set:

1. `--env=<name>` on a `php qt` command
2. `APP_ENV` from the real environment of the process, set by the web server, the container or the shell
3. `app_env` in `shared/config/env.php` (deprecated, see [Moving from `shared/config/env.php`](#moving-from-sharedconfigenvphp))
4. `production`

The name decides the file:

- `production` loads `.env`
- any other name loads `.env.<name>`, for example `.env.staging` or `.env.local`

With nothing set, the application runs as `production` and loads `.env`, so a single server needs no setup at all. An empty value, such as `APP_ENV=`, counts as not set.

A name that contains `/`, `\`, `..` or a null byte is rejected with "The environment name `<name>` is not valid.", because the name becomes part of a file name. When the file of the chosen environment does not exist, loading stops with "The file `.env.staging` not found."

`APP_ENV` cannot be set inside a `.env` file: it decides which `.env` file is read, so it has to come from outside.

On your own machine, a quick way to try another environment:

```bash
php qt serve --env=staging
```

This runs the development server with `.env.staging`. `--env` works on every `php qt` command.

## Creating the file of an environment

Each environment needs its own `.env` file before it can run. `core:env` creates it from `.env.example`, and `core:key` gives it an application key:

```bash
php qt core:env --env=staging
php qt core:key --env=staging
```

The first command copies `.env.example` to `.env.staging`, the second writes `APP_KEY` into `.env.staging`. Then fill in the values of that environment, such as the database settings, and the environment is ready to use.

`core:env` creates the file of the environment the application would load, chosen in the same order as above: with `APP_ENV=staging` set and no `--env`, it also creates `.env.staging`, and with nothing set it creates `.env`. When the file already exists, `core:env` asks before it overwrites it; `--yes` skips the question. See [`core:env`](../packages/console/built-in-commands.md#coreenv) for all its options.

## Setting `APP_ENV` on a server

Set `APP_ENV` where the server starts PHP. Only `production` needs no setting.

### Nginx and PHP-FPM

Pass it as a FastCGI parameter in the site configuration:

```nginx
location ~ \.php$ {
    include fastcgi_params;
    fastcgi_param APP_ENV staging;
    fastcgi_pass unix:/run/php/php-fpm.sock;
}
```

Or set it in the PHP-FPM pool, for example `/etc/php/8.2/fpm/pool.d/www.conf`:

```ini
env[APP_ENV] = staging
```

PHP-FPM starts its workers with an empty environment by default (`clear_env = yes`), so an `APP_ENV` exported in the server's shell or in systemd does not reach PHP. Use one of the two settings above, or set `clear_env = no` in the pool.

### Apache

In the virtual host, or in `.htaccess` when the host allows it:

```apache
SetEnv APP_ENV staging
```

### Docker

```bash
docker run -e APP_ENV=staging my-app
```

In `docker-compose.yml`:

```yaml
services:
  app:
    image: my-app
    environment:
      APP_ENV: staging
```

With a PHP-FPM image, the `clear_env` note above applies.

### Kubernetes

In the container of the pod spec, or from a ConfigMap:

```yaml
env:
  - name: APP_ENV
    value: staging
```

### The command line

Pass `--env` to the command. It works the same in every shell:

```bash
php qt migration:migrate --env=staging
```

`APP_ENV` works too. In Bash you can set it for one command, `APP_ENV=staging php qt migration:migrate`; in PowerShell, `$env:APP_ENV = "staging"` sets it for the rest of the session.

`php qt serve` hands the chosen environment to the development server it starts, so the pages it serves run in the same environment as the command.

## Moving from `shared/config/env.php`

A project can also choose its environment in `shared/config/env.php`:

```php
return [
    'app_env' => 'staging',
];
```

The file still works as a fallback, after `--env` and `APP_ENV`, but it is deprecated and will be removed in 3.3.0. In debug mode, while the file exists, the application logs a deprecation warning once its error handler is set up: in the application log for `php qt` commands, and in the debug bar for web requests.

To move away from it:

1. Delete `shared/config/env.php`.
2. Where the project runs in another environment than `production`, set `APP_ENV` as shown in [Setting `APP_ENV` on a server](#setting-app_env-on-a-server).

Projects created from the starter project for 3.2 do not contain the file.

## Lifecycle and Loading

The `Environment` service implements a "one-shot" loading pattern.

### `load()`

- **One-shot**: Once the environment is loaded, subsequent calls to `load()` are no-ops.
- **Initialization**: It chooses the environment name as described in [Choosing the environment](#choosing-the-environment), checks that the matching `.env` file exists (`EnvException` otherwise), loads the variables, and marks the environment as loaded.
- The boot does this for you; you call it yourself only in custom bootstraps or tests.

### `env(string $key, $default = null)`

This helper function provides access to environment variables.

- **Contract**: You must call `load()` before accessing any variables via `env()`. If the environment has not been loaded yet, calling `env()` will throw an `EnvException`.
- **Typed values**: values from `.env` are text. To read a boolean or an integer, use `env_bool()` and `env_int()`; see [Reading booleans and numbers](../packages/environment/usage.md#reading-booleans-and-numbers).

> **Warning**: In long-lived processes (like workers, daemons, or some test suites), be aware that once `load()` is executed, the environment state is fixed. Reloading variables requires the process or the service state to be reset.

## Server Accessor Contract

The `Server` class provides a controlled gateway to the server state.

### Metadata Accessor Details

| Method | Behavior Contract |
| :--- | :--- |
| `protocol()` | Returns `https` if `HTTPS` is truthy/not `off` OR `SERVER_PORT` is `443`; defaults to `http`. |
| `contentType(true)` | Returns `CONTENT_TYPE` but strips all characters after the first `;` (e.g., `application/json; charset=UTF-8` becomes `application/json`). |
| `getAllHeaders()` | Normalizes `HTTP_*` keys by removing the prefix, converting underscores to hyphens, and forcing lowercase. |
| `acceptedLang()` | Extracts the first language from `HTTP_ACCEPT_LANGUAGE` and returns only the first two characters in lowercase. |
| `ip()` | Precedence: `HTTP_CLIENT_IP` -> `HTTP_X_FORWARDED_FOR` -> `REMOTE_ADDR`. |

> **Proxy/Security Caveat**: The `ip()` method trusts headers provided by the client (proxies/load balancers). In production environments, ensure your entry point configures the application to support only trusted proxies.

```php
use Quantum\Environment\Environment;
use Quantum\Di\Di;

$env = new Environment();
$env->load();

Di::set(Environment::class, $env);

// Access a variable
$dbHost = env('DB_HOST', 'localhost');
```

## What to read next

After environment loading behavior, continue with:

- [Configuration](configuration.md)
- [Request Lifecycle](request-lifecycle.md)
- [Modules](../core-concepts/modules.md)
