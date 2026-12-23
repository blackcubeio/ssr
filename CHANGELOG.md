# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2026-12-23

### Changed

- The major version follows the Blackcube 2.0.0 packages.
- Requires `blackcube/dcore`, `blackcube/fileprovider` and `blackcube/injector` `^2.0`.
- Requires `yiisoft/aliases` and `yiisoft/cache`: `SsrRouteProvider` scans the routes with them whatever the framework;
  they were suggestions. `yiisoft/translator` joins the suggestions, for `YiiLocaleManager`.

### Documentation

- Error pages: `fromError()` needs a Type carrying the error route and an active element per language, otherwise the default 404 answers (`docs/errors.md`, `llm-doc/yii.md`).
- Special routes: 404 on `/robots.txt`, `/llms*.txt` and `/sitemap.xml` is the expected state of a fresh application (`docs/routing.md`, `llm-doc/handlers.md`).
- Handler registry: a persistent cache does not see a handler file added after the scan (`docs/routing.md`, `llm-doc/handlers.md`).
- SEO: `pageTitle`, meta tags and JSON-LD need an active Xeo with a title (`docs/seo.md`, `llm-doc/seo.md`).
- llms.txt: a menu node whose content or tag is not published is left out, with the nodes under it (`docs/routing.md`).

## [1.1.1] - 2026-12-03

### Added

- `llms.txt` and `llms-full.txt` are answered with `Vary: Accept-Language`: their text follows the language of the request, and a cache in front of the site now keeps one copy per language. `Handlers\AbstractTextHandler::vary()` names the request header a text handler depends on, `null` by default.

## [1.1.0] - 2026-12-02

## [1.0.1] - 2026-11-12

### Changed

- `Services\HandlerRegistry` is renamed `Services\SsrRouteProvider`. `Interfaces\RouteProviderInterface` is removed: its `getErrorHandlerInfo(int $statusCode)` belongs to `Blackcube\Dcore\Interfaces\SsrRouteProviderInterface`, the single interface bound to the provider in the Yii config, the PHP-DI definitions and the Laravel provider (`SsrRouteProviderInterface` → `SsrRouteProvider`). An application that overrides the binding or type-hints the former names switches to the new ones.

## [1.0.0] - 2026-10-25

Initial release.
