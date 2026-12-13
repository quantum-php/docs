# Cookie Usage

## Read a cookie

```php
$userId = cookie()->get('user_id');
```

Use `has()` when the cookie is optional:

```php
if (cookie()->has('remember_token')) {
    $token = cookie()->get('remember_token');
}
```

Because presence checks treat empty values as missing, prefer non-empty strings or arrays for stored values.

## Write a cookie

```php
cookie()->set('remember_token', $token, 60 * 60 * 24 * 30, '/', '', true, true);
```

Arguments:

1. `key`
2. `value`
3. lifetime in seconds from now
4. cookie path
5. domain
6. `secure`
7. `httponly`

`time = 0` creates a session cookie instead of a persistent cookie.

## Store structured data

Cookie values are serialized before encryption, so strings, numbers and arrays come back as you stored them:

```php
cookie()->set('preferences', ['theme' => 'dark', 'compact' => true], 3600);

$preferences = cookie()->get('preferences');
```

Store an array, not an object. A cookie comes from the browser, so the package never rebuilds an object from it: a stored object comes back as `__PHP_Incomplete_Class`.

Keep payloads small. This package does not add cookie size management or chunking.

## Read a cookie your application did not set

A theme switcher or an analytics script may set its own cookies in the browser. They are not signed, so `get()` returns them as the text the browser sent:

```php
// document.cookie = "theme=dark" in the browser
$theme = cookie()->get('theme'); // 'dark'
```

The same happens to a signed cookie that someone changed: it no longer matches its signature, so you get its raw text, not a decrypted value. Anything a visitor can write may end up in `get()`, so validate the value before you use it, like any other request input.

## Delete one cookie or clear all cookies

```php
cookie()->delete('remember_token');
cookie()->flush();
```

`flush()` deletes every cookie currently visible in the wrapper.

## Integration notes

Encryption and signing both use `APP_KEY`. When you change the key, the cookies set before no longer match their signature and are returned as text, so users who were remembered by a cookie sign in again.
