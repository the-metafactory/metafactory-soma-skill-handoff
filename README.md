# metafactory-soma-skill-handoff

The **Handoff** skill: a deliberate, durable, recipient-addressed transfer of
work state between sessions and collaborators.

A handoff is what you write when a session ends, a collaborator in another
timezone picks up, or a new agent resumes a run. The skill gathers what actually
happened — active algorithm-run state, session progress, git status across the
repos you touched — renders the meta-factory one-page handover template, persists
it as a committed markdown file under the project's `handovers/`, and records the
transfer through existing soma verbs.

It is **deliberate** (you invoke it; not automatic compaction), **durable** (a
committed file, not ephemeral context), and **recipient-addressed** (it names who
it is for and orders "Next Up" for them).

## Install

```
arc install github:the-metafactory/metafactory-soma-skill-handoff
```

## Artifact inventory

| Path | What it is |
|---|---|
| `arc-manifest.yaml` | The single manifest (schema `arc/v1`), declaring the skill and its capability surface. |
| `skill/SKILL.md` | Entrypoint: frontmatter + routing table; carries the anti-criteria. |
| `skill/Workflows/CreateHandoff.md` | Capture current work state into a handover doc and record it via soma. |
| `skill/Workflows/ResumeHandoff.md` | Locate the newest handover and resume from it. |
| `skill/references/handover-template.md` | The canonical one-page handover format. |

## What it wraps

The workflows orchestrate **existing** soma CLI verbs only — no new soma-core
commands: `soma algorithm show`, `soma session handoff`, `soma session resume`,
`soma memory digest`.

## Anti-criteria

- **Never auto-send externally (drafts only)** — the skill writes and records a
  handover; delivery is a separate, human-initiated act.
- **Does not replace `soma precompact`** — deliberate, recipient-addressed
  transfer, not automatic context-compaction survival. The two coexist.
- **Stores pointers, not duplicated state** — links issues, commits, runs, and
  soma records rather than copying their contents.

## Provenance

Pathfinder for the skill-estate migration epic (the-metafactory/arc#316), created
under issue [the-metafactory/arc#320](https://github.com/the-metafactory/arc/issues/320):
the first repo born under the extended `metafactory-<app>-skill-<name>` naming
grammar and the normalized `arc/v1` manifest contract (spec §4.1/§4.2). CI runs
the shared `validate-manifest` gate from the first commit.

## License

[Apache-2.0](LICENSE).
