# Di Contracts

This page summarizes the runtime contracts exposed by the Di package.

## Registration contracts

### Concrete classes must be instantiable

`DiRegistry::register()` rejects a concrete class when either of these is true:

- the class does not exist
- the class exists but `ReflectionClass::isInstantiable()` returns `false`

That means interfaces, abstract classes, and traits cannot be used as concrete targets.

### Abstract keys must be real class-like names

When you register or set an abstract key explicitly, that key must already exist as a class or interface.

The package does not support arbitrary string service identifiers.

### The concrete must be an instance of the abstract

`register($concrete, $abstract)` and `registerDependencies()` refuse a concrete class that is not an instance of the abstract, through `is_a($concrete, $abstract, true)`, with `DiException::notInstanceOf(...)`.

### Duplicate registrations are not replaced

A registry key can only be registered once. Re-registering the same abstract throws `DiException::dependencyAlreadyRegistered(...)`.

`registerDependencies()` is slightly softer: it silently skips keys that already exist.

## Instance contracts

### `has()` and `isRegistered()` mean different things

- `isRegistered($abstract)` checks whether a binding exists in `DiRegistry`
- `has($abstract)` checks whether a shared instance already exists in `DiContainer::$container`

A dependency can be registered without being instantiated, and an instance can exist only after resolution or `set()`.

### `set()` validates type compatibility

`set($abstract, $instance)` requires the instance to satisfy the abstract via `is_a($instance, $abstract)`.

If not, it throws `DiException::invalidAbstractDependency(...)`.

### `set()` does not overwrite existing instances

If the container already holds an instance for the abstract key, `set()` throws `DiException::dependencyAlreadyRegistered(...)`.

The `$override` parameter does not change this part of the behavior.

### `$override` only affects registry collisions

When `$override` is `false`, `set()` also refuses to insert an instance if the abstract already has a registry binding.

When `$override` is `true`, that registry collision check is skipped.
This does not rewrite the stored binding in `DiRegistry`; it only seeds the runtime container with the supplied object. If you later call `resetContainer()`, that seeded instance is removed and the container falls back to the original registered concrete.

## Resolution contracts

### `get()` requires prior registration

`get()` throws `DiException::dependencyNotRegistered(...)` when the abstract is unknown to the registry.

Unlike `create()`, it does not auto-register the class.

### `create()` self-registers missing classes

`create()` calls `register($dependency)` when the dependency is not already registered.

That means plain instantiable classes can be created without an explicit boot-time registration step.
It also means the binding stays in the registry after the fresh instance is returned, so a later `get($dependency)` call can reuse that self-registration and start returning a shared instance for the same class key.

### Shared caching is keyed by abstract name

When `get()` resolves `FooInterface::class` to `FooService::class`, the cached instance is stored under `FooInterface::class`, not under the concrete class name.

A separate abstract key pointing to the same concrete class would get its own cached instance unless you seed the container manually.

### A passed object wins over the container

When a parameter type is a single class that is registered or instantiable, the resolver takes the next manual argument if it is an object of that class. Otherwise it injects the class from the container, and the manual argument, a `null` included, stays for the next parameter.

### A class parameter takes only a manual argument that fits

A class, interface or enum parameter that the container cannot fill takes the next manual argument only when it is an object of that type, or `null` when the type allows it. Otherwise the argument stays for the next parameter. Untyped parameters, built-in types and unions with a built-in member other than `null` take the next argument as it is.

### Union, intersection and DNF types

A parameter whose type has only classes, interfaces and `null` is filled in this order: a manual argument that fits, the one class the container can build, the default value, `null` when allowed. When the container can build more than one, the resolver throws `DiException::ambiguousParameter(...)`, also when the type allows `null` or has a default. See [Union and intersection types](usage.md#union-and-intersection-types).

### Array-typed parameters receive all remaining args

For an `array` parameter, the resolver returns the remaining `$args` array as-is.

It does not shift one array element.

### Required parameters are never filled with `null`

When the resolver cannot produce a value from the container or the manual args, it returns:

1. the default value, if present
2. `null`, if the parameter is untyped or its type allows `null`
3. otherwise it throws `DiException::parameterNotResolvable(...)`, naming the parameter, the method or closure and the type

## Callable contracts

### `autowire()` returns arguments only

`autowire()` prepares an argument list and returns it. The caller is responsible for invoking the callable.

### Only closures and array callables are accepted

These are accepted for argument resolution:

- `function () {}`
- `[$service, 'handle']`
- `[Handler::class, 'run']`

Class-string array callables are only practical when the target method is static or when you use the reflected signature and then invoke the method yourself on an instance. The container does not instantiate the target object for you.

These are rejected by the current implementation:

- `'strlen'`
- invokable objects such as `new Handler()` with `__invoke()`

Rejected callable shapes throw `DiException::invalidCallable(...)`.

## Reset contracts

### `resetContainer()` preserves bindings

`resetContainer()` clears only cached shared instances and the active circular-dependency map.

Registered bindings remain available.

### `reset()` clears everything

`reset()` calls both `DiRegistry::reset()` and `resetContainer()`.

After `reset()`, the container behaves like a fresh empty container.

## Exception messages

The package defines dedicated messages for:

- unregistered dependencies
- duplicate dependencies
- non-instantiable concretes
- invalid abstract dependencies
- circular dependency chains
- invalid callable input
- parameters that cannot be resolved
- parameters that match more than one dependency

A binding whose concrete is not an instance of its abstract uses the shared `notInstanceOf()` message.

All package-level validation errors use `Quantum\Di\Exceptions\DiException`.
