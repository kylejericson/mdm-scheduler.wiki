# MDM Scheduler

Schedule Jamf Pro and Iru (formerly Kandji) API actions. Enable a policy at 2am,
scope a configuration profile to a group on Friday, move a Mac into an Iru
blueprint by serial number, send an MDM command to a smart group on a cron.

Self-hosted, two containers, one SQLite file.

> Not affiliated with, endorsed by, or supported by Jamf or Iru. "Jamf" and
> "Jamf Pro" are trademarks of JAMF Software, LLC. "Iru" and "Kandji" are
> trademarks of Iru, Inc.

## Start here

| If you want to | Read |
|---|---|
| Get it running | [[Installation]] |
| Point it at Jamf Pro | [[Connecting Jamf Pro]] |
| Point it at Iru | [[Connecting Iru]] |
| Build your first schedule | [[Scheduling Jobs]] |
| Add colleagues and set roles | [[Users and Roles]] |
| Turn on passkeys or an authenticator app | [[Two Factor Authentication]] |
| Put it behind HTTPS | [[HTTPS]] |
| Work out why something failed | [[Troubleshooting]] |
| See what changed in a version | [[Release Notes]] |

## What it does

**Jamf Pro**

- Enable or disable a policy
- Add or remove a computer group from a policy's scope
- Assign or unassign a macOS configuration profile to a computer group
- Assign or unassign a mobile configuration profile to a mobile device group
- Send MDM commands to computers or mobile devices

**Iru**

- Move devices into a blueprint, by serial number or by emptying a source blueprint
- Send any of 24 device actions

Both platforms share the same scheduler: one-shot at a datetime, or a 5-field
cron expression, each schedule carrying its own timezone.

## What makes it different from a cron job wrapping curl

- **Live discovery.** Dropdowns list your actual policies, profiles, groups and
  blueprints. You pick names, not IDs.
- **Group membership resolves when the job fires**, not when you schedule it. A
  smart group that changes in between does the right thing.
- **Pre-flight.** One inventory sweep per run checks which targets can actually
  take the command. Devices that can't are skipped and named in the log instead
  of failing the whole job.
- **Targets can be serial numbers**, Jamf IDs, or both mixed in one list.
- **Run log per job** with the API response or the exact error, so a 2am failure
  is still legible at 9am.

## Before you deploy it

This tool stores MDM API credentials and can send `EraseDevice` to a fleet.
Access to its UI is equivalent to admin access to your MDM tenant. Read
[[Security]] before putting it anywhere other people can reach.

From 3.0.0 it has named accounts with roles, passkeys and TOTP, login
throttling and an audit log — which is what makes exposing it defensible. It
still has no SSO and no approval workflow; [[Security]] lists what is and isn't
there.

## Project

- Source: [kylejericson/mdm-scheduler](https://github.com/kylejericson/mdm-scheduler)
- Licence: MIT
- Issues and feature requests: the repo's Issues tab — never paste credentials
- Created by Kyle Ericson · kyle@ericsontech.com
