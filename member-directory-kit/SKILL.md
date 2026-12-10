---
name: member-directory-kit
description: "Build a full member directory you own — a Brilliant Directories-style directory without the directory platform — with a static public site on Astro + Cloudflare Pages (fast, indexable profile and landing pages on your own domain) generated from a Google Sheet, and a Google Apps Script member portal on the same sheet for member login, self-editing, applications, credential verification, member article posting and admin moderation. Covers custom fields and taxonomies, search and filters, featured/verified badges, bilingual listings, member-authored articles with author pages and editorial moderation, contact leads, optional reviews, eligibility gates for a defined credential-and-language niche, and an honest scale/SEO comparison. Includes a complete worked example: a directory of EMDR-certified Chinese-speaking therapists. Use when a solo or group practice, or a colleague community, wants to create, rebuild or migrate a therapist directory with member login and heavy customization without a monthly directory-platform fee."
---

# Member Directory Kit — A Directory You Own

Commercial directory platforms (Brilliant Directories and similar) bundle four things: a public website, a member database, a member login, and an admin. You pay monthly, forever, and you customize inside their form builders, their editors and their workarounds. This kit unbundles them into parts you own:

1. **Public site — Astro + Cloudflare Pages.** A static site generated from the sheet: one real, indexable URL per member, per city/state, per specialty and per insurance, with structured data, sitemap and fast global hosting on your own domain, free.
2. **Database — one Google Sheet.** Members, taxonomies, applications, leads and config. The sheet is the single source of truth; the site is a build of it, the portal edits it.
3. **Member portal — one Google Apps Script web app.** Login, application, self-editing, photo/link management, renewal and attestation — editing *only the member's own row*, server-side enforced. The same portal is where members write and submit articles.
4. **Member articles — content members own, published by the directory.** Members draft articles in the portal (title, body, cover image, topics, language); articles sit in an editorial queue, and approved articles build to the static site as real article pages linked to the author's profile, the author's profile lists their articles, and topic landing pages collect them. Articles are a discovery and credibility engine for the niche — in the worked example, EMDR education for Chinese-speaking clients.
5. **Admin — the sheet plus a small admin view in the portal.** Approve, verify, feature, suspend, moderate articles and export without a platform dashboard.

A simpler all-Apps-Script variant (public directory also in Apps Script, embedded in Google Sites) is covered in `references/architecture.md` for small, non-SEO directories — it is how many referral directories start. This kit's default is the hybrid, because a public directory lives or dies on search, and static pages are what search engines index well.

## What "done" means

1. **Eligibility is defined before design.** Who may be listed, what credential/language/license evidence proves it, who verifies it, and how often it is re-verified — written in Config, enforced in the application flow. See the worked example in `references/emdr-chinese-therapists-example.md`.
2. **The sheet matches `references/data-model.md`** — stable MemberID on every row, columns matched by header name, taxonomies in their own tabs, no member ever joined by display name.
3. **The static site builds from the sheet and only from the sheet** — every Approved, public member gets a profile page; every defined landing-page combination gets a page; build output is verified against the sheet's Approved count before deploy.
4. **Members can log in and edit only their own profile** — tested with two member accounts cross-trying each other's rows. Edits follow the owner's moderation choice (live immediately, or queued as Pending Changes for approval) and are change-logged with an admin email.
5. **Applications are gated** — eligibility questions first, evidence upload/attestation second, admin verification third, public listing last. Nobody is public before verification.
6. **Search and filters work on the live site** — by location/state, specialty, insurance, language/dialect, client type, format and fee, in both site languages if bilingual.
7. **Every public claim is a verified fact** — licenses in states the member actually holds, languages a member actually speaks, certifications actually documented. Unverified = unlisted for that claim.
8. **Leads reach a human** — contact/consult forms write to the Leads tab and email the member (and optionally the admin), never expose a member's personal email, and carry a crisis disclaimer that is not a booking path.
9. **Members can publish, through moderation.** A signed-in member can draft and submit an article, see its status (Draft / In Review / Approved / Changes Requested), revise and resubmit, and withdraw it. Only Approved articles build to the site; every article page names its author, links their profile, carries the article's language, and shows a not-medical-advice / crisis disclaimer where the topic touches treatment.
10. **Rebuilds are routine** — a documented trigger (admin button / scheduled build) regenerates and redeploys the site after approvals, edits and article approvals; a stale site is a known state with a visible "last built" timestamp, not a mystery.
11. **The limits are stated to the owner** — scale ceiling, rebuild latency, no native payments/messaging — per `references/architecture.md`. No one is sold a platform this is not.

