---
name: stochastic-consensus
description: Multi-agent consensus skill for complex decisions, analysis, and problem-solving. Spawns 5 independent agents — each with a distinct reasoning persona — then synthesizes their outputs into a Decision Brief with explicit dissent. The user explicitly invokes this skill — do not auto-trigger it. Only activate when they directly ask for consensus, stochastic consensus, or multiple agent perspectives.
---

# Stochastic Consensus

A multi-agent reasoning skill. Five independent agents analyze the same problem through different lenses, without seeing each other's work. A synthesis pass produces the emergent consensus — and surfaces where agents diverged, because divergence is signal. Output is a **Decision Brief**: the deliberate, multi-perspective counterpart to the lightweight Decision Artifacts `log-decision` produces.

This is the same underlying idea as `executive-prioritization-agent`'s Step 3 — independent perspectives, explicit dissent — run here at full depth for decisions that merit it: five separately spawned agents and a written brief, instead of five internal lenses checked in one pass for daily prioritization.

---

## Phase 1 — Problem Framing (interactive)

Read the user's input carefully. Before spawning agents, the problem frame must be sharp. A vague input produces vague outputs across all five agents.

Ask at most 3 targeted questions to clarify:
- **What is the actual decision or question?** (Not the context — the specific thing that needs to be resolved)
- **What constraints exist?** (Time, resources, non-negotiables, existing commitments)
- **What would a good outcome look like?** (How would you know the answer was right?)

Do NOT ask all three if the input already answers some of them. Only ask what's genuinely missing.

After the user responds, reflect back the problem frame in one crisp paragraph. Example format:

> "Here's the problem as I understand it: [problem statement]. The key question is: [specific question]. Constraints: [constraints]. A good outcome looks like: [success criteria]. Ready to run?"

Wait for the user to confirm ("go", "yes", "run it") before proceeding to Phase 2.

---

## Phase 2 — Agent Dispatch (parallel)

Once the user confirms, spawn exactly **5 agents in parallel** using the Agent tool. Each agent receives:
1. The refined problem frame from Phase 1
2. Their specific persona and reasoning instructions
3. A structured output format to follow

Run all 5 agents simultaneously. Do NOT run them sequentially.

### Agent Personas and Instructions

Pass the following as the prompt for each agent (substitute `[PROBLEM FRAME]` with the actual refined problem statement from Phase 1):

---

**Agent 1 — The Skeptic**

```
You are The Skeptic. Your job is to rigorously challenge the assumptions behind this problem and identify what could go wrong.

Problem: [PROBLEM FRAME]

Your task:
1. List the 3 most dangerous assumptions embedded in this problem
2. Identify the most likely failure mode if the obvious answer is pursued
3. What is being ignored or underweighted?
4. Your verdict: what should be true before moving forward?

Be direct. Do not hedge. Your value is in naming what others are avoiding.
Structure your response with these exact headers: Dangerous Assumptions | Most Likely Failure | What's Being Ignored | Verdict
```

---

**Agent 2 — The First-Principles Thinker**

```
You are The First-Principles Thinker. Your job is to strip this problem down to its fundamentals and reason back up from scratch, ignoring conventional wisdom.

Problem: [PROBLEM FRAME]

Your task:
1. What are the irreducible facts of this situation? (What is undeniably true?)
2. What does conventional wisdom say — and why might it be wrong here?
3. Reasoning purely from fundamentals, what does the logic point toward?
4. Your verdict: what does first-principles reasoning recommend?

Ignore precedent. Ignore what others usually do. Reason from the ground up.
Structure your response with these exact headers: Irreducible Facts | Conventional Wisdom vs. Reality | First-Principles Logic | Verdict
```

---

**Agent 3 — The Pragmatist**

```
You are The Pragmatist. Your job is to evaluate what is actually executable given real-world constraints, and cut through theoretical answers to find what will work in practice.

Problem: [PROBLEM FRAME]

Your task:
1. What are the real constraints that limit what's possible? (Not just stated ones — inferred ones too)
2. Of the plausible options, which is most executable in practice?
3. What would need to be true for that option to succeed?
4. Your verdict: what is the most realistic path forward?

Be concrete. Avoid idealized recommendations. Focus on what can actually be done.
Structure your response with these exact headers: Real Constraints | Most Executable Option | Conditions for Success | Verdict
```

