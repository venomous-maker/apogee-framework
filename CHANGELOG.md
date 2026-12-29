# Changelog

Every release of apogee-framework, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.9.2 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.9.1 (2026-12-29)

### Security

- Uses apogee-auth 0.3.1: signing in no longer
  tells which accounts exist (an unknown email costs a password check, as a wrong password does).

## 0.9.0 (2026-12-29)

Needs grav 1.24.0 or later.

- An app's `main` can be `fn main(args: Array<string>) -> int { return app.run(args) }`.
  `Process.exit(app.run(Process.args()))` still works.
- Written-out lists, with no cast on the first item: `withProviders(new AppServiceProvider())`,
  `withMigrations(new CreateUsers(), new CreatePosts())`, `withSeeders(...)`,
  `group("api", "throttle:60,1", "auth:api")`, `environmentIs("local", "staging")` and
  `app.call(command, ...answers)`. The array forms stay.

## 0.8.0 (2026-12-18)

### Security

- Uses the releases that fix the issues reported by @Steiner-254: apogee-http 0.5.0,
  apogee-validation 0.4.0, apogee-view 0.3.0, apogee-mail 0.5.0, apogee-notifications
  0.2.0, grav-db 0.4.1 and grav-orbit 0.4.0. **Breaking** for an app that relies on what
  they change: the `image` rule takes no SVG (`image:allow_svg` does), file rules judge the
  bytes, a notification's `line()` is plain text (use `markdown()` for markup), and `insert`
  returns 0 when no row was added.

### Database

- A thread whose database connection is gone, and cannot reconnect by itself, gets a new
  one at its next request instead of failing until the app restarts.

## 0.7.3 (2026-12-16)

- On SQLite, a package's background thread (Telescope's writer) writes through a
  connection of its own. It shared the main thread's, and the two at once could
  crash the program, hang it or damage the database: `migrate` on a new database
  with `APP_ENV=local` failed about half the time.

## 0.7.2 (2026-12-15)

- apogee-routing 0.3.4: `throttle:` counts each route on its own (unnamed routes
  of the API group shared one allowance), and signed-in users apart from others
  behind the same IP.

## 0.7.1 (2026-12-15)

- Dependencies moved to their new releases: apogee-http-client 0.3.1, apogee-socialite 0.2.5, apogee-scout 0.2.5. A POST that timed out over a reused
  connection could be sent twice; it no longer can.

## 0.7.0 (2026-12-15)

- Controller actions can take a `RequestData`: the request as a typed, validated
  object (apogee-validation 0.3.0), and `FormRequest.into::<T>()` gives one.
- Route model binding with no code on the model: grav-orbit 0.3.5 gives every
  `Model` Laravel's `routeKeyName()` and `resolveRouteBinding` family, and
  apogee-routing 0.3.3 calls them, adds `.withTrashed()` on routes and fills
  `{post:slug}` with the slug in URLs.
- Dependencies moved to their new releases: apogee-validation 0.3.0, apogee-session 0.2.5, apogee-auth 0.2.5, apogee-package 0.1.4, apogee-crypt 0.2.4, apogee-pennant 0.2.4, apogee-storage 0.2.4, apogee-queue-dashboard 0.3.4, apogee-pulse 0.2.4, apogee-sockets 0.2.4, apogee-socialite 0.2.4, apogee-lang 0.2.4, apogee-telescope 0.3.1, apogee-scout 0.2.4, apogee-broadcast 0.2.4, apogee-notifications 0.1.1.

## 0.6.0 (2026-12-15)

### Breaking changes

- Notifications live in apogee-notifications, which the framework imports, so
  an app's code is unchanged. A package that imported `Notification` or
  `NotificationSender` from apogee-mail imports apogee-notifications instead.

### Requirements

- Needs grav 1.18.1 or later. Uses apogee-mail 0.4.0, apogee-notifications
  0.1.0, grav-cache 0.2.6 (the memory cache no longer grows with every key it
  ever held) and grav-orbit 0.3.4 (`rememberTotals`, NULLs in text columns).

### Notifications

- Notifications come from apogee-notifications (imported with the framework),
  wired by a new `NotificationServiceProvider`: the sender has the mail manager
  (a `MailMessage` can pick its mailer), the queue, events and the log, and is
  `Notifications`' sender, so `user.notify(x)` works anywhere.
- `notifications.store` (`NOTIFICATIONS_STORE`): `memory` (the default), `cache`
  (the app's cache store) or `database` (the `notifications` table:
  `CreateNotificationsTable`). `notifications.limit` (200) caps each user's in
  memory and cache; `notifications.cache_ttl` expires cached ones.

## 0.5.0 (2026-12-11)

### Requirements

- Needs grav 1.17.0 or later. Uses grav-redis 0.3.0, grav-db 0.3.0,
  apogee-http 0.4.0, apogee-http-client 0.3.0, apogee-queue 0.4.0 and
  apogee-telescope 0.3.0 (deadlines through `Context`, and tracing).

### Tracing

