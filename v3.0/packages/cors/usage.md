# Cors Usage

## Publish the config

The package default allows any origin without credentials. To change it, publish the config into `shared/config/cors.php` and edit the copy:

```bash
php qt config:publish Cors
```

The file holds six options:

```php
return [
    'allowed_origins' => ['*'],
    'allowed_methods' => ['*'],
    'allowed_headers' => ['*'],
    'exposed_headers' => [],
    'max_age' => null,
    'supports_credentials' => false,
];
```

Any other key stops the request with `Quantum\Cors\Exceptions\CorsException`, for example:

```text
The CORS option `Access-Control-Allow-Origin` is not supported.
```

## Allow any origin

With `'*'` in `allowed_origins`, every response gets `Access-Control-Allow-Origin: *`, whether the request sent an `Origin` header or not. All origins get the same answer, so caches can share it.

## Allow a list of origins

To let only your own front ends call the application, list their origins: scheme, host and port, exactly as the browser sends them in the `Origin` header.

```php
'allowed_origins' => ['https://app.example.com', 'http://localhost:5173'],
```

A request from a listed origin gets that origin back in `Access-Control-Allow-Origin`. A request from another origin, or without an `Origin` header, gets no CORS headers, and the browser blocks the script from reading the response. Every response gets `Vary: Origin`, so a cache never serves one origin's answer to another.

## Send cookies and credentials

A single-page app that calls the API with its session cookie, or with `fetch(..., { credentials: 'include' })`, needs credentials allowed:

```php
'allowed_origins' => ['https://app.example.com'],
'supports_credentials' => true,
```

A listed origin then also gets `Access-Control-Allow-Credentials: true`.

Credentials need a list of origins. With `'*'` in `allowed_origins`, `supports_credentials` is ignored and no credentials header is sent: otherwise every website could read your users' data with their cookies.

## Allow methods and headers

A preflight asks which method and request headers the real request may use. `allowed_methods` and `allowed_headers` answer it:

```php
'allowed_methods' => ['GET', 'POST', 'PUT', 'DELETE'],
'allowed_headers' => ['Content-Type', 'Authorization'],
'max_age' => 600,
```

`max_age` is the number of seconds a browser may reuse a preflight answer; with `null`, no `Access-Control-Max-Age` header is sent.

With `'*'`:

- `allowed_methods` answers `*`. When credentials are sent, browsers read `*` literally, so the requested method is sent back instead, with `Vary: Access-Control-Request-Method`.
- `allowed_headers` answers with the headers the preflight asks for, with `Vary: Access-Control-Request-Headers`. A literal `*` would not cover `Authorization`.

These options only matter for preflights, which use `shared/config/cors.php` or the package default, never a module's file. [Where the config comes from](overview.md#where-the-config-comes-from) explains why.

## Expose response headers

By default a script can read only a few simple response headers. List the others it may read, for example the limit that [RateLimit](../ratelimit/overview.md) sends:

```php
'exposed_headers' => ['X-RateLimit-Limit'],
```

They are sent in `Access-Control-Expose-Headers` on responses that are not preflights. `'*'` exposes every header, but only without credentials: when credentials are sent, it is left out.
