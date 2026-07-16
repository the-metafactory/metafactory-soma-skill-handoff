# CreateHandoff

Capture the current work state into a durable, recipient-addressed handover
document, then record the transfer through soma.

**Anti-criteria (binding):** draft only — never transmit the handover to a person
or channel; this does not replace `soma precompact`; store pointers (issue/commit/
run/session references), never duplicated state.

## Inputs

- **To:** who is picking this up (a collaborator, the next session, an agent).
  Defaults to "next session" when unspecified.
- **Project key:** the soma session project this work belongs to. Discover it with
  `soma session list` if unknown.

## Steps

1. **Gather the active algorithm-run state.** List runs and read the active one:
   ```
   soma algorithm list
   soma algorithm show --id <run-id>
   ```
   Pull the current phase, open steps, and unverified criteria — these seed
   *Outstanding* and *Next Up*, and the run id + phase seed *Agent Context →
   Current State*. If no algorithm run is active, skip this step.

2. **Gather session progress.** Read the recorded decisions, work, blockers, and
   next steps for the project:
   ```
   soma session list
   ```
   Decisions feed *Decisions Made*; recorded work feeds *Done*; blockers and
   next steps feed *Outstanding* and *Next Up*.

3. **Gather git status across touched repos.** For each repository worked in:
   ```
   git -C <repo> status --short
   git -C <repo> log --oneline <base>..HEAD
   ```
   The commit count and range populate the `**Commits:**` line; uncommitted or
   unpushed work is *Outstanding*. Link the range; do not paste diffs.

4. **Render the template.** Fill
   [../references/handover-template.md](../references/handover-template.md)
   — **Done / Outstanding / Next Up / Decisions Made / Insights / Agent Context**.
   Address *Next Up* to the recipient and order it for them. Keep it to one screen:
   link issues, commits, runs, and soma records rather than copying their content.

5. **Persist the document.** Write it to the project's handovers directory:
   ```
   handovers/YYYY-MM-DD-handover.md
   ```
   Use today's date. One handover per working day — if today's file exists, update
   it rather than creating a second.

6. **Record the handoff on the session.** Register a pointer to the persisted
   document (not its contents):
   ```
   soma session handoff <project> "handover at handovers/YYYY-MM-DD-handover.md — <one-line summary>"
   ```

7. **Write the session digest.** Capture the durable session summary:
   ```
   soma memory digest --session <session-id> --body "<8-15 line summary>"
   ```

8. **Confirm.** Report the path of the written handover and the soma records
   created. Do not send it anywhere — delivery is a separate, human-initiated act.
