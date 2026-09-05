# Upgrading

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
