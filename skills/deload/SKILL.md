---
name: deload
description: End a session by writing a handover that carries this session's story and the whole ledger of open items, every row placed.
argument-hint: "[what the next session is for]"
disable-model-invocation: true
---

Set this session down so the next one can lift it. This is the writing end of
`no-fossils.md`, the procedure file beside this one; `/preload` is the reading end.

Follow the **Procedure** section of `no-fossils.md` step by step: name the starting
point (this session's session-start note), keep the narrative to what happened in this
session, place every ledger row from that note (finished rows under work done, rows the
owner closed under decisions, all others under unfinished work, marked *untouched* where
this session did nothing to them), use only evidence already in hand plus the five
repo-state reads, write the file to `docs/handover-<date>-<slug>.md` in the layout that
document gives, apply its labels, run its closing cross-check, and report the path.

Arguments: any words given describe what the next session is for. They shape the summary
and the order of the next steps. They never remove a ledger row.

Two limits hold throughout. A handover does no new investigation: where a check is needed,
it records the need as a ledger row or marks the claim *unverified*. And no row is dropped
for being old, untouched or dull: a row leaves the ledger only at preload, on evidence. The
owner decides whether the file is committed.

The project's settings (owner, tracker, main branch) are in `docs/no-fossils-settings.md`.
Read it first. Where it is missing, say so and use the defaults the procedure gives.