- `tracing.*`, from the OpenTelemetry variables (`OTEL_TRACES_EXPORTER`,
  `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME`, `OTEL_TRACES_SAMPLER_ARG`):
  exporter `otlp`, `telescope` (Telescope's Spans tab) or both. The server, queue
  workers and commands trace requests, queries, Redis and HTTP calls and jobs.
  Off by default.

### Serving

- `http.request_timeout_ms` (where `req.context()` ends) and `http.encodings`
  (the codings `compress` uses, best first: zstd, br, gzip by default).

## 0.4.5 (2026-12-10)

- A setting that needs Redis (`CACHE_STORE`, `SESSION_DRIVER` or
  `QUEUE_CONNECTION` set to `redis`) without a `REDIS_URL`, or with one that is
  not a Redis URL, stops the app at start with a message naming both, instead
  of "not a Redis URL: " at the first request that touched the cache.
- The database connects at its first query, not at start: commands that read
  no rows (`key:generate`, `make:*`, `route:list`) run with the database down
  or not yet created. Needs grav-orbit 0.3.3 (`DB.connectLazily`).

## 0.4.4 (2026-12-09)

- apogee-routing 0.3.2: `@Mounted` controllers, mounted inside a route group
  with `router.mount::<C>()` (the boot-time `discover()` skips them).

## 0.4.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-support 0.2.1, apogee-container 0.2.1, apogee-config 0.2.1, apogee-events 0.2.1, apogee-http 0.3.1, apogee-routing 0.3.1, apogee-validation 0.2.2, apogee-session 0.2.4, apogee-view 0.2.2, apogee-auth 0.2.4, apogee-queue 0.3.4, apogee-console 0.2.5, apogee-scheduler 0.2.6, apogee-mail 0.3.3, apogee-package 0.1.3, apogee-crypt 0.2.3, apogee-storage 0.2.3, apogee-lang 0.2.3, apogee-sockets 0.2.3, apogee-broadcast 0.2.3, apogee-queue-dashboard 0.3.3, apogee-pennant 0.2.3, apogee-scout 0.2.3, apogee-telescope 0.2.3, apogee-pulse 0.2.3, apogee-socialite 0.2.3, grav-cache 0.2.5, grav-orbit 0.3.2, grav-logger 0.2.2.

## 0.4.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-auth, apogee-broadcast, apogee-console, apogee-crypt, apogee-lang, apogee-mail, apogee-package, apogee-pennant, apogee-pulse, apogee-queue, apogee-queue-dashboard, apogee-scheduler, apogee-scout, apogee-session, apogee-socialite, apogee-sockets, apogee-storage, apogee-telescope, grav-cache, grav-redis.

## 0.4.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-broadcast, apogee-console, apogee-crypt, apogee-lang, apogee-mail, apogee-package, apogee-pennant, apogee-pulse, apogee-queue, apogee-queue-dashboard, apogee-scheduler, apogee-scout, apogee-socialite, apogee-sockets, apogee-storage, apogee-telescope, grav-cache, grav-db, grav-orbit.

## 0.4.0 (2026-11-25)

Needs grav 1.12.0 or newer.

- Modules connect themselves: every class extending `ApogeePackage`
  (apogee-package) is found when the app is created, its defaults applied,
  its migrations added to `migrate`, and it is registered and booted;
  `app.packages` lists them.
- The bundled modules are packages now: their settings, wiring, commands and
  middleware moved out of the framework into each module, and their tables
  into migrations (run `migrate`; they were made at boot before).

### Dependencies

- Uses apogee-http 0.3.0, apogee-routing 0.3.0, apogee-validation 0.2.1, apogee-session 0.2.2, apogee-view 0.2.1, apogee-auth 0.2.2, apogee-queue 0.3.1, apogee-console 0.2.2, apogee-scheduler 0.2.3, apogee-mail 0.3.0, apogee-package 0.1.0, apogee-crypt 0.2.0, apogee-storage 0.2.0, apogee-lang 0.2.0, apogee-sockets 0.2.0, apogee-broadcast 0.2.0, apogee-queue-dashboard 0.3.0, apogee-http-client 0.2.0, apogee-pennant 0.2.0, apogee-scout 0.2.0, apogee-telescope 0.2.0, apogee-pulse 0.2.0, apogee-socialite 0.2.0, grav-cache 0.2.2, grav-orbit 0.3.0 (from their GitHub tags).

## 0.3.1 (2026-11-21)

- The newest releases of the modules: Pennant keeps resolved values a moment
  (a flag check costs a lookup, not a query), Telescope's N+1 check and Pulse's
  recording are cheaper.
- Laid out by `grav fmt` and tidied as grav 1.11's lints suggest; no change in
  behaviour.

## 0.3.0 (2026-11-21)

Needs grav 1.10.1 or newer.

- Twelve more modules, each wired from the configuration by a provider:
  crypt, storage, lang, broadcast and sockets, pennant, scout, telescope,
  pulse, queue-dashboard, socialite and http-client. The dashboards are open
  locally and gated (`viewTelescope`, `viewPulse`, `viewQueueDashboard`)
  elsewhere; their routes run with the session and refuse cross-site
  requests that change something (`same-origin`).
- On SQLite, the modules write their tables through Orbit's connection, so
  they join a transaction in progress (a seeder's) instead of waiting on it.
- Commands: `sockets:serve`, `telescope:prune`, `telescope:clear`, `pulse:clear`.
- An app key too short to encrypt with leaves `Crypt` unset instead of
  stopping the app.

## 0.2.2 (2026-11-21)

### Requirements

- Uses apogee-queue v0.3.0, apogee-scheduler v0.2.2 and apogee-mail v0.2.2.

## 0.2.1 (2026-11-20)

### Requirements

- Uses the 0.2.1 releases of apogee-session, apogee-auth, apogee-queue, apogee-console, apogee-scheduler, apogee-mail, grav-cache, grav-redis and grav-logger.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.1 (2026-11-19)

- Uses the newer releases of apogee-queue, apogee-console, apogee-scheduler, apogee-mail, grav-cache, grav-orbit, grav-db (faster row loading and query building in grav-orbit and grav-db).

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

The [Apogee](https://github.com/venomous-maker) web framework for [Grav](https://github.com/venomous-maker/grav): one `Application` that wires every Apogee module from your `.env` and `config/*.json`.
