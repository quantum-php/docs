# Cookie Contracts

## Public methods

```php
all(): array
has(string $key): bool
get(string $key)
set(string $key, $value = '', int $time = 0, string $path = '/', string $domain = '', bool $secure = false, bool $httponly = false): void
delete(string $key, string $path = '/'): void
flush(): void
```

## Read contract

### `all()`

Returns all currently stored cookies, each value read as `get()` reads it.

Use it when you need the full cookie bag in application form instead of encrypted transport form.

### `has()`

Returns `true` only when the key exists and the stored value is not empty.

That means these values behave as absent:

- `''`
- `'0'`
- `0`
- `false`
- `null`

### `get()`

Returns the value of a present cookie:

- with a valid signature, the decrypted value; strings, numbers and arrays come back as they were stored, and an object comes back as `__PHP_Incomplete_Class`
- without a valid signature, the text the browser sent, unchanged

Returns `null` when `has()` is false.

## Write contract

### `set()`

Writes the cookie in two places:

- updates the in-memory storage used by the current request
- schedules the outgoing browser cookie with `setcookie(...)`

The lifetime argument is relative, not absolute. Passing `3600` means "expire in one hour".

Values are serialized, encrypted and signed before storage. The signature is an HMAC-SHA256 with a key derived from `APP_KEY`, and the cookie holds `<encrypted value>.<signature>`.

### `delete()`

Removes the key from in-memory storage and sends an expired cookie header when the cookie is considered present.

Deletion only exposes a `path` argument. Domain, secure, and HttpOnly flags are not repeated here.

### `flush()`

Deletes every cookie key currently available in the wrapper by calling `delete()` for each one.

## Failure behavior

Without `APP_KEY`, writing a cookie and reading a signed one throw an `AppException`.

With the key in place, a value that was changed or not set by the application does not throw on read. It is returned as text and is never decrypted or unserialized.
