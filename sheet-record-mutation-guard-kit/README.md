# Sheet Record Mutation Guard Kit

**Never write the wrong row.** A short, strict protocol for updating or deleting one record in a Google Sheet (or any sheet-backed app) without touching a different record by mistake: locate by stable ID, assert the ID in the target row immediately before every positional write, snapshot before a delete, re-derive rows after any shift, and read back by ID — with a restore-first procedure if the wrong record was ever touched.

This kit is an **agent skill**: plain-Markdown instructions an AI agent (or a careful human, or a script's author) follows whenever it writes to a sheet-backed table. It follows the open Agent Skills format (`SKILL.md`) and **works with any capable AI agent — it is not tied to one vendor.** It pairs with the other kits in this repository whose apps store records in Sheets (the Practice CRM Kit, the Simple EHR Kit, the Apps Script Build Checklist Kit).

## Why this exists

Rows move. Sorting, filtering, inserts, deletes, and other writers shift row numbers between the moment a record is looked up and the moment it is written. A write aimed by a remembered row number can land on a completely different record — and the write itself succeeds, so nothing complains. In a practice system, that wrong row is another client's lead or another provider's record. The fix costs seconds per write: assert the record's ID in the row you are about to touch, in the same pass as the write, and read it back afterwards.

## What's inside

| File | What it is |
|---|---|
| `SKILL.md` | The rules: locate by ID, assert before mutating, snapshot before a delete, re-derive after shifts, verify and report by ID, restore on error. An agent should read this first. |
| `references/mutation-protocol.md` | The step-by-step protocol for updates, deletes, and batches, plus the restore-on-error procedure and the reporting format. |
| `PROMPT.md` | A copy-paste starter prompt for chat-based agents. |
| `skill.yaml` | Skill metadata for tools that index skills by file. |

## How to use it

**As a standing rule:** hand the kit to your agent once and tell it the protocol applies to every sheet write it ever makes for you — not just in one app.

**In code:** bake the assertion into any script or automation that writes positionally (a scheduled sweep, a bulk cleanup): read the target row's ID cell, compare, write, read back. Prefer the app's own ID-based record operation whenever one exists.

**Your values, not anyone else's:** the kit names no table, ID scheme, or practice — it works with whatever stable ID your own tables already use.

## Use it with any AI agent

**A. Agent with native skill support** — install or drop this whole folder where your tool keeps skills, then tell it to use the `sheet-record-mutation-guard-kit` skill for sheet writes.

**B. Coding agent with a workspace** — unzip this kit into a project folder, open it in the tool, and send the starter prompt in `PROMPT.md`.

**C. Chat-only agent** — start a new conversation, upload this kit's `.md` files, then paste the starter prompt from `PROMPT.md` before asking for any sheet update or delete.

## What it is not

- Not a database migration: if your tables have outgrown Sheets, the protocol still protects the writes you make on the way out, but it is not a scaling strategy.
- Not a substitute for backups: the pre-write capture restores one record; a workbook backup restores everything else.

## Downloading this skill as a zip

GitHub has no per-folder download button. To get just this folder as a zip: copy this folder's address — `https://github.com/mindxassociates/ai-skills-for-therapists-in-private-practice/tree/main/sheet-record-mutation-guard-kit` — paste it into [download-directory.github.io](https://download-directory.github.io/), and download the zip it creates. (Or download the whole repository from its front page: green **Code** button → **Download ZIP**, and keep just this folder.) Unzip it and hand the whole folder to your AI agent.
