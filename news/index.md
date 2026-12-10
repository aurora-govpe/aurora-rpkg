# Changelog

## aurora 0.1.13

- The package now requires R \>= 4.2, because ‘plumber2’ and ‘waysign’,
  hard dependencies, do.
- `aurora_dockerfile(aurora_source = )` now defaults to `"aurora"`, so
  generated images install the released package from CRAN instead of a
  pinned GitHub tag. Pass a GitHub spec
  (e.g. `"aurora-govpe/aurora-rpkg@v0.1.13"`) to install a development
  version; the “unpinned ref” hint now only fires for GitHub specs
  without an `@tag`.
- Author metadata updated: corrected name spellings, added ORCIDs, and
  added Hortênsia Nunes Braz de Oliveira as an author.

## aurora 0.1.12

CRAN release: 2026-06-24

### CRAN review fixes

- Package code no longer modifies the global environment:
  [`aurora_app()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_app.md)
  now sources `helpers/*.R` into a dedicated environment (parented on
  the global env) and parses each router with `parse_file(env = )` so
  handlers still resolve helpers, without anything landing in
  `.GlobalEnv`.
- The YAML emitters no longer carry a default output path:
  [`aurora_shinyproxy_yaml()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_shinyproxy_yaml.md)
  and
  [`aurora_ruscker_yaml()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_ruscker_yaml.md)
  take `file = NULL` and require an explicit path when `write = TRUE`
  (no writes to [`getwd()`](https://rdrr.io/r/base/getwd.html) by
  default).
- `DESCRIPTION` adds an auto-linked reference to the ‘plumber2’ web
  framework.

### Changes

- [`aurora_dockerfile()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_dockerfile.md)
  default pin bumped to `@v0.1.12`.

## aurora 0.1.11

### New

- [`aurora_ruscker_yaml()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_ruscker_yaml.md)
  emits a [Ruscker](https://github.com/StrategicProjects/ruscker) app
  spec for a built aurora image, the counterpart to
  [`aurora_shinyproxy_yaml()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_shinyproxy_yaml.md).
  Ruscker is a lightweight ShinyProxy alternative that reads the same
  `application.yml` schema; since an aurora app is a stateless
  ‘plumber2’ API, the spec uses `type: api` with an `api:` block
  (`port`, `docs-path`, `health-path`, optional `rate-limit`/`cors`) and
  a replica pool (`min-replicas`/`max-replicas`). See
  [`vignette("deploy")`](https://aurora-govpe.github.io/aurora-rpkg/articles/deploy.md).

### Changes

- [`aurora_dockerfile()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_dockerfile.md)
  default pin bumped to `@v0.1.11` (now `@v0.1.12`).

## aurora 0.1.10

### Changes

- CRAN resubmission: the plumber2 documentation link in `README.md` now
  points to the canonical `https://plumber2.posit.co/` (the old
  `https://posit-dev.github.io/plumber2/` returned a 301 redirect,
  flagged by CRAN incoming checks).
  [`aurora_dockerfile()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_dockerfile.md)
  default pin bumped to `@v0.1.10`.

## aurora 0.1.9

### Changes

- CRAN submission polish: the pkgdown URL in DESCRIPTION/README is now
  the canonical form (trailing slash, no redirect).
  [`aurora_dockerfile()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_dockerfile.md)
  default pin bumped to `@v0.1.9`.

## aurora 0.1.8

### New

- `_aurora.yml` gains an optional `statics:` key – a map of URL prefix
  to directory, served by
  [`aurora_app()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_app.md)
  at that prefix in addition to `www/` at `/`. Lets several apps share
  assets (logo, JS libraries, CSS) from one server-side directory
  mounted as a volume. Relative paths resolve against the app root; a
  missing directory (e.g. an unmounted volume) is skipped with a warning
  so the app still starts. The root path `/` stays reserved for `www/`.
  See
  [`vignette("deploy")`](https://aurora-govpe.github.io/aurora-rpkg/articles/deploy.md)
  and ADR-018.

### Changes

- `aurora_dockerfile(aurora_source = )` default pin bumped to `@v0.1.8`.

## aurora 0.1.7

### Changes

- CRAN preparation: templates no longer ship hidden files. The template
  `.dockerignore` is bundled un-hidden (as `dockerignore`) and renamed
  by
  [`aurora_create_app()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_create_app.md);
  the empty `www/`/`www/images/` `.gitkeep` placeholders are gone (the
  scaffold creates `www/images/` itself). Scaffolded apps are unchanged.
  `R CMD check --as-cran` is now 0/0/0.
- `aurora_dockerfile(aurora_source = )` default pin bumped to `@v0.1.7`.

## aurora 0.1.6

### New

- `aurora_build_image(platform = )` selects the image’s target platform
  via `docker build --platform`, defaulting to `"linux/amd64"` so images
  built on Apple Silicon run on the usual x86-64 servers (an arm64 image
  fails there with `exec format error`). Pass `platform = NULL` to build
  for the host architecture.

### Changes

- `aurora_dockerfile(aurora_source = )` default pin bumped to `@v0.1.6`.
- New deploy-vignette section on publishing images to Docker Hub / GHCR.

## aurora 0.1.5

### Changes

- `aurora_dockerfile(locale = )` now defaults to `"pt_BR.UTF-8"`
  (matching the `tz = "America/Recife"` default). Pass
  `locale = "C.UTF-8"` for the universal UTF-8 locale, or any other.
- **debian**: a specific locale is now generated in the image
  (`apt-get install locales` + `locale-gen`), since the rocker/Ubuntu
  base ships only en_US.UTF-8. Combined with the alpine `musl-locales`
  support, a non-C locale works on both flavors out of the box.

## aurora 0.1.4

### New

- `aurora_dockerfile(locale = )` controls the image `ENV LANG`/`LC_ALL`
  (default `"C.UTF-8"`), pairing with `tz =`.
- `tz` and `locale` arguments are now validated at generation time: an
  unknown timezone (not in
  [`OlsonNames()`](https://rdrr.io/r/base/timezones.html)) errors
  instead of silently falling back to UTC in the container; a non-UTF-8
  locale warns.

### Fixes

- alpine: a specific locale (e.g. `pt_BR.UTF-8`) now installs the
  `musl-locales`/`musl-locales-lang` packages so it actually resolves
  in R. musl support is partial (charset/messages apply; collation falls
  back to C).

## aurora 0.1.3

### Fixes

- Alpine: also set `ENV TZDIR=/usr/share/zoneinfo` (alongside `tzdata`)
  so the baked timezone actually resolves in R. r-minimal strips R’s
  bundled zoneinfo, so without `TZDIR` R warned “unknown timezone” and
  fell back to UTC despite `tzdata` being installed.

## aurora 0.1.2

### Fixes

- Alpine Dockerfiles now install `tzdata` whenever
  `aurora_dockerfile(tz = )` is set (the default). Alpine ships no
  timezone database, so `ENV TZ` previously fell back to UTC; with
  `tzdata` the timezone (e.g. `America/Recife`) resolves in the OS, R,
  and DB drivers.

## aurora 0.1.1

Hardening and ergonomics distilled from migrating and containerizing a
real app.

### New

- [`aurora_config()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_config.md)
  reads `data/config.yml` anchored to the app root (no cwd pitfall).
- [`aurora_check()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_check.md)
  lints an app: UI code in runtime helpers, packages used but undeclared
  in `_aurora.yml`, missing prebuilt UI.
- JSON serializer helpers
  [`aurora_unbox()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_unbox.md)
  /
  [`aurora_geojson()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_geojson.md)
  /
  [`aurora_unique()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_unique.md)
  (NULL-safe unbox / sf -\> GeoJSON / sorted-unique).
- `aurora_app(attach = )` / `_aurora.yml: attach:` attaches the declared
  runtime `packages:` before sourcing helpers, so handlers can call them
  unqualified.
- `aurora_run(on_exit = )` runs a cleanup function when the server stops
  (e.g. `pool::poolClose()`), on plumber2’s `"end"` lifecycle event.
- `aurora_dockerfile(tz = )` bakes `ENV TZ` (default `America/Recife`);
  the default `aurora_source` is pinned to a release tag for
  reproducible builds.

### Fixes

- Helpers are sourced with the app directory as the working directory,
  so app-root-relative paths (`config::get("data/config.yml")`,
  `readRDS("data/x.rds")`) resolve as they did under the plumber-v1
  entrypoint.
- Helper/router/UI-builder load failures name the offending file and
  hint a missing package, instead of a bare `loadNamespace` error.
- Alpine Dockerfiles get per-package system deps (`sf` -\>
  gdal/geos/proj, `RPostgres` -\> libpq, …) plus gfortran/libgfortran;
  `.dockerignore` excludes `data/`.

### Docs

- Refreshed README and pkgdown home; modern bslib theme keyed to the
  logo (Inter + Jost + JetBrains Mono, warm palette, light/dark switch);
  package authors.

## aurora 0.1.0

First release (2026-06-01). A complete dev loop, theming, UI↔︎API wiring,
opt-in auth/data/telemetry, Docker/ShinyProxy generation, three worked
examples, and a pkgdown site. `R CMD check` is clean (0 errors / 0
warnings).

### Dev loop

- [`aurora_create_app()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_create_app.md)
  (templates: `minimal`, `auth`),
  [`aurora_build_ui()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_build_ui.md),
  [`aurora_app()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_app.md),
  [`aurora_run()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_run.md),
  [`aurora_add_route()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_add_route.md).
- `aurora_run(watch = TRUE)`: live-reload rebuilds the static UI when
  `build_ui.R`/`ui_modules/` change (polls via `later`).

### Theming

- Theming via **brand.yml**: the `minimal` template ships `_brand.yml`
  and uses `bs_theme(version = 5, brand = TRUE)`; bslib bakes the theme
  into the static HTML at build time. aurora builds no theming layer.

### UI ↔︎ API

- [`aurora_component()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_component.md):
  thin helper emitting an element wired to a JSON endpoint via
  `data-endpoint`; app JS renders. No rendering JS shipped.

### Auth (opt-in)

- JWT-cookie scheme
  [`aurora_auth_jwt()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_auth_jwt.md) +
  [`aurora_jwt_token()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_jwt_token.md),
  [`aurora_jwt_decode()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_jwt_decode.md),
  [`aurora_jwt_guard()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_jwt_guard.md),
  [`aurora_set_auth_cookie()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_set_auth_cookie.md),
  [`aurora_clear_auth_cookie()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_set_auth_cookie.md).
  The `auth` template gates `/api/*` with a `@header` guard and
  [`reqres::abort_unauthorized()`](https://reqres.data-imaginist.com/reference/abort_http_problem.html).

### Data

- [`aurora_data_store()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_data_store.md) +
  [`aurora_data_register()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_data_register.md),
  [`aurora_data_get()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_data_get.md),
  [`aurora_data_names()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_data_names.md):
  globals-free store that hot-reloads a dataset when its file changes on
  disk.

### Telemetry

- OpenTelemetry logging via `aurora_run(otel = TRUE)` /
  `aurora_app(otel=)` / `AURORA_OTEL` — wires
  `api_logger(logger_otel())`, off by default.

### Deploy

- [`aurora_dockerfile()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_dockerfile.md)
  with a `flavor` argument: `"debian"` (default; `rocker/r-ver` + Posit
  Package Manager binaries) or `"alpine"` (`rhub/r-minimal`
  - `installr`, a tiny source-built image).
    [`aurora_build_image()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_build_image.md)
    and
    [`aurora_shinyproxy_yaml()`](https://aurora-govpe.github.io/aurora-rpkg/reference/aurora_shinyproxy_yaml.md)
    (emits a ShinyProxy `proxy.specs` block).

See the package website for the full reference and articles.
