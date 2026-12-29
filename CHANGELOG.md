# @vskstudio/takt-angular

## 0.10.3

### Patch Changes

- Package metadata now names VSK, the company that publishes Takt, as author and copyright holder (previously "VSK Studio"). No code change.

## 0.10.2

### Patch Changes

- 1a88058: Ships `@vskstudio/takt-core` 0.12.3, which stops the `takt.auto.js` bundle from overwriting `window.takt`. The Angular wrapper does not load that bundle, so its runtime is unchanged. The `@vskstudio/takt-core` peer range is raised to `>=0.12.3`.

## 0.10.1

### Patch Changes

- 0ed511d: Embarque takt-core 0.12.2 : liste unique de 21 extensions de téléchargement. La doc de file-extensions liste désormais les 21 extensions.

## 0.10.0

### Minor Changes

- 21a5120: Requires `@vskstudio/takt-core` 0.12.1 and exposes what it adds. `provideTakt()` gains `redactUndecodablePaths` (default `true`, forwarded to core), and `<takt-analytics>` gains the `redact-undecodable-paths` and `file-extensions` attributes, and `<takt-analytics track-404>` enables 404 reporting (`track404` stays accepted as an alias). The package re-exports core's `normalizeHost` and the `TrackOptions` and `Payload` types. `redactRoutes` now accepts core's brace syntax and `<regex>` constraints. The minor bump is additive: new public options and a raised core peer dependency.

## 0.9.1

### Patch Changes

- Published to npm through Trusted Publishing (OIDC) instead of a long-lived token. No runtime change.

## 0.9.0

### Minor Changes

- Requires `@vskstudio/takt-core` 0.11.0 or later, and the self-contained `/element` build now bundles it: route redaction applies to outbound-link and file-download destinations and to the `404` path, `exclude` matches case-insensitively on the percent-decoded path, and the server client refuses a plain `http://` endpoint outside localhost.

## 0.8.0

### Minor Changes

- b53657c: New `redactRoutes`, `routeTemplates` and `routeTemplate` options on `provideTakt()`, forwarded to core, and a `redact-routes` attribute on `<takt-analytics>`. The `routeTemplate` resolver runs in the injection context of `provideTakt`, so it can `inject(Router)`, and the new `routeTemplateFromSnapshot()` helper turns a router snapshot into a template such as `/users/:id` without adding a dependency on `@angular/router`. With `routeTemplates` on, the initial pageview waits for the app to become stable so the initial navigation has matched its route. Requires `@vskstudio/takt-core` 0.10.0.

## 0.7.0

### Minor Changes

- 56b476a: New `debug` option on `provideTakt()` and `debug` attribute on `<takt-analytics>`. `TaktService.optOut()`, `optIn()` and the new `isOptedOut()` work before `provideTakt()` boots, and the package re-exports `optOut`, `optIn` and `isOptedOut` from core. Requires `@vskstudio/takt-core` 0.9.0, where `scrubUrl` also covers outbound-link and file-download URLs.

## 0.6.2

### Patch Changes

- Republish from `dist/` so the package ships its `exports`/`module`/`types` entry points again. 0.6.1 was published from the repo root (whose `package.json` lacks those fields), which left the package unresolvable, the same regression as 0.5.0. A `prepublishOnly` guard (`scripts/guard-publish-dir.mjs`) now aborts any publish started outside the built `dist/` tree, so the mistake can no longer reach the registry.

## 0.5.2

### Patch Changes

- Require takt-core >=0.6.0, whose default ingest endpoint and stats/widget host are now the hosted Takt origin (https://taktlytics.com). Docs updated to match; no wrapper code change.

## 0.5.1

### Patch Changes

- Republish from `dist/` so the package ships its `exports`/`module`/`types` entry points. 0.5.0 was published from the repo root (whose `package.json` lacks those fields), which left the package unresolvable; the `release` script now publishes the built `dist/` tree.

## 0.5.0

### Minor Changes

- 8e69653: Expose advanced tracker options: enabled, sampleRate, trackQuery, queryParams,
  scrubUrl (function prop / config only) and tagged. Peer dep raised to takt-core >=0.5.0.

## 0.3.1

### Patch Changes

- Harden the embed iframe: add `referrerpolicy="strict-origin-when-cross-origin"` and document that the bypassed `src` only ever sees a `host` that core has scheme-validated.

## 0.3.0

### Minor Changes

- Add native `TaktBadge` and `TaktEmbed` widget components and re-export the public stats client (`createStats`) and widget URL builders from `@vskstudio/takt-core`. Requires `@vskstudio/takt-core` >= 0.3.0.

## 0.2.0

### Minor Changes

- Initial release. Idiomatic Angular wrapper for `@vskstudio/takt-core`:
  - `provideTakt(config)`: standalone `EnvironmentProviders` that boots Takt in the browser only, fires the initial pageview, enables spa/outbound/files autocapture, and disposes on app destroy.
  - `TaktService`: root-provided injectable (`track`, `pageview`, `optOut`, `optIn`, `instance`), a never-throwing no-op before init and on the server.
  - `TaktEventDirective`: `[taktEvent]` standalone directive for declarative click tracking with `[taktProps]` and `[taktRevenue]`.
  - `./element`: the framework-agnostic `<takt-analytics>` custom element with a self-contained CDN bundle.
