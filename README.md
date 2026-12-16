# CoS-workflow

A personal Chief-of-Staff workflow for Claude Code: plain markdown storage, no required third-party app, no graphical setup, no separate install step. Run a daily triage-and-prioritization loop (the **TRACE loop**: Triage → Route → Approve → Commit → Evaluate), track workstreams, log decisions, and get multi-perspective consensus on hard calls.

## Install

CoS-app is a ready-to-run project folder, not a Claude Code plugin — there's no registration step and no marketplace entry.

1. **Download** this repo as a zip: click **Code → Download ZIP** on GitHub (no git or GitHub account needed), or `git clone` it if you prefer. Unzip it anywhere on your machine and keep the folder around — this is where your setup conversation and its files will live.
2. **Open the unzipped folder in Claude Code** — `cd` into it and run `claude` in a terminal, or open it as the project folder in the desktop app.
3. **Say one thing**:

   > "set up CoS-app"

   Do this in the same Claude Code session you have open in that folder — a different session won't have the folder open and can't run the conversation for you.

That triggers the `onboarding` skill — a short conversation, not a form. It asks where to keep your files, who you are, your first 2-3 workstreams, and who you delegate to, then offers to connect your email, calendar, or chat — entirely optional, and if you want one, it connects it for you (you just approve the sign-in screen). Skip it and everything else still works; only the daily scan needs a connector. It writes `config.md` and the starting files. No placeholders to hand-edit. When it's done, it tells you exactly what to say next to start using it.

**Moving the folder later:** everything CoS-app needs — its skills, agents, and templates — lives inside this folder. Move it anywhere; just reopen Claude Code there afterward.

**Uninstalling:** delete the folder (and wherever you told `onboarding` to keep your files, if that was somewhere else). There's no plugin registration or marketplace entry left behind anywhere else on your machine.

## Skills (v0)

| Skill | What it does |
|---|---|
| `onboarding` | First-run setup, fully conversational. Also handles adding/removing a team member later — there's no separate people-management skill |
| `run-the-workflow` | The core TRACE loop: triages signals, organizes tasks, proposes prioritization with 5-perspective consensus, drafts follow-ups |
| `log-decision` | Registers a made decision as a lightweight Decision Artifact |
| `workstream` | Create, update, or archive a workstream (project or ongoing area) |
| `stochastic-consensus` | Deliberate multi-agent consensus on a hard question — produces a Decision Brief, not a quick artifact |
| `status-report` | Consolidated executive view across every active workstream — status, risks, linked decisions — with a next step to go deeper, see decisions, or stop tracking one |

Agents (`.claude/agents/*.md`) are spawned by `run-the-workflow`, not called directly: `updates-seeker-agent`, `task-organizer-agent`, `executive-prioritization-agent`, `followup-drafter-agent`.

## Connectors

See [CONNECTORS.md](CONNECTORS.md). Microsoft 365 (Outlook email + Calendar) works end-to-end in v0. Gmail, Google Calendar, and Slack are selectable at onboarding but are fast-follow — the framework supports the whole menu generically; those just aren't wired to a live MCP server yet. iCloud Mail and iOS Calendar aren't supported — no MCP server exists for either — and onboarding says so upfront rather than offering them.

## Storage

Plain `.md` files in whatever folder you point `onboarding` at — see [VAULT STRUCTURE.md](VAULT%20STRUCTURE.md). If that folder happens to be an Obsidian vault, it works fine as plain files inside it. Obsidian is never required and its CLI is never called.

## Viewing your files (optional)

Everything CoS-app writes is plain `.md` files — open, read, and edit them in any text editor, and the workflow runs exactly the same either way. But if you want a more pleasant way to browse and navigate them (linked notes, backlinks, a visual file tree, search across everything), download [Obsidian](https://obsidian.md) (free) and point it at the same folder you gave `onboarding`. Obsidian is just an optional choice for a better experience.

## Templates

`templates/` has the standalone files `onboarding` and the other skills fill in: Workstream Tracker, Task Tracker, Decision Artifact, Delegates, and the Coordination Report format model.

---

Built by César Rodríguez — [cesarrg.com](https://cesarrg.com). If you are consuming this directly from Github consider subscribing to [my newsletter](https://www.cesarrg.com/#/portal/signup). Questions or comments? Reach me at support@cesarrg.com.
