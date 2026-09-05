# HTTPS

The stack ships a Caddy sidecar that fronts the app and gets certificates from
Let's Encrypt. You configure it in the UI under **Branding → HTTPS**; the app
renders a Caddyfile and hands it to Caddy's admin API, which reloads with no
downtime. Renewal is automatic — there is no cron to maintain.

## Pick a challenge type first

Let's Encrypt has to verify you control the hostname. Two ways, with very
different prerequisites:

| | HTTP-01 | DNS-01 |
|---|---|---|
| Needs | Public A record + inbound port 80 forwarded to the container | A DNS API token for the zone |
| Exposure | **The console becomes reachable from the internet** | Nothing opened; host can stay on a private network |
| Renewal | Port 80 must stay open permanently | Nothing to keep open |

There is no offline or email-only validation. The contact email only receives
expiry notices.

**For a tool that can wipe a fleet, DNS-01 with a LAN-only host is the safer
posture.** One password, no MFA, no rate limiting, no lockout — that's the login
page HTTP-01 puts on the public internet. Use HTTP-01 only if you actually need
remote access, and if you do, put something in front of it (VPN, Cloudflare
Access, an allowlist on the router).

## Setting it up

1. **Branding → HTTPS.**
2. **Serve HTTPS** on.
3. **Hostname** — the public name, e.g. `mdm.example.com`. Normalised to
   lowercase.
4. **Contact email** — for Let's Encrypt expiry notices.
5. **Validation method** — HTTP-01 or DNS-01.
   - HTTP-01: make sure the A record resolves and port 80 reaches the container
     *from outside*. Testing from inside your own LAN proves nothing; most
     routers don't hairpin NAT.
   - DNS-01: pick your provider and paste an API token scoped to that zone.
6. **Use Let's Encrypt staging** — tick this for the first attempt. Worth one run
   before spending production rate limit.
7. **Save & apply**, wait ~20 seconds, then **Check certificate**.
8. Untick staging, **Save & apply** again, and see [Switching off staging](#switching-off-staging).

## DNS-01 providers

Built into the sidecar: **IONOS, Cloudflare, DigitalOcean, Hetzner, Linode,
Vultr, deSEC, DuckDNS, Gandi**. Each field shows where to create its token.

These all authenticate with a single API token, which is what the form collects.
Route 53, Azure, Google Cloud DNS, GoDaddy, OVH and Namecheap need several
credential values and would need per-provider fields before they could be
offered. Selecting an unknown provider falls back to IONOS rather than writing an
unbuildable config.

To add one: add a `--with github.com/caddy-dns/<name>` line to
`Dockerfile.caddy`, add the same name to `DNS_PROVIDERS` in `app/tls.py`, and
rebuild. A test asserts those two lists agree, so a provider offered in the
dropdown but not compiled in fails CI rather than failing at issuance time.

## Staging first, and why

Let's Encrypt production allows **5 failures per hostname per hour**. Staging has
generous limits and identical mechanics, so a misconfigured port forward costs
nothing to discover there.

A staging certificate is a real ACME certificate — it just chains to an untrusted
root, so browsers reject it. The issuer name always carries a `(STAGING)` prefix
and a silly two-word codename, e.g. `(STAGING) Baloney Bulgur YE2`. That prefix is
the reliable way to tell staging from production; the trailing code is not.

## Switching off staging

Unticking staging and applying **does not** replace the certificate on its own.
Caddy will not discard a certificate that is still valid just because the
configured CA changed, so it keeps serving the staging one.

The status line detects exactly this — staging off, staging certificate on the
wire — and tells you to restart. To force it:

```bash
docker exec mdm-scheduler-caddy rm -rf \
  /data/caddy/certificates/acme-staging-v02.api.letsencrypt.org-directory
docker restart mdm-scheduler-caddy
```

Do that **after** a successful production issuance, so the real certificate is
already in storage. That only discards a throwaway certificate — the production
one and your ACME account are in separate directories.

## Verifying

**Check certificate** in the UI does a real TLS handshake with your hostname as
SNI and reports the issuer and days remaining. A loaded config proves nothing
about whether issuance actually happened, which is why the check handshakes
rather than reading the config back.

Four states:

| Status | Means |
|---|---|
| Certificate from `Let's Encrypt E5`, valid for 89 days | Done |
| Staging certificate … | Untick staging, apply, and restart Caddy as above |
| Caddy is serving its internal certificate | Issuance hasn't succeeded — read the log |
| No TLS handshake from the Caddy sidecar | Either issuance is still in flight (wait 20s) or Caddy has no HTTPS config |

From a shell, the stronger check is chain validation rather than reading the
issuer name:

```bash
echo | openssl s_client -connect 127.0.0.1:443 -servername mdm.example.com \
  -verify_hostname mdm.example.com 2>/dev/null | grep "Verify return code"
```

`Verify return code: 0 (ok)` means the system trust store validated it.

**View generated config** shows the exact Caddyfile in use, with the DNS token
redacted, so the proxy config is reviewable rather than a black box.

## Reading Caddy's log

This is where the real answer lives when issuance fails:

```bash
docker logs mdm-scheduler-caddy --tail 100 2>&1 \
  | grep -iE "acme|challenge|certificate|error|obtain"
```

| Log line | Means |
|---|---|
| `certificate obtained successfully` | Done. Re-check status |
| `served key authentication` from several remote IPs | Let's Encrypt reached your port 80 — HTTP-01 is working |
| `Invalid response from http://…/.well-known/acme-challenge/…` | Let's Encrypt could not reach port 80 |
| `could not determine zone` | DNS-01 token is for the wrong zone, or lacks write access |
| Nothing ACME-related at all | No HTTPS config loaded — apply from the UI |

Let's Encrypt validates from several vantage points around the world, so a
handful of `served key authentication` lines from different IPs is normal and is
proof your forward works.

## Restarts

The config the app pushes to Caddy's admin API lives in Caddy's memory. Two
things keep HTTPS alive across restarts:

- The sidecar runs with `--resume`, so it reloads the config it last accepted
  rather than the plain-HTTP starting config.
- The app re-applies the stored config at startup, which covers a recreated
  container, a lost `caddy_config` volume, or a database restored onto a new
  host.

If you're on a version before 2.3.2, a `docker restart` of the Caddy container
silently dropped HTTPS entirely while the UI still showed it enabled. Upgrade.

## Notes

- The Caddy admin API (`:2019`) is reachable only on the compose network and is
  never published to the host. Anything that can reach it can reconfigure the
  proxy.
- The DNS API token is encrypted at rest with the same key as your MDM
  credentials, and is never rendered into the page.
- Certificates live on the `caddy_data` volume. Losing it costs a re-issuance,
  nothing more — but if you're rebuilding repeatedly, use staging so you don't
  burn production rate limit.
- Port 8000 still serves the app directly over plain HTTP. That's deliberate —
  it's how you get in to configure HTTPS in the first place — but don't forward
  it from the internet.
