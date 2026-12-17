# Module Usage

## Load enabled module routes

Use `ModuleLoader` when you need the route closures for the modules currently enabled in `shared/config/modules.php`.

```php
use Quantum\Module\ModuleLoader;

$loader = new ModuleLoader();
$routes = $loader->loadModulesRoutes();

foreach ($routes as $module => $defineRoutes) {
    $defineRoutes();
}
```

What to expect:

- disabled modules are skipped
- enabled modules without a route file raise an exception during loading
- each module route file returns a closure rather than an array or other value

For development tooling or long-lived processes, use a fresh `ModuleLoader` after editing module config, dependency files, or route files so the next read uses the updated definitions.

## Read module dependencies

```php
use Quantum\Module\ModuleLoader;

$loader = new ModuleLoader();
$dependencies = $loader->loadModulesDependencies();
```

This returns one merged dependency map across enabled modules.

Use `getModuleDependencies('Blog')` when you need the bindings declared by one module.

## Scaffold a new module

```php
use Quantum\Module\ModuleManager;

$manager = new ModuleManager(
    moduleName: 'Blog',
    template: 'DefaultWeb',
    enabled: true,
    withAssets: true,
);

$manager->create();
```

`create()` checks that the module is new, copies the template into `modules/Blog`, and adds `Blog` to `shared/config/modules.php`. If any of that fails, it removes what it copied, so a failed run leaves no half-made module behind.

## Choose templates carefully

Use a template name that exists under `src/Module/Templates`.

Examples available in the package:

- `DefaultApi`
- `DefaultWeb`
- `DemoApiSingle`
- `DemoApiMulti`
- `DemoWebSingle`
- `DemoWebMulti`
- `Toolkit`

If the template directory is missing, module generation stops before any files are copied.

## Copy assets when the template ships an assets directory

`withAssets` makes the manager copy `Templates/<Template>/assets` into `public/assets/<ModuleName>`.

That is useful for web-facing templates such as `DefaultWeb`, `DemoWebSingle`, or `Toolkit`.

When a template has no `assets` directory, leave `withAssets` set to `false`.

## Handle a module that already exists

`create()` never overwrites a module. When the name or the prefix is taken, or the module's folder is already there, it stops before it writes anything and throws `ModuleException`:

```php
use Quantum\Module\Exceptions\ModuleException;

try {
    $manager->create();
} catch (ModuleException $e) {
    // A module or prefix named `Blog` already exists
    // The directory `.../modules/Blog` already exists
    echo $e->getMessage();
}
```

A folder left over from a module you removed counts too: delete or rename it, then create the module again. The full list of refusals is in the [`create()` contract](contracts.md#create-void).

## Common reminders

- `ModuleLoader` registers dependencies in its constructor, so instantiating it also updates the DI container.
- Disabled modules are skipped for dependency registration.
- `create()` writes the files and updates `shared/config/modules.php` in one call.
- Generated files in a template's `src/` tree receive placeholder replacement, and generated PHP files use the current module base namespace from `request()`.
