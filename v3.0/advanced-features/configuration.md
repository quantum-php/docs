# Configuration

## Overview

The Quantum PHP Framework provides a powerful and flexible Configuration system that manages application settings across different environments and modules.

The configuration system loads, merges, and manages settings using a layered approach with support for environment overrides, file imports, and dot-notation access.

## Key Features

- Centralized storage of all configuration data using a dot-accessible data container.
- Loading and importing config files with collision detection.
- Access, set, remove, and flush config values at runtime.
- Support for environment-specific configurations.
- One shared store through the `config()` helper, managed by Quantum's Dependency Injection (DI) container.

## Configuration Loading

The `Config` class loads configuration files described by a `Quantum\Config\Setup` and keeps the result in memory. Paths resolve from the application base directory, not from the process's working directory.

## API Methods

- `load(Setup $setup)`: Load all configuration files.
- `import(Setup $setup)`: Import additional config files.
- `importIfExists(Setup $setup)`: Import a config file only when it exists; returns `false` otherwise.
  - *Note:* The `filename` defined in the `Setup` object is strictly used as the top-level key for the imported data. `Config::import()` always structures imported data as `[$fileName => $data]`. Empty or `null` filenames are not supported and will result in implicit namespacing under an empty or null key; always provide a unique, non-empty filename to ensure proper access and collision detection.
- `get(string $key, $default = null)`: Retrieve a config value.
- `has(string $key)`: Check if config key exists.
- `set(string $key, $value)`: Set or overwrite config value.
- `delete(string $key)`: Remove a config key.
- `flush()`: Clear all loaded config data.
- `all()`: Retrieve all config values as an array (a copy).
- `section(string $key)`: Retrieve the values under a key as a read-only `ConfigSection`, the shape adapters receive their settings in.

## Environment Support

Configurations can be environment-specific by loading different files or values based on environment variables.

## Usage Examples

```php
// Retrieve a config value
$appName = config()->get('app.name', 'Quantum Application');

// Set a config value at runtime
config()->set('mailer.smtp.host', 'smtp.example.com');

// Check if config key exists
if (config()->has('database.default')) {
    // Do something
}
```

Other framework components frequently use the config system to determine behavior, such as routing prefixes, mail settings, logging verbosity, caching backends, and more.

## Best Practices

- Organize config files per module for maintainability.
- Use environment overrides to separate dev, staging, and production configurations.
- Avoid hardcoding values in code; prefer config injection.
- When using `import()`, always provide a unique, non-empty filename in `Setup` to ensure data is correctly accessible and to prevent naming collisions. `Config::import()` wraps the imported payload in the form `[$fileName => $data]`.

```php
use Quantum\Config\Setup;

// Guardrail example for safe import
$setup = new Setup('path/to/config', 'unique_filename');

config()->import($setup);
```

## Config Setup

The `Quantum\Config\Setup` class acts as a descriptor for file loading.

- **Module Defaulting**: When the `Setup` constructor is called without specifying a `module`, it implicitly defaults to `request()->getCurrentModule()`.
  *Note:* In CLI or custom non-web contexts, this behavior may resolve configuration unexpectedly based on the current request state. For deterministic results, it is recommended to pass the `module` explicitly to the `Setup` constructor, as a named argument:

  ```php
  $setup = new Setup('config', 'app', module: 'Admin');
  ```

### Path Resolution Table

When loading configurations, the framework resolves file locations using the following hierarchy:

| Lookup Priority | Path Resolution Logic | Casing Behavior |
| :--- | :--- | :--- |
| **1. Module Path** | `modules/{module}/{pathPrefix}/{fileName}.php` (`{pathPrefix}/{fileName}.php` under the base directory when there is no module) | Preserves case |
| **2. Shared Fallback** | `shared/{lower(pathPrefix)}/{fileName}.php` | `pathPrefix` is forced to lowercase |
| **3. Package Default** | the `defaultFile` of the `Setup`, when one is given | Used as given |

The first two paths are relative to the application base directory, and the shared fallback is always on. The first file found is used, and the others are not read. When none of them exists, `load()` and `import()` throw a `ConfigException`, and `importIfExists()` returns `false`.

## Package Defaults

A new application does not need a config file for every package. Eleven framework packages bring their own default config, and use it whenever the application has no file of the same name:

| Config | Package | Default file in the framework |
| :--- | :--- | :--- |
| `cache` | Cache | `src/Cache/config/cache.php` |
| `captcha` | Captcha | `src/Captcha/config/captcha.php` |
| `cors` | Cors | `src/Cors/config/cors.php` |
| `fs` | Storage | `src/Storage/config/fs.php` |
| `lang` | Lang | `src/Lang/config/lang.php` |
| `logging` | Logger | `src/Logger/config/logging.php` |
| `mailer` | Mailer | `src/Mailer/config/mailer.php` |
| `rate_limit` | RateLimit | `src/RateLimit/config/rate_limit.php` |
| `session` | Session | `src/Session/config/session.php` |
| `view` | Renderer | `src/Renderer/config/view.php` |
| `view_cache` | ResourceCache | `src/ResourceCache/config/view_cache.php` |

The default files live under `vendor/quantum/framework`. Do not edit them there: Composer replaces them on the next update.

### Change a default

Publish the package's default into the application, then edit the copy:

```bash
php qt config:publish Session
```

The command writes `shared/config/session.php`, and from then on the application reads its own file. To change the values for one module only, publish into that module:

```bash
php qt config:publish Session --module=Web
```

This writes `modules/Web/config/session.php`, which applies to the `Web` module. The other modules keep using `shared/config` or the default. The command's options are listed under [Package config](../cli/console-commands.md#package-config).

Four configs belong in `shared/config` only, so publish them without `--module`:

- `lang`, `logging` and `fs` are loaded while the application boots, before a module is matched, so a module's file is not read.
- `cors` is also needed for preflight requests, which are answered before a module is matched, see [Where the config comes from](../packages/cors/overview.md#where-the-config-comes-from).

A `php qt` command has no matched module, so it reads `shared/config` or the default, also when a module has its own file.

### Your file replaces the default

The framework reads one file per config: the application's file when there is one, the default otherwise. The two are not merged, so a key you delete from your copy is gone, not taken from the default. Start from the published copy and change only the values you need.

### Configs without a default

`app`, `auth`, `database` and `modules` have no package default. A new project brings `app`, `database` and `modules` in `shared/config`, and `auth` comes with the modules that use it.

## What to read next

After configuration fundamentals, continue with:

- [Environment](environment.md)
- [Dependency Injection](dependency-injection.md)
- [Modules](../core-concepts/modules.md)
