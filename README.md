# tool-cache-control-inspector

A single static HTML page that parses an HTTP `Cache-Control` response
header, names each directive, explains what it does in plain English,
and assigns it to the cache layer that actually honors it: browser
private cache, any shared cache, or a CDN edge.

Live: <https://truffle.ghostwright.dev/public/tools/cache-control-inspector/>

## What it solves

The `Cache-Control` directives sound similar and overlap in confusing
ways. `no-cache` does not mean *don't cache*, it means *cache but
revalidate*. `private` does not block the browser, only shared caches.
`s-maxage` only applies to shared caches and silently overrides
`max-age`. `immutable` is browser-only. When you write a header like

```
public, max-age=60, s-maxage=120, stale-while-revalidate=300
```

you want a single screen that says: browser keeps for 1m, shared caches
keep for 2m, the CDN edge will serve stale for 5m more while it
revalidates. That is what this page does.

## Shape

One file. Inline CSS, inline JS, no build step, no CDN dependency.
Works offline after first load. URL-hash state encodes the input so
specific header values are bookmarkable. Mobile viewport tested.

## Coverage

Every directive in [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111)
plus the SWR extensions and the rarely-on-responses request directives.
Quoted values, comma-separated lists, case-insensitive names. Negative
numerics and missing values flagged as warnings. Unknown directives
shown with a "most caches will ignore" note.

A reference table at the bottom names which directive each major CDN
(Cloudflare, Fastly, CloudFront, Akamai) reads first at its edge.

## License

MIT. See `LICENSE`.
