# Di Usage

This package gives you two main workflows:

- register a binding and resolve a shared instance with `get()`
- create a fresh object graph on demand with `create()` or `autowire()`

## Register an interface binding

Use `register()` when application code depends on an interface or abstract class name. `MailerInterface` and `SmtpMailer` stand for an interface and a class of your own.

```php
use App\Contracts\MailerInterface;
use App\Services\SmtpMailer;
use Quantum\Di\Di;

Di::register(SmtpMailer::class, MailerInterface::class);

$mailer = Di::get(MailerInterface::class);
```

`get()` returns the same shared instance on later calls for `MailerInterface::class`.

`register()` checks the pair before it stores it: the class must be a `MailerInterface`. A class that does not implement the interface is refused at once, not when a page first asks for the mailer:

```php
Di::register(ReportBuilder::class, MailerInterface::class);
// DiException: The `App\Services\ReportBuilder` is not instance of `App\Contracts\MailerInterface`.
```

The same check applies to the bindings in a module's `config/dependencies.php`. The module loader registers them during the web boot, so a wrong pair there stops the boot.

## Create a class without pre-registration

Use `create()` when you want a fresh instance and do not need shared caching. `ReportBuilder` stands for a class of your own.

```php
use App\Services\ReportBuilder;
use Quantum\Di\Di;

$builderA = Di::create(ReportBuilder::class);
$builderB = Di::create(ReportBuilder::class);
```

`$builderA` and `$builderB` are different objects.

Because `create()` auto-registers missing classes against themselves, this works even when `ReportBuilder` was not registered earlier.
That self-registration persists in the container registry, so a later `Di::get(ReportBuilder::class)` call will succeed and start returning a shared instance for that class key.

## Seed a prebuilt instance

Use `set()` when you already have an object and want the container to return it later. `ClockInterface` stands for an interface of your own, and `FakeClock` for a test double of it.

```php
use App\Contracts\ClockInterface;
use App\Testing\FakeClock;
use Quantum\Di\Di;

Di::set(ClockInterface::class, new FakeClock());

$clock = Di::get(ClockInterface::class);
```

The current implementation has two gotchas:

- you cannot call `set()` twice for the same abstract once an instance already exists
- the abstract key must be a real class or interface name

Also, `set()` seeds only the runtime container entry. If you clear the container with `Di::resetContainer()`, the seeded object is removed and future `get()` calls fall back to the registered concrete binding.

## Autowire a callable

`autowire()` prepares the arguments for a closure or array callable.

```php
use App\Contracts\MailerInterface;
use Quantum\Di\Di;

$args = Di::autowire(
    function (MailerInterface $mailer, string $subject = 'Hello') {
        return [$mailer, $subject];
    },
    ['Weekly digest']
);
```

The returned `$args` array contains the resolved mailer instance plus the manual subject argument.

You still invoke the callable yourself:

```php
$result = (function (MailerInterface $mailer, string $subject = 'Hello') {
    return [$mailer, $subject];
})(...$args);
```

If you pass a class-string array callable such as `[Handler::class, 'run']`, `autowire()` only reflects the method signature. It does not create a `Handler` instance or perform the method call for you.

## Understand argument precedence

The container fills the parameters of a constructor or callable one by one, from left to right. The manual `$args` are positional: the resolver does not match them by parameter name, and each parameter that takes one leaves the rest for the parameters after it. When the router calls a controller action, the route values are these `$args`, so the rules below decide which parameter gets `$postUuid` and which gets a service.

### Class parameters come from the container

If a parameter type is registered in the container, the shared instance is injected. If the type is not registered but names an instantiable class, the container creates it.

An object you pass yourself comes first, when it is an object of that class. So you can hand a constructor a specific instance:

```php
$builder = Di::create(ReportBuilder::class, [new FakeClock()]);
```

With a constructor `__construct(ClockInterface $clock)`, `ReportBuilder` gets the `FakeClock` even when `ClockInterface` is bound to another class. A passed `null`, or an object of another class, does not replace the container's object; it is left for the next parameter.

### Scalar values are positional

Untyped parameters and built-in types such as `string` and `int` take the next manual argument as it is:

