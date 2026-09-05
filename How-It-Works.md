# How It Works

For anyone reading the code, debugging something odd, or deciding whether to
trust it.

## Shape

```
FastAPI (routes, Jinja templates, single-password session auth)
   └── APScheduler (in-process, one job per schedule, misfire grace 1h)
         └── app/actions.py    dispatch: action name -> vendor calls
               ├── app/jamf_client.py   token cache, Classic + Pro endpoints
               └── app/iru_client.py    bearer token, device + blueprint calls
                     └── SQLite via SQLAlchemy (instances, jobs, run logs)

Caddy sidecar (separate container) — TLS termination, configured over its admin API
```

Two containers, one SQLite file, no message queue, no worker pool. A scheduled
job runs in a background thread in the same process that serves the UI.

## Modules

| File | Responsibility |
|---|---|
| `app/main.py` | Routes, session auth, forms |
| `app/models.py` | `Instance`, `Branding`, `Job`, `JobLog` |
| `app/database.py` | Engine, session scope, startup migration |
| `app/crypto.py` | Fernet encrypt/decrypt of stored secrets |
| `app/scheduler.py` | Registering, removing and executing jobs |
| `app/actions.py` | The action catalogue and dispatch |
| `app/clients.py` | Vendor abstraction — `client_for(instance)` |
| `app/jamf_client.py` | Jamf Classic + Pro API |
| `app/iru_client.py` | Iru API |
| `app/tls.py` | Caddyfile rendering, admin API, certificate status |

Routes and the scheduler never branch on vendor. They ask `clients.client_for()`
for something that speaks the right protocol, which is what made adding Iru a
new module rather than a rewrite.

## Scheduling

Schedules live in the database and are re-registered with APScheduler at startup,
so a restart doesn't lose them. Triggers are `DateTrigger` for one-shots and
`CronTrigger` for cron, each with the job's own timezone.

Times are persisted in **UTC** and rendered per job. SQLite drops `tzinfo` on
storage, so every read passes through a helper that re-attaches UTC — without it,
comparing a stored time to `now()` raises on the first restart.

`execute_job` never raises. Anything that goes wrong is caught, recorded as a
failed run with the message, and the scheduler carries on. A broken job doesn't
take down the scheduler thread or affect other jobs.

Misfire grace is one hour: a job whose fire time passed while the container was
down runs at startup if it's within that window, and is skipped otherwise.

## Credentials

`SECRET_KEY` → SHA-256 → Fernet key. Every credential field is encrypted before
it goes into SQLite and decrypted on read.

A decryption failure returns an empty string rather than raising, so a changed or
missing `SECRET_KEY` degrades to "authentication fails, here's the error" instead
of a container that won't boot.

## Migrations

Forward-only, at startup: read `PRAGMA table_info` for each table and
`ALTER TABLE ADD COLUMN` anything missing, with a default. No migration tool, no
version table, no down-migrations.

This suits a single-file SQLite app where every added column has a sensible
default. It would not suit anything needing data transformation.

## Jamf specifics worth knowing

- **The Classic API serves JSON bodies labelled `text/plain;charset=utf-8`.** The
  client parses regardless of the declared content type. Trusting the header made
  discovery silently return zero objects against real tenants.
- **Writes go as `application/xml`**, not `text/xml`.
- **Redirects are not followed.** httpx strips `Authorization` on a cross-origin
  redirect, so a redirected write would 401 confusingly or replay
  unauthenticated. A redirect raises and names the `Location`.
- **Scope writes are read-modify-write.** Fetch the current group list, add or
  remove one, PUT the whole list back. A console change between the read and the
  write is overwritten.

## The pre-flight

One paged inventory sweep per run (`/api/v1/computers-inventory`,
`/api/v2/mobile-devices-detail`, or Iru's `/api/v1/devices`) resolves management
IDs, serial numbers and management state for the whole target set, then partitions
it into sendable and skipped. Jamf commands then go out as one batched call; Iru
has no batch endpoint, so it's one call per device.

This is why MDM commands need read privileges on top of send privileges — a
frequent source of confusing 401s.

## TLS

The app never handles TLS itself. It renders a Caddyfile and POSTs it to Caddy's
admin API (`/load`, `Content-Type: text/caddyfile`), which reloads with no
downtime and no restart of the scheduler.

`/load` replaces the **entire** config, so every rendered config re-declares
`admin 0.0.0.0:2019` — omitting it would drop Caddy back to `localhost:2019`, out
of reach of the app container.

Certificate status does a real TLS handshake with the configured hostname as SNI
and parses the DER the server presents. A loaded config proves nothing about
whether issuance actually happened.

## Testing

The suite runs the real app against a fake Jamf Pro and a fake Iru, so `pytest`
needs no tenant and touches no devices. The fakes mislabel content types and
return the real error envelopes the way the real services do, which is how those
bugs stay fixed.

```bash
pip install -r requirements-dev.txt
ruff check .
pytest -q
```

CI runs lint, tests, a Docker build and a container boot check on every push and
PR.
