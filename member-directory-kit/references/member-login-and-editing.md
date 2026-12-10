# Member portal — login, application, self-editing, admin

One Apps Script web app, deployed under the admin's Google Workspace account, bound to the directory workbook. Four surfaces: Apply, Sign in / My Profile, My Articles (see `member-articles.md`), and Admin (visible only to Config AdminEmails).

## Login methods — pick one in the setup interview

| Method | How it works | Fit |
|---|---|---|
| **Google sign-in (recommended)** | App deployed to require Google sign-in; server reads the signed-in email and matches `Members.LoginEmail`. No password exists anywhere. | Members with a Google account (personal Gmail counts). Best security, zero credential support burden. |
| **Email magic link** | Member enters their email; portal emails a one-time link (token stored **hashed**, 30-minute expiry, single use) that opens their session. | Members without Google accounts. More code, email-deliverability dependent. |
| **Name + per-member PIN** | Member picks their name and enters a PIN issued at approval (stored **hashed**, per member, changeable by admin reset). | Small, closed colleague networks only. Weakest; never a single shared PIN for the whole directory. |

Whichever method: identity is resolved **server-side on every call**, the resolved MemberID scopes every read and write, and a request naming another MemberID is rejected and logged. Session state never trusts a client-supplied ID.

## Application flow

1. **Eligibility first.** The niche gate questions (credential, language, license, geography) come before the long profile form. An applicant who fails a hard gate gets a polite, specific stop message — not a full form to nowhere.
2. **Profile fields** from the data model, taxonomy pickers only, photo by public URL or Drive upload to the directory's photo folder.
3. **Evidence.** Certification/registry proof by link or upload (stored in a private Drive folder, linked in the member record, never published), license details, language-evidence per the directory's rule.
4. **Attestation + consent.** Applicant attests the information is true and consents to public listing of the allowlisted fields. Timestamped.
5. **Admin queue.** Application lands in Applications + an admin email. Reviewer verifies evidence (see the example reference for what counts), then Approves (MemberID + Approved row created), requests info, or Declines with a reason the applicant sees.
6. **Welcome.** Approval email: how to sign in, how edits and moderation work, rebuild cadence ("changes appear on the public site after the next build"), article invitation, re-verification date.

## Self-editing

- The edit form is grouped (Identity / Practice / Credentials & eligibility / Fees & links / Bio per language) and prefilled from the member's row.
- **Partial-save rule:** saving one group never blanks another; empty fields preserve on-file values unless the member explicitly clears a field the UI marks clearable.
- **Moderation modes (Config):** `live` — edits write immediately and ChangeLog + admin email record them; `queued` — edits write to PendingChanges, public data unchanged until an admin approves. Credential, license-state and language fields are **always queued**, in both modes — a member cannot self-verify a claim by editing it.
- Photo/link changes validate format (https, image loads) before saving.
- Annual attestation: portal prompts when LastAttestedDate is >12 months old; credential renewal dates surface 60/30/7 days ahead to member and admin.

## Admin view

Queues in one place: Applications, PendingChanges, Articles InReview, expiring credentials, stale attestations. Actions: approve / reject with note, feature/unfeature, suspend (PublicListing off, row kept), message member (from the admin mailbox, logged). Every action writes ChangeLog and emails the affected member. Admin identity is checked server-side against Config on every call — the Admin link being hidden is not the control.

## Notifications (branded HTML, from the directory's mailbox)

Application received (applicant + admin), decision (applicant), change queued/approved/rejected (member), article status changes (author — see `member-articles.md`), lead received (member, optionally admin), credential/attestation reminders. A failed notification never fails the underlying save — wrap, log, surface in Admin.
