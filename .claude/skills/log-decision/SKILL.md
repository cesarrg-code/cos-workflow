---
name: log-decision
description: Register a made decision as a Decision Artifact — the single source of truth for how decisions are captured, structured, stored, and indexed. Use when the user says something was decided, approved, or chosen, or when run-the-workflow hands off approved decisions for registration.
---

# Log Decision

Registers decisions into the owner's Decision Log. Invoked directly by the user, or called by `run-the-workflow`'s executive-prioritization step after its Decision Registration Gate is approved. Reads `config.md` at the vault root for `vault_path`; if missing, point the user to `onboarding` first.

Plain filesystem Read/Edit/Write only — no required third-party app or CLI.

## Scope

- **Reads:** `1. Areas/Management/Decision Log.md`, existing Decision Artifact files anywhere outside `1. Areas/Private/` (duplicate checks), workstream tracker files, and the active Task Tracker's `## 🗓️ Monthly Goals` section (to match a decision to a goal).
- **Creates:** new decision artifacts in `0. Inbox/` only. The user files them into workstream folders themselves.
- **Writes (targeted edits only):** Decision Log index rows and by-workstream bullets; the `## Related` section of the matching workstream tracker; the matching Monthly Goal bullet in the active Task Tracker; on an existing artifact, only its `status` frontmatter and appended dated notes.
- **Never:** `1. Areas/Private/`; creating files anywhere except `0. Inbox/`; moving or renaming files.

## Decision types

- **Decision Artifact** — inline pipeline capture, 25-30 lines, produced by this skill from daily signals or a direct call.
- **Decision Brief** — deliberate multi-perspective analysis, 100+ lines, produced by the `stochastic-consensus` skill. Do not create Briefs here — only index one in the Decision Log if asked.

## What qualifies as a decision

Register only a **made** decision with durable value: a direction chosen among alternatives, an escalation resolved, a budget/headcount/capacity allocation, a scope change, or a reversal of a prior decision.

Do not register: decisions still pending, status updates, logistics changes, FYI items, or trivial choices with no reversibility risk.

**Strategic value heuristic:** HIGH if it has alternatives considered, affects multiple workstreams, involves a senior stakeholder, or has a clear revisit-if condition. LOW if informational or an irreversible one-way door already walked through.

## Step 1: Resolve placement

Every artifact is created in `0. Inbox/`. The Decision Log is always updated wherever the artifact ends up — its index row and by-workstream bullet use a wikilink by filename, so the link keeps resolving after the user moves the file.

Identify the decision's workstream (glob `0. Projects/**/*Tracker.md` for a keyword match) — it drives the Decision Log section, the workstream backlink (Step 3.5), and a `workstream:` frontmatter value telling the user where to file it.

For HC/org/personnel decisions, still create the artifact in the Inbox, free of personnel detail, with a line `> ⚠️ HC/org decision — file manually`, and skip the workstream backlink.

**Filename:** `Decision Artifact - [Short Topic] - YYYY-MM-DD.md` (date the decision was made, not today, if they differ).

**Duplicate check:** search `0. Inbox/` and `0. Projects/` for an existing artifact on the same topic. If one exists, append an update instead of creating a near-duplicate. If it covers a different topic that happens to share a name, disambiguate the filename.

## Step 2: Create the artifact

One artifact per decision, never bundled. Use `templates/Decision Artifact.md` as the exact template (25-30 lines). The `decision` frontmatter field must match the Decision Log index one-liner exactly. Always populate `## Revisit If` with concrete, checkable conditions — `run-the-workflow`'s Decision Revisit Monitoring step reads this every run, and empty or vague conditions make it useless.

If the decision advances one of the active Monthly Goals in the Task Tracker, set the `goal` frontmatter field to that goal's short text (match it against `## 🗓️ Monthly Goals` in the active Task Tracker). Leave it blank if no Monthly Goal applies — don't force a match.

## Step 3: Update the Decision Log

Path: `1. Areas/Management/Decision Log.md`. Two targeted edits, never a rewrite:

1. **Index table** — add one row: `| YYYY-MM-DD | [Workstream] | [one-line decision] | Artifact | [Goal advanced, or —] | [[Decision Artifact - Short Topic - YYYY-MM-DD]] |`. `Type` is `Artifact` here (`Brief` is reserved for `stochastic-consensus` output). Use the artifact's `goal` field for the Goal column, or `—` if it's blank.
2. **By Workstream section** — add a bullet under the matching `### [Workstream]` heading, creating the heading in alphabetical order if it doesn't exist.

## Step 3.5: Link the artifact to its workstream and goal

1. In the artifact's `## Related` section, link `[[<Workstream Tracker filename>]]`.
2. In the workstream tracker's `## Related` section, add `[[<Decision Artifact filename>]]` — append a bullet, or create the section if it doesn't exist. Never drop an existing link.
3. If the artifact's `goal` field is set, find that goal's bullet under `## 🗓️ Monthly Goals` in the active Task Tracker and append a backlink at the end of the line: ` — advances [[<Decision Artifact filename>]]`. If the goal already has one or more decision backlinks, add to the list rather than replacing it.

Skip 1-2 if the decision maps to no workstream or is an HC/org decision. Skip 3 if the `goal` field is blank.

## Step 4: Confirm

Report: artifact path(s) created; Decision Log index row + workstream bullet added; the bidirectional `## Related` link (or noted as skipped); the Monthly Goal backlink (or noted as skipped, no goal named); any decisions not registered and why.

## Notes

- Deciding *what* is decision-worthy from raw signals happens in `run-the-workflow`'s updates-seeker step, surfaced for approval at the executive-prioritization step's Decision Registration Gate. This skill handles registration after approval — but applies the "What qualifies" filter itself when the user calls it directly.
- Decision Revisit Monitoring (checking whether an active decision's `Revisit If` conditions have triggered) is a read-only step owned by `run-the-workflow`. This skill only writes; it does not evaluate triggers.
