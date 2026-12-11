# Running notes (maintainers)

This repo is the Crewtide status page, built from the Upptime template (MIT). It must stay **public**: public
repos' GitHub Actions minutes are free (the uptime check runs every 5 minutes).

## What it checks
Plain GETs of public pages only, every 5 minutes (`.upptimerc.yml`). Nothing is created; no API or App Check calls.

| Name on the page | URL |
|---|---|
| Website | https://crewtide.app/ |
| Booking pages | https://crewtide.crewtide.app/ |
| Staff sign-in | https://crewtide.crewtide.app/login |
| Public demo | https://demo.crewtide.app/ |

A failing check opens a GitHub issue (an "incident") with no assignee. HQ's hourly routine reads open incidents
and asks the owner before any outage email goes out.

## No personal token
The org keeps the built-in Actions token read-only by default, so each workflow asks for
`contents/issues/actions: write` in its own `permissions:` block (hand edit). Because of that:
- `update-template.yml` and `updates.yml` are deleted, and the "Update template" step is removed from `setup.yml`.
  They pulled Upptime's `@master` code daily and would overwrite the hand edits (and the built-in token can't
  push workflow changes anyway).
- To upgrade Upptime: copy the new workflow files from upstream `upptime/upptime`, re-add the `permissions:`
  block and the header note, drop the update-template step again, validate with js-yaml, and push.

## Look and search engines
Crewtide colors and self-hosted fonts (Sora, DM Sans, SIL OFL) live in `.upptimerc.yml` (`css`) and `assets/`.
`assets/` is copied to the site root: `robots.txt` (Disallow: /), `favicon.svg`, `logo.svg`, the two font files (no subfolders: Upptime's copy step fails on them).
Every page carries `<meta name="robots" content="noindex, nofollow">`. Keep both.

## DNS
`status.crewtide.app` CNAME `kinetic-coast-studios-llc.github.io`, DNS only (grey cloud) in Cloudflare.
`status` is a reserved business address in Crewtide sign-up (`functions/lib/signup/slug.mjs`).
