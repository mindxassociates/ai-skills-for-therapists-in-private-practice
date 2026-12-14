# Mutation protocol — step by step

Follow these steps for **every** positional update, delete, or cell edit aimed at a specific record in a sheet-backed table. Do not skip steps because the table "looks stable" — the failure this prevents is silent and lands on a different record.

## Before you start

1. Name the record by its **stable ID** (Lead ID, Provider ID, Client ID, Invoice ID — whatever the table's ID column holds). If the request identifies the record only by name, resolve the name to an ID first and confirm there is exactly one match; zero or multiple matches = stop and ask.
2. List the fields you will change and their new values. Anything not on this list must not change.

## Update / cell edit

3. Read the header row and map each field to its column **by header name**.
4. Scan the ID column for the target ID and note the row it is on **now**.
5. Capture the row's current values for every field you will change (your pre-write capture — you need it if step 9 happens).
6. **Assert:** read the ID cell of that exact row again, immediately before writing, and compare it character for character with the target ID. Mismatch = stop, go back to step 4.
7. Write only the listed fields.
8. **Verify:** assert on the write response (e.g. updated cell count matches expectation), then read the record back **by ID** and confirm each intended field changed and no other field moved. Read **one neighbouring record** back too and confirm it is untouched.

## Delete

3–5. As above, except the capture in step 5 is the **full row, every field** — a delete with no snapshot is unrecoverable. Also note the IDs of the rows directly above and below.
6. **Assert** the ID in the target row immediately before deleting, exactly as for an update.
7. Delete the row.
8. **Verify:** scan for the target ID — it must be gone. Check the rows that were above and below: both neighbours present, in order, with only the target missing.

## Batches

- Assert the ID in the target row **for every record**, in the same pass as that record's write. One verified row never vouches for the next.
- Do **updates first, deletes last**.
- After **any** insert or delete, **re-derive** every remaining row number by scanning for each ID again. Never adjust remembered row numbers by arithmetic.
- If any record in the batch fails its assertion, stop the batch, report which records were already written (by ID) and which were not, and re-derive before resuming.

## Restore on error

If a read-back shows the wrong record was touched:

1. Stop. Do not redo the intended change yet.
2. Restore the wrongly touched record **field by field from its pre-write capture**.
3. Read it back by ID and confirm it matches the capture exactly.
4. Only then redo the intended change on the correct record, following the full protocol from the top.
5. Verify **both** records by ID.
6. Report: the intended record ID and fields changed; the wrongly touched record's ID; what was restored; and the verification result for both.

If you have no pre-write capture for a wrongly touched record, say so plainly and stop — reconstructing values from memory or inference is worse than disclosing the gap.

## Reporting format

Report every mutation as: **record ID + fields changed + read-back result**. Never report only a row number ("updated row 42") — a row number cannot be checked against the record, and it may already point somewhere else.

## Prefer the ID-based operation

If the sheet-backed app offers its own record operation addressed by ID (an update-by-ID endpoint, a form that edits one record, an API keyed on the ID), use it instead of a positional write. It resolves the ID server-side and removes the offset risk entirely. The protocol above is for when a positional write is the only route.
