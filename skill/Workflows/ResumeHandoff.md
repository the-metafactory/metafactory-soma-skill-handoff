# ResumeHandoff

Locate the newest handover, replay the recorded session state through soma, and
confirm the resumed context in one screen.

## Inputs

- **Project key:** the soma session project to resume. Discover it with
  `soma session list` if unknown.

## Steps

1. **Locate the newest handover.** In the project's handovers directory, take the
   most recent by date:
   ```
   ls handovers/*-handover.md | sort | tail -1
   ```
   Read that file — its **Agent Context → Required Reading** is the ordered load
   list; **Current State** names the active run and phase; **Next Up** is what to
   do first.

2. **Replay the recorded session state.** Resume the soma session:
   ```
   soma session resume <project>
   ```
   This prints the recorded decisions, work, blockers, and next steps captured at
   handoff time.

3. **Reconcile with the run (if any).** If the handover's *Current State* names an
   algorithm run, read it to confirm phase and open items:
   ```
   soma algorithm show --id <run-id>
   ```

4. **Load Required Reading.** Open the files listed in *Agent Context → Required
   Reading*, in order, before making the decisions the *Research* subsection gates.

5. **Confirm resumed state in one screen.** Summarize: the handover you resumed
   from (path + date), who it was from, the active run/phase, and the top *Next Up*
   item you are about to act on. That single screen is the confirmation that the
   transfer landed.
