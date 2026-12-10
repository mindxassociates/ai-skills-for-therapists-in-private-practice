# Test checklist — in order, before launch and after structural changes

## Data

- [ ] Every tab and header matches `data-model.md`; columns matched by header name (reorder a non-key column, reload portal and rebuild — nothing breaks).
- [ ] MemberIDs unique and stable; no join anywhere uses display name (search the code).
- [ ] Taxonomy pickers in Apply/Edit show only Active values, in both languages.

## Application and verification

- [ ] An ineligible applicant (fails each hard gate in turn) gets the specific stop message and no public trace.
- [ ] A complete application lands in Applications, admin email arrives, applicant confirmation arrives.
- [ ] Approval creates the MemberID + Approved row; decline and needs-info paths notify with reasons.
- [ ] A claim field (certification, license state, language) cannot be made public without the verification fields being set — try approving with evidence missing; the badge must not render.

## Portal and identity

- [ ] Member A signs in and edits their profile (live mode: public data changes after rebuild; queued mode: PendingChanges row appears, public data unchanged).
- [ ] Member A attempts Member B's profile edit, article edit and leads — all rejected and logged.
- [ ] Credential-field edit by the member queues for admin even in live mode.
- [ ] Partial save: editing one group leaves all other groups' values intact.
- [ ] Admin queue shows applications, changes, articles and expiring credentials; every admin action writes ChangeLog and emails the member.
- [ ] Attestation and renewal reminders fire at the configured thresholds (test with a back-dated record).

## Articles

- [ ] Member drafts, submits; status InReview visible to author and admin; admin email arrives.
- [ ] ChangesRequested returns specific notes; resubmission works; approval publishes after rebuild at the correct URL with the author's byline linking to a live profile.
- [ ] The author's profile lists the article; topic collection includes it once the minimum is met.
- [ ] Article footer disclaimer and crisis line render in the article's language; a withdrawn article disappears on the next build.
- [ ] A Suspended member cannot submit a new article.

## Public site

- [ ] Live profile count = Approved + PublicListing rows; article count = Published rows. Counts recorded.
- [ ] One profile per language opened live: badges match verification records, fees show as the member stated them, links work, photo or initials fallback renders.
- [ ] Filters: each taxonomy filter returns the members a sheet filter predicts, in both languages; dialect/language filtering distinguishes varieties (e.g. Cantonese ≠ Mandarin).
- [ ] Landing pages: every generated page meets the minimum-member rule; one page's member list reconciled against the sheet by hand.
- [ ] Lead form from a live profile: Leads row written, member emailed, visitor sees the crisis disclaimer; member's real email appears nowhere in page source.
- [ ] Generated `members.json` inspected in full — allowlist only.
- [ ] Sitemap URL count reconciles with pages built; one profile and one article URL from the sitemap open live; `hreflang` pairs correct where both languages exist.
- [ ] Mobile: browse, profile, article and lead form all usable at a phone width; JS disabled: profile and article content still readable.

## Operations

- [ ] Rebuild by admin button and by schedule both succeed; a deliberately broken build (bad taxonomy key) fails loudly and leaves the previous site live.
- [ ] Workbook backup copy exists and opens.
- [ ] LastBuiltAt and counts in Admin match the live site.
