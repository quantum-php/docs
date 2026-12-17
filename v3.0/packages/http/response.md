# Http Response

## Purpose

`Quantum\Http\Response` is Quantum's mutable outbound response builder.

It tracks:

- HTTP status code
- response headers
- response payload data
- XML root template
- JSONP callback name

## Core write API

The general-purpose mutators are:

- `set($key, $value)`
- `delete($key)`
- `setHeader($key, $value)`
- `deleteHeader($key)`
- `setStatusCode($code)`

Each setter that affects status, headers, or body content returns `$this`, so response construction is chainable.

## Status handling

Every method that takes a status, `setStatusCode()`, `getText()`, `html()`, `json()`, `jsonp()`, `xml()`, `redirect()` and `back()`, accepts a `Quantum\Http\Enums\StatusCode` case or the number:

```php
use Quantum\Http\Enums\StatusCode;

return response()->json(['status' => 'error'], StatusCode::NOT_FOUND);

return response()->json(['status' => 'error'], 404);
```

`StatusCode` is an int-backed enum with the codes from 1xx through 5xx. `getStatusCode()` returns the number, not a case, so compare it with the case's value: `getStatusCode() === StatusCode::NOT_FOUND->value`.

Status codes are validated against the package's internal status-text map. `setStatusCode()` throws `InvalidArgumentException` for an unknown number, and `getText($code)` uses the same map and throws for unknown values too.

Default status is `200 OK`.

## Header handling

Headers are stored exactly under the keys you provide.

Unlike request headers, response headers are not normalized to lowercase.

That means `hasHeader('Content-Type')` and `hasHeader('content-type')` are different lookups unless you reuse the same key casing.

### Content type helpers

`setContentType($contentType)` is a convenience wrapper around `setHeader('Content-Type', ...)`. It takes a `Quantum\Http\Enums\ContentType` case, such as `ContentType::JSON`, or any content type as text, such as `'text/csv'`.

`getContentType()` returns the header as text, and falls back to `text/html` when no `Content-Type` header has been set. Compare it with the case's value: `getContentType() === ContentType::JSON->value`.

### Redirects

`redirect($url, $code = 302)` only does two things:

- sets the status code
- sets the `Location` header

It does not clear existing body data and does not force a content type.

### Redirecting back

After a form fails validation, or after an action on a list page, you usually want to send the visitor back to the page they came from. `back($data = [], $code = 302)` does that:

```php
return response()->back();
```

To keep what the visitor typed, pass it as the first argument. It is stored for the next request, and the form reads each value with [`old()`](helpers.md#old-input-helper), as after `redirectWith()`:

```php
return response()->back($request->all());
```

The `back()` helper does the same, see [Redirect helpers](helpers.md#redirect-helpers).

`back()` goes to the referrer the browser sent, but only when it has the same scheme, host and port as `base_url()`. In every other case it goes to `base_url()`:

- the request has no referrer, or an empty one
- the referrer is on another site, so a page cannot use `back()` to send a visitor away
- the referrer contains a backslash or user info (`user@host`)

An empty `$data` stores nothing, so old input from an earlier `redirectWith()` is kept.

Behind a proxy that terminates TLS, or where the `Host` header is not pinned, the detected `base_url()` can differ from the address visitors use. Set `app.base_url` in that case, so the comparison uses the right origin.

## Body formats

The response body is stored as an internal array and later formatted based on the current content type.

### HTML

`html($html, $code = null)`:

- sets content type to `text/html`
- optionally sets the status code
- stores the HTML string under `ReservedKeys::RENDERED_VIEW`

`formatHtml()` then returns only that stored rendered-view value.

Any other body keys remain in the response array but are ignored by HTML rendering.

### JSON

`json($data = null, $code = null)`:

- sets content type to `application/json`
- optionally sets the status code
- merges the provided array into the existing response array

`formatJson()` uses `json_encode($this->all(), JSON_UNESCAPED_UNICODE)`.

Notable behavior:

- JSON calls append/overwrite keys instead of replacing the whole payload
- encoding failures collapse to an empty string because of `?: ''`

### JSONP

`jsonp($callback, $data = null, $code = null)` behaves like `json()` but also stores the callback function name and sets content type to `application/javascript`.

`formatJsonp()` returns:

```php
<callback>(<json>)
```

The callback name usually comes from the request, and the browser runs the response as a script. So `jsonp()` accepts only a JavaScript function name, such as `handleData` or `app.handlers.done`, and throws an `HttpException` for anything else:

```php
return response()->jsonp((string) request()->get('callback'), ['status' => 'success']);
```

A request without a `callback` throws the exception too, because an empty name is not valid.

### XML

`xml($data = null, $root = '<data></data>', $code = null)`:

- sets content type to `application/xml`
- optionally sets the status code
- stores the provided root element template
- merges provided data into the existing response array

`formatXml()` converts the internal response array into XML through `SimpleXMLElement` and `DOMDocument`.

Important XML details:

- numeric keys are renamed to `item0`, `item1`, and so on
- keys containing `@` are split into a tag name plus JSON-decoded attributes
- scalar values are escaped with `htmlspecialchars()`
- nested arrays become nested XML elements

If `SimpleXMLElement::asXML()` fails, the formatter returns an empty string.

## Content resolution

`getContent()` selects a formatter from a fixed map:

- `text/html` -> `formatHtml`
- `application/xml` -> `formatXml`
- `application/json` -> `formatJson`
- `application/javascript` -> `formatJsonp`

Any other content type raises `HttpException("Unsupported content type: ...")`.

## Sending the response

`send()` performs real output side effects.

When the environment is not in testing mode, it clears every active output buffer first:

```php
while (ob_get_level() > 0) {
    ob_end_clean();
}
```

It then:

1. emits each stored header with `header("$key: $value")`
2. sets the HTTP status with `http_response_code(...)`
3. echoes the formatted content

`send()` does not terminate the PHP process by itself.

## Flush behavior

`flush()` resets the response object back to a clean baseline:

- status -> `200 OK`
- headers -> empty array
- payload -> empty array
- XML root -> `<data></data>`
- JSONP callback -> empty string

Because `response()` is DI-backed, `flush()` is the package-level way to reuse the shared response instance safely in the same process.
