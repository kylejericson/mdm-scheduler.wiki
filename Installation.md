# Installation

## What you need

Docker with the Compose plugin. That's it — no Python, no separate database, no
reverse proxy to configure. Roughly 1 GB of disk for the images, and a host that
can reach your MDM's API over HTTPS.

Both `linux/amd64` and `linux/arm64` are published, so a Raspberry Pi 4/5 or an
Apple-silicon VM works as well as an x86 box.

## Quick start

```bash
git clone https://github.com/kylejericson/mdm-scheduler.git
cd mdm-scheduler
./scripts/bootstrap.sh        # generates SECRET_KEY, asks for a UI password
docker compose up -d
```

Open `http://<host>:8000` and sign in as **admin** with the password you just
set. Add an MDM instance, press **Test**, then go to **Users** to create real
accounts and enrol a second factor.

`bootstrap.sh` only writes a `.env` file. Do it by hand if you prefer:

```bash
cp .env.example .env
printf 'SECRET_KEY=%s\n' "$(openssl rand -hex 32)" >> .env
$EDITOR .env                  # set ADMIN_PASSWORD and TZ
```

> **Back up `SECRET_KEY` alongside the data volume.** It encrypts your stored MDM
> credentials. Restore a database without it and every credential is unreadable —
> you'd re-enter them all. `bootstrap.sh` deliberately refuses to overwrite an
> existing `.env` for this reason.

## Build from source instead

`compose.yaml` pulls a prebuilt multi-arch image from GHCR. To build locally —
also what you want if you're modifying the code:

```bash
docker compose -f compose.dev.yaml up -d --build
```

The Caddy sidecar is always built locally in both cases, because DNS-01
validation needs DNS provider modules compiled into the Caddy binary. That first
build takes several minutes; it's Go compiling, not a hang.

## What it publishes

| Port | Serves |
|---|---|
| 8000 | The app directly, plain HTTP. Handy on a LAN, and it's how you configure HTTPS in the first place |
| 80 | Caddy — HTTP, plus ACME HTTP-01 challenges |
| 443 | Caddy — HTTPS once you enable it |

Set `PORT`, `HTTP_PORT` or `HTTPS_PORT` in `.env` if any of those clash with
something already on the host.

## Dockge

Dockge reads `compose.yaml` directly, so clone into your stacks directory:

```bash
cd /opt/stacks
git clone https://github.com/kylejericson/mdm-scheduler.git
cd mdm-scheduler && ./scripts/bootstrap.sh
```

Refresh Dockge and start the `mdm-scheduler` stack.

## Portainer

Point a Git stack at the repository, then add `SECRET_KEY`, `ADMIN_PASSWORD` and
`TZ` as stack environment variables instead of using a `.env` file.

## Volumes

| Volume | Holds |
|---|---|
| `mdm_scheduler_data` → `/data` | SQLite database (instances, schedules, run logs) and uploaded branding |
| `mdm_scheduler_caddy_data` → `/data` in the Caddy container | TLS certificates and the ACME account |
| `mdm_scheduler_caddy_config` → `/config` | Caddy's autosaved configuration |

Back up the first one, together with `SECRET_KEY`. The other two rebuild
themselves — losing them costs a fresh certificate issuance, nothing more.

Upgrading from the old `jamf-scheduler` name? Set `DATA_VOLUME` in `.env` to the
existing volume name (find it with `docker volume ls`) to keep your instances and
history.

## First steps after it's up

1. **Your account** → register a passkey (needs [[HTTPS]] first) or an
   authenticator app, and save the recovery codes.
2. **Users** → create accounts for anyone else, with the narrowest role that
   works. See [[Users and Roles]].
3. **Users → Security policy** → turn off break-glass once your recovery codes
   are saved somewhere safe.

## Verify

```bash
curl -s localhost:8000/health
```

Returns JSON with the running version. If that works and the UI loads, move on to
[[Connecting Jamf Pro]] or [[Connecting Iru]].
