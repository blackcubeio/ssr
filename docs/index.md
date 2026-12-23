# Blackcube SSR

Server-side routing bridge for Blackcube CMS. Maps dcore slugs to PHP handlers, injects SEO metadata, serves special routes (sitemap, robots, llms, markdown) — framework-agnostic with Yii3, Slim, and Laravel implementations.

## Architecture

```
Request → SsrRoutingMiddleware → findHandler() → HandlerDescriptor → dispatch → Response
                                    ↓
                          special routes (sitemap, robots, llms, md, redirect)
                          slug lookup → CMS element → handler
```

`AbstractSsrRouting` provides the shared `findHandler()` logic. `PsrSsrRoutingMiddleware` and `LaravelSsrRoutingMiddleware` extend it, provide their framework-specific handler classes via `getHandlerMap()`, and dispatch the resolved handler; `YiiSsrRoutingMiddleware` extends `PsrSsrRoutingMiddleware` and inherits both.

| Implementation | Framework | Xeo delivery |
|---|---|---|
| `YiiSsrRoutingMiddleware` | Yii3 (PSR-15) | `XeoInjection` → view renderer injections + `AssetManager` |
| `PsrSsrRoutingMiddleware` | Slim (PSR-15) | `Xeo` + JSON-LD → PSR-7 request attributes |
| `LaravelSsrRoutingMiddleware` | Laravel | `Xeo` + JSON-LD → `$request->attributes` (Symfony ParameterBag) |

## Components

| Component | Description |
|---|---|
| `AbstractSsrRouting` | Shared routing logic — special routes, redirect, CMS elements, xeo, fluent config |
| `SsrRoutingMiddlewareInterface` | PSR-15 interface — `withExcludedPrefixes()`, `withXeo()`, `withMdAlternate()` |
| `YiiSsrRoutingMiddleware` | Yii3 implementation — Xeo via view renderer injections |
| `PsrSsrRoutingMiddleware` | Slim implementation — Xeo via PSR-7 request attributes |
| `LaravelSsrRoutingMiddleware` | Laravel implementation — Xeo via Symfony request attributes |
| `Handlers\*` | PSR-15 handlers for special routes (sitemap, robots, llms, md, redirect) |
| `Handlers\Laravel\*` | Laravel-native handlers for special routes |
| `SsrRouteProvider` | Route provider — attribute scanning + config, handler analysis, caching |
| `XeoInjection` | Yii SEO injection — meta/OG/Twitter tags, canonical link, JSON-LD, layout title |
| `YiiFallbackHandler` | Yii 404 handler — dispatches to CMS error handler or default |
| `YiiThrowableResponseFactory` | Yii error factory — resolves status code, dispatches to CMS error handler |
| `YiiLocaleManager` | Yii locale state — set/get/applyLocale, session-backed, validates against `Language::query()->active()` |
| `RoutingHandler` | PHP attribute — marks classes/methods as route or error handlers |
| `Quill` | HTML helper — cleans Quill editor output (styles, empty tags, spans) |
| `JsonLdAssetBundle` | Yii asset bundle — JSON-LD `<script>` tag injection in `<head>` |
| `Laravel\BlackcubeServiceProvider` | Laravel service provider — registers all Blackcube bindings |

## Documentation

- [Installation](installation.md) — requirements, Yii3 setup, Slim setup, Laravel setup
- [Routing](routing.md) — middleware, route provider, attributes, dispatch modes
- [SEO](seo.md) — Xeo injection, meta tags, Open Graph, Twitter Cards, JSON-LD
- [Errors](errors.md) — Yii fallback handler, throwable factory, error handler registration
- [Locale](locale.md) — YiiLocaleManager (set/get/applyLocale, session-backed, supported locales via Language)
- [Integration](integration.md) — PSR interfaces, Yii integration, Slim integration, Laravel integration, Quill helper
