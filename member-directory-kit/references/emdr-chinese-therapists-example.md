# Worked example — a directory of EMDR-certified Chinese-speaking therapists

A complete configuration of this kit for the niche colleagues ask about most: clients searching in Chinese for an EMDR therapist who actually speaks their language, and therapists whose certification no general directory verifies. Every choice below is a template — another niche (a different modality, language or population) substitutes its own gate in the same slots.

## The niche promise

"Every therapist listed here is (1) licensed where they practice, (2) EMDR certified — not merely EMDR trained — and (3) able to conduct therapy in Chinese. All three are verified before listing, and re-verified on a cycle."

That third sentence is the directory's entire credibility. The configuration below exists to make it true.

## Eligibility gate (written into Config and the Apply page)

| Gate | Rule | Evidence | Re-verification |
|---|---|---|---|
| Licensure | Holds an active license to practice psychotherapy independently in at least one US state (or the directory's chosen jurisdiction), and lists only states where licensed. | License number + state lookup by reviewer; LicensedStates must match lookup result. | At license renewal; portal prompts 60/30/7 days before EligibilityRenewalDate for licenses too. |
| EMDR certification | **EMDR Certified Therapist** status (EMDRIA in the US, or the EMDR association of the member's country) — completion of basic training alone does **not** qualify; basic-trained clinicians may be waitlisted or, if the owner chooses, listed in a clearly separate "EMDR Trained" tier that never shares the Certified badge or the niche landing pages. | EMDRIA (or equivalent) directory listing URL showing Certified status, or certificate copy uploaded to the private evidence folder. Reviewer opens the registry listing — a self-typed "certified" is not evidence. | EMDRIA certification renews on a 2-year cycle; directory re-checks the registry listing before the renewal date and flips the badge off automatically if unverified past it. |
| Chinese language | Can conduct full therapy sessions in Chinese — Mandarin (普通话), Cantonese (粤语), or another named variety, recorded separately because clients search by it. Conversational-only or heritage-speaker-without-clinical-fluency does not qualify for the language badge. | Member attestation describing clinical use of the language **plus one of**: education/clinical training conducted in Chinese, a bilingual clinical role on a verifiable profile, or a short verification conversation with a directory reviewer. Record which in LanguageVerified basis. | At annual attestation. |
| Standing | No unresolved license-board discipline the directory's policy excludes (policy written by owner before launch, applied uniformly). | Applicant attestation + state lookup glance. | Annual. |

Tier decision to make explicitly in the interview: **Certified-only** (smaller, stronger promise — recommended) vs Certified + clearly-separated Trained tier. Never blend them in one list, one badge or one landing page.

## Member fields for this niche (deltas from the base model)

- `EMDRCertificationBody` (EMDRIA / other), `EMDRCertifiedSince`, registry URL (evidence, not public), badge label: "EMDR Certified · EMDRIA" / Chinese display: "EMDR 认证治疗师".
- `ChineseVarieties`: multi-select 普通话 Mandarin / 粤语 Cantonese / 其他 (named) — powers dialect filters and pages; a client who needs Cantonese is not served by a Mandarin-only match.
- `ChineseName` （中文名）: shown on the Chinese profile and used in Chinese search — clients search by it.
- Bio in English and in Chinese as **separate member-supplied columns**; a member fluent enough for the badge can write both, and the Chinese bio is never a machine translation of the English one.
- Trauma/population specialties emphasized in taxonomy order: PTSD/trauma, complex trauma, grief, perinatal, first responders, etc. — ordered by what this audience searches, not alphabetically.
- `OffersEMDRIntensives`, `EMDRConsultation` (for therapists seeking consultation — an optional colleague-facing field that makes the directory useful to members, not only clients).

## Site configuration

- Languages: English + Simplified Chinese, full parity for interface and landing pages; member content per Hard rules.
- Chinese professional terms, used everywhere including article templates: 心理咨询师 for therapist (never 医生 for a therapist), EMDR 眼动脱敏与再加工， 创伤 for trauma. Directory name in Chinese states the niche plainly, e.g. "EMDR 认证中文心理咨询师目录".
- Landing pages (minimum 1 member for niche pages — in a sparse niche, one verified therapist *is* the answer to the search):
  - `/emdr/chinese-speaking-therapists/` + `/zh/emdr/...` equivalents — the flagship page, with owner-written copy explaining EMDR, certification vs training, and how verification works.
  - Per state: `/emdr/chinese-speaking-therapists/<state>/`, per variety: `.../cantonese-speaking/`, and combined where members exist.
  - Specialty intersections members actually cover (EMDR + grief, EMDR + perinatal) once ≥2 members qualify.
- Filters in Chinese and English alike: state, variety （普通话/粤语）, specialty, insurance, format, sliding scale.

## Articles for this niche

Seed the article program at launch — do not wait for organic submissions:

- Founding members are each invited (by name, with a topic) to submit one launch article: "什么是 EMDR" (What EMDR is), "EMDR 和普通谈话治疗有什么不同", "如何选择 EMDR 咨询师：认证与培训的区别", one on EMDR for a specific population the author serves.
- Editorial rules from `member-articles.md` apply with this niche's claims discipline: EMDR's evidence base may be described accurately (including its recognition for PTSD); cure and guaranteed-outcome language is returned for revision, in both languages.
- Articles in Chinese are the SEO and community asset general directories cannot copy — a Chinese-language EMDR explainer by a verified certified therapist, on the directory's domain, linked to a bookable profile.

## Launch sequence for this example

1. Owner writes the eligibility policy (this file, edited) and the Certified-only vs tiered decision.
2. Recruit 5–10 founding members personally — every one through the real Apply → verify (license lookup + EMDRIA registry + language basis) → approve flow.
3. Verify badges render, niche landing pages build, Chinese filters work, one founding article completes the full moderation → publish path.
4. Open applications publicly with the verification promise front and center; announce where Chinese-speaking EMDR therapists actually gather (professional associations, EMDRIA community, WeChat professional groups) — as an invitation to apply, never as scraped listings.
5. Quarterly: registry re-check report, article pipeline (who has not written, which search topics are uncovered), dialect/geography gap list for targeted invitations (e.g. "no Cantonese-speaking certified member in Florida yet").
