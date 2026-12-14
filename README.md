# backlog-skill

A Claude skill that keeps **one shared backlog** across every chat and project, and categorizes each item automatically.

## How it works

```
"add to backlog: …"  →  skill  →  finds the "Backlog" Sheets artifact (creates it on first use)
                              →  checks for duplicates → categorizes → writes rows
                              →  replies: TL;DR + the changed rows + up to 2 flags
```

- **Skill** (`backlog/SKILL.md`) = the rules: where data lives, columns, how to categorize.
- **Sheet** ("Backlog" artifact on claude.ai) = the data. Not stored in this repo.

## Columns it fills

ID · Title · Product · Priority · Status · Type · Impact · Effort · Confidence · Goal link · Due · Dependencies · Description · Source · Created · Updated

Priority rule: P0 = blocks a deadline/launch · P1 = high impact, small/medium effort · P2 = high impact + large effort, or medium impact · P3 = low impact or idea.

## Commands

- `add to backlog: …` (one item or a brain-dump)
- `show backlog`
- `move B-012 to Doing` / `close B-004`
- `reprioritize Gyro OS items`

## Install

1. Zip the `backlog/` folder (SKILL.md at the top of the folder).
2. Upload the zip in Claude's skills settings.

## Limits

- Needs claude.ai with artifacts + the Claude Docs connector (Sheets). In Claude Code it only prints rows; it does not store them.
- The product list in SKILL.md is specific to my products. Edit it for yours.
