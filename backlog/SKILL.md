---
name: "backlog"
description: "Use when Omri says backlog, 'add to backlog', 'log this idea/bug/task', 'show/edit/reprioritize the backlog', or /backlog, from any chat or project."
---

# Backlog

One shared backlog for all of Omri's products and work, stored in ONE Sheets artifact titled exactly **"Backlog"**. This skill holds the rules; the sheet holds the data. Never keep backlog items only in chat or in memory.

## 1. Locate the store (every run)
1. Call list_artifacts with query "Backlog". Use the artifact titled exactly "Backlog".
2. If none exists: list_types → Sheets → create_from_type titled "Backlog", follow the type's instructions, and write the header row from section 3.
3. If Sheets / Claude Docs tools are not available in this session (e.g. Claude Code): say so in one line, write the items in the section-3 format in the reply, and tell Omri to paste or re-run from a chat that has artifacts. Do not invent another store.
4. Read the current rows before any write, so IDs and duplicates are correct.

## 2. Operations
- **Add**: parse the input (one item or a brain-dump of many). Split into atomic items. Check for duplicates/near-duplicates against existing rows; if found, propose merging instead of adding.
- **Edit**: match by ID or by title text. Change only the fields asked; update `Updated`.
- **Show**: default view = open items sorted by Priority, then Product. Show a short table, not the full sheet.
- **Reprioritize / review**: re-score open items, flag stale items (no update in 30+ days), and items with no link to a goal.
- **Close**: set Status = Done (never delete rows unless Omri explicitly asks).

## 3. Columns (fill every column for every item)
| Column | Values / rule |
|---|---|
| ID | B-001, B-002 … next free number |
| Title | ≤ 10 words, verb first ("Add drift alert to Gyro OS") |
| Description | 1–2 lines, Omri's words where possible |
| Product | Infer: Gyro OS, Reality Check, Search OS, PEVOT, Job search, Personal site, or a new product name if clearly different. "Unclear" if you can't tell |
| Type | Feature · Bug · Research · Experiment · Content · Ops/Chore · Idea |
| Goal link | Which bigger goal it serves (revenue, launch, validation, learning, hiring). "None" if none — this is a warning sign |
| Impact | H / M / L — effect on the goal |
| Effort | S (<½ day) · M (1–3 days) · L (>3 days) |
| Confidence | H / M / L — how sure we are the impact is real |
| Priority | P0 = blocks a deadline or launch · P1 = H impact + S/M effort · P2 = H impact + L effort, or M impact · P3 = L impact or idea |
| Due | Date only if Omri stated one or it ties to a known deadline; else blank |
| Dependencies | IDs or external blockers; blank if none |
| Status | Inbox · Next · Doing · Blocked · Done · Dropped |
| Source | Chat/project where it was logged |
| Created / Updated | ISO dates |

## 4. Thinking rules for categorization
- Infer, don't interrogate. Ask at most ONE question, only if Product or Impact is truly unguessable; otherwise mark the guess with "(?)" in Description.
- Be brutally honest: if an item has no goal link, low impact and L effort, say so and suggest Dropped or P3.
- New items start as Status = Inbox unless Omri says otherwise.
- Never inflate priority. Max ~3 open P0s; if a 4th appears, say which existing P0 should drop.

## 5. Reply format
- Start with a 1-line TL;DR ("Added 3 items, 1 merged, top priority is B-014").
- Then a compact table of only the touched rows: ID · Title · Product · Type · Priority · Status.
- Then at most 2 flags (duplicates, no goal link, too many P0s, stale items).
- No fluff, no recap of steps.