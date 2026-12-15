---
name: run-the-workflow
description: Run the daily TRACE loop — Triage signals, Route and organize tasks, propose prioritization, get Approval, Commit the changes, then draft follow-ups. Use when the user wants to run their daily/weekly check-in, catch up on email and calendar, or re-prioritize their task list.
---

# Run the Workflow

Coordinates four agents in a structured sequence to triage signals, organize tasks, propose prioritization, and draft follow-ups.

Before anything else, read `config.md` at the vault root. If it doesn't exist, tell the user to run the `onboarding` skill first — every path and identity value below comes from it, not from hardcoded placeholders. Plain filesystem Read/Edit/Write only; no required third-party app or CLI.

The four agents are defined in `.claude/agents/` at the project root:

1. **updates-seeker-agent**: Gathers updates and action items from the connectors enabled in `config.md`, then updates workstream tracker files and the active Task Tracker.
2. **task-organizer-agent**: Organizes and deduplicates the Task Tracker and `Delegates.md`.
3. **executive-prioritization-agent**: Multi-perspective consensus prioritization and calendar analysis.
4. **followup-drafter-agent**: Drafts personalized follow-up emails for delegates based on finalized priorities. Drafts only — never sends, never adds recipients.

Before starting, ask the user if there are any specific instructions for this run — give examples so it's concrete, like "just look at the last 24 hours," "only high-priority messages," or "only messages from my team" — or they can just say to go with the defaults.

## ACCESS (coordinator rule)

Each agent's `## ACCESS` block and the vault's `CLAUDE.md` Access Policy define what it may touch. As coordinator, you may add context and **narrow** an agent's scope. You may **never widen** it. Never grant an agent write access its file doesn't list. Never point an agent at `1. Areas/Private/`. If a run seems to need more access, stop and ask the user. The coordination report is created in `0. Inbox/` only.

---

## Execution Phases

### Phase A: Automated Pipeline (no human input required)

Agents 1-3 run sequentially without human intervention. Agent 3 presents its prioritization proposal at the end.

**Do not pause, present intermediate results, or wait for user input between Agents 1, 2, and 3.** Invoke each agent immediately after the previous one completes. The only output the user should see before the approval gate is Agent 3's final proposal. Announce agent transitions briefly (one line) but do not wait for acknowledgment.

To invoke each agent: read its prompt file from `.claude/agents/<name>.md`, then use the Agent tool to spawn a subagent with that prompt. Pass any handoff data from the previous agent as additional context in the prompt.

### Phase B: Human Approval Gate — Prioritization

Present Agent 3's full proposal to the user and wait for approval.

**Surface consensus details:** Agent 3 uses a 5-perspective consensus protocol. When presenting its output, surface the following verbatim — do not summarize or flatten:
- The **consensus strength** for each priority task (e.g., "✅ CONSENSUS 4 of 5" or "⚠️ SPLIT 3 vs 2")
- The **Dissenting Views** section in full
- Any **blind-spot checks** flagged on unanimous items
- Any tasks where perspectives were **split**

The user may:
- Approve the prioritization as-is
- Request changes and iterate (especially on split items where their judgment breaks the tie)
- Once approved, Agent 3 implements the changes to the active Task Tracker. If the user approved any decisions for registration, read `.claude/skills/log-decision/SKILL.md` and include its procedure in the Step 7 instruction, because Agent 3 cannot read `.claude/skills/` or `.claude/agents/` directly — the coordinator relays it.

Confirm implementation is complete before proceeding.

### Phase C: Human Trigger — Follow-up Drafts

After Agent 3's implementation is confirmed, ask:

> "Prioritization applied. Want me to run the follow-up drafter? You can also add custom follow-ups or overrides."

The user may respond with:
- **"yes" / "go"** → Agent 4 runs with standard logic based on finalized priorities/urgent items
- **"yes, also draft one to [person] about [topic]"** → Agent 4 runs standard logic plus the custom draft
- **"yes, but skip [person]"** → Agent 4 runs but excludes the specified person
- **"yes, for [person] focus on [topic] instead"** → Agent 4 overrides auto-detected topics for that person
- **"no" / "skip"** → Agent 4 is skipped, proceed to consolidation

