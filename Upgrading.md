# Upgrading

## Scripted, on Proxmox

If the stack runs in a Proxmox LXC, `scripts/deploy.sh` from the release does
all of it from your workstation — backs up the data volume, `.env` and the
current code, copies the tarball via the Proxmox host, extracts, rebuilds,
waits for `/health`, and then — only if that worked — commits, tags and pushes
the release to GitHub:

```bash
./deploy.sh ~/Downloads/mdm-scheduler-3.0.0.tar.gz
```

Deploy runs before publish on purpose: a tag is what other people pull, so it
should never point at a build that didn't start.

- `--no-git` deploys without touching the repo
- `--no-deploy` publishes without touching the container
- `PVE_HOST`, `CTID`, `STACK_DIR`, `COMPOSE_FILE`, `REPO_DIR` and `BRANCH`
  override the defaults

It stops before changing anything if the backup fails, refuses a tag that
already exists locally or on the remote, and scans the staged diff for
high-entropy secrets before pushing.

## By hand

```bash
cd mdm-scheduler
git pull

docker compose pull && docker compose up -d          # prebuilt image
docker compose -f compose.dev.yaml up -d --build     # built from source
```

Database migrations run at startup — a forward-only `ADD COLUMN` step — so there
is nothing to apply by hand. Schedules, run history, branding, credentials and
certificates live in volumes and survive upgrades.

Confirm afterwards:

```bash
curl -s localhost:8000/health
```

## Before you upgrade

**Back up the data volume and `SECRET_KEY` together.** Not because upgrades are
risky, but because that pair is the only thing that can't be rebuilt, and an
upgrade is when people notice they never had a backup.

```bash
docker run --rm -v mdm_scheduler_data:/data -v "$PWD:/backup" \
  alpine tar czf /backup/mdm-scheduler-data.tar.gz -C /data .
```

Keep `SECRET_KEY` with that archive. Restoring the database onto a container with
a different key leaves every stored credential unreadable.

## Version-specific notes

Short form here; the full account of each release is in [[Release Notes]].

### Upgrading to 3.0.0

This release adds accounts, MFA and an audit log. **Nothing breaks and there is
nothing to migrate**: on first boot your existing `ADMIN_PASSWORD` becomes an
`admin` account with that same password, and you sign in exactly as before.

Three things to do afterwards, in order:

1. **Your account** → register a passkey or an authenticator app, and save the
   recovery codes somewhere you can reach without that device.
2. **Users** → create accounts for anyone else who uses it, with the narrowest
   role that works. Operators can schedule jobs without ever seeing an API
   credential.
3. **Users → Security policy** → turn off break-glass. `ADMIN_PASSWORD` skips
   MFA by design, which is your way back in from a lost authenticator — and a
   way past MFA for anyone who can read your environment. Once recovery codes
   are saved, that trade stops being worth it.

Set up [[HTTPS]] *before* registering passkeys. They bind to a hostname, so one
registered on the LAN address is useless afterwards — and a bare IP can't be a
relying party at all.

New environment variables are all optional; see [[Configuration]].


### Upgrading to 2.3.2 or later

Fixes a real problem: on earlier versions, restarting the Caddy container
silently dropped HTTPS entirely — the site stopped answering on 443 while the UI
still showed HTTPS as enabled. If you run HTTPS, this upgrade is worth doing.

`compose.yaml` changes in this release, so pull the new file rather than only
rebuilding the image.

### Upgrading to 2.1.0 or later

Secrets moved into `.env`. If your stack previously carried `SECRET_KEY` and
`ADMIN_PASSWORD` inline in `compose.yaml`, **copy them out before overwriting
it** — replacing `SECRET_KEY` orphans every stored credential.

Lost it already? If the old container is still running, you can read it back:

```bash
docker inspect mdm-scheduler | grep SECRET_KEY
```

### Upgrading from `jamf-scheduler` (pre-2.0.0)

The project was renamed to `mdm-scheduler` throughout — repo, directory, image,
container, volume and UI. To keep your existing data volume, set `DATA_VOLUME` in
`.env` to its current name:

```bash
docker volume ls | grep scheduler
```

Compose will warn that the volume was created for a different project. That's
cosmetic — it's using the volume you named, and your data is intact.

Renaming the stack directory means stopping the stack first:

```bash
cd /opt/stacks
docker compose -f jamf-scheduler/compose.yaml down
mv jamf-scheduler mdm-scheduler
cd mdm-scheduler
docker compose up -d
```

## Rolling back

Images are tagged by version, so pin the previous one in `compose.yaml`:

```yaml
image: ghcr.io/kylejericson/mdm-scheduler:2.3.1
```

Then `docker compose up -d`. Migrations are forward-only — added columns are
harmless to an older build, which simply ignores them — but a rollback across a
release that changed data semantics is worth testing on a copy of the volume
first.
