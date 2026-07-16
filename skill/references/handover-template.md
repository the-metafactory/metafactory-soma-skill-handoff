# Handover template

The canonical one-page async status format, mirrored from the meta-factory
`handovers/README.md`. One handover per working day, saved as
`handovers/YYYY-MM-DD-handover.md`. Keep it to one screen — if you need to
scroll, you wrote too much. Link issues and commits; do not duplicate their
content.

```
# Handover — YYYY-MM-DD

**From:** who → **To:** who
**Commits:** count (link range)

## Done
Bullet list of completed work. Link issues where they exist.

## Outstanding
Work started but not finished. Blockers. Things that need input.

## Next Up
Prioritized list of what should happen next.

## Decisions Made
New design decisions, resolved questions, or direction changes worth knowing.

## Insights
The "aha" moments — concepts, patterns, or ideas that emerged from the work.
Non-obvious things that don't fit in a commit message.

## Agent Context
Machine-readable section for AI agents resuming work.
- Required Reading: ordered list of files to load for context
- Current State: active layer, phase, key facts
- Research: which docs to read before making which decisions
- Key Constraints: non-negotiable rules from design decisions
```

## Section intent

- **Done** — what completed since the last handover. Link the issues/PRs.
- **Outstanding** — started-but-unfinished work, blockers, anything awaiting input.
- **Next Up** — prioritized for the recipient; this is the recipient-addressed core.
- **Decisions Made** — resolved questions and direction changes worth knowing.
- **Insights** — the most valuable part long-term; the non-obvious "aha" moments.
- **Agent Context** — the machine-readable block an agent loads to resume the run.

## Conventions

- One handover per working day (skip days with no meaningful work).
- Keep it to one screen.
- Link issues and commits, don't duplicate their content.
- The "Insights" section is the most valuable part long-term.