## Setup interview (ask once, before building anything)

1. **Directory identity** — name, owning practice/community, domain/subdomain, tagline in every site language.
2. **Purpose and audience** — public client-facing directory, colleague referral directory, or both? That decides SEO investment, lead routing and whether profiles show fees.
3. **Eligibility gate** — the niche definition: credential(s) required (e.g. a named certification), language(s) required (which languages/dialects, what fluency evidence), license requirement, geography. Who verifies, with what evidence, how often re-verified? Use `references/emdr-chinese-therapists-example.md` as the template for writing this down.
4. **Membership model** — free, free-with-approval, or paid? If paid: charge outside the system (Stripe payment links) and record status in the sheet — the kit does not build a billing engine.
5. **Member fields** — start from `references/data-model.md` and cut/add: photos, bio in which languages, specialties, insurances, fees/sliding scale, client types/ages, modalities, format, booking/website/video links, social links.
6. **Taxonomies** — the controlled lists (specialties, insurances, languages, modalities, states) members pick from. Members never free-type taxonomy values.
7. **Login method** — Google sign-in matched to the member's email on file (recommended), email magic link, or name + PIN for a small closed network. See `references/member-login-and-editing.md` and record the choice.
8. **Moderation model** — profile edits live immediately, or Pending Changes approved by admin? Applications always require admin verification regardless.
9. **Languages of the site** — single or bilingual; if bilingual: which fields are stored per language, who supplies translations, and the rule that a member's own bio is published as supplied, never machine-translated silently.
10. **Landing pages** — which combinations deserve SEO pages (state, city, specialty, insurance, language, credential niche) and the minimum member count before a combination gets a page (default: 1 for niche pages, 3 for generic).
11. **Leads** — contact form per member, central contact form, or direct booking/website links only? Who receives what, and the crisis wording shown on every form.
12. **Articles** — may members post articles? (Recommended: yes.) Who moderates, against what editorial rules (original work, no client stories, no outcome guarantees, claims about a modality kept to what the evidence supports), in which languages, with what topics taxonomy, and does an article require the author to be Verified before it can be approved?
13. **Admin** — admin email(s), who owns the sheet, the Astro repo and the Cloudflare Pages project, and the rebuild cadence (on approval, daily, or both).

## Hard rules

