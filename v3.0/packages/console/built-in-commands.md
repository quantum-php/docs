# Console Built-in Commands

The Console package ships the framework commands used for common local development and project maintenance tasks. When one of them reports an error, it exits with status `1`, so scripts can rely on the status (see [Exit status contract](contracts.md#exit-status-contract)).

## Local development

### `serve`

Starts PHP's built-in web server against the `public` directory.

```bash
php qt serve --host=127.0.0.1 --port=8000
```

Behavior you can rely on:

- the command starts at the requested port and scans forward until it finds a free port
- it checks up to 50 ports total
- `--open` tries to open the resolved URL in the default browser
- invalid ports below `1` or above `65535` throw an error
- the server runs in the command's environment: it starts with the current environment variables and `APP_ENV` set to the chosen environment, so `php qt serve --env=staging` serves pages with `.env.staging`

Caveat: if your requested port is busy, the command may start on a later port instead of failing immediately.

### `route:list`

Builds the route collection and prints a table of registered routes.

```bash
php qt route:list
php qt route:list --module=Blog
```

Contract:

- `--module` filters routes case-insensitively by module name
- closure routes are shown as `Closure`
- controller routes are shown as `Controller@action`
- long action names are shortened in the table output
- a configured module without routes, such as a disabled one, prints "The module has no routes" and exits with status `0`; a module that is not configured is an error, "The module is not found"

## Cron and cache maintenance

### `cron:run`

Runs due cron tasks through the Cron package.

```bash
php qt cron:run
php qt cron:run --task=nightly-report --force
```

Contract:

- `--task` runs one named task instead of the full due-task scan
- `--path` overrides the configured cron directory
- `--force` bypasses normal lock protection
- a full run prints execution counts for total, executed and skipped tasks, and for locked and failed tasks when there are any
- a failed task makes the command exit with status `1`, with or without `--task`; a locked or not yet due task does not
- a cron error, such as an unknown task name, also exits with status `1`

### `cache:clear`

Clears resource cache files.

```bash
php qt cache:clear --all
php qt cache:clear --type=views
php qt cache:clear --module=blog
```

Contract:

- at least one of `--all`, `--type`, or `--module` is required
- valid cache types are `views` and `asserts`
- module matching uses configured module names
- the cache is always cleared on the local disk, whatever the default storage is
- hidden files, such as `.htaccess`, are removed from the folders being cleared; hidden files and folders directly in the cache directory, such as `.gitkeep`, are kept
- a link to a folder inside a cleared folder, a Windows junction included, is removed and its target stays as it is; a folder you clear may itself be a link, and then its contents are cleared but the hidden files directly in it are kept
- with `--all` or `--type`, a folder that cannot be read stops the command with `Unable to read the directory: <path>` and status `1`; what was removed before that stays removed
- a cache directory that does not exist yet is not an error: the command says there is nothing to clear and exits with status `0`, so a first deploy goes through
- it is an error when the cache path is a file or a link without a target, or when its parent folder is missing or cannot be entered

Caveat: the built-in type name is `asserts`, not `assets`.

## Project setup

### `core:env`

Copies `.env.example` to the file of the chosen environment: `.env` for `production`, `.env.<name>` for any other environment.

```bash
php qt core:env
php qt core:env --yes
php qt core:env --env=staging
```

Contract:

- the command requires `.env.example` in the project base directory
- it creates the file the application would load, with the environment chosen as for every command: `--env`, then `APP_ENV`, then `app_env` in `shared/config/env.php`, then `production` (see [Choosing the environment](../../advanced-features/environment.md#choosing-the-environment)); an empty `--env=` counts as not given
- if that file already exists, the command asks before overwriting unless `--yes` is passed, and the question names the file
- both files are looked up in the project base directory, not in the folder you run the command from, so the question appears wherever you start it
- an environment name that contains `/`, `\`, `..` or a null byte stops the command with "The environment name `<name>` is not valid." and nothing is written
- it runs while the chosen file is still missing, which is when it is needed

### `core:key`

Generates a random application key and stores it in the file of the chosen environment: `.env`, or `.env.<name>` with `--env` or `APP_ENV`.

```bash
php qt core:key
php qt core:key --length=32 --yes
php qt core:key --env=staging
```

Contract:

- the `--length` option controls the byte count before hex encoding
- the stored key is therefore twice the numeric length in visible characters
- if `APP_KEY` already exists and is non-empty, the command asks before replacing it unless `--yes` is passed
- a replaced key makes remember-me cookies encrypted with the old key unreadable; they are deleted on the next visit and remembered users sign in again (see [Remember-me behavior](../auth/adapters.md#remember-me-behavior))

### `install:debugbar`

Publishes the browser files of `php-debugbar/php-debugbar` into `public/assets/DebugBar/Resources`, so the debug toolbar can load its styles and scripts. Run it once in a new project, and again after an upgrade that brings a new major version of the package.

```bash
php qt install:debugbar
```

Contract:

- the files come from the package's `resources` folder, and the toolbar loads the bundled `dist/debugbar.min.css` and `dist/debugbar.min.js`
- the command counts as already installed only when both bundled files exist; otherwise it copies again, over files an older version published, and keeps files the application added there, such as `custom_debugbar.css`
- it creates `public/assets/DebugBar/Resources` when the folder is missing
- it stops with a `FileSystemException` when the package folder cannot be found or a file cannot be copied, instead of reporting success

### `install:openapi <module>`

Publishes Swagger UI assets if needed, injects an `openapi` route group into the module route file when missing, and writes `resources/openapi/spec.json` for the target module.

Use it only after the module exists and has controllers with OpenAPI attributes in `Controllers/OpenApi`. `php qt install:demo` runs it for the `Api` module when it installs the API demo. See [OpenAPI resource generation](../../cli/code-generation.md#openapi-resource-generation) for what it produces and how the documentation is written.

### `install:toolkit <username> <password>`

Sets basic-auth environment values and then scaffolds the Toolkit module by internally running `module:generate`.

## Scaffolding and migrations

### `module:generate <module>`

Creates a new module and adds it to module config.

```bash
php qt module:generate Blog --template=DefaultWeb --with-assets
```

Contract:

- `--template` defaults to `DefaultWeb`
- `--yes` controls the generated module's enabled status
- `--with-assets` installs template assets with the module
- it never overwrites a module: a taken name or prefix, or a folder that is already there, stops it before it writes anything; see [`create()`](../module/contracts.md#create-void)

### `migration:generate <action> <table>`

Creates a migration file through `MigrationManager`.

Valid actions are the same ones described by the command help: `create`, `alter`, `rename`, and `drop`.

### `migration:migrate [direction]`

Applies or rolls back migrations.

```bash
php qt migration:migrate
php qt migration:migrate down --step=1
php qt migration:migrate down --yes
```

Contract:

- default direction is `up`
- `down` asks for confirmation before the rollback: "This operation will revert all the database changes, including the data. Continue?"
- `--yes` (`-y`) answers that question in advance, so a script or another command, such as `php qt install:demo`, can roll back without a keyboard
- `--step` limits how many migrations to apply or revert
- "Nothing to migrate" exits with status `0`, so a deploy without new migrations goes through
- a wrong direction, an unsupported database driver, or a migration class that does not extend `Migration` exits with status `1`

## Version output

### `core:version`

Prints the framework version as ASCII art plus a plain confirmation line.

This command reads the version from `config('app.version')` and falls back to `UNKNOWN` when that value is missing.
