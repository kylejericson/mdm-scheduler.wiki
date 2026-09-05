# Configuration

Everything is environment variables, read at container start. Put them in `.env`
next to `compose.yaml`, or set them as stack variables in Portainer.

| Variable | Default | Notes |
|---|---|---|
| `SECRET_KEY` | *required* | Encrypts stored MDM credentials, signs session cookies. Generate with `openssl rand -hex 32`. Changing it makes stored credentials unreadable |
| `ADMIN_PASSWORD` | *required* | The UI password. There is no username |
| `TZ` | `UTC` | Default timezone for new schedules and for dashboard timestamps |
| `PORT` | `8000` | Host port for the app |
| `HTTP_PORT` | `80` | Host port for Caddy's HTTP listener |
| `HTTPS_PORT` | `443` | Host port for Caddy's HTTPS listener |
| `DATA_DIR` | `/data` | Where the SQLite database lives inside the container |
| `SESSION_MAX_AGE` | `86400` | Session lifetime in seconds |
| `LOG_RETENTION` | `500` | Run-log rows kept per job |
| `HTTP_TIMEOUT` | `45` | Per-request timeout against the MDM API, in seconds |
| `MAX_LOGO_BYTES` | `2097152` | Branding logo upload cap |
| `DATA_VOLUME` | `mdm_scheduler_data` | Override to adopt an existing named volume |

## SECRET_KEY

This is the one that matters. It derives the Fernet key (SHA-256 of the value)
used to encrypt every stored API credential and DNS token, and it signs session
cookies.

- Generate it once, with `openssl rand -hex 32`.
- Store it with your database backup, not only in `.env` on the host.
- If you lose it, the app still starts — decryption failures degrade to empty
  strings rather than crashing — but every instance will fail to authenticate
  until you re-enter its credentials.

## Timezones

`TZ` sets the default, but each schedule stores its own timezone. Times are
persisted in UTC and rendered per job, so a job scheduled for "07:00
America/Chicago" stays at 07:00 local across daylight-saving changes.

Any IANA zone name works (`America/Chicago`, `Europe/London`, `Australia/Sydney`).

## After changing anything

```bash
docker compose up -d          # recreates containers with the new environment
```

`docker restart` is not enough — environment variables are set at container
creation.
