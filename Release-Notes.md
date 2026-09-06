# Release Notes

What changed, newest first. The full detail lives in `CHANGELOG.md` in the repo;
this is the version worth reading before you upgrade.

---

## 3.0.0 — Accounts, MFA and an audit trail

The release that makes putting this on the public internet defensible.

**Upgrading is automatic.** On first boot your existing `ADMIN_PASSWORD` becomes
an `admin` account with that same password. Nothing to migrate, nothing stops
working. See [[Upgrading]].

### Named accounts and roles

Real user accounts, each with its own password (Argon2id) and its own sessions,
so sign-ins are attributable and individually revocable.

| Role | Can do |
|---|---|
| **Admin** | Everything: users, MDM instances and credentials, settings, HTTPS |
| **Operator** | Create, edit and run jobs — never sees an API credential |
| **Viewer** | Read the dashboard and run logs |

The Operator role is the one that earns its keep: someone who schedules profile
scoping every Friday does not need the ability to read your Jamf client secret.

Admins can reset a password, clear a lost second factor, disable an account, or
sign someone out everywhere. The last active admin cannot be demoted, disabled
or deleted.

Full detail: [[Users and Roles]].

### Passkeys and authenticator apps

**Passkeys (WebAuthn)** — Touch ID, Windows Hello, hardware keys. Either as a
one-step sign-in (the authenticator verifies you locally *and* proves
possession, so that's already two factors) or as a second step after a
password. Several per account, each named and individually removable.

**Authenticator apps (TOTP)** — enrolled from a QR code the app renders itself.
No CDN, and your secret never passes through third-party JavaScript.

**Ten single-use recovery codes**, stored hashed, issued with your first factor.

**Require MFA** is an admin switch: accounts without a factor can reach their
own account page and nothing else until they enrol.

One thing to know going in: passkeys bind to a *hostname*. One registered at
`mdm.example.com` will not work at `http://192.168.1.10:8000` — that's the
property that makes them unphishable. Set up [[HTTPS]] first, and keep an
authenticator app for the LAN address.

Full detail: [[Two Factor Authentication]].

### Hardening

- **Login throttling**, counted per account *and* per source IP over the same
  window. The first stops someone grinding one password; the second stops a
  spray across many usernames, which a per-account limit never notices.
- **Server-side sessions.** The cookie carries a token; only its SHA-256 is
  stored. Sessions can be listed and revoked — which a signed cookie alone can
  never be, since it stays valid until it expires no matter what you do.
  Changing a password signs out every other session.
- **TOTP codes cannot be replayed.** The 30-second step a code came from is
  burned once used, so a code read over your shoulder is useless immediately.
- **A regressed passkey counter is refused as a probable clone**, with an
  explanation rather than the library's arithmetic.
- Failed sign-ins say the same thing whether or not the account exists, so the
  login form is not a username oracle.

### Audit log

Every sign-in, failed sign-in, sign-out, break-glass use, user and role change,
factor change, session revocation, instance change, settings change and job
created/edited/deleted/run — with actor, target, detail and source address.
Filterable by actor and action.

Two deliberate design choices: the actor's username is copied onto each row
rather than joined, so deleting a user doesn't erase what they did; and
`job-run` is written *before* the run starts, so a job that hangs still shows
who set it going.

### Break-glass

`ADMIN_PASSWORD` still signs in as `admin`, skipping MFA. That's the documented
way back in after a lost authenticator — and equally a way past MFA for anyone
who can read your container's environment. Every use is its own audit action,
and there's a switch on the Users page to turn it off once your recovery codes
are saved. **Turn it off.**

### Deployment

`scripts/deploy.sh` releases in one command from your workstation: backs up the
data volume, `.env` and current code; copies the tarball through the Proxmox
host into the container; extracts, rebuilds, waits for `/health`; then commits,
tags and pushes to GitHub. Deploy runs before publish, so a tag never points at
a build that didn't start.

### Also fixed

- **TOTP no longer depends on the container's timezone.** pyotp derives its
  counter from local wall-clock time for naive timestamps, so a container with
  `TZ` set to anything but UTC would have produced codes that disagreed with
  every real authenticator app. Verification now passes explicitly UTC-aware
  timestamps.
- The "New job" empty state used to redirect operators to the instance form —
  a page they can't open. A redirect straight into a 403.

### New settings

All optional; see [[Configuration]]. `LOGIN_MAX_FAILURES`, `IP_MAX_FAILURES`,
`LOGIN_WINDOW_SECONDS`, `LOGIN_LOCKOUT_SECONDS`, `RECOVERY_CODE_COUNT`,
`AUDIT_RETENTION`, `WEBAUTHN_RP_ID`, `WEBAUTHN_RP_NAME`,
`WEBAUTHN_EXTRA_ORIGINS`.

---

## 2.3.2 — HTTPS survives a restart

**Restarting the Caddy container silently turned HTTPS off.** The config the app
sends to Caddy's admin API lives in memory, and the container starts from
`Caddyfile.initial` — plain HTTP — so any restart dropped TLS while the Branding
tab still showed HTTPS as enabled, and the site stopped answering on 443
entirely.

Fixed two ways, because they cover different failures: the sidecar now runs with
`--resume` so it reloads the config it last accepted, and the app re-applies the
stored config at startup, which covers a recreated container or a database
restored onto a new host.

`compose.yaml` changes in this release — pull the new file, don't just rebuild
the image.

## 2.3.1 — Certificate status told the truth

The status probe read `getpeercert()`, which returns `{}` whenever
`verify_mode` is `CERT_NONE` — Python only builds that dict as a side effect of
validating the chain, and this check deliberately doesn't validate. A perfectly
good certificate was reported as "Caddy served no certificate for that
hostname". It now reads the DER and parses it.

Staging certificates are also called out as their own state. A staging cert is a
real ACME certificate, so nothing flagged it, yet no browser trusts it — the
most confusing possible way for HTTPS to look finished.

## 2.3.0 — Packaged for other people

`scripts/bootstrap.sh`, a rewritten README, release documentation, issue and PR
templates. First run is clone → bootstrap → `docker compose up`.

## 2.2.x — Nine DNS providers

DNS-01 via IONOS, Cloudflare, DigitalOcean, Hetzner, Linode, Vultr, deSEC,
DuckDNS and Gandi. A test cross-checks the dropdown against the modules actually
compiled into the Caddy image, so offering a provider that was never built in
fails CI rather than failing at issuance time.

## 2.1.0 — HTTPS from the Branding tab

Let's Encrypt via a Caddy sidecar, configured in the UI. Both ACME challenges,
a staging toggle, and certificate status read from a real TLS handshake rather
than from the config.

## 2.0.0 — Iru support, and a new name

Renamed from Jamf Pro Scheduler. Instances carry a vendor, and picking an Iru
instance swaps the whole action menu, its pickers and its discovery calls. All
24 Iru device actions, plus blueprint moves by serial number.

## 1.x — Jamf Pro

MDM commands on the documented `/api/v2/mdm/` endpoints, serial-number
targeting, the pre-flight capability check, org branding, light/dark mode and
the built-in help page.
