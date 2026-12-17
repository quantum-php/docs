# Cors

The Cors package lets a web page on another origin call your application. A browser only lets a script read a cross-origin response when the response says that origin is allowed; this package adds those Cross-Origin Resource Sharing (CORS) headers to every response, from the `cors` config.

There is nothing to call: the framework applies CORS itself, and an application that needs no rules of its own needs no config file.

## Default behavior

Without a `cors.php`, the package default applies: any origin may call the application, without cookies or authorization credentials. Every response gets:

```text
Access-Control-Allow-Origin: *
```

A preflight is told that any method is allowed, and gets back the request headers it asks for. The options and how to change them are on [Cors usage](usage.md).

## Where it runs

Before some cross-origin requests, for example a `PUT` or a request with an `Authorization` header, the browser sends a preflight: an `OPTIONS` request with an `Access-Control-Request-Method` header, asking what is allowed. Quantum answers it right away with `204 No Content`, before looking for a route.

The CORS headers are added in the last step of every web request, when the response is sent: to a preflight answer, to a matched route's response and to a not-found page. The [request lifecycle](../../advanced-features/request-lifecycle.md) shows where that step sits.

## Where the config comes from

The `cors` config is looked up like any other config: the module's `config/cors.php`, then `shared/config/cors.php`, then the package default. The first one found is used.

A preflight is answered before the route is known, so it never uses a module's `cors.php`: it gets `shared/config/cors.php` or the package default. Browsers read the allowed methods, headers and max age only from the preflight answer, so keep your CORS settings in `shared/config/cors.php`.
