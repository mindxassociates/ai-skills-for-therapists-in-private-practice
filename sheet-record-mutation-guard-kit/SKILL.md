---
name: sheet-record-mutation-guard-kit
description: A safety protocol for updating or deleting one record in a sheet-backed table (Google Sheets or a sheet-backed app) without touching the wrong row. Use whenever an agent or a script will update, delete, or edit a cell of a specific record by row position — assert the record's stable ID in the target row immediately before every positional write, snapshot the full row before a delete, re-derive row numbers after any insert/delete shifts rows, read the record and one neighbour back by ID, and restore field-by-field from the pre-write capture if the wrong record was touched. Prefer the app's own ID-based record operation whenever one exists.
---

# Sheet Record Mutation Guard Kit — Never Write the Wrong Row

Sheet-backed apps store records as rows, and rows move. Sorting, filtering, inserts, deletes, and other writers all shift row numbers between the moment you look a record up and the moment you write to it. A write aimed by a remembered row number can therefore land on a completely different record — silently, because the write itself succeeds. In a practice system that wrong row is another client's lead, another provider's record, another invoice.

This kit is the protocol that prevents it. It is short on purpose: the whole discipline is **locate by ID, assert by ID immediately before writing, verify by ID afterwards**.

## The rules

### 1. Locate the record by its stable ID

- Find the target row by scanning the ID column for the record's stable ID — never by counting rows from a header, a filtered view, or an earlier listing.
- Treat every remembered row number as stale. Read the header row in the same pass and map each field you will write to its column **by header name**, not by a remembered column letter.
- Stop and ask when the ID matches zero rows or more than one row. A name match alone never identifies a record: names repeat, and name order varies (first-last vs last-first).

### 2. Assert the ID in the target row before you mutate

- Immediately before a positional update, delete, or cell edit, read back the ID cell of the exact row you are about to write and compare it **character for character** with the intended ID.
- Write only when that assertion passes **in the same working pass** as the mutation. An assertion from an earlier read, a search result, or a summary does not count.
- Repeat the assertion for **every record in a batch**. One verified row never vouches for the next row — a single offset error otherwise repeats across the whole batch.
- Prefer an API or app operation that addresses the record **by ID** over a positional write whenever one exists. The app's own ID-based operation resolves the ID server-side and removes the offset risk entirely.

### 3. Snapshot before a delete

- Capture the **full target row** — its ID and every field — before deleting it, and keep that capture until the result is verified.
- Assert the ID in the target row first, exactly as for an update. A delete aimed one row off destroys a record nobody asked to remove.
- After the delete, check the rows directly above and below: they should be the neighbours you saw before, with only the target gone.

### 4. Re-derive rows after structural shifts

- Any insert or delete shifts every row below it. After any structural change in a batch, **re-derive every remaining row number** by scanning for each record's ID again — never by adding or subtracting from remembered numbers.
- In a mixed batch, do **updates first and deletes last**, re-deriving row numbers between the two groups, so a delete never shifts a row that still needs updating.

### 5. Verify and report

- Read the mutated record back **by its ID** after writing and confirm every intended field changed and no other field moved.
- Read **one neighbouring record** back as well when the write was positional. An offset error shows up there first.
- Assert on the write response itself (for example the updated cell count) before the read-back. A call that reports success while updating zero cells changed nothing.
- Report the **record ID and the fields changed**, never just a row number, so the result can be checked against the record itself.

### 6. If the wrong record was touched — restore first

- Restore the wrongly touched record **field by field from your pre-write capture** before redoing the intended change.
- Then verify **both** records by ID: the restored record matches its capture, and the intended record now carries the intended change.
- Report what happened plainly: which record was touched, what was restored, and the verification result. A caught-and-restored error that is disclosed is recoverable; a hidden one is not.

## When this applies

Every positional write to a sheet-backed table: a CRM lead update, a roster edit, a credentialing-status change, a fee-schedule correction, a bulk cleanup — by an agent, a script, or an automation such as a scheduled sweep. The higher the write volume, the more the protocol matters, because batch writes repeat a single offset error across every record in the batch.

## Reference files

- `references/mutation-protocol.md` — the step-by-step protocol: locate, assert, snapshot, write, re-derive, read back, restore on error, with a worked batch example.
