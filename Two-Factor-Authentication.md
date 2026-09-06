# Two-Factor Authentication

Two kinds of second factor, because they cover different situations.

| | Passkey | Authenticator app |
|---|---|---|
| What it is | WebAuthn credential — Touch ID, Windows Hello, a hardware key | 6-digit TOTP code |
| Phishing-resistant | **Yes** — the credential only works on your hostname | No |
| Works on the LAN IP | No | Yes |
| Needs HTTPS | Yes | No |
| Can sign in on its own | Yes | No, password first |

Register both if you can. A passkey for daily use, an authenticator app for the
times you're on the LAN address or on a machine that doesn't have your passkey.

## Passkeys

**Your account → Passkeys → Register a passkey.** Name the device first —
"work laptop", "yubikey" — because a list of three entries called "Passkey" is
useless when you need to remove one.

You can register several. Losing one device shouldn't lock you out.

### One-step sign-in

A passkey on its own is enough to sign in. The authenticator verifies you
locally (biometric or device PIN) *and* proves possession of the credential, so
that's already two factors — there's nothing useful a password would add.

The sign-in page shows **Sign in with a passkey** when it's usable. Credentials
are registered as discoverable, so you don't type a username first.

### Passkeys are bound to a hostname

This is the part that surprises people, so it's worth being clear: a passkey
registered at `mdm.example.com` **will not work** at
`http://192.168.1.10:8000`. The browser won't even offer it.

That isn't a limitation to work around — it's the property that makes passkeys
unphishable. The credential is scoped to a domain, so a look-alike site cannot
ask for it, because it isn't that domain.

Consequences:

- Set up HTTPS **before** registering passkeys. See [[HTTPS]].
- Keep an authenticator app enrolled if you ever sign in on the LAN address.
- **Changing your hostname invalidates every registered passkey.** Everyone
  re-enrols. Pick the name you'll keep.

The relying party ID comes from the HTTPS hostname configured under Branding,
not from whatever host the request arrived on — otherwise a passkey would break
the first time someone reached the app by a different name. `WEBAUTHN_RP_ID`
overrides it if you need something else.

### Cloned authenticators

Every assertion carries a signature counter that only goes up. If one comes back
lower than the app has already seen, two devices are answering for the same
credential — a clone. The sign-in is refused and you're told to remove that
passkey and register a new one.

Authenticators that don't implement the counter report zero forever. That's
normal and isn't treated as a signal.

## Authenticator apps

**Your account → Authenticator app → Set up.** Scan the QR code with 1Password,
Authy, Google Authenticator or similar, then enter a code to confirm. If you
can't scan, expand "Can't scan it?" for the secret in text.

The QR code is rendered by the app itself, not by a JavaScript library from a
CDN. Handing your TOTP secret to third-party script would be a poor way to set
up MFA, and the app deliberately loads nothing external at runtime anyway.

### Codes cannot be replayed

The 30-second step a code came from is recorded and never accepted twice. A code
someone reads over your shoulder is useless the moment you've used it — without
this, it would stay valid for the rest of its window.

### If codes keep failing

Almost always clock drift on the phone. Turn on automatic time. One step either
side is accepted, so up to 30 seconds of drift is tolerated.

*(If you ran a 3.0.0 pre-release with `TZ` set to something other than UTC, codes
disagreed with every real authenticator app — pyotp derives the counter from
local wall-clock time for naive timestamps. Fixed in 3.0.0 final.)*

## Recovery codes

Ten codes, generated when you add your first factor. Each works exactly once.

They're stored hashed, so **nobody can show them to you again** — not an admin,
not by reading the database. Save them when they're shown.

Save them somewhere you can reach *without* the device holding your other
factor. A password manager on a different device, or printed. A note on the
laptop whose Touch ID is your passkey is not a recovery plan.

Signing in with one warns you how many are left. **Generate a new set** from
your account page invalidates the old ones.

## Requiring MFA

An admin can require it for everyone under **Users → Security policy**. Accounts
without a factor can reach their own account page and nothing else until they
enrol.

Turn this on after people have enrolled, not before.

## If you're locked out

In order of preference:

1. **A recovery code.** "Lost your device?" on the verify screen.
2. **Another admin clears your factors.** Users → Manage → *Clear all factors*.
   You re-enrol at next sign-in.
3. **Break-glass.** If it's still enabled, the container's `ADMIN_PASSWORD`
   signs in as `admin` and skips MFA. See [[Users and Roles]].
4. **Host access.** Set a new `ADMIN_PASSWORD`, re-enable break-glass, get in,
   fix it, turn it off again.

If you're the only admin and you've turned break-glass off, options 2 and 3
don't exist — which is exactly why the recovery codes matter.
