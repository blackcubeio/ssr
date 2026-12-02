# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [1.1.0] - 2026-12-02

## [1.0.1] - 2026-11-12

### Changed

- `Services\HandlerRegistry` is renamed `Services\SsrRouteProvider`. `Interfaces\RouteProviderInterface` is removed: its `getErrorHandlerInfo(int $statusCode)` belongs to `Blackcube\Dcore\Interfaces\SsrRouteProviderInterface`, the single interface bound to the provider in the Yii config, the PHP-DI definitions and the Laravel provider (`SsrRouteProviderInterface` → `SsrRouteProvider`). An application that overrides the binding or type-hints the former names switches to the new ones.

## [1.0.0] - 2026-10-25

Initial release.
