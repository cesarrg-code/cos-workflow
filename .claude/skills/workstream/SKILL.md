---
name: workstream
description: Create, update, or archive a workstream (a project or ongoing area of responsibility) using the unified Workstream Tracker template. Use when the user wants to start tracking something new, says a workstream's status changed, or wants to retire/archive one that's done or no longer active.
---

# Workstream

One template, one skill, for anything the user is responsible for tracking — a project with an end date or an ongoing area, no separate shapes. Reads `config.md` at the vault root for `vault_path`; if it's missing, tell the user to run the `onboarding` skill first.

## Create

1. Ask for: name, owner (default to the config owner), a one-line current status, and any known risks. Don't ask for more than that — the template is deliberately minimal.
2. Check `0. Projects/` for an existing folder with the same or a very similar name. If one exists, this is an update, not a create — go to **Update** instead.
3. Create `0. Projects/<Workstream Name>/<Workstream Name> Tracker.md` from `templates/Workstream Tracker.md`, filled with what the user gave you.
4. Confirm the file path back to the user.

## Update

1. Find the workstream's tracker file (glob `0. Projects/**/*Tracker.md` for a name match, or ask the user if it's ambiguous).
2. Ask what changed — status, the status description, or risks. Targeted edit only: update `## Current Status`, `## Risks`, `status` frontmatter, and `last_updated`. Never rewrite the rest of the file.
3. Follow the Writing Rules in `vault/CLAUDE.md` if this project's CLAUDE.md is merged into the vault: state what changed, what it means, what's next — not the investigation that got you there.
4. Confirm the updated fields back to the user.

## Archive

1. Find the workstream's tracker file.
2. Confirm with the user before moving anything — ask why it's archiving (done, cancelled, superseded) and set `status:` frontmatter to that value.
3. Move the whole workstream folder from `0. Projects/<Workstream Name>/` to `3. Archive/<Workstream Name>/`. Use a file-move, not a copy-then-delete that could silently drop a file.
4. If other trackers or decision artifacts link to this workstream (`## Related` sections, or `workstream:` frontmatter on decision artifacts), leave those links as-is — wikilinks by name keep resolving after the move. Do not chase down and rewrite every backlink.
5. Confirm the new path back to the user.

## Notes

- This skill manages workstreams only. To add, remove, or update someone on the team/delegates list, use `onboarding` — see its "Add or remove a team member" section.
- This skill never touches `1. Areas/Private/` or anything outside `0. Projects/` and `3. Archive/`.
- `run-the-workflow`'s executive-prioritization step reads active workstream trackers for context — creating or archiving one here is the only way that step's picture of "what's active" changes, so don't skip the move step in Archive thinking a status-only edit is enough.
