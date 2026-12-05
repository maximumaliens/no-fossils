---
name: preload
description: Start a session by reading the newest handover, checking every open item against direct evidence, and writing the session-start note.
argument-hint: "[handover path] [what this session is for]"
disable-model-invocation: true
---

Read a handover, check the repository against it, record where things stand, and stop. This
is the reading end of `no-fossils.md`, the procedure file beside this one; `/deload` is the writing end.

Follow the **Preload** section of `no-fossils.md` step by step: select and read the
handover and the previous session-start note, take the five repo-state reads and report
drift, review every row of the ledger (the handover's lists and the previous note's rows
together) with one lookup each against direct evidence, fix the direction, write the
session-start note to `docs/session-start-<date>-<slug>.md`, and report as step 6 of that
section says (top priority first).

Arguments: a path selects the handover; any remaining words name this session's task and
become the note's direction. With no task named and the handover's next steps ambiguous, the
note ends with the question for the owner.

The direction, supplied or inferred, is context recorded in the note. It is not
authorisation: no implementation, planning or research begins under it. The bounded review
of the ledger in step 3 is part of preload and runs as written: a row leaves the ledger only
as done, superseded or held by the tracker, each shown once in the note; a row the handover
dropped is reviewed and marked, so the drop is visible. After the note is saved and
reported, stop and await the owner's next instruction. Appending to the note's Corrections
section is the one edit made to it later in the session.

The project's settings (owner, tracker, main branch) are in `docs/no-fossils-settings.md`.
Read it first. Where it is missing, say so and use the defaults the procedure gives.
