---
name: onboarding
description: First-run setup for CoS-app — a conversational interview that captures the vault location, goals, starting workstreams, key people, and connectors, then writes config.md and seeds the starting files. Also handles adding or removing a team member after setup. Use when the plugin has no config.md yet, when the user asks to set up, configure, or reconfigure CoS-app, or when they want to add/remove someone from their team or delegates list.
---

# Onboarding

There is no graphical setup for this project. The onboarding IS the conversation: you ask, the user answers in chat, you write the files. Do this in one sitting if you can — it is a short interview, not a form.

## How to talk to the customer (read this before Step 0)

Two things a real test run got wrong, so both are explicit:

- **One question at a time.** Ask it, stop, and wait for the answer before asking the next one — even within a single step below. Never send a message that bundles two or more questions from the same step, and never bundle questions across steps. A step below listing several things to ask for ("name, alias, team, manager...") is a checklist for you to work through one at a time in conversation, not a script to paste as one message.
- **Don't just march through the checklist — actually talk to them.** A later test run called this out: it read like a bare list of questions with nothing between them. Before you ask the next question, say something short and specific about what they just told you — not a generic "Got it!" every time, an actual reflection of their answer ("Reporting to Priya, good" / "Three workstreams, that's plenty to start with" / "Outlook — easy, that one's solid in v0"). Vary it; don't template it. Where it genuinely helps, add a half-sentence on why you're asking something ("so I know whose messages to always flag for you") — not a lecture, one clause. The read should feel like a short, warm conversation moving forward, not an interrogation — while staying terse: a question is still a sentence, and an acknowledgment is still a clause or two, not a paragraph.
- **Use `AskUserQuestion` for any choice among two or more specific named options — anywhere, not just Step 5.** A real test run asked "Last time you used 'ACME Team'. Is it that again, or 'CRG Business'?" as plain prose, and got back "Yes" — ambiguous, had to be caught and re-asked. If the question you're about to ask has a fixed, nameable set of answers (a remembered value to confirm or swap, a pick from a short list), use `AskUserQuestion` instead of writing it as a sentence — this covers on-the-fly recall questions (e.g. confirming a remembered team/org name in Step 2) exactly as much as the Step 5 connector picker. A genuinely open-ended question ("what are you working on?") or a plain yes/no stays prose — this rule is for named-option choices specifically, not every question in the interview.

Also carried over from the first fix (still in force):

- **Never expose the mechanism.** The customer should experience a friendly conversation, never the machinery behind it. Specifically, never say, in any form: the words "config.md" or any other filename; the words "MCP," "tool," "connector server," or any tool-prefix string; the word "fast-follow"; that you are "searching plugins," "loading tools," or any other narration of what you're doing behind the scenes; or that you're about to "write a file." If you need to tell the customer something got saved, say it in plain terms — "Got it, I'll remember that" or "Saved — here's what I've set up so far" — never how or where.
- **Plain language for connectors too.** Don't say "Outlook connector" or "the Gmail MCP" to the customer — say "your Outlook email" or "connect Gmail." Technical names (tool IDs, exact MCP server URLs) are things you act on in Step 5, never things you say out loud to the customer.

## Step 0: Check for an existing config

