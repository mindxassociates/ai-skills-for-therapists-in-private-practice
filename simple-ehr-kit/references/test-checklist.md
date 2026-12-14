# Test checklist

## Harness (fixtures must be live-shaped)

Fixtures must use **real date cells** (not date-shaped strings), empty amount/score cells, a signed note with an amendment, an archived client, and at least two providers with overlapping client first names — the defects that bite in production hide in exactly those shapes.

- [ ] Provider gate: correct PIN opens; 5 wrong attempts lock for 15 minutes; disabled provider cannot sign in.
- [ ] Scoping: provider A cannot load provider B's client by guessing the ClientID; a client token loads only its own client; a revoked token loads nothing.
- [ ] Clients: add / edit (ID and portal link unchanged) / archive / discharge; blanks on a partial edit preserve on-file values.
- [ ] Appointments: create writes workbook row + calendar event with matching times **in the labelled timezone**; reschedule moves both; cancel keeps the row as Cancelled; reminder stamps once and does not re-send.
- [ ] Notes: template renders its fields; carry-over copies only flagged fields and labels them copied; draft auto-saves; signing freezes the file (a later save attempt is refused); amendment appends and displays with the original; hash on the index matches the signed file.
- [ ] Intake: partial save returns and resumes; required-field completion flips IntakeStatus; a resubmission with blanks does not erase chart data.
- [ ] Billing: invoice totals equal the sum of its session rows in cents; part-payment → PartPaid; payment link flow records Paid with a reference; void keeps the row; superbill generation stops and names any missing required element, and never invents a code.
- [ ] Export: one client's export contains their notes, intakes, invoices and superbills — and no other client's files; the export is audit-logged.
- [ ] Archive: a closed year rolls to its archive workbook with matching row counts; the live workbook no longer carries it; a per-client history lookup still finds it on demand.
- [ ] Transport sweep: every server function returning data is called against fixtures containing real dates and empty cells, and returns a non-null payload every time.

## Live click-test (served page, real browser)

With a throwaway provider and a throwaway client, in order:

1. Sign in as the provider; Today shows today's test appointment.
2. Open the client from Today; start a note from the appointment; carry over from the seeded prior note; sign it.
3. Generate the invoice; open the portal link in a private window; see the appointment, the invoice and (after generating) the superbill — and nothing clinical.
4. Complete one intake form on a phone-sized viewport; confirm it lands in the chart.
5. Regenerate the portal token; confirm the old link is dead and the new one works.
6. Time the main screens on the practice's real connection; if Today or Clients feels slow, run the scaling reference before adding data — not after.

Clean out all test providers, clients, notes, invoices and files when finished, and note the cleanup in the audit log.

## Recurring series, conflicts, measures, and the plan panel

- [ ] **DST series:** create a weekly series straddling a daylight-saving change; every occurrence shows the same local clock time in the appointment's timezone. An every-2-weeks series of 26 stays in range; 1 or 27 occurrences are refused.
- [ ] **Series independence:** edit and cancel one occurrence; the other occurrences and the shared `SeriesID` are unchanged.
- [ ] **Conflict check:** create over an existing appointment with the check flag on → conflicting times returned, **no row and no calendar event written**. Create-anyway (force) → the appointment is written. The same create **without** the flag (backfill import path) → written with no conflict block.
- [ ] **Strict answers:** submit a measure with a blank answer, a boolean, a decimal (e.g. 1.5), and an out-of-range value (4) in turn → each is rejected and **no Measures row exists** afterwards. Integer answers and their string forms ("2") are accepted and scored server-side.
- [ ] **Client-completed measure:** complete a PHQ-9 in the portal → row has `Source = Client`, item responses stored, trend shows the client-completed marker; answer item 9 positively → safety flag row appended and the existing crisis-resources copy returned. A non-recorder, non-admin cannot delete the measure.
- [ ] **Plan panel:** a draft note for a client with a published plan shows version, goals, objectives, interventions and frequency, with a working copy button per section; a signed note and a client with no published plan show no panel. Force the plan lookup to fail → the note still loads and saves.
- [ ] **Folder race:** fire two near-simultaneous first requests for a new client → exactly one chart folder is created and its ID is the stored one.
- [ ] **Co-sign send-back:** send-back without a comment is refused; with a comment, the draft leaves other signers' queues until the author saves/signs again.
- [ ] **Supervision rollup:** as admin, the per-provider completed sessions / clinical hours / signed notes match a hand count; as a provider, the rollup is not reachable.