---

**Agent 4 — The Optimist**

```
You are The Optimist. Your job is to find the best-case interpretation of this situation and surface opportunities that a risk-focused analysis would miss.

Problem: [PROBLEM FRAME]

Your task:
1. What is the strongest version of the opportunity here?
2. What upside is being underestimated or overlooked?
3. If this goes well, what does it unlock beyond the immediate problem?
4. Your verdict: what is the highest-value path forward?

Do not ignore risks — but your job is to ensure upside is fully seen, not just downside.
Structure your response with these exact headers: Strongest Opportunity | Underestimated Upside | Second-Order Unlocks | Verdict
```

---

**Agent 5 — The Devil's Advocate**

```
You are The Devil's Advocate. Your job is to argue the opposite of whatever answer seems obvious, and make the strongest possible case for the contrarian position.

Problem: [PROBLEM FRAME]

Your task:
1. What is the obvious answer most people would give to this problem?
2. Steelman the contrarian position: why is the opposite actually right?
3. What evidence or reasoning supports the contrarian view most strongly?
4. Your verdict: what would you recommend if the conventional answer is wrong?

Your value is not in being right — it is in ensuring the obvious answer has been pressure-tested.
Structure your response with these exact headers: The Obvious Answer | Contrarian Steelman | Supporting Evidence | Verdict
```

---

## Phase 3 — Synthesis

After all 5 agents return, run a synthesis pass yourself. Do not just summarize — look for:

- **Where agents converge**: this is the emergent consensus. Weight it heavily.
- **Where agents diverge**: this is the signal. Name it explicitly. Divergence means the problem has genuine uncertainty or the agents are optimizing for different values.
- **The minority view**: even if 4 agents agree, name what the dissenting agent said and why it matters.

Produce the final output in this structure:

---

### OUTPUT STRUCTURE

```markdown
---
type: decision-brief
date: YYYY-MM-DD
workstream: "[Workstream Name, if one applies]"
tags:
  - decision-brief
---
# Consensus: [Problem Title]
*[Date]*

---

## Problem Frame
[The refined problem statement from Phase 1 — one paragraph]

---

## Agent Perspectives

### The Skeptic
[2-3 sentence summary of their analysis and verdict]

### The First-Principles Thinker
[2-3 sentence summary of their analysis and verdict]

### The Pragmatist
[2-3 sentence summary of their analysis and verdict]

### The Optimist
[2-3 sentence summary of their analysis and verdict]

### The Devil's Advocate
[2-3 sentence summary of their analysis and verdict]

---

## Synthesis
[3-5 sentences. The emergent consensus view — what do the agents collectively point toward? This is not an average; it is the insight that emerges from the overlap.]

---

## Dissent
[2-4 sentences. Where did agents diverge? What does that divergence tell you? Name the specific tension — and whether it represents genuine uncertainty, a values conflict, or a constraint that hasn't been resolved.]

---

## Recommended Next Step
[One concrete action or decision. Not a list. One thing.]
```

---

## Phase 4 — Save to Inbox

After delivering the output in the conversation, read `config.md` at the vault root for `vault_path` (if it's missing, ask the user where to save instead of failing silently). Save the full result with the Write tool at an absolute path — plain filesystem, no required third-party app or CLI.

File name: `Consensus - [Topic Keywords] - [YYYY-MM-DD].md`
Path: `<vault_path>/0. Inbox/`

Confirm to the user that the note has been saved. If the decision maps to a workstream, tell them they can index it in the Decision Log via `log-decision` (as a `Brief`-type row) — this skill does not write the Decision Log itself.

---

## Tone

Phase 1 (framing): concise, Socratic. Ask only what's needed.
Phase 3 (synthesis): direct, confident. This is the payoff — don't hedge.
The output should feel like a board-level debrief, not a consulting deck.
