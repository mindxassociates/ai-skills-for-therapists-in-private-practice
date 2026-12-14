# Starter prompt — copy, paste, send to your AI agent

Use this with any AI agent (skill-based, coding-workspace, or chat-only). If your agent doesn't load skill folders automatically, upload or include all of this kit's files first (`SKILL.md` and `references/mutation-protocol.md`), then paste the prompt below.

---

Apply the Sheet Record Mutation Guard Kit to every sheet write in this task.

Work in this order, and don't skip steps:

1. Read `SKILL.md` and `references/mutation-protocol.md` in full before writing anything.
2. For every record I ask you to update, delete, or edit:
   - Identify it by its **stable ID**, never by name alone and never by a remembered row number. If the ID matches zero rows or more than one row, stop and ask me.
   - Map each field to its column by **header name** from a fresh header read.
   - Capture the current values of the fields you will change (for a delete: the full row).
   - **Immediately before writing**, read the ID cell of the exact row you are about to write and compare it character for character with the intended ID. Write only if it matches, in the same pass.
   - After writing, read the record back **by ID**, confirm only the intended fields changed, and read one neighbouring record back as an offset check.
3. In a batch: assert every record individually, do updates before deletes, and re-derive row numbers by ID scan after any insert or delete — never by arithmetic on remembered rows.
4. If a read-back ever shows the wrong record was touched: restore it field by field from the pre-write capture **before** redoing the intended change, verify both records by ID, and tell me plainly what happened.
5. Prefer the app's own ID-based record operation over a positional write whenever one exists.
6. Report each mutation as **record ID + fields changed + read-back result** — never as just a row number.

Start by confirming you've read the kit and naming the first record's ID and the fields you will change.

---
