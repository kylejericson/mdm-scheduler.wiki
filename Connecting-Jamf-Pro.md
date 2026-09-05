# Connecting Jamf Pro

## Create an API Role and Client

In Jamf Pro: **Settings → System → API roles and clients**.

1. **API Roles** → New. Name it something like `MDM Scheduler`, and grant only the
   privileges below that match what you actually intend to schedule.
2. **API Clients** → New. Assign the role you just made, enable the client, and
   save. Jamf shows the **client secret exactly once** — copy it now.

A Jamf Pro user account with a username and password also works, but an API
Client is preferable: it's scoped by role, it doesn't consume a user seat, and it
doesn't stop working when someone's password policy fires.

## Add the instance

**Instances → Add instance**:

| Field | Value |
|---|---|
| Vendor | Jamf Pro |
| Name | Whatever you'll recognise — `Production`, `Sandbox` |
| Base URL | `https://yourtenant.jamfcloud.com` — no trailing slash, no `/api` |
| Auth type | API Client |
| Client ID / Client Secret | From the API Client you created |
| Verify SSL | Leave on unless you're on an on-prem tenant with a private CA |

Press **Test**. A healthy result reports the Jamf Pro version and a count of the
objects it can see. If it reports a version but zero objects, the credentials are
valid and the role is missing read privileges — see [[Troubleshooting]].

## Privileges

### Always needed, for discovery

- `Read Policies`
- `Read macOS Configuration Profiles`
- `Read Mobile Device Configuration Profiles`
- `Read Smart Computer Groups` **and** `Read Static Computer Groups`
- `Read Smart Mobile Device Groups` **and** `Read Static Mobile Device Groups`
- `Read Computers`, `Read Mobile Devices`

The Smart and Static group privileges are separate. Granting one gives you a
partial list, which looks like missing groups rather than a permissions problem.

### Per write action

| Action | Privilege |
|---|---|
| Enable / disable a policy | `Update Policies` |
| Add / remove a computer group from policy scope | `Update Policies` |
| Assign / unassign a macOS profile | `Update macOS Configuration Profiles` |
| Assign / unassign a mobile profile | `Update Mobile Device Configuration Profiles` |

Scope lives on the policy or profile object itself, so the `Update … Computer
Groups` privileges are **not** required. This tool never edits a group's own
definition.

### MDM commands need three things together

This is the part that trips everyone up. All three, or you get a 401 or 403 that
doesn't obviously name the cause:

1. **`View MDM command information in Jamf Pro API`** — required by every
   `/api/v2/mdm/` endpoint. The near-identically named
   `Send MDM command information in Jamf Pro API` does **not** satisfy it. Adding
   the wrong one of the pair is the single most common cause of
   `403 INVALID_PRIVILEGE`.
2. **`Read Computers` / `Read Mobile Devices`** — the pre-flight inventory sweep
   resolves management IDs, serial numbers and management state. Every Send
   privilege with no read access still returns `401`.
3. **The per-command Send privilege:**

| Command | Privilege |
|---|---|
| Computer lock | `Send Computer Remote Lock Command` |
| Computer wipe | `Send Computer Remote Wipe Command` |
| Computer restart | `Send Computer Restart Command` |
| Computer shut down | `Send Computer Shut Down Command` |
| Computer remote desktop on/off | `Send Computer Remote Desktop Command` |
| Computer unmanage | `Send Computer Unmanage Command` |
| Blank push | `Send MDM Check In Command` |
| Mobile lock | `Send Mobile Device Remote Lock Command` |
| Mobile wipe | `Send Mobile Device Remote Wipe Command` |
| Mobile restart | `Send Mobile Device Restart Device Command` |
| Mobile shut down | `Send Mobile Device Shut Down Command` |
| Mobile Lost Mode on | `Send Mobile Device Enable Lost Mode Command` |
| Mobile Lost Mode off | `Send Mobile Device Disable Lost Mode Command` |
| Mobile clear passcode | `Send Mobile Device Clear Passcode Command` |
| Mobile update inventory | `Send Inventory Requests to Mobile Devices` |
| Mobile unmanage | `Send Mobile Device Unmanage Command` |

## Least privilege is worth the effort

A role that can read groups and update profile scope cannot wipe a laptop. If all
you schedule is profile scoping, don't grant the Send privileges — then a
compromise of this tool cannot erase anything. Give each Jamf instance its own
API Client with the narrowest role that covers the schedules you actually run.

## Which APIs it uses

| Purpose | Endpoint |
|---|---|
| Discovery, policy and profile writes | Classic API, `/JSSResource/...` |
| MDM commands | Pro API, `POST /api/v2/mdm/commands` |
| Blank push | Pro API, `POST /api/v2/mdm/blank-push` |
| Inventory sweep | `/api/v1/computers-inventory`, `/api/v2/mobile-devices-detail` |
| Unmanage, mobile clear passcode, mobile update inventory | Classic API — v2 has no equivalent |

Tokens are cached in memory and refreshed before expiry.

## Site-scoped clients

If the API Client is bound to a Site, it only sees objects in that Site. This
looks exactly like missing read privileges: **Test** reports a version and small
or zero object counts. Check the client's Site assignment before re-checking the
role.
