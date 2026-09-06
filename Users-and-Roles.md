# Users and Roles

From 3.0.0 the console has real accounts. Sign-ins are attributable, revocable,
and scoped by role.

## Roles

| Role | Can do |
|---|---|
| **Admin** | Everything: users, MDM instances and credentials, branding, HTTPS, security policy |
| **Operator** | Create, edit, pause and run jobs. Uses live discovery against configured instances, but never sees a credential and cannot add or edit one |
| **Viewer** | Read the dashboard and run logs. No writes at all |

The split that matters is Admin vs Operator. Someone who schedules profile
scoping every Friday does not need the ability to add an MDM tenant or read the
API client secret, and giving them Operator means a compromise of their account
cannot leak your Jamf credentials.

Role checks are one policy function rather than a decorator per route, so a
route added later is covered by default instead of exposed by omission.

## Adding a user

**Users → Add a user.** Username, optional display name and email, role, and an
initial password of at least 12 characters.

They're prompted to change it at first sign-in. Send that initial password over
something other than email — a password manager share link, or in person.

## Managing one

**Manage** on any row opens:

- **Details and role.** Unticking *Active* signs out every session immediately.
- **Set a new password.** Signs out their sessions and re-prompts them.
- **Clear all factors.** The lost-phone fix — removes passkeys, the authenticator
  app and unused recovery codes so they can enrol again.
- **Sign out everywhere.** For a lost laptop, without disabling the account.
- **Delete.** Their audit history is kept.

The last active admin cannot be demoted, disabled or deleted. Locking every
admin out of a tool that can wipe your fleet is not a state worth allowing.

## Security policy

Two switches, on the same page.

**Require MFA for every account.** Accounts without a factor can reach their own
account page and nothing else until they register one. Turn this on after
everyone has enrolled, or expect a support ticket.

**Allow break-glass sign-in.** See below.

## Break-glass

The container's `ADMIN_PASSWORD` signs in as `admin` regardless of that
account's own password, and skips MFA entirely.

That is the documented way back in when the phone with your authenticator is
gone and you have no recovery codes left. It is also, unavoidably, a way past
MFA for anyone who can read the container's environment — a compromised host, a
`docker inspect`, a leaked `.env`, a screenshot of your terminal.

Every use is recorded in the audit log as its own action, so it stands out.

**Turn it off once your recovery codes are somewhere safe.** Recovery codes do
the same job with none of the standing risk. If you turn it off and then lose
everything, you can still get back in by setting a new `ADMIN_PASSWORD` and
temporarily re-enabling it — but that needs shell access to the host, which is
the point.

## Sessions

Sessions are rows in the database, not just signed cookies. That is what makes
"sign that laptop out now" possible — a signed cookie stays valid until it
expires no matter what you do.

The cookie carries a random token; only its SHA-256 is stored, so a copied
database yields no usable sessions.

Each user sees their own sessions under **Your account** with start time, last
seen and source address, and can revoke any of them. Admins can revoke all of
anyone's from the Users page.

Changing a password — your own or an admin resetting it — signs out every other
session automatically.

## Login throttling

Failures are counted two ways over the same 15-minute window:

- **Per account**, default 5, then a 15-minute lockout. Stops someone grinding
  one password.
- **Per source IP**, default 20. Stops someone spraying one password across many
  usernames — which the per-account limit alone would never notice.

Both are configurable; see [[Configuration]].

Behind the Caddy sidecar every request would otherwise appear to come from the
compose network, so `X-Forwarded-For` is honoured — but only when the immediate
peer is a private address. Port 8000 is directly reachable and that header is
trivially forged, so it isn't trusted from the internet.

## Audit log

**Audit** records sign-ins and failures, sign-outs, break-glass use, user and
role changes, factor changes, session revocations, MDM instance changes,
settings and HTTPS changes, and every job created, edited, deleted or run — with
the actor, the target, a detail line and the source address.

Filterable by actor and by action.

Two design notes worth knowing:

- The actor's username is stored on each row rather than joined from the users
  table, so deleting an account doesn't erase the record of what it did.
- `job-run` is written *before* the run starts, so a job that hangs or takes the
  container down with it still shows who set it going.
