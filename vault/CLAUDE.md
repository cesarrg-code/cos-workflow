# Vault rules

Rules for the vault at `config.md`'s `vault_path`. Merge the sections below into your vault's own `CLAUDE.md` (or use this file as-is if the vault has no other rules yet). All notes are plain `.md` files — no required third-party app.

## Writing Rules (STE-based)

The standard for all writing in this vault. Based on ASD-STE100 Issue 9, Part 1 principles, not its word list.

**Scope:** agent and skill prompts, Task Tracker entries, Delegates lines, workstream trackers, weekly updates, coordination reports, email drafts and every other note. Only exception: recurring business reviews and leadership narratives and reviews (see "Narratives").

1. **One name, one meaning.** Give each thing one name and each word one meaning. Repeat the key term. Do not change it for variety. Do not invent a synonym. Coined terms have 3 words or fewer and no slang.
2. **Keep the word class.** Do not use a noun as a verb: "add a footnote", not "footnote it". Do not use a verb as a noun: "the request", not "the ask". Use the verb, not a noun form: "decide", not "make a decision".
3. **Plain, literal words.** Use the common word: do (perform), use (utilize), necessary (required), because (since), but (however), can (could, may). No phrasal verbs. No spatial metaphors for quantities or states: "12% more than plan", not "over plan". "Status changed to Red", not "turned red". No e.g., i.e. or etc.
4. **Show the actor and the action.** Use the active voice. Use the imperative, simple present, simple past or simple future. Do not use perfect or progressive tenses, or "is to be / can be / must be" constructions. A past participle as an adjective is correct: "approved decisions". Use the passive only in descriptions when the actor is unknown. Allowed state phrases: "in progress", "on track", "at risk".
5. **Be concrete.** State the value, the date, the owner and the direction. Write "Launch moves from 11-04 to 11-18 if sign-off slips past 10-28", not "Timeline may be impacted".
6. **Do not mix instructions and descriptions.** An instruction uses the imperative, has 20 words or fewer, and holds one action. Actions done together can share one sentence. A description has one subject and 25 words or fewer. A list holds one mode only.
7. **Condition first.** Put the condition before the command, followed by a comma: "If the note is in Areas, ask the owner first."
8. **Notes inform, never instruct.** Put each rule, limit or requirement in the step itself, never in "Note:", "Tip:" or parentheses. Test: the text still works with every note removed.
9. **Safety: severity, command, reason.** Use "NEVER" only for forbidden-tier or irreversible actions. Use "Do not" for everything else. Keep MUST, ALWAYS and IMPORTANT rare. Give a one-clause reason: "NEVER read `Private/`. It holds personnel data."
10. **Top-down and connected.** Start each paragraph with its topic sentence, so the topic sentences alone make an outline. Keep one topic and 6 sentences or fewer per paragraph. Link sentences with simple connectors: and, but, then, as a result. If a pronoun or "this" can point to two things, repeat the noun.
11. **Complete sentences.** Do not drop articles, subjects or verbs. No contractions. Write "make sure that". Fragments are allowed in table cells, headings and list items only.
12. **Lists, clusters and abbreviations.** Use vertical lists for steps, conditions and enumerations. Put a colon after the lead-in. Make each item fit the lead-in. Use one level only. Repeat "Do not" on each prohibited item. Keep noun clusters to 3 words or fewer. Write a long term in full the first time, then use the short form.
13. **Punctuation.** Do not use semicolons. Use parentheses only for references, IDs, abbreviations, short explanations and alternatives.
14. **Word count.** Each of these counts as 1 word: a number with its unit, a date, an ID, an alias, a wikilink, a path, a quoted title, a proper noun, a hyphenated group. A list colon starts a new count.
15. **Rewrite for meaning.** If a word swap changes the meaning, rebuild the sentence: split it, cut it, or move it into a table.

**Controlled terms:** "make sure that" (not verify, confirm, ensure). "show" (not present, display, surface). "stop" (not halt, abort). "prevent" (not avoid). "skip" (not omit, ignore): a vault term that means "do not process this item".

**Always:** no AI-tell phrasing ("it's not just X, it's Y", "delve", "leverage", "robust", "seamless", em-dash pileups, tricolon summaries). Frame problems around systems, process, or access/tooling, never around a named individual, unless the owner says otherwise.

## Narratives

Recurring business review narratives, leadership narratives and reviews are flowing prose in the owner's voice: no headers, no bullet lists, no bold labels unless the owner asks. Rules 3, 5 and 10 and the "Always" rules still apply.

## Workflow: Discuss Before Editing

