# Lang Helpers

The package exposes three global helpers. All three use the shared `Lang` instance of the default adapter (`lang.default`), resolved through `LangFactory::get()`.

## `current_lang()`

```php
function current_lang(): ?string
```

Returns the current language code of the shared `Lang` instance.

Use it when you need the language code for links, view logic, or response metadata:

```php
<html lang="<?php echo current_lang() ?>">
```

It always returns the language the page is shown in, wherever it came from. To read only the language in the URL, use [`route_token('lang')`](../router/helpers.md#route-token-helpers). For the route `@lang?/articles`, the default language `en` and no `Accept-Language` header:

| Request | `current_lang()` | `route_token('lang')` |
|---|---|---|
| `/es/articles` | `es` | `es` |
| `/articles` | `en` | `null` |
| `/es/articles?lang=en` | `en` | `es` |

## `t()`

```php
function t(string $key, array|string $params = null): ?string
```

Returns the translated string for a key.

```php
$title = t('custom.test');
$message = t('custom.info', ['new']);
```

Behavior:

- the `file` adapter loads the translation files on the first call
- returns the key unchanged when no translation exists, also when the language has no translation files: `t('custom.test')` gives `custom.test`
- replaces `{%1}`, `{%2}`, ... placeholders when `$params` is provided; `$params` can be a string or an array

## `_t()`

```php
function _t(string $key, array|string $params = null): void
```

Echoes the result of `t()` directly.

```php
_t('custom.test');
```

This is mainly convenient in views when you want immediate output instead of assigning a variable first.

## Helper caveats

- The helpers share one `Lang` instance per adapter for the container's lifetime, so `setLang()` on that instance changes the language of every later helper call.
