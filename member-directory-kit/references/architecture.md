# Architecture — hybrid by default, Apps Script-only when small

## The hybrid (this kit's default)

```
Google Sheet (source of truth)
  ├─ Members / Config / Taxonomies / Applications / Leads / Articles / ChangeLog
  │
  ├─► Apps Script member portal (login, apply, self-edit, articles, admin queue)
  │     writes ─► the same sheet, change-logged, admin emailed
  │
  └─► Build step (script pulls Approved public data, allowlist only)
        ─► Astro static site ─► Cloudflare Pages (your domain)
              profile pages · landing pages · article pages · search/filters (client-side)
              contact forms ─► Apps Script endpoint ─► Leads tab + member email
```

Why static for the public side: directory discovery is search. Static pages get real URLs (`/therapists/jane-doe/`, `/emdr/chinese-speaking/new-york/`), load in under a second worldwide, carry per-page meta and JSON-LD, appear in a sitemap, and cost nothing to host. An Apps Script `/exec` page does none of that well — it is iframe-embedded, slow to cold-start, and effectively invisible to search.

Why Apps Script for the portal: login, forms, moderation and email are exactly what Apps Script + Sheets does well at this scale, inside a Google Workspace account the owner already has, with no server to maintain.

## The all-Apps-Script variant

Public directory as a second Apps Script app reading the same sheet live, embedded in Google Sites (the classic referral-directory pattern). Choose it when: the directory is internal or colleague-only, SEO does not matter, membership is under ~200, and launching this week matters more than discoverability. Everything else in the kit — data model, login, verification, articles (as portal-only reading pages), moderation — applies unchanged. Migration to the hybrid later is a site build, not a data migration, because the sheet never changes.

## Feature comparison with directory platforms

| Capability | This kit | Directory platform (e.g. Brilliant Directories) |
|---|---|---|
| Member profiles, custom fields | Yes — fields are sheet columns | Yes — inside their form builder |
| Member login + self-edit | Yes — Google / magic link / PIN | Yes |
| Applications + admin approval | Yes | Yes |
| Credential verification workflow | Yes — explicit, evidence-based, kit-defined | Manual / add-on, platform-shaped |
| Member articles / blog posting | Yes — portal draft → moderation → static page | Yes |
| Search + filters | Yes — client-side, taxonomy-driven | Yes |
| SEO landing pages | Yes — generated, per-page meta + schema | Yes |
| Reviews | Optional simple version (sheet queue → profile display) | Native |
| Payments / paid tiers | External only (Stripe links, status in sheet) | Native |
| Member-to-visitor messaging | No — contact/lead forms + member's own links | Native (varies) |
| Real-time updates | No — rebuild cadence (minutes–daily) | Yes |
| Email marketing, CRM extras | No — use your own tools | Bundled (varies) |
| Your data, portable | A spreadsheet you own | Export, platform-shaped |
| Monthly platform fee | $0 (Workspace + free tiers) | Yes |

## Scale and limits, honestly

- **Members:** comfortable to ~2,000 public profiles. Static sites handle far more; the sheet and the portal are the ceiling.
- **Traffic:** Cloudflare Pages is not the limit. Portal concurrency (Apps Script) is — dozens of simultaneous member edits is fine; hundreds is not what this is for.
- **Rebuild latency:** a build for 2,000 profiles + articles is minutes. Approvals appear on the next build, not instantly — say so in the member welcome copy.
- **Search:** client-side over a generated JSON index is fast to ~5,000 records. Beyond that, move search to a hosted index — out of kit scope.
- **Quotas:** Apps Script daily email / runtime quotas apply to portal notifications and lead mail; at directory scale this is ample, and the build must degrade gracefully (log, don't lose the lead).

## When not to use this kit

- You need paid membership billing, trials and dunning as a core system.
- You need real-time availability/booking inside the directory (link out to booking instead).
- Membership will exceed a few thousand in year one, or members will edit concurrently at marketplace scale.
- Nobody will own verification and moderation. An unmoderated niche directory is worse than none — its one asset is that its claims are checked.
