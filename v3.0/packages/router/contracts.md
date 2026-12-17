# Router Contracts

This page documents behavior you can rely on when integrating with Router.

## Route definition forms

```php
$route->get('health', function () {
    return response()->json(['ok' => true]);
});

$route->get('posts', 'PostController', 'index');
```

Contract:

- Closure route: closure handler only
- Controller route: controller + non-empty action required
- Handler return value must be `Quantum\Http\Response`

## HTTP methods

Methods are required.

`get()`, `post()`, `put()`, `patch()` and `delete()` each register a route for one HTTP method (see [Basic route definitions](../../core-concepts/routing.md#basic-route-definitions)).

`add()` accepts a pipe-delimited list (example: `GET|POST`) and normalizes values before matching.

## Naming

```php
$route->get('dashboard', 'DashboardController', 'index')->name('dashboard');
```

Contract:

- `name()` must follow a route definition
- names are unique per module
- the same name can exist in another module

## Group contracts

```php
$route->group('account', function ($route) {
    $route->get('profile', 'AccountController', 'profile');
    $route->post('avatar', 'AccountController', 'avatar')
        ->middlewares(['VerifiedUser']);
})->middlewares(['Auth']);
```

Contract:

- Nested groups are rejected
- Shared middleware/cache/rate-limit config should be chained after `group(...)`
- Route-level chaining applies only to that route

## Pattern contracts

Supported segment types:

- `:alpha`
- `:num`
- `:any`

Rules:

- explicit parameter names are alphabetic
- duplicate parameter names in one route are rejected
- optional segments resolve to `null` when absent

## Route token contracts

```php
$route->get('@lang/posts', 'PostController', 'posts');
$route->get('@lang?/post/[uuid=:any]', 'PostController', 'post');
```

Contract:

- `@lang` matches only the values of `lang.supported`, written exactly as in the config: with `es` supported, `/ES/posts` does not match
- `@lang?` also matches a URL without the segment, and its value is then `null`
- the value is in `getRouteTokens()`, never in `getRouteParams()` or the action arguments
- an empty `lang.supported` matches no language, so `@lang?/posts` matches only `/posts`
- `@lang` twice in one route throws a `RouteException`: ``Route param name `@lang` already in use``
- a supported value that is empty, is not a string or contains `/` throws a `RouteException` when the routes are built

## Dispatch contracts

For controller routes:

- the controller is instantiated directly for each dispatch, so constructor-free controllers fit best here
- target action method must exist
- controller action returns `Response`
- action parameters and `__before()` / `__after()` hook parameters are resolved through the DI container
- if `__before()` / `__after()` exist, they run around the action

## Controller request contracts

Router asks the CSRF package to validate every `POST`, `PUT`, `PATCH` and `DELETE` request before the action or closure runs, unless the route or its group is set to `csrf(false)`. Calling `csrf()` on the route builder before any route or group throws a `RouteException`.

See the [Csrf contracts](../csrf/contracts.md#route-verification-contract) for what decides whether a request is checked.

## Integration checks

Keep these contracts in mind when wiring routes:

- invalid method declarations
- incomplete controller/action definitions
- duplicate route names in one module
- nested groups
- invalid route parameter names
- the `@lang` token used twice in one route
- non-`Response` handler return values
