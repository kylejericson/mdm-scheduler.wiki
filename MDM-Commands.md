# MDM Commands

## Jamf Pro — computers

| Command | Notes |
|---|---|
| `DeviceLock` | Requires a 6-digit PIN, enforced by the form. Optional message |
| `EraseDevice` | Requires a 6-digit PIN. Sends `returnToService.enabled: false` |
| `RestartDevice` | |
| `ShutDownDevice` | |
| `EnableRemoteDesktop` | |
| `DisableRemoteDesktop` | |
| `BlankPush` | Wakes an MDM check-in. Its own endpoint, not a command type |
| `UnmanageDevice` | Classic API — v2 has no equivalent |

## Jamf Pro — mobile devices

| Command | Notes |
|---|---|
| `DeviceLock` | No PIN for mobile |
| `EraseDevice` | No PIN for mobile |
| `RestartDevice` | |
| `ShutDownDevice` | |
| `EnableLostMode` | Message required |
| `DisableLostMode` | |
| `ClearPasscode` | Classic API — v2 `CLEAR_PASSCODE` needs an `unlockToken` this tool has no way to supply |
| `UpdateInventory` | Classic API |
| `UnmanageDevice` | Classic API |

Commands go out as one batched call to `POST /api/v2/mdm/commands`, except blank
push (`/api/v2/mdm/blank-push`) and the three Classic-only ones above.

## Iru — device actions

All 24 documented actions, sent as
`POST /api/v1/devices/{id}/action/{action}`, one call per device.

| Action | Notes |
|---|---|
| Lock device | **Iru returns the unlock PIN** — captured in the run log, and the only copy |
| Erase device | Erase All Content and Settings. 6-digit PIN required for Macs |
| Restart device | |
| Shut down device | |
| Blank push | Wakes MDM check-in |
| Update inventory | |
| Perform daily check-in | |
| Reinstall the Iru agent | |
| Renew MDM profile | |
| Configure device | Marks the device as configured |
| Enable remote desktop | |
| Disable remote desktop | |
| Clear passcode | |
| Unlock a local account | Username required |
| Delete a local user | Username required |
| Set device name | Name required |
| Enable Lost Mode | Message required. iOS/iPadOS |
| Disable Lost Mode | |
| Play Lost Mode sound | |
| Update Lost Mode location | |
| Enable personal hotspot | |
| Disable personal hotspot | |
| Enable data roaming | |
| Disable data roaming | |

## Partial target sets

A run sends to every capable device and logs the rest. One stale laptop in a
group of 300 doesn't abort the job — it gets named in the log as skipped. If
nothing at all is sendable, the run is marked failed.

## Destructive commands

`EraseDevice` and `DeviceLock` do exactly what they say, on a schedule, without a
confirmation dialog at 2am.

- Test with **Run now** against one device — a spare, or your own — before
  scheduling against a group.
- Prefer explicit serial lists over smart groups for wipes. A smart group whose
  criteria someone widens later will quietly widen the blast radius of a job you
  scheduled months ago.
- Write down the PIN for a Mac lock or erase. Jamf requires you to set it; Iru
  generates it and returns it in the run log. Either way, without it the machine
  stays locked.
- Consider not granting the Send privileges at all if you never intend to
  schedule these — see [[Connecting Jamf Pro]].

## Why a command can be accepted and still not run

The API accepting a command means Jamf or Iru queued the request, not that the
device will execute it. Reasons a queued command does nothing:

- The device is offline. MDM commands wait for the next check-in; a blank push
  can nudge it.
- The hardware or OS doesn't support it. EACS needs Apple Silicon or T2 on
  macOS 12+; Jamf reports `400 No command was queued`.
- The device has since been unenrolled.
- Another instance of the same command is already pending (Iru returns
  `400 Command already running`).

See [[Troubleshooting]] for what each error means.
