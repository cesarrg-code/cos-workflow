---
name: status-report
description: Give a consolidated executive view across every active workstream — status, risks, and linked decisions — with a next step to go deeper, see related decisions, or stop tracking one. Use when the user asks for a "status report," "status update," "status update across everything," or a consolidated/executive view of what's being tracked.
---

# Status Report

Read-only and presentational. Reads `config.md` at the vault root for `vault_path`; if it's missing, tell the user to run the `onboarding` skill first — same convention as `workstream` and `log-decision`.

## Step 1: Gather active workstreams

Glob `0. Projects/**/*Tracker.md` for every active workstream. Don't include `3. Archive/` — archived workstreams are out of scope unless the user explicitly asks to see archived ones too (if they do, glob `3. Archive/**/*Tracker.md` separately and label those rows archived in the output).

If there are no active workstreams, say so plainly and suggest the `workstream` skill to start tracking one — don't show an empty table.

## Step 2: Pull the essentials from each tracker

For each tracker file, read it, don't dump it. Pull:
- **Name** — the `name` frontmatter field or the heading.
- **Status** — the emoji and label from the `**Status:**` line (🟢 On track / 🟡 At risk / 🔴 Blocked).
- **Current state** — the `## Current Status` text, trimmed to one line for the overview.
- **Risks** — count the bullets under `## Risks`; if there's more than one, name the most urgent.
- **Decisions** — count the `[[...]]` wikilinks under `## Related` that point to a Decision Artifact (filenames starting with `Decision Artifact`); note the most recent by the date in its filename.

## Step 3: Present the overview

One compact row per workstream, not the full tracker file. Plain language, no file paths, no section names. Something like:

| Workstream | Status | Current state | Risks | Decisions |
|---|---|---|---|---|
| Feature Launch | 🟢 On track | Shipped the beta to 10% of users, metrics look good | None | 1 (pricing) |
| Hiring Plan | 🔴 Blocked | Waiting on headcount approval from finance | 1 — approval slipping past Q1 | 2 |

Keep each cell to a phrase. This is a scan, not a report to read line by line.

## Step 4: Offer a next step

After the overview, ask what they want to do next, with concrete options:

> "Want me to go deeper on any of these, show you the decisions behind one, or is one of these done and ready to stop tracking?"

- **Go deeper on one:** show that workstream's full `## Current Status` text, every risk, and its linked decisions by name — not just the count. Still no file paths or section names.
- **See decisions for one:** list the linked decision artifacts by their one-line `decision` frontmatter value, read from the workstream's `## Related` links. If the user wants the full history rather than just what's currently linked, check `1. Areas/Management/Decision Log.md`'s by-workstream section instead.
- **Stop tracking one:** this is an archive action — hand off to the `workstream` skill rather than doing it here. Read `.claude/skills/workstream/SKILL.md` and follow its Archive steps directly, the same way `run-the-workflow` hands decisions to `log-decision` instead of reimplementing registration.

## Notes

- This skill never writes anything on its own — the overview and the "go deeper" / "see decisions" follow-ups are read-only. The only state-changing path is the explicit handoff to `workstream`'s Archive flow in Step 4.
- Follows the same `config.md`-missing convention as every other skill: point to `onboarding`, never fail silently.
