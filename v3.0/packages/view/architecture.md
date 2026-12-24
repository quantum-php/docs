# View Architecture

The View package sits on top of Renderer and coordinates the rest of the page-rendering pipeline.

## Main components

### `View`

`Quantum\View\View` owns request-time rendering state:

- the current layout file
- accumulated view params
- layout asset definitions collected through `setLayout()`
- the last rendered page body and view file from a full page render

It does not resolve template files itself. It always delegates the final template render to `Renderer`.

### `ViewFactory`

`ViewFactory::get()` is the standard entry point.

It resolves the view service through DI and memoizes one `View` instance inside the factory. In practice, repeated `view()` calls during the same container lifecycle return the same object.

That shared-instance behavior matters because layout, params, and layout asset definitions are mutable state, not one-shot method arguments.

### `RawParam`

`RawParam` is the package's explicit escape hatch.

If a param is wrapped in `RawParam`, the View package skips HTML escaping for that value and returns the original payload to the renderer.

## Full render flow

`render()` follows this sequence:

1. require a layout to be set
2. merge any runtime params into the existing param bag
3. render the page view through the renderer and remember its file name
4. register layout assets, if any were attached through `setLayout()`
5. render the layout through the renderer
6. optionally cache the final layout HTML by request URI when view cache is enabled

The body view renders before the layout. Layout templates can then read the rendered body through `getContent()`.

When view cache is enabled, the package still renders the page and layout first. It then stores the final HTML under the current request URI and returns the cached copy for that URI.

## Partial render flow

`renderPartial()` is deliberately smaller.

It merges params into the shared param bag and renders the requested file. It does not require a layout, does not change the remembered view file, and does not trigger asset registration or view-cache writes.

## Escaping boundary

Picture a page that lists posts and renders each one with a card partial. The page gets `$post` with its title already escaped and passes it on with `partial('post/partials/post-item', ['post' => $post])`. The card has to print the title escaped once, not twice.

Before each render, the package escapes the params with `htmlspecialchars(..., ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8')`: strings, the strings inside arrays, and the public properties of objects. A value wrapped in `RawParam` reaches the template as it is.

To escape each value once, the `View` instance remembers every string it produced by escaping. When such a string comes back, for example because a page passed it on to a partial, it is printed as it is. That is safe: escaping leaves no `<`, `>` or quotes in it. Any other string is escaped. The list lasts as long as the shared `View` instance, and `flushParams()` keeps it.

Objects are escaped in place: their public string properties are replaced with the escaped text, so the object you passed holds escaped values after the render. Each object is handled once per render, and only properties whose value changes are written. An object that refers to itself renders, and so does a readonly property or an enum case that needs no escaping, such as an `int` id or the case `draft`.

Limits:

- a readonly property or an enum case whose value needs escaping, such as `a&b`, stops the render with PHP's `Error`, because the value cannot be replaced; pass the value itself or an array instead of the object
- text that is the same as a string the view escaped earlier, such as `I&#039;m` typed by a visitor after `I'm` was escaped, is printed as it is and shows as `I'm`

## Integration points

The package relies on other packages for surrounding concerns:

- Renderer: template adapter and file lookup
- Asset: registers layout assets before layout render
- Debugger: reads the last rendered view file (`getViewFile()`) when the debug toolbar renders; the View does not depend on it
- ResourceCache: caches final layout output by request URI
