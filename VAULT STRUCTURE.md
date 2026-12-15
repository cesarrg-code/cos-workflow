# Vault Structure (reference)

This is the folder layout `onboarding` creates under the vault path you give it, and the layout every skill and agent in this project expects. Plain markdown files — no Obsidian CLI, no required third-party app. If you happen to point this at an Obsidian vault, it works fine as plain files inside it; Obsidian is never required.

```
<vault_path>/
├── config.md                                  # Owner identity, team, enabled connectors, paths — written by `onboarding`
├── CLAUDE.md                                  # Vault rules: Access Policy, writing rules (merge from this project's vault/CLAUDE.md)
├── 0. Inbox/
│   ├── Task Tracker - <Month Year>.md         # Active task tracker (one file per month)
│   ├── Delegates.md                           # Asks delegated to the team, one section per person
│   └── Coordination Report - YYYY-MM-DD.md    # run-the-workflow's consolidated output
├── 0. Projects/
│   └── <Workstream Name>/
│       └── <Workstream Name> Tracker.md       # Source of truth for workstream health
├── 1. Areas/
│   ├── Management/
│   │   └── Decision Log.md                    # Decision index and by-workstream bullets
│   ├── Templates/                              # Copies of this project's templates/*.md
│   └── Private/                                # Forbidden to every skill and agent
└── 3. Archive/                                 # Inactive notes, read only
```

There is no knowledge-base/wiki layer in this project. Routing context (who owns what, who to delegate or draft a follow-up to) comes from `config.md`'s `## Team` section and `Delegates.md`, not from a separate people database.

## Files each agent uses

| Agent | Reads | Writes |
|---|---|---|
| updates-seeker | Working connectors, Task Tracker, workstream trackers | Task Tracker, Delegates.md, workstream trackers |
| task-organizer | Task Tracker, workstream trackers, Delegates.md | Task Tracker, Delegates.md, Risks rows |
| executive-prioritization | Task Tracker, config.md Team section, Decision Log, calendar (if working) | Task Tracker, Decision Log (via `log-decision`), Delegates.md |
| followup-drafter | Task Tracker, Delegates.md, workstream trackers, config.md Team section | Email drafts only (no vault writes) |

The coordinator (`.claude/skills/run-the-workflow/SKILL.md`) reads `.claude/agents/*.md`, `.claude/skills/log-decision/SKILL.md`, and `templates/Agent Coordination Report - Format Model.md`, and writes the Coordination Report to `0. Inbox/`.
