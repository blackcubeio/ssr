# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Documentation

- Error pages: `fromError()` needs a Type carrying the error route and an active element per language, otherwise the default 404 answers (`docs/errors.md`, `llm-doc/yii.md`).
- Special routes: 404 on `/robots.txt` and `/llms*.txt` is the expected state of a fresh application (`docs/routing.md`, `llm-doc/handlers.md`).
- Handler registry: a persistent cache does not see a handler file added after the scan (`docs/routing.md`, `llm-doc/handlers.md`).
- SEO: `pageTitle`, meta tags and JSON-LD need an active Xeo with a title (`docs/seo.md`, `llm-doc/seo.md`).

## [1.0.0] - 2026-10-25

Initial release.