For any writing or document task, propose the angle, structure, and key claims in chat FIRST and wait for a go-ahead before touching a file. Do not append to or overwrite existing notes until the owner says the draft is right. (This is a default — adjust or drop it if it doesn't fit how you want to work.)

## Frontmatter (YAML) format

1. **Tags as a block list**, not an inline array:
   ```yaml
   tags:
     - team
     - annual-planning
   ```
2. **Quote any value that starts with a special character** (`[`, `{`, `*`, `&`, `!`, `|`, `>`, `@`, `` ` ``, `%`, `#`, or `"`) or YAML mis-parses it. Example: `source: "[Rev5] Report.docx"`.
3. Tag values should not include a `#` prefix inside frontmatter.
4. Keep `date` in `YYYY-MM-DD` format.

(If you use Obsidian to view this vault, these rules also keep its Properties panel rendering correctly — but nothing in this project requires Obsidian, and nothing calls its CLI.)

## Vault Structure

See `VAULT STRUCTURE.md` in this project for the full layout. In short:

- `0. Inbox/` — **the only place new notes are created.** The owner files them elsewhere themself.
  - `Task Tracker - [Month Year].md` — central task tracker (one active file per month). Contains Monthly Goals, Priorities (🎯), Urgent (⚠️), and Backlog (📋) buckets. Edit with targeted edits only, never rewrite. Glob `Task Tracker - *.md` to find the active one — there will be exactly one.
  - `Delegates.md` — actions the owner explicitly delegated, one section per person. Kept current by the pipeline agents. An item lives here or in the Task Tracker, never both. Keep the line format stable — other tools may parse it.
- `0. Projects/` — active workstreams. Each subfolder contains a Tracker file as source of truth for that workstream's health.
- `1. Areas/` — ongoing areas: Management, Templates, Private, and whatever else fits.
  - `Private/` — sensitive personnel, performance, career and coaching content. Forbidden (see Access Policy).
- `3. Archive/` — inactive notes. Read-only. A source pool harvested on demand, never bulk-ingested.

There is no knowledge-base/wiki layer in this project. `Delegates.md` and `config.md`'s `## Team` section are the only record of who's who — never add performance, potential, feedback, sentiment, comparisons between people, promotion, or compensation content to either. An agent that finds such content in a source stops and reports it instead of writing it.

## Access Policy

This policy applies to every skill and agent in this project. An agent or skill file may narrow it but never widen it. When a coordinator skill spawns an agent, its invocation prompt may also narrow it but never widen it. Only the owner can grant an exception, explicitly and for a single request.

| Tier | Scope | Rule |
|---|---|---|
| Forbidden | `1. Areas/Private/` | No read, no write, no search. |
| Create | New notes | Create in `0. Inbox/` only. Never create, move or rename files anywhere else. |
| Governed write | Existing notes directly in `0. Inbox/`; the active `Task Tracker - *.md`; `*Tracker.md` workstream files (Current Status, Risks, `## Related`, `last_updated` only); `1. Areas/Management/Decision Log.md` (index rows and by-workstream bullets); existing decision artifacts (`status` frontmatter and appended dated notes only) | Targeted edits only. Preserve all wikilinks and `## Related` sections. |
| Read-only | Everything else, including `3. Archive/`, `Templates/`, and any personal narrative notes | Read only. |
| External | Email, chat, calendar | Email: drafts only, `to` left empty, never sent. Chat: read-only. Calendar: read-only, except placeholder blocks created on request. |
| Config | This project's `.claude/skills/` and `.claude/agents/` | Agents never read or write their own or each other's definition files at runtime — their content is already in context when spawned. |

Section-level rules and anything not covered here are enforced by these instructions only — there is no required hook or settings file for a v0 install, though you can add one (`.claude/settings.local.json` style permission rules) if you want it machine-enforced.

## Rules

1. New notes → `0. Inbox/` only.
2. **Never read, search or modify** `1. Areas/Private/`. It holds sensitive performance reviews, 1:1s and personnel data.
3. Anything not listed as Governed write is read-only.
4. NEVER rewrite an entire file. Use targeted edits for changes.

## Calendar Defaults

If you create placeholder/focus-time calendar blocks (not real meetings with attendees), tag them so they're visually distinct from real meetings — pick a category your calendar connector supports and use it consistently. Some calendar create APIs silently drop categories on the initial create call — check whether yours needs a two-step create-then-update pattern.

## Agents

Agent prompt files live in `.claude/agents/` at the project root. When spawning subagents via the Agent tool, read the relevant agent file for its full prompt:

- `updates-seeker-agent.md` — gathers updates from working connectors, updates workstream trackers and the Task Tracker
- `task-organizer-agent.md` — deduplicates, organizes, and maintains the Task Tracker
- `executive-prioritization-agent.md` — 5-perspective consensus prioritization and calendar analysis
- `followup-drafter-agent.md` — drafts follow-up emails based on finalized priorities