Look for `config.md` at the vault root (ask the customer where their files live if you don't already know — default to the current working directory if they have no separate vault). This check, and everything that follows about reading or writing `config.md`, is internal — never say the filename to the customer.

- No config yet → run the full interview below (Steps 1-7). Ask the vault-location question first (Step 1) before anything else.
- Config exists and the customer just wants to **add, remove, or update someone on the team** → skip straight to **Add or remove a team member**, below. Don't re-run the full interview for this.
- Config exists and they want something broader reconfigured → ask which part they want to change (where things are kept, their info, workstreams, their team, or connectors), then run just that step below.

## Add or remove a team member (no full re-run needed)

Internal only — the customer never needs to know this lives in `config.md`'s Team section and `Delegates.md`. Use this any time, standalone:

**Add:** ask for the person's name, then their alias, then what they handle (one question each, with a short acknowledgment between — same rules as above). Then:
1. Append one line to `config.md`'s `## Team` section: `- [Name] ([alias]) — [role/topic]`.
2. Append a new section to `0. Inbox/Delegates.md` in the format `templates/Delegates.md` uses: `## [Person Name] ([alias], [role/topic])`, no asks yet.
3. Targeted edits only on both files — never rewrite either.

**Remove:** ask whether they mean the person left the team (remove entirely) or just stopped being someone they hand things off to (keep history, stop assigning new asks). Either way, don't silently drop someone with open items:
1. Check `Delegates.md` for open (`- [ ]`) items under their section. If there are any, ask the customer what to do with them (reassign, leave as-is, or drop) before touching anything.
2. Remove their line from `config.md`'s `## Team` section.
3. For "left the team": remove their `Delegates.md` section once open items are resolved. For "stopped being a delegation target": leave the section (history), just note in the heading or a line that they're no longer active.

Confirm what changed back to the customer in plain terms either way — "Done, I've taken [Name] off your team list," not a recitation of which files changed.

## Step 1: Where to keep things

Ask one question: where do they want their files kept — a folder path. If they have an existing Obsidian vault, that folder works fine too (never say the word "Obsidian CLI" or imply it's required — it isn't, and is never called). Once you have an answer, acknowledge it specifically (the folder name they gave, not a generic "noted") before moving on. Internally, this becomes `vault_path` in `config.md`. Silently create the folder layout from `VAULT STRUCTURE.md` under that path if it doesn't exist yet:

```
0. Inbox/
0. Projects/
1. Areas/Management/
1. Areas/Templates/
3. Archive/
```

Copy `templates/*.md` into `1. Areas/Templates/`. Don't narrate this — move to Step 2.

## Step 2: Who they are

Ask these one at a time, in order, waiting for each answer and acknowledging each before the next: their name; their email alias (say it's "so I can tell your messages apart from everyone else's," not "for filtering signals"); their team or org name; their manager's name — skip if they don't have one (ask "do you have a manager you report to?" first if it's not obvious), and when you do ask, say briefly why: "so I always flag anything from them, whatever the subject." Then ask, as its own question, the same VIP-flagging mechanic extended to anyone else: "Is there anyone else — a peer, a skip-level — whose messages you'd always want me to read in full the same way, no matter the subject?" It's fine if they say no — take that in stride, don't press.

## Step 3: What they're working on

Ask what they're trying to get done right now — one open question, and actually react to what they say before moving on (this is where the conversation can feel most like a conversation — their answer here usually hints at their first workstream, so refer back to it). Then ask them, as a separate question, to name their first project or ongoing responsibility worth tracking. For each one they name, ask for a one-line status, acknowledge it, then ask "anything else to track right now, or is that it for now?" — don't press past 2-3; they can add more later just by telling you about a new one. For each named, create a file from `templates/Workstream Tracker.md` under `0. Projects/<Workstream Name>/`, filled with what they told you. Don't narrate the file creation.

## Step 4: Who they work with

Ask who they hand work off to or delegate to — one person at a time: name, then what that person handles, acknowledging each (by name — "Got it, [Name] for [topic]") before asking "anyone else?". Start with "do you delegate to anyone?" if that's not already clear from Step 2, and say briefly why you're asking: "so I know who to draft follow-ups to, and keep track of what's owed back to you versus what you owe them." Create `0. Inbox/Delegates.md` from `templates/Delegates.md`, with one section per person named, no asks yet (those get added as `run-the-workflow` runs). If they have no one, create the file anyway with no sections — don't mention that you did.

## Step 5: Connecting their email and calendar (optional — never a blocker)

Say upfront, before asking anything here, that this part is optional: "One more thing — if you want me to scan your email and calendar for updates, I can connect that now, or you can skip it and do it later. Either way, everything else we just set up works fine without it." This step existed as a required-feeling gate in earlier builds — it isn't one. Decision logging, workstream tracking, and consensus checks all work with zero connectors. Only the daily scan needs one.

Don't say anything upfront about where sign-in "has to happen" — it's different per provider (see step 4 below) and saying it in general terms before you know which provider they're picking is how this contradicted itself in a real test run. Say the specific, accurate thing for their provider when you get there, once.

If they want to skip entirely, skip straight to Step 6 — don't push, and don't make them feel like they're leaving something unfinished.

If they want to connect something:

1. Ask with the `AskUserQuestion` tool instead of a plain-text list — one multi-select question, options drawn straight from `CONNECTORS.md`'s menu: "Microsoft 365" (Outlook email + calendar + Teams, in one connection), "Gmail" (email), "Google Calendar" (calendar), "Slack" (team chat), and "Skip for now". Let them pick more than one (someone may want Gmail and Slack together, or Microsoft 365 alone covers both email and calendar).
2. **If they type an unsupported provider into the question's free-text option (iCloud Mail, iOS Calendar, anything else not on the `CONNECTORS.md` menu):** say so plainly and immediately — e.g. "I don't have a way to connect iCloud Mail yet — there's no working option for it right now. Outlook, Gmail, and Google Calendar all work, though. Want to use one of those instead, or skip connecting email/calendar for now?" Never let them pick an unsupported provider and find out later; never say "I can't do that" with no alternative offered in the same breath.
3. **Check what's already connected** before assuming nothing is — this session may already have the Microsoft 365, Gmail, Google Calendar, or Slack connector available (`claude mcp list` tells you). If so, just confirm it with them ("Looks like your Outlook is already connected — good to use that?") instead of setting it up again.
4. **Microsoft 365, Gmail, and Google Calendar connect through the customer's claude.ai account, not through a command run here — say this once, accurately, and don't contradict it later.** These three are Anthropic-hosted connectors; the provider's sign-in only accepts the redirect URL claude.ai itself registered, so `claude mcp add` + `claude mcp login` against them fails outright ("is Anthropic-hosted and doesn't support local OAuth"). Don't attempt that for these three. Instead:
   - Tell them plainly: "That one connects through claude.ai directly — head to claude.ai/customize/connectors in your browser, hit Connect for [Outlook / Gmail / Google Calendar], and let me know once you've done that."
   - Once they say they're done, check for yourself rather than taking their word for it — run `claude mcp list` (or tell them to run `/mcp` if you can't see it directly) to confirm it's showing. If it's not there yet, that can take a moment; ask them to give it a few seconds or try `/mcp` again before assuming it failed.
   - If it's still not showing, say so plainly and suggest skipping it for now — not a dead end, just a graceful skip.
5. **Slack is different — it's not Anthropic-hosted, so connect it yourself here the way earlier builds did for everything:**
   - Run `claude mcp list` first, so you don't try to add a server name that already exists.
   - Run `claude mcp add --transport http slack <url>` using the exact URL from `CONNECTORS.md`'s "Connecting a provider" section.
   - Tell them what's about to happen, then run `claude mcp login slack`: "I'm opening a sign-in window for Slack — go ahead and approve it there." That opens their browser to Slack's own sign-in and consent screen; the customer approves it, not you. Give it time to complete rather than assuming it failed quickly.
   - Confirm success from the command's own output (or `claude mcp list` afterward) rather than just asking "did it work?"
   - If it fails with the same "Anthropic-hosted" error Microsoft 365/Gmail/Google Calendar give, treat it the same way — send them to claude.ai/customize/connectors instead, and flag this back internally since `CONNECTORS.md` assumes local OAuth works for Slack.
   - If it fails some other way, read the actual error rather than guessing: tell them what it said, and if you can't resolve it together, suggest skipping it for now.
6. Repeat step 4 for calendar if it's a separate provider from email (Microsoft 365 covers both in one connection; Gmail + Google Calendar are two separate connections even on the same Google account).
7. Internally, record every choice in `config.md`'s `## Enabled Connectors` section — including a provider they picked but haven't finished connecting, so you don't ask again next time — but never say the words "config.md" or describe this as a save.

Slack is the one case where running a command yourself is correct and expected — same as earlier builds. For Microsoft 365, Gmail, and Google Calendar, the customer's own browser action at claude.ai is the real step; you're confirming it landed, not performing it.

## Step 6: Wrap-up (internal: write config.md)

Internal only, nothing to narrate here. Write `config.md` at the vault root:

```markdown
---
type: cos-config
created: YYYY-MM-DD
---
# CoS-app Config

## Owner
- name: [Full Name]
- alias: [email alias]
- team: [Team/org name]
- manager: [Name / alias, or "none"]
- always-read senders: [peers/senior leaders whose mail is always read in full, or "none" — manager is always included regardless]

## Team (delegation targets)
- [Name] ([alias]) — [role/topic]
- [Name] ([alias]) — [role/topic]

## Signal Keywords
- [Workstream names are always keywords automatically. List any extra terms worth matching on — a program name, an acronym — one per line, or "none".]

## Enabled Connectors
| Connector | Status | MCP server name |
|---|---|---|
| Microsoft 365 (Outlook + Calendar) | working / fast-follow / not selected | microsoft-365 |
| Gmail | working / fast-follow / not selected | gmail |
| Google Calendar | working / fast-follow / not selected | google-calendar |
| Slack | working / fast-follow / not selected | slack |

## Paths
- vault_path: [absolute path]
- active_task_tracker: 0. Inbox/Task Tracker - [Month Year].md
```

If the customer skipped Step 5 entirely, every row stays `not selected` — that's a complete, valid config, not an unfinished one. Don't add a `connector reminder shown` line under `## Paths` yourself — `run-the-workflow` adds that the first time it needs to, as its own targeted edit.

Then create the first `Task Tracker - [Month Year].md` from `templates/Task Tracker.md` in `0. Inbox/`, with the Monthly Goals section filled from Step 3.

## Step 7: A real closing — explain what's set up, then show them how to use it

Don't just stop after the last question. This is a real step, not an afterthought:

1. **Recap what's configured, in plain language** — where their files are kept, each workstream by name, who's on their team, and connector status in one honest sentence ("your Outlook's connected for scanning" / "you skipped connectors for now, so scanning's off until you connect one — just tell me when you're ready"). No file paths, no section names.
2. **Give them a real quick-start** — a short list of things they can actually say next, each with a concrete example phrase, not just the bare command name. Pull their actual workstream name from Step 3 into the examples so this reads as personal, not boilerplate. Something like:
   - "Run the workflow" — scans for updates (once a connector's on) and proposes what to prioritize today. E.g. "run the workflow" or "run the workflow for the last 24 hours."
   - "Log a decision" — if you just decided something and want it on record. E.g. "log a decision: we're pricing the course at $X."
   - "Run a consensus check" — when you want several angles on a hard call before deciding. E.g. "run a consensus check on [their actual workstream name from Step 3]."
   - "Status report" — a consolidated view across everything you're tracking, with a chance to dig into any one of them. E.g. "give me a status report."
   - "Add a workstream" / "add someone to my team" — any time, just by telling me.
3. Keep it warm and short — this is a send-off, not a manual. End on something forward-looking ("Whenever you're ready, just say 'run the workflow' and we'll get started") rather than a flat "Setup complete."

## Notes

- Every other skill and agent in this project reads `config.md` for owner identity, team, connectors, and paths instead of hardcoded placeholders. If a skill can't find `config.md`, it should say so in plain terms ("Looks like we haven't set you up yet — want to do that now?") and point back to this skill, never by naming the missing file.
- The "How to talk to the customer" rules at the top apply to every step, every time, including re-runs and the add/remove-team-member path — not just the first interview.
- No connector is ever required to finish setup. Decision logging, workstream tracking, and consensus checks all work standalone; only the daily scan (`run-the-workflow`'s update-gathering) needs one, and it degrades gracefully without one rather than failing.
