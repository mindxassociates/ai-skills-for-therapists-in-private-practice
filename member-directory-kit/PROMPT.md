# Starter prompt — copy, paste, send to your AI agent

Upload (or install) every file in this kit first, then paste:

---

Build a member directory for me using the Member Directory Kit in this workspace.

Follow the kit exactly:

1. Run the **setup interview** in `SKILL.md` first — directory name and domain, purpose and audience, my **eligibility gate** (credential, language, license and geography, with who verifies what evidence and how often), membership model (free / free-with-approval / paid outside the system), member fields, taxonomies, login method, moderation model, site languages, landing-page rules, lead routing, **article posting and editorial rules**, and admin/rebuild cadence. If my directory has a credential or language niche, work through `references/emdr-chinese-therapists-example.md` with me as the template for defining the gate. Do not build anything until I have answered.
2. Build the **sheet** per `references/data-model.md`: Members, Config, Taxonomies, Applications, PendingChanges, Leads, Articles and ChangeLog tabs, stable MemberIDs, controlled taxonomy values, and the public allowlist marked. Seed it only with founding members who go through the real application flow.
3. Build the **member portal** (Apps Script) per `references/member-login-and-editing.md` and `references/member-articles.md`: application with eligibility questions and evidence, login by my chosen method, self-editing of *only the member's own row* enforced server-side, the moderation model I chose, member article drafting/submission with editorial queue, admin queue for applications, verifications, changes and articles, change logging and admin emails.
4. Obey the kit's hard rules throughout: the sheet is the single source of truth; certification, license and language claims publish only after recorded verification; **no passwords in the sheet**; taxonomy values are controlled, never free-typed; the public build publishes only the allowlist (never login emails, evidence or admin notes); bilingual interface text is language-pure per language with canonical stored values; member articles publish only after editorial approval, name their author, and contain no client stories or outcome promises; growth is invitation / self-application only — no scraped profiles.
5. Build the **static site** (Astro + Cloudflare Pages) per `references/static-site-and-seo.md`: data pulled from the sheet, one profile page per Approved public member, landing pages by my rules, article pages with author bylines linked to profiles, client-side search and filters, structured data, sitemap, and both languages if bilingual.
6. Deploy per `references/build-and-deploy.md` and **verify** per `references/test-checklist.md`: profile and article counts against the sheet, two member accounts cross-trying each other's edits, a submitted article through the full moderation flow, lead delivery, both languages live, mobile, and the sitemap. Report done / pending / blocked per item — don't call anything live until the public site shows it.
7. Set up the **operations cadence**: rebuild trigger after approvals and article approvals, the re-verification cycle for credentials and licenses, and the monthly stale-profile / dead-link sweep.

---
