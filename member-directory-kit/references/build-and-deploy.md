# Build and deploy

## Prerequisites

- A Google Workspace (or Google) account for the admin, owning: the workbook, the Apps Script project, the Drive folders (photos, evidence — private; article Docs), and the Sheets API access used by the build.
- A GitHub (or equivalent) repo for the Astro site; a Cloudflare account with a Pages project on the directory's domain/subdomain. Both free tiers suffice.
- If real client messages will flow through lead forms, run the portal inside a Google Workspace account with a signed BAA and keep lead content minimal — see `security-and-privacy.md`.

## Build order

1. **Workbook** from `data-model.md`; Config filled from the setup interview; Taxonomies seeded.
2. **Portal** (Apps Script): `Code.gs` (identity, sheet access by header name, application, profile edit, articles endpoints, admin actions, lead `doPost`, mail) + `Index.html` (Apply / Sign in / My Profile / My Articles / Admin views). Manifest declares exactly the scopes the code calls (spreadsheets, mail send, Drive for evidence/Docs/photos) — a missing scope fails silently inside try/catch, so test every notification.
3. **Deploy the portal** as a web app: execute as the admin account; access per login method (Google sign-in method requires authenticated deployment). Record the `/exec` URL in Config — deployments are versioned onto the *same* deployment so the URL never changes.
4. **Astro site** from `static-site-and-seo.md`: data pull script, templates, browse/filter page, article rendering from Docs (converted at build), sitemap, JSON-LD.
5. **Cloudflare Pages**: connect the repo, build command runs the data pull then `astro build`; set the Sheets credentials as Pages build secrets (never in the repo); custom domain + HTTPS verified.
6. **Rebuild path**: a "Rebuild site" admin action (portal button → repository dispatch / Pages deploy hook), plus a scheduled daily build. Test both before launch.

## Verification read-backs (every deploy, not just the first)

- Portal: sign in as a test member and as admin; submit a test application end-to-end; confirm admin email arrived.
- Site: compare live profile count to Approved+Public rows; open one profile per language, one landing page, one article; submit the lead form from a live profile and confirm the Leads row + member email.
- Record in Admin/Config: build time, counts, deploy result. Report pending/failed plainly — a failed build leaves the *previous* site live, which is safe, and is reported as stale, not as updated.

## Operations

- **Daily (automatic):** scheduled rebuild; expiring-credential scan emails admin a digest when anything is within 60 days.
- **Weekly (admin, ~30 min):** work the queues — applications, pending changes, articles in review (within the stated editorial SLA).
- **Monthly:** stale sweep — members who have not attested/logged in in 12 months get a check-in email before any status change; dead-link check on member website/booking links; photo link check; article link/date sweep.
- **Quarterly:** credential registry re-verification sample (all members over the cycle), article/member metrics report, taxonomy review (search terms with no filter, filter values nobody has), landing-page minimum review.
- **Backups:** weekly export of the workbook (Drive version history plus a dated copy); the Astro repo is the site backup — any build from the current sheet reproduces the site.
