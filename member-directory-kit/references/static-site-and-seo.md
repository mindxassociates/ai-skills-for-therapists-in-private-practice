# Static site — Astro + Cloudflare Pages

## Data pipeline

1. Build script (Node, in the Astro repo) reads the workbook via the Google Sheets API with a read-only service account / API key the admin owns — **Approved + PublicListing rows and Published articles only**, then filters again against the public allowlist in `data-model.md`. Defense in depth: the API view and the allowlist both gate.
2. Output: `src/data/members.json`, `articles.json`, `taxonomies.json`, generated at build time and git-ignored — member data is never committed to the repo.
3. The script validates before building: duplicate slugs, missing photos, taxonomy keys not in Taxonomies, Approved count vs generated count. A failed validation fails the build loudly; a half-built directory never deploys.
4. `LastBuiltAt` and the profile/article counts are written back to Config (portal-side script) and shown in Admin — staleness is visible, not guessed.

## Pages

- **Home** — directory name, the niche promise, search box, featured members, newest articles, how listing/verification works (trust page, linked from every profile).
- **Profile** — `/therapists/<slug>/` per language (`/zh/therapists/<slug>/`): photo, verified badges, bio, specialties/modalities, languages with dialect note, states, insurances, fees as stated, format/city, links (website, booking), lead form, their articles. Person + ProfessionalService JSON-LD.
- **Directory browse** — `/therapists/` with client-side search + filters over the generated JSON (state, specialty, insurance, language/dialect, modality, client type, format, fee presence). No server, no query backend.
- **Landing pages** — generated only for combinations that pass Config's minimum-member rule: `/therapists/state/<state>/`, `/therapists/city/<city>/`, `/specialty/<key>/`, `/insurance/<key>/`, `/language/<key>/`, and the niche pages that are the directory's reason to exist (credential × language × geography, e.g. `/emdr/chinese-speaking-therapists/new-york/`). Each has unique intro copy written by the owner (template + per-page fields in Config or a Pages tab) — thin auto-generated pages with only a list are not published; combine or hold them.
- **Articles** — per `member-articles.md`.
- **Static content** — About, Eligibility & Verification, Join/Apply (links to the portal), Contact, Privacy. Owner-edited in the repo (Markdown), not in the sheet.

## Bilingual structure

- URL-prefixed languages (`/`, `/zh/`), each page fully in its language: interface, taxonomy labels (from Taxonomies tabs), meta and JSON-LD. `hreflang` pairs on every page that exists in both; a profile existing in one language only is valid and gets no fake pair.
- Stored data stays canonical keys; labels resolve at build. Member bio publishes per supplied language column — see Hard rules 8–9 in SKILL.md.
- Use the community's own word for its language in that language's copy (e.g. 中文 for Chinese), and the directory's agreed professional terms consistently across every page and article template.

## SEO and performance essentials

- Per-page `<title>`/description from templates + member fields; canonical URLs; `sitemap.xml` generated from actual pages with the profile/article counts reconciled in the build log; `robots.txt` allowing all, pointing at the sitemap.
- Images: member photos resized/compressed at build (or served from a fixed-size transform), width/height set, lazy-loaded below the fold; initials fallback generated for missing photos.
- No client-side framework for content pages — Astro ships HTML; JavaScript only for browse filters and the lead form. Target: profile pages usable with JS disabled.
- Trackers: **none by default** — no analytics, pixels, or session replay (see `security-and-privacy.md`). If the owner later wants analytics, it goes in only behind consent gating, with the privacy policy updated in the same change.

## Lead form on a static site

The form posts to the portal's Apps Script endpoint (a `doPost` route that writes Leads and emails the member). It carries: visitor name, contact, short message, source profile, language, a checkbox consent, the crisis disclaimer, and a honeypot + timestamp check for spam. The member's real email is never in the page. If the endpoint fails, the form shows the member's public contact route (website link) as fallback — a lead is never silently lost to a success message.
