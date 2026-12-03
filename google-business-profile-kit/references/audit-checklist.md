# The read-only audit

The first pass changes **nothing**. Sign in as the profile owner, open the Business Profile Manager and the Search-based "Your business on Google" panel, and record every item below **verbatim** — exact wording, exact values, exact counts. The editor is the source of truth; the public panel is a separate check at the end, not a substitute.

Keep the baseline as a dated document. Every later fix cites it, and the monthly sweep diffs against it.

## 1. Profile basics

- [ ] Exact business name (flag any keyword stuffing — added services, cities, or taglines in the name field)
- [ ] Primary category
- [ ] All secondary categories
- [ ] Business description, verbatim, with its character count (limit 750). Check it answers: who you help, with what, where (areas/states), and how to start
- [ ] Opening date, if shown
- [ ] Website URL (exact — note if it points somewhere stale, e.g. an old landing page instead of the main site)
- [ ] Booking / appointment link (exact — it should land on the booking page, not the homepage; note if the editor merely *displays* a domain and verify the real target in the edit dialog)
- [ ] Phone number, and any separate chat/texting number
- [ ] Social links (each one, exact)
- [ ] Email, if the profile shows one (many profiles have none — record "none set" rather than assuming)

## 2. Hours

- [ ] Regular hours, day by day, verbatim from the editor — **not** from the public panel
- [ ] Whether separate "online service hours" exist (telehealth practices: record "not set" if absent)
- [ ] Every special-hours entry: date + open/closed + label if any. Count them. Note which upcoming closures are **missing** (see `hours-and-service-areas.md` for the year-ahead method)
- [ ] Compare the editor's regular hours against the owner's confirmed public hours from the setup interview. Any mismatch is a headline finding, stated plainly — profiles drift (evenings and weekend hours are the classic drift, because someone once widened them "temporarily")

## 3. Location and service areas

- [ ] Location state: is a street address displayed, or does the editor read "No location; deliveries and home services only"?
- [ ] If an address is on file but hidden, record "on file, display off" — do not record the address itself in the audit document if it is a home address; "home address on file, hidden" is enough
- [ ] Every service area, in editor order, with the total count. Google's cap is **20** — note if the profile is at the cap, and flag any city area that duplicates a state/province area already listed
- [ ] Public check (later, in §10): does a Directions button appear anywhere? For a service-area business it must not

## 4. Services

For **each category** on the profile:

- [ ] Every service name, in order
- [ ] Whether each service has a description (count: with / without)
- [ ] Any pending or under-review flags
- [ ] Duplicates within the same category, and near-duplicates (the same service under two names)
- [ ] Services the practice no longer offers (stale), and — from the practice's own service list — services offered but missing here

Totals must add up: services per category, overall total, total without descriptions. A service that exists under several categories is normal (Google attaches services per category); duplicates *within* one category are not.

Also record, for the fix phase: any service or language on the profile that the practice's roster does **not** support. That is a removal candidate, and it outranks additions.

## 5. Attributes

Open every attribute group in the editor (the "More" / About sections) and record each attribute's state: **Yes / No / not set**.

- [ ] Identity attributes ("Identifies as …-owned") — every one answered
- [ ] Crowd / accessibility / planning attributes (e.g. LGBTQ+ friendly, appointment required) — as offered for this business type
- [ ] Service options, including language assistance: **every language listed**, with its state. Languages the practice speaks must be Yes; all others should be No; anything left unset is a finding
- [ ] Note any attribute the public About tab displays that the editor does not offer a control for — public display and editor state can differ; the editor is what you can change

## 6. Photos and media

- [ ] Total photo count in the manager; logo present? cover present?
- [ ] Date/age of the most recent photo
- [ ] Any photos marked Pending
- [ ] Rough breakdown: provider/team headshots vs other photos vs old/stock imagery. Flag a gallery whose newest real photo is months old, and any photo the practice would not want public (wrong people, old branding, a personal photo)

## 7. Posts / updates

- [ ] Total posts; the 5 most recent: date, type (What's New / Offer / Event), status (Published / Pending / Rejected), text gist, button type and button URL
- [ ] Cadence: when was the last post, and what is the typical gap? A profile whose last post is months old is a finding

## 8. Q&A

- [ ] Does a Questions & answers section appear at all — in the Search panel or in Maps? How many questions/answers?
- [ ] If the section is absent everywhere: record "feature not present on this profile." Google has been removing Q&A from profiles; do not promise to seed questions into a feature that isn't there (see `posts-products-reviews.md`)

## 9. Reviews

- [ ] Total count and average rating
- [ ] Replied vs unreplied counts
- [ ] The 3 most recent: date, rating, gist (do not copy reviewer text into any client-facing document)
- [ ] Date of the newest review — a profile with no new review in many months is a finding, handled per the owner's recorded policy, not by improvising solicitations

## 10. Profile health and the public view

- [ ] Profile strength / completion indicator and "Verified" state
- [ ] Any Google prompts: suggested edits, pending edits awaiting review, recommendations (ads credit, "add photos", "create an offer" — record them as Google's suggestions, not as tasks)
- [ ] Advanced settings: the three "Google may contact you" toggles, especially **"Post on your behalf"** (should be OFF — see `posts-products-reviews.md`); phone display on/off; store code / labels if any
- [ ] **Performance** (the Insights view), for the longest window offered: total views, the interaction breakdown (calls, website clicks, bookings, chats), and the top search terms. Split the terms into **branded** (your practice name and variants) vs **discovery** (service + place searches by people who don't know your name). A profile found almost entirely by branded search is the normal starting state — and the reason the fix phase matters
- [ ] **Public Search panel**: search the practice name signed out or in a private window. Record: rating and review count shown, the one category Google displays, which buttons appear (Website / Call / Directions / Book / Chat), whether any address text appears, the hours line, and whether a Services or Products section renders
- [ ] **Maps listing**: same checks, plus the About tab's attribute list and the latest-photo age. Note any map pin oddity (a service-area business should not present like a visitable location)

## Presenting the audit

Group findings, don't dump the checklist:

| Group | Meaning | Examples |
|---|---|---|
| **Wrong** | Contradicts an owner-confirmed fact | Hours ≠ owner's public hours; a service/language nobody offers; a stale website URL |
| **Missing** | A field Google offers that is empty or unset | Services without descriptions; languages left unset; no online hours; no products (if wanted) |
| **Stale** | Was true, no longer is | Last post months ago; newest photo last year; a departed clinician's service still listed |
| **Owner's call** | Judgment, not fact | Review reply policy; products yes/no; which search markets to prioritize for service areas |

Nothing is edited until the owner has seen the baseline and decided the owner's-call items.
