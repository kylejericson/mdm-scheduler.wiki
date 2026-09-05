# Branding

**Branding** in the header sets how the tool presents itself. Useful if several
people in an org use it, or if you run more than one instance and want to tell
them apart at a glance.

| Setting | Effect |
|---|---|
| Organization name | Page title becomes "*Org* MDM Scheduler"; shown on the sign-in page |
| Logo | Appears in the header and on the sign-in page |
| Accent color | Buttons and highlights |
| Default theme | Light or dark, for viewers who haven't chosen |
| Support note | Internal text shown on the Help page — who to contact, a ticket queue link |

## Logo uploads

PNG, JPEG, WebP, GIF or SVG. Capped at 2 MB (`MAX_LOGO_BYTES`) and checked by
content type.

The file is written to `/data/branding/` on the data volume, so it survives
restarts and upgrades. Back it up with the database.

## Light and dark

The header toggle is per viewer, stored in that browser's `localStorage`. The
resolution order is: the viewer's own choice, then the org default, then the OS
setting. The theme is applied before first paint, so there's no flash of the
wrong one.

## Help page

`/help` is readable **without signing in**, deliberately — whoever is setting up
API permissions in Jamf or Iru often isn't the person with the UI password. It
documents every privilege and token permission the tool needs, per-command
tables, and what each error means.

Your support note appears there, so that page can carry your own escalation path
alongside the generic documentation.

## HTTPS

The HTTPS configuration also lives on this page. It's separate enough to have its
own: [[HTTPS]].
