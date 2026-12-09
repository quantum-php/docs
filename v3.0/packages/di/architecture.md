# Di Architecture

The Di package separates bindings, runtime instances, and the public API into three layers.

## Components

### `Di`

`Quantum\Di\Di` is a thin facade. It looks up the current `DiContainer` from `App::getContext()` and forwards the static call.

It does not store registrations or instances itself.

### `DiRegistry`

`DiRegistry` owns the binding map:

```php
private array $dependencies = [];
```

Each key is an abstract name and each value is a concrete class name.

The registry is responsible for validation during registration:

- concrete class must exist
- concrete class must be instantiable
- abstract key, when provided, must be an existing class or interface
- concrete class must be an instance of the abstract key
- abstract key cannot be registered twice

### `DiContainer`

`DiContainer` owns two runtime maps:

```php
private array $container = [];
private array $resolving = [];
```

- `$container` stores shared object instances keyed by abstract name.
- `$resolving` tracks the current dependency chain to detect circular references.

## Resolution pipeline

### 1. Binding lookup

`get()` and `create()` both end up in `resolve()`.

`resolve()` asks the registry for the concrete class behind the abstract key.

### 2. Circular dependency guard

Before instantiating anything, `resolve()` calls `checkCircularDependency()`.

If the same abstract is already in `$resolving`, the package builds a readable chain string from the current keys and throws `DiException::circularDependency(...)`.

### 3. Reflection-based construction

`instantiate()` creates a `ReflectionClass`, reads the constructor, resolves constructor parameters, and finally returns:

```php
new $concrete(...$params)
```

If the class has no constructor, it is instantiated with no arguments.

### 4. Shared vs fresh return path

`resolve()` behaves differently depending on the `$singleton` flag:

- `get()` calls `resolve(..., true)` and caches the created object in `$container`
- `create()` calls `resolve(..., false)` and skips container caching

The same binding can therefore produce either a shared instance or a fresh instance depending on which API you call.

## Parameter resolver rules

`resolveParameters()` loops over reflected parameters and delegates each one to `resolveParameter()`.

`resolveParameter()` reads the parameter type and takes one of two paths. The order each path follows, with examples, is in [Understand argument precedence](usage.md#understand-argument-precedence).

- A single named type takes the next manual argument when it is an object of that class, then asks the container, and looks at the remaining manual argument only when the container cannot fill it. A passed `null` does not replace the container's object.
- A union, intersection or DNF type of classes, interfaces and `null` takes the next manual argument when it fits, `null` included, then asks the container.

Both paths read `self` and `parent` as the class that declares the method, or its parent.

Both paths take a manual argument for a class type only when it fits, because `$args` are positional: a route value given to the wrong parameter would shift every value after it.

### Array parameters are special

When the parameter type is exactly `array`, the resolver returns the entire remaining `$args` array instead of shifting one element.

So this callable:

```php
function handle(array $payload)
```

receives every remaining manual argument as the payload array.

### Union members are checked without building them

For a union, intersection or DNF type, the resolver first lists the candidates: the member classes that are registered or instantiable, and whose object is every part of the intersection it belongs to. The class of that object is the class of the instance already in the container, put there by `get()` or `set()`, or else the concrete class in the registry. It only reads the container, the registry and reflection to do this. Building a member to see whether it works is not an option, because `create()` registers the class it builds, and that would change how later parameters resolve.

Only when exactly one candidate is left does the resolver build it, through `get()` when it is registered and `create()` otherwise, as for a single named type. A failure while building it propagates; no other member is tried.

### Required parameters fail early

When nothing fills a parameter whose type does not allow `null`, the resolver throws `DiException::parameterNotResolvable()` instead of returning `null`, so the error names the parameter, its method or closure, and its type, rather than surfacing later as a PHP `TypeError` in the call.

## Callable autowiring model

`autowire()` reflects only two callable shapes:

- `Closure`
- array callables

String callables and invokable objects are rejected by the current implementation, even though PHP itself supports them as `callable` values.

## Lifecycle boundaries

The package is container-scoped, not process-global by itself.

What feels global in application code comes from the `Di` facade reading the current app context. The real lifecycle is the lifecycle of the `DiContainer` instance attached to that context.

## Exception surface

The package raises `DiException` for its own validation failures:

- dependency not registered
- dependency already registered
- dependency not instantiable
- invalid abstract dependency
- circular dependency
- invalid callable
- parameter not resolvable
- ambiguous parameter
- a concrete that is not an instance of its abstract

Reflection and PHP type errors are not wrapped universally. Some failures can still surface as native reflection or runtime errors during construction.
