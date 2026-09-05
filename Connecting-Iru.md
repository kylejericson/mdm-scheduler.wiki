# Connecting Iru

Iru is the current name for Kandji. Its API still answers on the `api.kandji.io`
hostnames as well as `api.iru.com`.

## Create an API token

In Iru: **Settings → Access → API tokens**. Create a token and enable only the
permissions matching what you intend to schedule. The token is shown once.

While you're there, note the **API URL** on the same page — that's your Base URL.

## Add the instance

**Instances → Add instance**:

| Field | Value |
|---|---|
| Vendor | Iru |
| Name | Whatever you'll recognise |
| Base URL | `https://yourtenant.api.kandji.io` (US) or `https://yourtenant.api.eu.kandji.io` (EU) |
| API token | The token you just created |

Press **Test**. Selecting an Iru instance changes the whole action menu — the
Jamf policy and profile actions disappear, and blueprint moves appear.

## Token permissions

| Permission | Needed for |
|---|---|
| **Device list** | Serial number resolution, blueprint membership, the pre-flight check. Required for everything |
| **List Blueprints** | Populating the blueprint dropdowns |
| **Get Blueprint** | Naming source and destination blueprints in the run log |
| **Update Blueprint** | Moving a device to another blueprint |
| **Device Actions** | Each command is its own permission, named for what it does — `Send a blank push`, `Erase Device`, and so on. Enable only the ones you schedule |

## Endpoints used

Every call is from the official reference at `api-docs.iru.com`:

| Purpose | Endpoint |
|---|---|
| Blueprint dropdowns | `GET /api/v1/blueprints` |
| Serial resolution, membership, pre-flight | `GET /api/v1/devices` (paged, 300 per page) |
| Device actions | `POST /api/v1/devices/{id}/action/{action}` |
| Blueprint move | `PATCH /api/v1/devices/{id}` with `blueprint_id` |

## Things specific to Iru

**Locking a Mac returns an unlock PIN.** Iru generates it, and you cannot unlock
the machine without it. The PIN is captured in the run log — that log row is the
only place it exists, so don't schedule a lock you won't check the log for.

**One API call per device.** Iru has no batch command endpoint, so a job
targeting 200 devices makes 200 calls. The tenant rate limit is 10,000
requests/hour; a large fleet-wide action is well within that, but back-to-back
fleet jobs on a cron are worth spacing out.

**A device always belongs to exactly one blueprint.** There is no "unassign", so
removing a Mac from a blueprint means moving it to a different one. See
[[Iru Blueprints]].

## Iru errors worth recognising

| Error | Means |
|---|---|
| `400 Command already running` | Iru still has that command pending for the device. Wait for it to clear or expire |
| `400 Command is not allowed for current device` | The command doesn't apply to that hardware or OS version |
| `401` | Token is wrong, revoked, or the Base URL points at a different tenant |
| `403` | Token is valid but that specific permission isn't enabled |
