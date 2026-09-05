# Scheduling Jobs

A job is one action, against one instance, on one schedule.

## Building one

**Jobs → New job.**

1. **Instance.** Pick which MDM tenant. This determines everything below —
   choosing an Iru instance replaces the entire action list.
2. **Action.** What to do.
3. **Targets.** The form asks only for what the chosen action needs, and the
   dropdowns are populated live from that instance.
4. **Schedule.** One-shot or cron, plus a timezone.
5. **Save.** The job is registered with the scheduler immediately.

## Available actions

### Jamf Pro

| Action | Needs |
|---|---|
| Enable a policy | Policy |
| Disable a policy | Policy |
| Add computer group to policy scope | Policy, computer group |
| Remove computer group from policy scope | Policy, computer group |
| Assign macOS config profile to computer group | Profile, computer group |
| Unassign macOS config profile from computer group | Profile, computer group |
| Assign mobile config profile to mobile device group | Profile, mobile group |
| Unassign mobile config profile from mobile device group | Profile, mobile group |
| Send MDM command to computers | Command, targets |
| Send MDM command to mobile devices | Command, targets |

### Iru

| Action | Needs |
|---|---|
| Move devices to a blueprint | Source (serials or a blueprint), destination blueprint |
| Send MDM command to devices | Command, targets |

See [[MDM Commands]] for the command lists and [[Iru Blueprints]] for how moves
behave.

## Targeting devices

MDM command actions take either a group or an explicit list. In the list you can
mix freely:

```
C02XY1234567, 41, MBP-FINANCE-07, 52
```

Anything made only of digits is read as an MDM device ID. Anything else is read
as a serial number, case-insensitively. So you can paste serials out of a
spreadsheet without translating them to IDs first.

## Group membership resolves at run time

When you target a group, the tool expands its membership **when the job fires**,
not when you save it. A smart group whose membership changes in between gets the
current answer. This is usually what you want — "wipe everything in
`Pending-Wipe`" should mean whatever is in that group at 2am, not what was in it
last Tuesday.

The corollary: a job targeting a smart group whose criteria you later broaden
will act on more devices than you had in mind when you scheduled it.

## Pre-flight

Every MDM command run starts with one inventory sweep of the target set. It
resolves management IDs, serials and management state, then splits the targets:

- **Capable** devices get the command.
- **Unmanaged, MDM-disabled or unknown** devices are skipped and named in the run
  log.

A run log line looks like:

```
sent to 1: mac-01 (id 41, C02XY1234567) | skipped 1: old-intel-mac (id 30) - not MDM-capable
```

If *nothing* in the target set is sendable, the run fails loudly rather than
reporting success on a no-op.

Pre-flight cannot predict hardware or OS eligibility. Jamf can accept a command
and still decline to queue it — Erase All Content and Settings needs Apple
Silicon or T2 on macOS 12+, and an older Intel Mac produces
`400 No command was queued`. That failure lands in the run log at run time.

## Schedules

**One-shot** — a date and time in the job's timezone. After a successful
scheduled run the job pauses itself, so its history stays visible on the
dashboard rather than the job vanishing.

**Cron** — a standard 5-field expression:

```
┌───────── minute (0-59)
│ ┌─────── hour (0-23)
│ │ ┌───── day of month (1-31)
│ │ │ ┌─── month (1-12)
│ │ │ │ ┌─ day of week (0-6, Sunday = 0)
│ │ │ │ │
0 2 * * 6      02:00 every Saturday
30 18 * * 1-5  18:30 weekdays
0 */4 * * *    every four hours
0 6 1 * *      06:00 on the 1st of each month
```

Each job stores its own timezone, so 07:00 America/Chicago stays 07:00 local
across daylight-saving transitions.

## Run now

**Run now** executes immediately, outside the schedule, and never auto-pauses the
job. It's the right way to test a new job before trusting it to fire unattended —
build it, run it once, read the log, then leave it scheduled.

## Missed runs

If the container is down when a job should have fired, it runs on startup as long
as it's within a **1-hour misfire grace window**. Beyond that it's skipped, and
the next scheduled occurrence is the next chance. A cron job is more forgiving
here than a one-shot.

## Run logs

Every run records status, timestamp, and either the API response or the exact
error. The last 500 runs per job are kept (`LOG_RETENTION`).

Read the log rather than trusting the status colour: a run can succeed at the API
level and still have skipped most of its targets, and the log line is where that
shows.
