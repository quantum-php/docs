# Router Helpers

Use these helpers during a request when you need matched-route metadata.

## Current route helpers

```php
$current = current_route();
$params = route_params();
$name = route_name();
$prefix = route_prefix();
$cache = route_cache_settings();
```

Common helpers:

- `current_route()`
- `route_pattern()`
- `route_params()`
- `route_param(string $name)`
- `route_tokens()`
- `route_token(string $name)`
- `route_name()`
- `route_prefix()`
- `route_uri()`
- `route_method()`
- `route_cache_settings()`
- `current_middlewares()`
- `current_controller()`
- `current_action()`
- `route_callback()`
- `current_module()`

## Route token helpers

A route such as `@lang?/post/[uuid=:any]` has a parameter, `uuid`, and a token, `lang`. Each kind has its own helpers. For `/es/post/abc`:

```php
route_params();        // ['uuid' => 'abc']
route_param('uuid');   // 'abc'

route_tokens();        // ['lang' => 'es']
route_token('lang');   // 'es'
```

Give the name without the `@`. An optional token that the URL leaves out is still listed, with the value `null`. For `/post/abc`:

```php
route_tokens();        // ['lang' => null]
route_token('lang');   // null
```

On a route without tokens, or when no route matched, `route_tokens()` returns an empty array and `route_token('lang')` returns `null`.

The request object has the same values: `request()->getRouteTokens()` and `request()->getRouteToken('lang')`.

`route_token('lang')` is what the URL says. For the language the page is shown in, use [`current_lang()`](../lang/helpers.md#current_lang).

## Route lookup helpers

```php
$route = find_route_by_name('dashboard', 'Admin');
$exists = route_group_exists('auth', 'Admin');
```

## Module namespace helper

```php
$baseNamespace = module_base_namespace();
```

## Usage boundary

These helpers are request-scoped.

Call them from controllers, middleware, or request-time view logic.
`current_module()` returns `null` until the request object is registered, which makes it a safe presence check during bootstrap-adjacent code.
The rest are best used once routing has already matched the request.