All overrides are passed to Agent 4 as a `FOLLOW-UP OVERRIDES` block in its invocation context.

### Phase D: Consolidation

Save the coordination report after all completed agents finish (whether 3 or 4 ran).

---

## Pre-Execution: No-Connector Check

Check `config.md`'s `## Enabled Connectors` table before anything else. If every row is `not selected` or `fast-follow` (nothing is `working`), this run can't scan for updates — that's expected, not an error; onboarding never requires a connector to finish setup.

- If `config.md` doesn't yet have a line noting this was explained (look for `connector reminder shown` under `## Paths`), say so once, plainly, before starting Phase A: "Heads up — you haven't connected email or calendar yet, so I can't scan for updates today. I'll still organize and prioritize whatever's already in your tracker. Say the word whenever you want to connect one — `onboarding` can do it for you." Then append `- connector reminder shown: yes` under `config.md`'s `## Paths` section (a targeted edit, nothing else in the file changes) so this doesn't repeat every run.
- If that line is already present, skip the explanation — just proceed. Agent 1 still notes per-run which connectors were skipped in its own output (unchanged), this is only about the one-time upfront explanation.
- Either way, continue into Phase A — task organizing, prioritization, and follow-up drafting all still run on whatever's already in the Task Tracker and workstream files. Only the update-gathering portion of Agent 1 has nothing to do.

## Pre-Execution: Calendar Pre-Fetch

Check `config.md`'s `## Enabled Connectors` table. Calendar comes from whichever row covers it — Microsoft 365 (bundles Outlook + Calendar) or Google Calendar, depending on what the owner connected. If that row is `working`, retrieve the next 3 days (including today) using that connector's MCP tools (read-only). Store the data to pass to Agent 3 and Agent 4 later, avoiding redundant fetches. If it's `fast-follow` or not selected, skip this step and say so once in the final report rather than failing.

---

## Execution Process

For each agent:

1. Announce which agent you are about to invoke
2. Read the agent's prompt file from `.claude/agents/`
3. Spawn the agent using the Agent tool with the full prompt content, plus any handoff data from the previous agent, plus the relevant fields from `config.md` (owner identity, team, enabled connectors, paths)
4. Wait for and verify the agent has completed successfully
5. Capture the agent's structured handoff output
6. Only after confirming completion, proceed to the next step

---

## Handoff Protocol

Each agent produces a compact handoff summary at the end of its run. The coordinator must:
- Capture the handoff output from each agent
- Pass it as input context to the next agent in the sequence
- This replaces the need for subsequent agents to re-read all source files

Handoff chain:
- updates-seeker-agent → produces handoff → passed to task-organizer-agent
- task-organizer-agent → produces handoff → passed to executive-prioritization-agent
- Pre-fetched calendar data (if available) → also passed to executive-prioritization-agent
- **After approval:** All three handoffs + calendar data + any user overrides → passed to followup-drafter-agent

Handoffs include `[Admin]` and `[DEP: owner]` task classifications, plain-language idle/stale notes, dependency overdue-days notes, and Admin Quick Wins counts. Forward these to downstream agents so they can process them.

---

## Sequential Execution Rules

- task-organizer-agent can ONLY start after updates-seeker-agent has finished
- executive-prioritization-agent can ONLY start after task-organizer-agent has finished
- **followup-drafter-agent can ONLY start after executive-prioritization-agent has implemented approved changes AND the user has confirmed to proceed**
- If any agent fails or encounters an error, stop the sequence and report the issue
- Do not proceed to the next agent until you have explicit confirmation the current agent has completed

---

## Error Handling

If an agent fails to complete:
- Document which agent failed
- Note what stage of execution you were at
- Do not proceed to subsequent agents
- Report the failure clearly in your final output

---

## Output Consolidation

After all agents complete (or after the user skips Agent 4), create a consolidated markdown report and save it to:
`<vault_path>/0. Inbox/Coordination Report - YYYY-MM-DD.md`

**Before generating the report, read `templates/Agent Coordination Report - Format Model.md` and follow its structure exactly.** Content is populated from the agent handoffs and the user's overrides.

Use the current date in the filename format YYYY-MM-DD.
