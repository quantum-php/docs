# Console Contracts

This page covers the behavior you can rely on when building on the Console package.

## Custom command contract

A custom command should extend `Quantum\Console\CliCommand` and implement `exec()`:

```php
use Quantum\Console\CliCommand;

class SendReportsCommand extends CliCommand
{
    protected ?string $name = 'reports:send';
    protected ?string $description = 'Send pending reports';

    public function exec(): void
    {
        $this->info('Sending reports...');
    }
}
```

Contract:

- `exec()` is the command body
- command metadata is declared through properties, not constructor arguments
- input and output helpers are available only during `exec()`

## Argument and option declaration contract

Arguments use this shape:

```php
protected array $args = [
    ['module', 'required', 'The module name'],
];
```

Options use this shape:

```php
protected array $options = [
    ['force', 'f', 'none', 'Force execution'],
    ['path', 'p', 'optional', 'Custom path'],
];
```

Rules:

- argument entries are interpreted as `[name, mode, description]`
- option entries are interpreted as `[name, shortcut, mode, description, default?]`
- unsupported modes are silently ignored by the base class
- `getArgument()` and `getOption()` return an empty string when the key is missing

## Prompt contract

Use `confirm($message)` when the command should ask before destructive or overwrite-heavy work.

Contract:

- the prompt format is `message [y/N]`
- the default answer is `No`
- commands that add a `--yes` option usually skip the prompt themselves; the base class does not do that automatically

## Output contract

The helper methods write formatted lines directly to Symfony output:

- `output()` plain line
- `info()` green/info-style line
- `comment()` comment-style line
- `question()` question-style line
- `error()` error-style line, which also marks the command as failed (see [Exit status contract](#exit-status-contract))

The package does not buffer or structure output for later inspection.

## Exit status contract

A deploy script or a CI job only sees the exit status, so a command that reports an error also fails the process.

- a run in which `exec()` calls `error()` exits with status `1`
- a run without such a call exits with status `0`, including an early `return` after `info()` or `comment()`
- `error()` does not stop the command: `return` after it when nothing else should run
- each run starts clean, so a command object that failed once can succeed the next time
- use `comment()` for a warning that must not fail the command
- an exception thrown from `exec()` fails the process too
- when a command runs another command's `run()` method, it gets that command's status back and decides itself what to do with it; a failure there does not fail the caller

## Discovery contract

`CommandDiscovery::discover()` returns only metadata for command classes it can instantiate immediately.

Practical consequences:

- avoid required constructor parameters in commands meant for discovery
- avoid expensive constructor work when possible
- discovery is best for registration, listing, or help screens, not for lazy dependency setup
