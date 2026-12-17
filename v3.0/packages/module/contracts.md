# Module Contracts

## `ModuleLoader`

### `__construct()`

- resolves a filesystem service through `FileSystemFactory::get()`
- immediately registers merged module dependencies with the DI container

Treat construction as a boot step, not passive object creation.

### `loadModulesRoutes(): array<string, Closure>`

Returns route-definition closures keyed by module name.

Contract rules:

- reads module config lazily if it is not cached yet
- includes modules whose `enabled` option is truthy
- raises an exception when an enabled module has no `routes/routes.php`
- raises an exception when a route file returns something other than a `Closure`
- reuses cached route closures on later calls from the same loader instance

### `loadModulesDependencies(): array<string, string>`

Returns a merged dependency map for enabled modules.

Contract rules:

- includes modules whose `enabled` option is truthy
- missing dependency files are treated as empty
- non-array dependency files are treated as empty
- later modules override earlier dependency keys
- the loader instance reuses cached dependency data for each module

### `getModuleConfigs(): array`

Returns the raw `shared/config/modules.php` payload after loading it.

The returned array is cached on the loader instance, so a fresh loader is the cleanest way to pick up config edits made later in the same process.

## `ModuleManager`

### Constructor

```php
new ModuleManager(string $moduleName, string $template, bool $enabled, bool $withAssets = false)
```

Inputs:

- `moduleName` — directory name under `modules/` and config key in `shared/config/modules.php`
- `template` — template directory name under `src/Module/Templates`
- `enabled` — stored into generated module config
- `withAssets` — whether to also copy the template's `assets/` tree

### `create(): void`

Creates the module in one call: it checks that the module is new, copies the template, and adds the module to `shared/config/modules.php`.

It writes nothing and throws `ModuleException` when:

- `shared/config/modules.php` is missing: "Config not found for a module"
- another module in `shared/config/modules.php` has the same name, or uses the new module's lowercase name as its prefix: "A module or prefix named `<ModuleName>` already exists"
- another module already has the prefix the new module would get: the message names that module, "A module or prefix named `<OtherModule>` already exists". Two modules from the `DemoWebSingle` or `DemoWebMulti` templates both get an empty prefix, so a project can have only one of them.
- the folder `modules/<ModuleName>`, or with `withAssets` the folder `public/assets/<ModuleName>`, already exists: "The directory `<path>` already exists"

When the copy or the registration fails, it removes `modules/<ModuleName>` and, with `withAssets`, `public/assets/<ModuleName>` again, whatever the error, and rethrows it. It fails when:

- the template directory is missing, or `withAssets` is set and the template has no `assets` directory: "Template `<Template>` does not exist"
- a directory cannot be listed, or a copied file is missing afterwards: "Module creation incomplete: missing files."
- `shared/config/modules.php` cannot be written: "Failed to update the module config file"

The new module options are:

- `enabled` => constructor value
- `prefix` => `''` for `DemoWebSingle` and `DemoWebMulti`, otherwise `strtolower($moduleName)`

### File rewrite behavior

`create()` rewrites the whole `shared/config/modules.php` file using exported PHP.

That means:

- existing formatting is not preserved
- the config file should keep returning a valid PHP array after each write

## Exceptions exposed by the package

`ModuleException` covers the main user-visible failures:

- module config file missing
- module route file missing
- template missing
- duplicate module name or prefix
- module or assets directory already there
- module directory missing after the copy
- module config file not written
- directory listing failure
- incomplete file creation

Handle these exceptions at the point where you bootstrap or scaffold modules so startup and code generation issues surface clearly.
