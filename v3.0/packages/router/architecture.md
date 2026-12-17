# Router Architecture

Router runs in three stages: build, match, dispatch.

## 1) Build

`RouteBuilder` collects module route closures and produces a route collection.

At this stage, module-level prefix configuration is applied to routes.

The builder also receives the route tokens. The framework gives it one, `@lang`, with the languages of `lang.supported`, so the `lang` config is loaded before the routes are built. This happens in the same way for a web request, `php qt route:list` and `php qt install:openapi`.

A segment such as `@lang` is compiled into an expression that matches only those values. Any other segment that starts with `@`, such as `@john`, is plain text.

## 2) Match

`RouteFinder` scans routes in registration order.

Matching rules that affect usage:

- first matching route wins
- method and URI must both match
- query string is ignored for route matching

The matched route keeps the token values apart from the parameters. For the route `@lang?/post/[uuid=:any]` and the URL `/es/post/abc`:

```php
request()->getMatchedRoute()->getParams();   // ['uuid' => 'abc']
request()->getMatchedRoute()->getTokens();   // ['lang' => 'es']
```

Only the parameters are used as action arguments. That is why adding a language to a route does not change the signature of its action.

## 3) Dispatch

`RouteDispatcher` executes either:

- a closure handler, or
- a controller action

If `__before()` / `__after()` hooks exist on the controller, they run around the action.

## Group model

Groups are a route-definition convenience. They are not a separate runtime route type.

Use groups to:

- organize related routes
- apply shared metadata by chaining after `group(...)`

```php
$route->group('auth', function ($route) {
    $route->get('login', 'AuthController', 'showLogin');
    $route->post('login', 'AuthController', 'login');
})->middlewares(['Guest']);
```

## Route metadata

Route objects can carry metadata consumed by other packages:

- name
- module
- group
- prefix
- middlewares
- cache settings
- rate-limit settings
