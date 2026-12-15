# Connectors

CoS-app reads signals (emails, messages, calendar events) from connectors. A connector is an MCP server connected in Claude Code — CoS-app never asks for credentials itself, and never talks to an email/calendar/chat API directly.

## Baseline menu (setup order)

Only providers with a real, working MCP server are offered. Each row below has been checked against Anthropic's own MCP connector directory and/or the `claude mcp add` command — these aren't placeholders.

| Provider | Covers | Status in v0 | MCP server to add |
|---|---|---|---|
| Microsoft 365 | Outlook email, Outlook/M365 Calendar, Teams chat — all three in one connector | **Working** (email + calendar). Teams chat reads through the same connector but isn't exercised by v0 yet. | `https://microsoft365.mcp.claude.com/mcp` |
| Gmail | Email | Fast-follow — selectable, not wired yet | `https://gmailmcp.googleapis.com/mcp/v1` |
| Google Calendar | Calendar | Fast-follow — selectable, not wired yet | `https://calendarmcp.googleapis.com/mcp/v1` |
| Slack | Chat | Fast-follow — selectable, not wired yet | `https://mcp.slack.com/mcp` |

A connector marked "fast-follow" can still be selected at setup — it's recorded so onboarding doesn't need to run twice later — but `run-the-workflow` skips it today and says so in its output, rather than failing.

**Not supported in v0, and not planned soon:** iCloud Mail and iOS Calendar. No MCP server exists for either in this ecosystem as of this writing. `onboarding` says this upfront, before the customer picks one and hits a dead end, and steers them to Outlook (Microsoft 365), Gmail, or Google Calendar instead.

## Connecting a provider — two different mechanisms, not one

Verified against the installed Claude Code CLI (`claude mcp add --help`) and against `code.claude.com/docs/en/mcp.md`'s "Use MCP servers from claude.ai" section — not guesses. There isn't one uniform way to connect every provider:

**Microsoft 365, Gmail, and Google Calendar are Anthropic-hosted connectors.** Their upstream sign-in only accepts the redirect URL claude.ai itself registered, so running `claude mcp add` + `claude mcp login` against them fails outright with `is Anthropic-hosted and doesn't support local OAuth`. The real connection step is the customer's own browser action at **claude.ai/customize/connectors** — they click Connect there, not in a terminal. Once connected, Claude Code picks it up automatically in terminal/IDE/SDK sessions signed in with the same claude.ai account (confirm with `claude mcp list` or `/mcp` — no restart needed, though it can take a moment to show). `onboarding` sends the customer to that page and then checks `claude mcp list` itself to confirm it landed, rather than running an add/login command that's guaranteed to fail for these three.

**Slack is not Anthropic-hosted**, so the local flow still applies — `onboarding` runs this itself via its own shell access, and the customer's only action is approving the sign-in screen it opens:
```
claude mcp add --transport http slack https://mcp.slack.com/mcp
claude mcp login slack
```
Opens Slack's own OAuth approval screen for the workspace. Not yet confirmed against a live login (only checked that Slack's URL isn't on Anthropic's own domain, unlike the three above) — if `claude mcp login slack` ever returns the same "Anthropic-hosted" error, treat it like the three above and send the customer to claude.ai/customize/connectors instead.

**What CoS-app can't do:** connect Microsoft 365, Gmail, or Google Calendar without the customer's own action at claude.ai/customize/connectors — that step is always theirs, and no command run locally can substitute for it. Nor can it add a connector for a provider with no MCP server (iCloud, for instance), or skip connecting entirely and still scan email/calendar — that's a real dependency, not a gap. But it never leaves the customer to figure out *how* to connect: `onboarding` tells them exactly where to go (or runs the command itself, for Slack) and confirms the result itself rather than just asking "did it work?"

## Bring your own

If you have a different working MCP server for email, calendar, or chat — not on the menu above — you can wire it in as long as it produces the **normalized signal shape** below. The agents call "the connector configured for email" or "the connector configured for chat," resolved from `config.md`, not a specific server by name.

## Normalized signal shape

Whatever the source, a signal going into `updates-seeker-agent` should resolve to:

```
- source: email | calendar | chat | other
- from: sender name/alias
- when: date (and time, for calendar)
- subject_or_channel: email subject, or channel/DM name
- body: the text to extract updates/decisions/tasks from
- link_or_id: a permalink or message id, for citation
```

Wiring in a new connector means teaching the relevant agent step how to map that connector's tool output onto this shape — not changing the pipeline.

## Known tool names (for the agents, not the customer)

Confirmed from the connector's own listed tools, so the agents aren't guessing at an invented tool name:

- **Microsoft 365:** `outlook_email_search`, `outlook_calendar_search`, `chat_message_search`, `find_meeting_availability`.
- **Slack:** `slack_search_public_and_private`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_send_message`.
- **Gmail:** search/list tool is `search_threads` — confirmed against Google's own Gmail MCP reference (developers.google.com/workspace/gmail/api/reference/mcp), December 2026. It searches **threads**, not individual messages — read a specific message with `get_message` once you have its id from a thread result. Other tools: `create_draft`, `create_label`, `forward`, `list_drafts`, `list_labels`. Not yet verified against a live connected session (no Gmail connector was active when this was checked) — if the live tool list differs from the docs, flag it here and in `updates-seeker-agent.md`.
- **Google Calendar:** `create_event`, `delete_event`, `get_event`, `list_calendars`, `list_events`, `respond_to_event`, `search_events`, `suggest_time`.

## Where the choice lives

`config.md` (created by the onboarding skill, see `.claude/skills/onboarding/SKILL.md`) has an `## Enabled Connectors` section listing which of the above are active and which MCP server name to use for each. `run-the-workflow` and `updates-seeker-agent` read it before doing anything else.
