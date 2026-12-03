# Verification and monthly maintenance

## Why GBP verification is its own discipline

Google Business Profile edits are **reviewed, asynchronous, and displayed in two places that update at different speeds** (the editor, and the public panel). That combination defeats casual verification:

- A save toast says the edit was *submitted*, not that it is live.
- The editor then shows **CURRENT** (still live) and **PENDING** (submitted) side by side — the only honest read of an edit's state.
- The public Search panel can lag the editor's approval by minutes to hours, cheerfully showing the old value ("Closes 8 PM") after the editor already carries the new one.

So the rule is: **verify in the editor immediately, verify in public after the review window, and report the state you actually observed** — done / pending review / blocked, per item.

## The verification checklist (run after any fix pass)

### In the editor (immediately after saving)

- [ ] Re-open each edited section; confirm the pending banner ("Your edit is pending. It usually takes up to 10 minutes to be reviewed.") or its absence
- [ ] Read CURRENT vs PENDING for every edited field and diff it against what you intended — character by character for the description (a one-character punctuation change sneaking in alongside the intended edit is a real failure mode; if the diff shows *anything* beyond the intended change, save a correction before moving on)
- [ ] Hours: every day reads as intended, closed days ticked Closed
- [ ] Special hours: total count = baseline count + intended additions; spot-check the first, last, and year-end-tail entries
- [ ] Online service hours: re-open the sub-editor and confirm the saved values (the pending summary's wording for newly closed days can read as "Not set" — the sub-editor's ticked Closed boxes are the truth)
- [ ] Service areas: full list read back, total count correct, all licensed jurisdictions present, removed areas shown as removed, added areas present (allowing for Google's canonical place names)
- [ ] Attributes: re-open each group; the changed items show as updated in the pending diff; no language left unset
- [ ] Products: every product appears in the Products list with its photo, name, price state (price / no price / $0), and link as intended; note any PENDING badges
- [ ] Advanced settings: close and re-open; the three toggles read back in their intended states
- [ ] Profile summary page reflects the intended values (it often updates ahead of the formal approval)

### In public (after the review window — ~10 min for most edits, ~30 min for products)

- [ ] Search the practice name: knowledge panel shows the new hours line, the corrected description, the expected buttons, and **no address and no Directions button** for a service-area business
- [ ] Maps listing: same checks, plus About-tab attributes and newest-photo age
- [ ] Any item still showing the old value: record it as *propagation lag* with the time checked, and re-check it at the next sweep — do not re-save an edit that the editor already shows as approved; duplicate saves create duplicate pending diffs
- [ ] If an edit is **rejected**: read Google's stated reason, fix the cause, resubmit once, and log both attempts

### The run log

Every fix pass ends with a per-item log the owner can audit:

| Item | State | Evidence |
|---|---|---|
| e.g. Regular hours | Done — approved in editor; public panel lagging at last check | Editor read-back values + time checked |

States are only ever: **done** (verified), **pending review** (submitted, with the banner wording), or **blocked** (with Google's exact error or the missing control named). "Saved" is not a state.

## The monthly maintenance sweep

Once a month, a short pass keeps the profile from drifting back. It is an audit in miniature — read first, edit only what changed.

1. **Hours** — regular hours still match the owner's confirmed public hours? Any schedule change (a new evening, a dropped day) since last month?
2. **Special hours horizon** — the furthest closure is still ~12 months out? Add the new tail month (next year's same month) and any newly announced practice closures. Confirm the next 60 days of closures are all present.
3. **Roster diff** — clinicians joined or left? Joiner: headshot, services, languages added. Leaver: headshot removed, their unique services/languages removed in the same pass.
4. **Services & panels** — new service offered, service retired, insurance/EAP panel change that the description names? Update services and the description together so they never contradict.
5. **Photos** — newest photo date. If nothing new in ~60 days, add a photo (new headshot, team photo, a post image reused as a gallery photo).
6. **Posts** — at least one What's New post in the last month (the weekly cadence should make this four); last post's button link still lands correctly.
7. **Reviews** — new reviews since last sweep? Handled per the owner's recorded policy (drafts delivered for approval, or logged as unreplied-by-policy). Never let a negative review sit unreported to the owner.
8. **Products** — still accurate? Prices still following the pricing rule after any fee change; retired services' cards removed.
9. **Performance** — this month's views, interactions, and top search terms, split branded vs discovery. The trend that matters: discovery terms growing as a share of the total. A flat discovery line after several sweeps means the service-area and service work needs revisiting, not that the sweep failed.
10. **Settings spot-check** — "Post on your behalf" still OFF (settings can be re-toggled by prompts and other managers); manager access list still only the right people.

Record the sweep as a dated diff against the original baseline: what changed, what was fixed, what is pending, and what is now on the owner's decision list. A sweep that finds nothing wrong says exactly that, with the numbers — silence is not a report.
