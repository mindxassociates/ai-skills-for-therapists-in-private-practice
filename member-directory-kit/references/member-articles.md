# Member articles — posting, moderation, publishing

Articles are how a niche directory becomes the place its audience reads, not just searches. Members write; the directory moderates and publishes; every article markets its author honestly, under their verified profile.

## Where articles live

- **Index:** the Articles tab (see `data-model.md`) — status, author MemberID, topics, slugs, dates.
- **Body:** one Google Doc per article in a private Drive folder owned by the admin account (Doc ID in the Articles row). Docs beat sheet cells for long text: real editing, version history, comments for editorial feedback. The build converts the approved Doc to clean HTML/Markdown at build time.
- **Drafting:** members write in the portal's article form (title, excerpt, topics, language, cover image URL) with the body pasted/typed into a rich-enough plain editor that saves to their Doc — or, simpler v1, the portal creates the Doc, shares it to the author's Google account as editor, and the member writes in Docs. Pick one in the setup interview; do not build both.

## Member flow

1. Sign in → My Articles → New. Only Approved members in good standing see New; a Suspended member's articles stay published only if admin chooses (default: they stay, authorship is historical fact; new submissions close).
2. Draft autosaves; status stays Draft until the member presses Submit.
3. On submit: status InReview, admin email, author confirmation. The member sees status and reviewer notes in My Articles at all times.
4. ChangesRequested returns the article with specific notes; the member revises and resubmits. Approved queues it for the next build; PublishedAt and the live URL appear in My Articles after the build verifies.
5. Withdraw is always available to the author; admin Unpublish is always available to the directory. Both are logged with reasons; neither deletes the Doc or the row.

## Editorial moderation — the rules the reviewer applies

- **Original and the author's own.** No copied content; undisclosed AI-drafted clinical content is returned for rewrite/disclosure per the directory's policy recorded in Config.
- **No client material.** No stories, quotes or composites that could identify a client. Ever. This alone is grounds for ChangesRequested.
- **Claims discipline.** Modality claims stay within what the evidence supports ("EMDR can help process traumatic memories" — not "EMDR cures PTSD in 8 sessions"). No outcome guarantees, no cure language, no disparagement of other modalities.
- **Scope honesty.** An article may educate about the niche credential; it may not imply the directory endorses the author's individual services beyond listing, and it carries the standard footer: educational only, not medical advice, not a substitute for treatment, with the crisis line.
- **Language honesty.** An article publishes in the language(s) the author actually wrote. A translation is labelled with its translator (author / directory volunteer / professional) — never silently machine-translated into the author's name.
- **Links:** author's own booking/website links allowed in the byline only; no affiliate links, no product sales in article body unless the directory's policy allows and labels them.

## On the static site

- Article page: `/articles/<slug>/` (per language: `/zh/articles/<slug>/`), title, excerpt as meta description, author byline card (photo, name, credentials, Verified badge, link to profile), topic chips, publish/update dates, Article JSON-LD with `author` pointing at the profile URL.
- Author's profile page lists their published articles (newest first) — this is the member's visible return on writing.
- Topic collections: `/articles/topic/<key>/` and niche collections (e.g. `/articles/emdr/`) gather articles across authors; a topic page exists when it has ≥3 published articles (Config).
- Article index with search by title/topic/author; RSS feed generated at build.
- Related articles (same topics, other authors) at the foot — the directory promotes the niche, not just the author.

## Operations

- Editorial SLA is stated to members (e.g. review within 5 business days) and the queue is worked in order.
- Annual article sweep: dates checked, dead links fixed, modality claims re-read against current guidance; corrections are edited in the Doc, noted on the page ("Updated <date>"), and rebuilt.
- Metrics the owner actually looks at: articles per member, % of members who have published, top articles by visits (Cloudflare analytics), article→profile→lead path. Report quarterly; invite non-writing members by name with topic suggestions drawn from the directory's search terms.
