# Troubleshooting

Keyed on what you actually see. For HTTPS problems, see [[HTTPS]] — that page has
its own table.

## Connecting an instance

| Symptom | Cause |
|---|---|
| **Test** reports a version but zero policies/groups | Read privileges missing, or the API Client is scoped to a Site that excludes them. A version means the credentials are fine |
| `401` immediately on Test | Wrong client ID/secret, or the client is disabled in Jamf |
| Connection timeout | Base URL wrong, or the host can't reach the tenant. No trailing slash, no `/api` on the Base URL |
| SSL verification error | On-prem tenant with a private CA — untick Verify SSL for that instance |
| Iru `401` | Token wrong or revoked, or the Base URL points at a different tenant |
| Iru `403` | Token valid, that specific permission not enabled |

## Jamf writes

| Symptom | Cause |
|---|---|
| `401` on a write, reads fine | Missing the matching `Update …` or `Send …` privilege |
| `403 INVALID_PRIVILEGE` on a `/api/v2/mdm/` endpoint | Missing `View MDM command information in Jamf Pro API`. Check you didn't add `Send MDM command information in Jamf Pro API` instead — they're near-identical names and only the first one works |
| `401` on an MDM command with all Send privileges present | Missing `Read Computers` / `Read Mobile Devices`. The pre-flight sweep needs it |
| `409` | Classic API validation error — the object rejected the change |
| A redirect error naming a `Location` | Base URL is sending you somewhere else. Fix the Base URL; redirects aren't followed because httpx strips the `Authorization` header across origins |
| `400 No command was queued for computer N` | Jamf accepted it and declined. Device isn't eligible — Erase All Content and Settings needs Apple Silicon or T2 on macOS 12+ |
| A mobile smart group resolving to nothing | `Read Smart Mobile Device Groups` is a separate privilege from the Static one |

### Reading Jamf's error envelope

Jamf's JSON errors carry their own metadata, e.g. `"id": "0", "field": null`.
That's the *error object's* id, not your device's — a null field there does not
mean the device ID you targeted was null. The run log collapses it to one line
(`INVALID_PRIVILEGE Forbidden`) to avoid exactly that confusion.

## Iru

| Symptom | Cause |
|---|---|
| `400 Command already running` | Iru still has that command pending for the device |
| `400 Command is not allowed for current device` | Doesn't apply to that hardware or OS |
| Blueprint move reports "already in destination" | Not an error — the job is idempotent and skips those |
| A lock succeeded but you can't unlock | The PIN is in the run log for that run. It exists nowhere else |

## Jobs

| Symptom | Cause |
|---|---|
| Job never fired | Container was down at fire time and it fell outside the 1-hour misfire grace window |
| One-shot job shows as paused after running | Expected. One-shots pause themselves after a successful scheduled run so the history stays visible |
| Run "succeeded" but nothing happened on devices | Read the log line. Commands can be queued but not executed — offline device, ineligible hardware, since-unenrolled |
| Run failed with "nothing sendable" | Every target was skipped by the pre-flight. The log names each one and why |
| More devices affected than expected | The target was a smart group; membership resolves when the job fires, not when you saved it |
| A scope change you made in the console disappeared | Scope writes are read-modify-write. The tool reads the current group list, edits it, and PUTs the whole thing back — a console change between the read and the write is overwritten |

## Signing in

| Symptom | Cause |
|---|---|
| "Too many failed attempts" and the password is right | Lockout, default 15 minutes. An admin can clear it by resetting that user's password |
| No **Sign in with a passkey** button | Passkeys need HTTPS on the configured hostname. Over plain HTTP the button is hidden by design — see [[Two Factor Authentication]] |
| A registered passkey isn't offered by the browser | You're on a different hostname or the LAN IP. Passkeys are bound to one domain |
| Every passkey stopped working at once | The HTTPS hostname or `WEBAUTHN_RP_ID` changed. Everyone re-enrols |
| "That passkey's signature counter went backwards" | Two authenticators are answering for one credential. Remove it and register a new one |
| TOTP codes always rejected | Clock drift on the phone — turn on automatic time |
| "That code has already been used" | Codes are single-use within their 30-second step. Wait for the next one |
| Locked out entirely | Recovery code, then another admin clearing your factors, then break-glass. See [[Two Factor Authentication]] |
| Redirected to `/account?enroll=1` on every page | MFA is required org-wide and this account has no factor yet |
| A page says "That page needs a different role" | Expected — ask an admin to change your role under Users |

## The app

| Symptom | Cause |
|---|---|
| Every instance suddenly fails to authenticate | `SECRET_KEY` changed. Stored credentials are encrypted with a key derived from it; they can't be recovered, only re-entered |
| Unstyled page, no CSS | Old versions loaded Bootstrap from a CDN at runtime. Current images vendor it at build time; upgrade |
| `ADMIN_PASSWORD` changed but the old one still works | It creates the `admin` account only on first boot; after that the account has its own password. The new value still works as break-glass |
| Can't sign in at all after an upgrade | `docker compose up -d` after changing `.env`, not `docker restart` — environment is set at container creation |
| Times look wrong | Each job carries its own timezone; the dashboard uses `TZ`. Check the job, not just the host |

## Useful commands

```bash
# version and health
curl -s localhost:8000/health

# app logs
docker logs mdm-scheduler --tail 100

# caddy logs, ACME only
docker logs mdm-scheduler-caddy --tail 100 2>&1 | grep -iE "acme|certificate|error"

# what's actually running
docker compose ps

# recreate after an .env change
docker compose up -d
```

## Filing an issue

Open one on the [repo](https://github.com/kylejericson/mdm-scheduler/issues) with
the version from `/health`, the run log line, and what you expected instead.

**Never paste credentials, tokens, client secrets or `SECRET_KEY` into an issue,
a screenshot, or a log excerpt.** Redact the tenant hostname too if it identifies
your organisation. If you've already posted one by accident, rotate it — editing
the issue doesn't remove it from the edit history.
