<p align="center">
  <img src="docs/apogee-logo.svg" width="128" height="128" alt="Apogee logo">
</p>

<h1 align="center">Apogee</h1>

The [Apogee](https://github.com/venomous-maker) web framework for
[Grav](https://github.com/venomous-maker/grav): one `Application` that wires
every Apogee module from your `.env` and `config/*.json`.

**The modules it wires:**

| Area | Modules |
|---|---|
| Foundations | support, container, config, events |
| HTTP | http, routing, validation, session, view, auth |
| Background work | queue, scheduler, mail |
| Command line | console |
| Data and logs | grav-cache, grav-redis, grav-orbit (the ORM), grav-logger |
| Security and files | crypt, storage (local and S3 disks), lang (translations) |
| Real time | broadcast, sockets (a Pusher-protocol WebSocket server) |
| Product | pennant (feature flags), scout (search), socialite (OAuth and OpenID Connect sign-in), http-client |
| Watching | telescope (debugging), pulse (production metrics), queue-dashboard |

**What it adds:**

- service providers, including deferred ones
- the framework's console commands and `make:*` generators
- maintenance mode

```typescript
import "std"
import "apogee-framework"
use apogee.*

fn main() {
    let app = Application.configure(".")
        .withProviders([new AppServiceProvider() as ServiceProvider])
        .withRouting(fn(r: Router) { webRoutes(r) }, fn(r: Router) { apiRoutes(r) })
        .withMiddleware(fn(m: MiddlewareSetup) { m.alias("tenant", new IdentifyTenant()) })
        .withExceptions(fn(k: HttpKernel) { k.renderUsing("PaymentError", fn(e: Exception, req: Request) -> Response { return Response.json({"error": "payment"}, 402) }) })
        .withSchedule(fn(s: Schedule) { s.command("reports:send").dailyAt("07:00").onOneServer() })
        .withMigrations([new CreateUsers() as Migration, new CreatePosts()])
        .withSeeders([new DatabaseSeeder() as Seeder])
        .create()
    Process.exit(app.run(Process.args()))     // ./app serve | migrate | queue:work | schedule:run | make:model Post -m …
}
```

## The application

- **Paths:** `basePath`, `path(sub)`, `configPath`, `storagePath`,
  `resourcePath`, `databasePath`, `publicPath`.
- **Environment:** `isLocal()`, `isProduction()`, `environmentIs([...])`,
  `runningInConsole()`, `isDownForMaintenance()`.
- **Services:** `make::<T>()` resolves a service. `http()`, `router()`,
  `console()` and `schedule()` give the kernels.
- **Lifecycle:** `booting`, `booted`, `terminating` and `terminate` hooks.
- **Without a server or a terminal:** `app.handle(request)` sends a request
  through the app, and `app.call("migrate")` with `app.output()` runs a
  command. Both are for tests.

**Configuration** is read in this order:

1. `.env`, then `.env.<APP_ENV>` and `.env.local`
2. `config/*.json` (`config/app.json` becomes `app.*`)
3. the defaults in `defaults.grav`, each taken from an environment variable
   such as `DB_CONNECTION`, `QUEUE_CONNECTION`, `MAIL_MAILER` or `CACHE_STORE`

## Service providers

```typescript
class AppServiceProvider extends ServiceProvider {
    fn register() { self.app.container.singleton::<Payments>(fn(c: Container) -> Payments { return new Payments(Config.getString("services.stripe.key")) }) }
    fn boot(events: Events, gate: Gate) {                 // parameters from the container
        events.listen::<OrderPaid>(fn(e: OrderPaid) { … })
        gate.define("admin", fn(u: any, a: Array<any>) -> any { return (u as User).isAdmin })
    }
}
class ReportsProvider extends ServiceProvider {
    fn provides() -> Array<string> { return [nameof(Reports)] }   // deferred: registered when a Reports is first made
    fn register() { … }
}
```

## Modules that connect themselves

A module ships a class extending `ApogeePackage` (apogee-package): its default
settings, its migrations, its commands, and what it binds, registers and
routes. When the app is created every such class in the program is found,
its defaults applied under the app's own configuration, its migrations added
to `migrate`, and it is registered and booted like a provider: importing the
module is all it takes. The modules the framework ships (crypt, storage, lang,
broadcast, sockets, pennant, scout, telescope, pulse, queue-dashboard,
socialite) and apogee-fortify, -permission and -sanctum connect this way;
`app.packages` lists what was connected. A module's tables come from its
migrations, so run `migrate` after adding one. `<name>.enabled = false` leaves
a package out.

Each framework provider builds its module from the configuration, as a
singleton made on first use:

| Provider | What it sets up |
|---|---|
| Logging | `single`, `daily`, `stderr`, `stack` and `null` channels |
| Events | discovery of listener classes; queued listeners go to the queue |
| Cache | `memory`, `file`, `redis` or `database` |
| Database | the default connection, a pool, the migrator; Orbit models carried by id in queued jobs; validation's `unique`/`exists` through Orbit |
| Queue | `sync`, `memory`, `database` or `redis`; failed jobs in a file or table; batches in the cache |
| Views | the template paths, the shared `appName` and `appUrl`, and `route()` |
| Mail | `log`, `smtp`, `array` and `sendmail` mailers |
| Notifications | the sender (apogee-notifications) over mail, database, broadcast and log; `notifications.store` is `memory`, `cache` or `database` (`NOTIFICATIONS_STORE`), capped at `notifications.limit` per user; `user.notify(x)` and `Notifications` work everywhere |
| Session | `file`, `memory` or `redis` |
| Auth | a gate with discovered policies; `web` (session), `api` (token) and `basic` guards over `auth.model` |
| Routing | the router and HTTP kernel (see below) |
| Schedule | the schedule, in the app's time zone |
| Console | the commands below, plus your discovered `ConsoleCommand`s |
| Crypt | `Crypt` with the app key (`APP_PREVIOUS_KEYS` still read); a `MessageSigner` |
| Storage | the `local` (`storage/app`) and `public` disks, and `s3` when `AWS_BUCKET` is set; `FILESYSTEM_DISK` is the default |
| Lang | a translator over `lang/`, in `app.locale` with `APP_FALLBACK_LOCALE` |
| Broadcasting | `BROADCAST_CONNECTION`: `null`, `log` or `sockets` (`SOCKETS_URL`, `SOCKETS_APP_ID/KEY/SECRET`); events dispatched as `BroadcastEvent`s go out; `POST /broadcasting/auth` signs private and presence channels |
| Features | `FEATURES_STORE`: `database` (default), `cache` or `memory`; the `feature:name` middleware |
| Scout | `SCOUT_DRIVER`: `database` (full-text search in the app's database, the default), `meilisearch` (`MEILISEARCH_HOST`, `MEILISEARCH_KEY`) or `memory` |
| Telescope | `TELESCOPE_ENABLED` (default: only when `APP_ENV=local`): every request with what it did, at `/telescope` |
| Pulse | `PULSE_ENABLED`: per-minute production metrics, at `/pulse` |
| Queue dashboard | `QUEUE_DASHBOARD_ENABLED`: jobs, waits, failures and batches, at `/queue-dashboard` (`QUEUE_DASHBOARD_DRIVER`: `database`, `redis` or `memory`) |
| Socialite | each provider with a client id (`GITHUB_CLIENT_ID`, `GOOGLE_CLIENT_ID`… and `_CLIENT_SECRET`, `_REDIRECT_URI`; `MICROSOFT_TENANT`, `GITLAB_HOST`, `OIDC_ISSUER`) |

The three dashboards answer anyone on this machine when `APP_ENV=local`.
Anywhere else they answer only a signed-in user whom the gate allows
`viewTelescope`, `viewPulse` or `viewQueueDashboard`:

```typescript
gate.define("viewPulse", fn(user: any, args: Array<any>) -> any { return (user as User).isAdmin })
```

Their routes run with the session (so the gate knows who is signed in) and
the `same-origin` middleware: a request that changes something is refused
when its `Origin` (or `Referer`) names another site, so no other page can
press a dashboard's buttons for a signed-in admin.

An app key too short to encrypt with (under 32 bytes) leaves `Crypt` unset
rather than stopping the app; `key:generate` makes one that is long enough.

**Routing in detail:**

- **Middleware aliases:** `session`, `csrf`, `auth`, `guest`, `can` and
  `throttle`.
- **Groups:** `web` (session and CSRF) and `api` (throttled, under `/api`).
- **Every request:** the maintenance check runs first, including on unknown
  paths.
- **After the response:** after-response jobs run.
- **Errors:** they're reported to the log.

## Commands

| | |
|---|---|
| App | `about [--json]`, `env`, `key:generate [--show]`, `config:show [key]`, `route:list [--method --name --path --json]`, `serve [--host --port --workers]`, `down [--secret --with-secret --retry --refresh --status --message --allow]`, `up`, `inspire` |
| Database | `migrate [--seed --isolated]`, `migrate:status`, `migrate:rollback [--step]`, `migrate:reset`, `migrate:refresh [--seed]`, `migrate:fresh [--seed]`, `db:seed [--class]` (each asks first in production unless `--force`) |
| Queue | `queue:work [connection] [--queue=high,default --tries --timeout --sleep --backoff --max-jobs --max-time --memory --rest --threads --stop-when-empty --once]`, `queue:failed`, `queue:retry id… / --all`, `queue:forget`, `queue:flush [--hours]`, `queue:restart`, `queue:clear`, `queue:monitor queues [--max]` |
| Schedule | `schedule:run`, `schedule:work`, `schedule:list`, `schedule:test`, `schedule:interrupt`, `schedule:clear-cache` |
| Other | `cache:clear`, `view:clear`, `mail:test to [--mailer]`, `sockets:serve [--host --port]`, `telescope:prune [--hours]`, `telescope:clear`, `pulse:clear` |
| Generators | `make:command`, `controller [--resource --api --invokable --model]`, `middleware`, `request`, `resource`, `model [-m -c -f -s --policy -a]`, `job [--unique]`, `event`, `listener [--event --queued]`, `mail [--markdown]`, `notification`, `policy [--model]`, `provider`, `rule`, `migration [--create --table]`, `seeder`, `factory`, `test` |

## Serving

`./app serve` runs the standard library's HTTP server: one event-loop thread
per CPU, with every connection kept alive. Out of the box it takes as many
connections at once as the process may open files for: it raises the soft
descriptor limit to the hard one. An idle connection costs about 1 KB, so
50,000 at once fit in about 60 MB. `config/http.json` tunes it:

```json
{
    "host": "*", "port": 8000,
    "workers": 0,
    "max_connections": 0,
    "idle_timeout_ms": 15000,
    "header_timeout_ms": 20000,
    "max_body_bytes": 10485760,
    "max_requests_per_connection": 0,
    "compress": false,
    "encodings": ["zstd", "br", "gzip"],
    "request_timeout_ms": 0
}
```

`compress` turns response compression on, using the first of `encodings` the
client accepts. `request_timeout_ms` is when a request's `req.context()` ends
(0: never). Hand that context to database, Redis and HTTP calls
(`pool.with(req.context(), ...)`, `Fetch.withContext(req.context())`) and they
stop when the request runs out of time.

`workers` is the number of event-loop threads (0: one per CPU). Raise it when
handlers wait on slow services, since a handler runs on its connection's loop.
`max_connections` 0 means "as many as the descriptor limit allows"; more get a
503. For a burst of thousands of new connections at once, the kernel's accept
queue (`net.core.somaxconn`, often 4096) may also want raising.

Build the server with `grav build --release` for production. It drops the
stack-trace bookkeeping and serves about a third more requests a second.

## Tracing

Set the standard OpenTelemetry variables in `.env` (or `tracing.*` in
`config/tracing.json`) and requests, database queries, Redis commands, outgoing
HTTP calls and queued jobs become spans of one trace, in `serve`, `queue:work`
and every command:

```sh
OTEL_TRACES_EXPORTER=otlp          # none (default), otlp, telescope, or telescope,otlp
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_SERVICE_NAME=shop-api         # else APP_NAME
OTEL_TRACES_SAMPLER_ARG=0.1        # keep a tenth of the traces
```

`telescope` records spans on Telescope's Spans tab, with no collector to run.
A job carries the trace it was dispatched in, so a request and the jobs it
queued are one trace. With no exporter nothing is traced, and nothing costs more.

## Migrating from several servers

When several servers start at once, each running `./app migrate`, migrations
still run once. The migrator holds a database lock while it works, so the
other servers wait for it and then find nothing left to run. With
`--isolated` (Laravel's flag), a server skips instead of waiting and exits 0.
A unique index on the migrations table backs the lock up.

## Maintenance mode

`./app down --secret=letmein --retry=60` sends a 503 to everyone, with a
`Retry-After` header and JSON or a page depending on the request. These still
get through:

- the IPs passed with `--allow`
- `/up`, the health check
- browsers that visited `/letmein`, which get a signed bypass cookie

The state is a file, so every process sharing the storage directory sees it.

## Tests

```
grav test tests/framework.grav
```

The tests run an app from a temporary folder through its configuration,
providers, migrations, seeders, HTTP routes, validation, token auth, a queued
job that sends mail, maintenance mode and the commands.