1. **The sheet is the single source of truth.** The static site and the portal both read it; neither keeps a second copy of member data. Config and taxonomies live in the sheet, not hardcoded in templates — a non-developer admin can change a filter without a code deploy.
2. **Stable MemberID, always.** Every member, application and lead joins on a generated ID (e.g. `M0001`). Never join, look up or edit by display name — names change, duplicate and transliterate.
3. **Eligibility claims are verified, never self-declared into public view.** Certification, licensure and language claims appear publicly only after the verification step in the member's record is marked Verified with evidence type and date. Self-reported values sit in a separate column until then.
4. **A member edits only their own row — enforced server-side.** The portal checks the signed-in identity against the row's login email on every read and every write. A client-side hidden field is not enforcement.
5. **No passwords in the sheet.** Google sign-in needs none; magic links are stored hashed with an expiry; PINs (closed networks only) are stored hashed and are per-member, never one shared PIN for the whole directory.
6. **Professional public information only in the public build.** The build script publishes an explicit allowlist of columns. Login emails, evidence files, admin notes, IP/internal flags and application answers never reach the static site — the generated data file is inspected before deploy.
7. **Taxonomy values are controlled.** Specialties, insurances, languages and modalities come from Taxonomies tabs. Free text lives only in bio/notes fields. This is what keeps filters, landing pages and translations coherent.
8. **Language purity in the interface.** In a bilingual build, each language version shows only its own language for interface text, labels and taxonomy display names; member-supplied bio content runs as supplied per language. Stored values stay canonical (English keys) — translation is display, never stored data.
9. **Never machine-translate a member's credentials, specialties or bio into public view without labelling it.** If a member supplies one language only, show that language's profile complete and mark the other as member-supplied-pending, or hold the second version — do not silently fabricate fluency.
10. **A build is not a verification.** After every deploy: profile count matches Approved rows, a sample profile in each language is opened live, filters are exercised, one landing page's member list is checked against the sheet, and the sitemap count is recorded.
11. **Crisis safety on every contact path.** Directory and lead forms state the service is not for emergencies and show the local crisis line (988 in the US) — and a lead form never promises a response time the member has not committed to.
12. **Articles are the author's, moderated by the directory.** An article publishes only after editorial approval; the author keeps copyright and is named on the page. No client stories, vignettes that could identify a client, outcome promises, or articles a member did not write (including undisclosed AI-drafted clinical claims). An approved article can be unpublished by admin at any time with the reason logged; the author's draft and history are never silently deleted.
13. **Growth is invitation / self-application only, unless the owner decides otherwise in writing.** Do not scrape registries or auto-create profiles for people who never applied — scraped, unclaimed profiles with wrong facts are the harm this kit exists to replace.

## Workflow

1. **Define eligibility and fields.** Run the setup interview; write the niche gate following `references/emdr-chinese-therapists-example.md`; finalize the sheet per `references/data-model.md`.
2. **Build the sheet + portal first.** Members, Config, Taxonomies, Applications, Leads, Articles, ChangeLog tabs; the Apps Script portal per `references/member-login-and-editing.md` (login, apply, edit, admin queue) and `references/member-articles.md` (draft, submit, moderate, publish).
3. **Seed and verify.** Enter 5–10 founding members *through the application flow*, verify their evidence, approve them. A directory that launches empty or unverified never recovers credibility.
4. **Build the static site.** Astro project per `references/static-site-and-seo.md` and `references/build-and-deploy.md`: data pull from the sheet, profile + landing templates, search/filter, structured data, sitemap, bilingual routing.
5. **Deploy and verify.** Cloudflare Pages deploy, custom domain, then the full pass in `references/test-checklist.md` — counts, cross-member edit attempts, lead delivery, both languages, mobile.
6. **Operate.** Application review queue, re-verification cycle, rebuild cadence, monthly dead-link / stale-profile sweep — per `references/build-and-deploy.md` §Operations.

## Files

- `references/architecture.md` — the hybrid design, the all-Apps-Script variant, an honest feature-by-feature comparison with directory platforms, scale limits and when *not* to use this kit.
- `references/data-model.md` — every tab and column: Members, Config, Taxonomies, Applications, PendingChanges, Leads, Articles, ChangeLog — with the public allowlist marked.
- `references/member-login-and-editing.md` — the Apps Script portal: three login methods compared, application flow, self-editing, moderation queue, admin functions, notifications.
- `references/member-articles.md` — member article posting: drafting in the portal, article storage (sheet index + Drive docs), editorial moderation, bilingual articles, author pages, topic collections, disclaimers and takedown.
- `references/static-site-and-seo.md` — the Astro site: data pipeline, profile and landing-page templates, client-side search/filter, bilingual structure, structured data, sitemap, performance rules.
- `references/emdr-chinese-therapists-example.md` — the worked example end to end: a directory of EMDR-certified Chinese-speaking therapists — eligibility, EMDR certification evidence, language/dialect handling, fields, landing pages and launch sequence.
- `references/build-and-deploy.md` — build order, Apps Script deployment, Cloudflare Pages setup, rebuild triggers, verification read-backs, operations and maintenance.
- `references/security-and-privacy.md` — identity enforcement, what never publishes, evidence-file handling, consent, and the Google Workspace BAA note.
- `references/test-checklist.md` — acceptance tests in order: data, portal, site, SEO, bilingual, leads, operations.
