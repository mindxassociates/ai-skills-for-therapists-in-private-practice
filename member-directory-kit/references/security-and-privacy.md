# Security and privacy

## Identity and access

- Identity is resolved server-side on every portal call from the chosen login method; the resolved MemberID scopes all reads/writes. Admin actions additionally check the caller against Config AdminEmails server-side.
- Cross-member access is tested, not assumed: the test checklist includes two accounts attempting each other's profile edit, article edit and lead view — all must fail and log.
- Tokens (magic links) and PINs are stored hashed with expiry/single-use where applicable. No plaintext credential ever sits in the sheet, an email, or a log.
- Evidence files (certificates, license documents) live in a private Drive folder shared only with admin reviewers — links to them are never in build data, public pages or member-visible fields beyond the owner's own record view.

## What publishes — and what never does

- The static build publishes an explicit column allowlist (`data-model.md`). Before the first launch and after any data-model change, a human inspects one generated `members.json` record in full and confirms no LoginEmail, evidence, admin note, application answer or lead data is present.
- Members consent at application to exactly the allowlisted fields being public; the Apply page lists them in plain language, per language of the site.
- A member can withdraw (PublicListing off) at any time; the next build removes the profile, and the admin confirms removal on the live site. Article authorship of already-published articles is handled per the article policy the member agreed to (default: articles remain, byline kept, profile link removed if the profile is gone).

## Leads and messages

- Lead forms collect the minimum: name, contact, short message. Copy instructs visitors not to send detailed clinical history, and shows the crisis line with a not-for-emergencies statement.
- Lead notifications go to the member's LoginEmail (private) — never display it. Lead rows are visible to admin and the recipient member only.
- If the directory operates under a Google Workspace BAA, lead handling inherits those safeguards; the kit does not make the directory "HIPAA compliant" — it keeps client data minimal, access-scoped and auditable, which is the honest claim.

## Articles

- Article Docs are private until published; published content is exactly the approved version (post-approval author edits return the article to InReview if the portal allows direct Doc editing — configure the Doc sharing accordingly).
- Reviewer comments live in the Doc / review notes, visible to the author — write them as editorial feedback, because the author will read them.

## Data hygiene

- Professional information only in Members; no client data anywhere in the workbook, ever.
- ChangeLog is append-only and admin-visible; it is the audit trail for who changed, approved or published what, and when.
- On a member's exit, their private data (login email, evidence links) is removed on request; public-history facts (they were listed, articles they authored) follow the consent they signed.
- Backups of the workbook are admin-account only; a backup shared for troubleshooting is shared redacted.

## Trackers: ship tracker-free by default

The directory ships **tracker-free by default**: no analytics, no advertising pixels, and no session-replay scripts. With essential cookies only, **no cookie banner is needed**, and the privacy policy says exactly that — essential cookies only, no analytics or pixels, nothing sold or shared for cross-context behavioural advertising. Do not add any tracker back without consent gating in front of it (the tracker loads only after an affirmative opt-in) and a matching privacy-policy update in the same change.
