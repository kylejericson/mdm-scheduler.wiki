# Iru Blueprints

## Blueprints are exclusive

In Iru a device belongs to exactly one blueprint at all times. There is no
unassign operation in the API — so "remove this Mac from the Pilot blueprint"
isn't a thing you can express. What you can express is "move this Mac to
Standard", which has the same effect and is explicit about where it lands.

That's why the action is called **Move devices to a blueprint** rather than
add/remove.

## Building a move

**Jobs → New job**, pick an Iru instance, action **Move devices to a blueprint**.

**Source** — either:

- **Serial numbers.** A list, comma-separated. Case-insensitive.
- **A blueprint.** Every device currently in it. Membership resolves when the job
  fires, not when you save.

**Destination** — a blueprint, picked from a dropdown populated live from your
tenant.

## Behaviour

- Devices **already in the destination are left alone**, so a job is safe to
  re-run. Re-running after a partial failure retries only what didn't move.
- Serials that don't resolve to a device are named in the run log as skipped
  rather than failing the run.
- Devices that are unmanaged or removed are skipped and named, the same as with
  MDM commands.
- Source and destination are named in the log by blueprint name, not just ID.

## Worked examples

**Pilot ring, then back.** Move six Macs into `Pilot` on Monday at 08:00, and
schedule a second job moving that same serial list to `Standard` on Friday at
18:00. Two one-shot jobs, or two cron jobs if the ring rotates weekly.

**Empty a staging blueprint nightly.** Source `Staging`, destination `Standard`,
cron `0 3 * * *`. Anything enrolled into Staging during the day lands in Standard
overnight.

**Onboarding hand-off.** New Macs enrol into a minimal blueprint; a cron job moves
everything out of it into the full one an hour later, after the initial installs
have run.

## What a move actually does

`PATCH /api/v1/devices/{id}` with the destination's `blueprint_id`. That reassigns
the device; Iru then applies the destination blueprint's configuration on the next
check-in.

A move is a configuration change, not an instant reconfiguration. Give devices a
check-in cycle before judging whether it worked, and use **Blank push** if you
want to hurry them along.

## Permissions

Needs `Update Blueprint` to perform the move, `List Blueprints` and
`Get Blueprint` for the dropdowns and log names, and `Device list` for serial
resolution and membership. See [[Connecting Iru]].
