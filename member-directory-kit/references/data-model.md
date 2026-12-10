# Data model — one workbook, eight tabs

All tabs live in one Google Sheet owned by the admin account. Columns are matched **by header name, never by position**, in the portal and the build. `Public?` marks the static-build allowlist: only Public columns may appear in generated site data.

## Members

One row per member, keyed by `MemberID` (`M0001`, generated at application, never reused).

| Column | Public? | Notes |
|---|---|---|
| MemberID | Yes (in URL slug use Slug) | Stable key for every join |
| Status | No | Applicant / Approved / Suspended / Inactive |
| PublicListing | No | TRUE only when Status=Approved and member opted in |
| Slug | Yes | `firstname-lastname-city`, unique, generated, admin-fixable |
| DisplayName | Yes | As the member wants it shown |
| DisplayNameAltLang | Yes | Name in the second site language, member-supplied |
| Credentials | Yes | Degrees/licenses suffixes, as verified |
| PhotoURL | Yes | Public URL; initials fallback when empty/broken |
| Headline | Yes | One line, member-supplied, moderated |
| Bio | Yes | Per language: BioEN / BioZH etc. as separate columns |
| Languages | Yes | Taxonomy keys (see Taxonomies); dialect detail in LanguagesNote |
| LicensedStates | Yes | Taxonomy keys; verified against license evidence |
| LicenseNumbers | No | Stored for verification; publish only if the directory's policy says so |
| Specialties / Modalities / Insurances / ClientTypes / AgeGroups | Yes | Taxonomy keys, multi-value, `;`-separated |
| Format | Yes | In-person / Telehealth / Hybrid + city/state for in-person |
| Fees / SlidingScale | Yes | Free text as member states it; never a directory-invented flat price for a varying fee |
| WebsiteURL / BookingURL / VideoURL / ProfileLinks | Yes | Member-managed links |
| ContactEmailPublic | Optional | Only if the member explicitly publishes one; default is the lead form |
| LoginEmail | **No** | Identity key for the portal; never published |
| LoginMethod | No | Google / MagicLink / PIN |
| EligibilityCredential | Yes (badge) | e.g. EMDR Certification — display value |
| EligibilityStatus | Yes (badge) | Verified / Pending / Expired — badge shows only Verified |
| EligibilityEvidenceType | No | Certificate / registry listing / attestation + link |
| EligibilityVerifiedDate / EligibilityRenewalDate | No (year may show) | Drives re-verification queue |
| LanguageVerified | Yes (badge) | Per the directory's language-evidence rule |
| Featured | Yes (ordering) | Admin-set |
| SortWeight | No | Admin ordering within lists |
| MemberSince / LastAttestedDate | Yes / No | Annual attestation drives LastAttestedDate |
| AdminNotes | **No** | Never public, never in build data |

## Config

Key/value rows the portal and build both read: DirectoryName, Domain, AdminEmails, SiteLanguages, ModerationMode (`live` / `queued`), LoginMethod, RebuildCadence, LandingPageMinMembers, CrisisLineText per language, LeadNotifyAdmin (TRUE/FALSE), ArticleModeration (always `queued` by default), EligibilityLabel (e.g. "EMDR Certified"), LastBuiltAt (written by the build).

## Taxonomies

One tab per taxonomy (Specialties, Modalities, Insurances, Languages, States, ClientTypes, ArticleTopics) with columns: `Key` (canonical, stored in member data), `LabelEN`, `LabelAltLang`, `Active`, `Sort`. Filters, forms, landing pages and translations all read these tabs. Retire a value with Active=FALSE; never delete a key members already use.

## Applications

ApplicationID, SubmittedAt, ApplicantName, LoginEmail, answers to eligibility questions, evidence links, status (New / InReview / Approved / Declined / NeedsInfo), reviewer, decision date, MemberID created on approval. Declined applications stay for audit; their data never builds.

## PendingChanges

ChangeID, MemberID, SubmittedAt, field-by-field old/new values (JSON), status (Pending / Approved / Rejected), reviewer note. Used only in `queued` moderation mode; in `live` mode edits write directly and this tab stays empty — ChangeLog still records them.

## Articles

ArticleID (`A0001`), MemberID (author — join key, never author name text), Slug, Title and TitleAltLang, Language(s), TopicKeys (taxonomy), CoverImageURL, Status (Draft / InReview / Approved / ChangesRequested / Published / Withdrawn / Unpublished), SubmittedAt, ReviewedBy, ReviewNote, PublishedAt, DriveDocID (body source, see `member-articles.md`), Excerpt per language. Only Approved/Published articles with an Approved author build.

## Leads

LeadID, CreatedAt, MemberID (recipient), visitor name/contact, message, source page, language, notified-at, status (New / MemberContacted / Closed). No clinical detail is solicited; the form copy says so. Leads are never public.

## ChangeLog

Timestamp, Actor (member/admin/system), MemberID or ArticleID, Action, field-level summary. Append-only; the portal writes it on every mutation, including admin decisions. This is the audit trail that replaces a platform's activity log.
