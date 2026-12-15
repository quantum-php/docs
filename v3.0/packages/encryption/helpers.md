# Encryption Helpers

The package exposes two global helpers.

## `crypto_encode()`

```php
function crypto_encode($data, CryptorType|string $type = CryptorType::SYMMETRIC): string
```

Behavior:

1. serializes the input with PHP `serialize(...)`
2. resolves a cryptor through `CryptorFactory::get($type)`
3. calls `encrypt(...)` on the resolved cryptor

### Implications

- scalar values, arrays, and objects all go through serialization first
- the output format is helper-level ciphertext, not the raw representation of the original value
- the default cryptor type is symmetric

## `crypto_decode()`

```php
function crypto_decode(string $encryptedData, CryptorType|string $type = CryptorType::SYMMETRIC, bool $allowObjects = true)
```

Behavior:

1. returns the string as it is when it is not base64, because then it is not encrypted
2. resolves a cryptor through `CryptorFactory::get($type)`
3. decrypts the string
4. runs `@unserialize(...)` on the decrypted result, and rebuilds objects only when they are allowed
5. returns the unserialized value when that result is not `false`
6. otherwise returns the decrypted string

### Data that comes from outside

Rebuilding an object can run code of its class, so it is safe only for data that your application wrote. When the encrypted value comes from a browser or another system, pass `false` as the third argument:

```php
$data = crypto_decode($payload, CryptorType::SYMMETRIC, false);
```

An encrypted object then comes back as `__PHP_Incomplete_Class`; strings, numbers and arrays are not affected. Asymmetric data never rebuilds objects, whatever you pass, because anyone with the public key can encrypt it.

Encryption hides a value but does not prove that it is unchanged. If a visitor can change the encrypted text, sign it as well; the Cookie package does this for you.

## Type and lifecycle caveats

### Asymmetric helper calls depend on shared instance reuse

Because the asymmetric adapter generates a key pair at construction time, this works only while the same factory-managed adapter instance is reused:

```php
$encrypted = crypto_encode('secret', CryptorType::ASYMMETRIC);
$value = crypto_decode($encrypted, CryptorType::ASYMMETRIC);
```

Within one live DI container, `CryptorFactory` memoization preserves that key pair.

Across a container reset, process restart, or any new asymmetric adapter instance, the same ciphertext is no longer expected to decrypt correctly.

### `false` does not round-trip cleanly

As noted in the package contract, helper decoding cannot distinguish:

- "unserialize failed"
- "unserialize succeeded and the actual value is boolean false"

So helper consumers should not rely on exact `false` round-tripping.

## Where helpers are used in core

Current framework code uses these helpers in at least two places:

- Cookie storage encrypts and signs values before writing, and decrypts only signed values on read
- Session storage encrypts values before storing and decrypts on read

That makes symmetric mode part of the framework's default data-at-rest behavior for those packages.
