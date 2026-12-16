# WVAS Exhibition Home

One address and one QR code for everything about a WVAS exhibition. A single
static page (`public/index.html`), no build step, plus one small function for
the exhibitor page's password.

## What it shows

The page switches automatically by date, using the settings saved on the
entry form's settings page (Exhibition Admin → Entry Form Settings, at
`/admin/settings/`):

| Phase | When | Aimed at |
|---|---|---|
| Coming soon | before "Entries Open On" | everyone: what's next |
| Entries open | from "Entries Open On" until the entry cut-off | artists: enter, how to enter, stewarding, profiles, key dates |
| Entries closed | after the cut-off, before "Exhibition Opens On" | artists: stewarding, key dates |
| Exhibition on | "Exhibition Opens On" to "Exhibition Closes On" | visitors: catalogue, artists, find us |
| Between exhibitions | after "Exhibition Closes On" | everyone: photo, next exhibition |

## Two audiences

The official WVAS site links here twice:

- **Information** — the plain address, open to everyone. From entries opening
  until the exhibition closes it shows the visitor view (dates, find us,
  catalogue); the rest of the year, the general "our exhibitions" page.
- **Exhibitors** — `?for=exhibitors`, linked from the password-protected
  "Exhibitors Only" page on the society website. Our own password is switched
  off so members aren't asked twice; anyone who has the direct address can open
  the page, and nothing on it is secret. To bring our password back, set
  `GATE_ON` to `true` in `public/index.html`. It is then checked by
  `netlify/functions/exhibitors.mjs` against the `EXHIBITORS_PASSWORD` variable
  on this Netlify site, so make sure that is up to date first. This repo is
  public, so the password must never be written into it. (The rota's Contacts
  page has its own password, `CONTACTS_PASSWORD`, which is still on.)

`?for=visitors` temporarily shows the main page (the official site links to it by
mistake). The original always-visitor view is at `?for=visitors-original`.

Title, dates, opening times and "Next exhibition" all come from that page;
nothing here needs editing between exhibitions. The accent colour follows the
title: "Spring" gives blossom pink, anything else the house gold.

## Previewing a phase

Add `?phase=artists`, `?phase=closed`, `?phase=visitors`, `?phase=between`
or `?phase=upcoming` to the address, or `?date=2027-04-10` to see the page
as it will look on that day. Nothing is changed for anyone else.

## Changing a link

All the other sites' addresses are in the `LINKS` block at the top of the
script in `public/index.html`. The Find us text is in `findUsPanel()`.

## Exhibition Admin (`/admin/`)

The "Exhibition Admin" link in the footer of the exhibitors' page (only there,
not on the public pages) opens `/admin/`. Those pages actually
live on the entry form site (which holds the Google Sheets key); `netlify.toml`
proxies `/admin/*` and `/admin-api/*` through to `wvas-ex-entry.netlify.app`,
so this site needs no secrets of its own. Passwords are set on the entry form
site: `PRINTING_PASSWORD` for printing, `ADMIN_PASSWORD` for settings.
