---
name: Handoff
description: Deliberate, durable, recipient-addressed work-state transfer. Renders the one-page handover template (Done / Outstanding / Next Up / Decisions Made / Insights / Agent Context) from live algorithm-run, session, and git state, persists it to the project's handovers/ directory, and records it via soma. USE WHEN create handoff, write a handover, hand this off, resume handoff, pick up the handover, catch me up on where we left off, bridge to the next session or collaborator.
---

# Handoff

A **deliberate, durable, recipient-addressed** transfer of work state — the thing
you write when a session ends, a collaborator in another timezone picks up, or a
new agent resumes a run. It gathers what actually happened (active algorithm-run
state, session progress, git status across the repos you touched), renders the
meta-factory one-page handover template, persists it as a durable file in the
project's `handovers/` directory, and records the transfer through the existing
soma session + memory verbs.

It is *deliberate* (you invoke it; it is not automatic compaction), *durable*
(the handover is a committed markdown file, not ephemeral context), and
*recipient-addressed* (it names who it is for and orders "Next Up" for them).

## Routing

| You want to… | Workflow |
|---|---|
| Capture the current work state into a handover doc | [Workflows/CreateHandoff.md](Workflows/CreateHandoff.md) |
| Locate the newest handover and resume from it | [Workflows/ResumeHandoff.md](Workflows/ResumeHandoff.md) |

The rendered document follows [references/handover-template.md](references/handover-template.md):
**Done / Outstanding / Next Up / Decisions Made / Insights / Agent Context**.

## What it wraps

The workflows orchestrate existing soma CLI verbs only — this skill adds no new
soma-core commands:

- `soma algorithm show --id <run-id>` — read the active run's state
- `soma session handoff <project> <text>` — record the handoff on the session
- `soma session resume <project>` — replay the recorded session state
- `soma memory digest --session <id> --body <text>` — write the session digest

## Anti-criteria

- **Never auto-send externally (drafts only).** The skill writes and records a
  handover; it never transmits it to a person or channel. Delivery is a separate,
  human-initiated act.
- **Does not replace `soma precompact`.** This is deliberate, recipient-addressed
  transfer — not the automatic context-compaction survival mechanism. The two
  coexist; a handoff is authored on purpose, precompact fires on its own.
- **Stores pointers, not duplicated state.** The handover links issues, commits,
  runs, and soma records; it does not copy their contents. If you need to scroll,
  it was written wrong.
