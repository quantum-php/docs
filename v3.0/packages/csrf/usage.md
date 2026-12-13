# Csrf Usage

## Add a token to an HTML form

```php
<form method="POST" action="/profile">
    <input type="hidden" name="csrf-token" value="<?= csrf_token(); ?>">

    <!-- other fields -->
</form>
```

That is all a form needs. The router checks the token of every `POST`, `PUT`, `PATCH` and `DELETE` request before the action or closure runs. When the token is missing or wrong, the request fails with a `CsrfException`.

Do not call `csrf()->checkToken()` in the action as well: the router has already used the token, so a second check fails.

## Send the token from JavaScript

A request without a form can send the token in the `X-csrf-token` header:

```js
const token = document.querySelector('input[name="csrf-token"]').value;

fetch('/profile', {
    method: 'POST',
    headers: {'X-csrf-token': token},
    body: new URLSearchParams({name: 'Anna'}),
});
```

A token works once. When the page stays open and sends more requests, return a new token from the action and use it for the next request:

```php
return response()->json([
    'status' => 'success',
    'token' => csrf_token(),
]);
```

## Switch the check off for an API or a webhook

A payment provider that calls your webhook, or a mobile app that signs in with an access token, has no session and cannot send the token. Switch the check off with `csrf(false)` on the route:

```php
$route->post('webhook', 'WebhookController', 'handle')->csrf(false);
```

or on a whole group:

```php
$route->group('api', function ($route) {
    $route->post('posts', 'PostController', 'create');
    $route->delete('posts/[id=:num]', 'PostController', 'delete');
})->csrf(false);
```

A route's own setting wins over its group's, so `->csrf()` on one route inside the group keeps the check for that route.

Keep the check on for every route that a browser reaches with a session cookie, and protect the other routes in a different way, such as an access token or a signature.

The older way, `public bool $csrfVerification = false;` on the controller, still works but is deprecated and is removed in 3.2. The setting of the route or group wins over it. The property must be `public`: with a `protected` or `private` one, the write requests of that controller fail with a PHP error.

## Check a token yourself

On a route with the check switched off, you can still validate a token where you need it:

```php
use Quantum\Csrf\Exceptions\CsrfException;

try {
    csrf()->checkToken(request());

    // continue with the update
} catch (CsrfException $e) {
    // reject the request
}
```

## Know the boundaries

Keep these constraints in mind:

- the package stores only one active token per session
- repeated token generation returns the existing token until validation clears it
- validation throws exceptions instead of returning `false`
- `csrf_token()` cannot work until `APP_KEY` is available

## Good fit for this package

Use Csrf when you want a simple framework-level guard around forms and other state-changing requests.

If you need multiple concurrent tokens per user flow, token scoping per form, or custom rotation rules, you will need to build those rules around the package's single-token contract.