```php
$args = Di::autowire(
    function (string $name, int $count) {},
    ['cache', 3]
);
```

### A class parameter takes only an object that fits

Some class parameters cannot come from the container: an interface without a binding, an abstract class, an enum. Such a parameter takes the next manual argument only when it fits the type, that is an object of that class, or `null` when the type allows it. A route value never fits, so it stays in line for the parameter it belongs to:

```php
$args = Di::autowire(
    function (?ClockInterface $clock, string $postUuid) {},
    ['postUuid' => '28a6d22f']
);
// [null, '28a6d22f']
```

With no binding for `ClockInterface` and without the `?`, the call throws a `DiException` for `$clock`, see [When nothing fills a parameter](#when-nothing-fills-a-parameter). An enum parameter takes a case, not its value as text: `CacheType $type` takes `CacheType::FILE`, and `'file'` does not fit. `self` and `parent` stand for the class that declares the method and its parent, so the container fills them like any other class.

### Union and intersection types

A parameter can name several classes. `MailerInterface|NotifierInterface $sender` accepts either, `ReaderInterface&WriterInterface $stream` needs an object that is both, and a DNF type such as `(ReaderInterface&WriterInterface)|null` combines the two. `NotifierInterface`, `ReaderInterface`, `WriterInterface`, `FileStream` and `SendmailMailer` stand for interfaces and classes of your own. The container fills such a parameter in this order:

1. The next manual argument, when it fits the type.
2. Otherwise the one class the container can build: a registered class, or an instantiable one. For an intersection, a class counts only when the object it gives, an instance put in with `set()` or else one of the registered class, is every part, for example `ReaderInterface` registered to a `FileStream` class that implements both interfaces.
3. When the container can build more than one of them, it throws `DiException::ambiguousParameter()`. It does not pick one by the order you wrote them in. Narrow the type to the class the code needs, or pass the object. A union of two concrete classes, such as `SmtpMailer|SendmailMailer`, always has two classes the container can build, so it needs the object passed.
4. When it can build none, the default value, then `null` when the type allows it. Otherwise it throws `DiException::parameterNotResolvable()`.

The container is asked before the default, as for a single class: `MailerInterface|NotifierInterface|null $sender = null` receives the `SmtpMailer` registered for `MailerInterface` when `NotifierInterface` has no binding, just as `?MailerInterface $sender = null` does. Several candidates are refused even when the type allows `null` or has a default, because `null` would hide a choice the container cannot make.

A union with a built-in member other than `null`, such as `int|Post $id` or `Post|false $post`, where `Post` stands for a class of your own, is a value parameter: it never comes from the container and takes the next manual argument as it is.

### When nothing fills a parameter

A required parameter that gets no value from the container, no manual argument and no default, and whose type does not allow `null`, throws `DiException::parameterNotResolvable()`. The message names the parameter, the method or closure, and the type:

```text
The parameter `$clock` of `App\Services\ReportBuilder::__construct` with the type `App\Contracts\ClockInterface` cannot be resolved.
```

A closure is named `{closure}`, after its class when it is declared in one. An untyped parameter, or one whose type allows `null`, receives `null` instead.

### Array parameters capture the remaining args

If a parameter is typed as `array`, it receives the full remaining manual argument list.

```php
$args = Di::autowire(
    function (array $payload) {},
    ['a' => 1, 'b' => 2]
);
```

In the current implementation, `$payload` becomes the remaining `$args` array exactly as held by the resolver.

## Handle circular dependencies early

If class graphs reference each other in a loop, resolution fails with `DiException::circularDependency(...)`.

Example shape:

- `A` depends on `B`
- `B` depends on `A`

The exception message includes the chain that was being resolved.

## Reset state in tests or isolated runs

Use:

- `Di::resetContainer()` to clear shared instances but keep bindings
- `Di::reset()` to clear both bindings and shared instances

`reset()` is the stronger reset and is usually the safer option for test isolation.

## Caveats

- `get()` fails for unknown abstractions; it does not auto-register them.
- `autowire()` does not accept string callables or invokable objects.
- Shared instances are container-scoped. If the app context changes containers, later `Di::...` calls follow the new container.
