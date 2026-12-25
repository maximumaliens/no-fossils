# NoFossils

*Nothing dead carried forward, nothing open left behind.*

NoFossils is a pair of skills for AI coding agents, `/deload` and `/preload`, built around
one idea: a ledger of open work that is re-checked at the start of every session.

## How I use it

The skills hold the rules. How faithfully an agent keeps them depends on what surrounds
them. This is the setup they were developed in, and the one I recommend.

**A top-tier model.** I run these on Claude Opus 5.5 or above. The agent is typically used 
as a 'coordinator' rather than a build or verify agent. The procedure is long and strict.
A smaller model is more likely to skip a row, or to accept the last handover's word where
the rules ask for evidence.

**Project instructions that back the same habits.** These are adapted from my project's CLAUDE.md:

```markdown
## Handovers
Handovers follow the NoFossils procedure (`no-fossils.md` in the `deload` and `preload`
skill folders). `/deload` writes one; `/preload` reads the newest and writes the
session-start note. Project settings are in `docs/no-fossils-settings.md`.

## Evidence before claims
Report a fact only from a direct read: a command's output, a file, a tracker entry.
Otherwise label it unverified. A statement in an agent-written document, a handover
included, is a claim and not evidence.

## Owner decisions
The owner's recorded decisions stand. Where you believe one should change, name the
conflict and propose the change. Adopt it only once the owner agrees.

## When corrected
State the corrected premise in one line and continue the work. Add the correction to the
session-start note's Corrections section.

## Nothing leaves silently
Never drop, close or merge an open item without evidence or the owner's word.
```

**An owner who is present.** Preload stops and waits for me, and I correct drift when I see
it. The method assumes a human who decides; it is not built to run unattended.

**A tracker whose entries can be cited.** A row can only leave to the tracker when an entry
can be pointed at and read.

**A clear after every preload.** See the tip under *Use*.

## The problem

If you like to use a single agent session as a coordinator, your CTO, your ideas man/woman, or your best friend, you want a multi-dimensional
handover skill (in real terms: a handover that keeps track of everything still open, not only the last task). Long projects outlive any single
agent session. Context windows fill up. Sessions get expensive. The usual fix is a handover note, and handover notes fail in two ways. 
Both happened on the project this skill was inspired from.

- **Fossils.** Outstanding items were copied forward through three handovers without anyone
  re-examining them. Four were already dead.
- **Vanishing.** Items a session had not touched were left out of its handover. They
  disappeared from the record while still open.

A later check found a third problem: one session start carried 88 open rows, closed none,
and 25 of them were already in the project's issue tracker.

## The rules

- **Every open item sits on a ledger.** A handover carries the whole ledger, not only what
  the session worked on.
- **Every item is checked against direct evidence at each preload.** A commit, a merged
  branch, a file, a tracker entry. "The last handover said so" does not count.
- **An item leaves in only three ways:** done, closed by the owner, or held by the project's
  tracker. Silence is never a verdict.
- **Dropped items are caught.** Preload compares the new handover with the previous ledger
  and marks anything that went missing.
- **Preload starts no work.** It reads, checks, records and stops, so the human decides what
  happens next.

The ledger is deliberately temporary. It holds what has no permanent home yet, and it
shrinks as items are filed where they belong.

## Who this is for

Projects that run for weeks or months with many open threads, a human owner who makes the
decisions, and some kind of issue tracker.

If you only need to pass one in-progress task to the next agent, this is heavier than you
need. A single-file handoff skill will serve you better.

## What is in this repository

| Path | What it is |
|---|---|
| `skills/deload/` | The skill that writes the handover at the end of a session. |
| `skills/preload/` | The skill that reads the handover at the start of the next session, checks the ledger and writes the session-start note. |
| `no-fossils.md` in each skill folder | The procedure. It holds every rule. The two copies are identical, so each skill works on its own. |
| `examples/` | One invented cycle: a session-start note, the handover written from it, and the next session-start note. |

## Install

1. Install the two skills. Either run the skills installer in your project:

   ```bash
   npx skills add maximumaliens/no-fossils
   ```

   or copy the `skills/deload` and `skills/preload` folders into your project's skills
   folder by hand. For Claude Code that is `.claude/skills/`. Each folder carries its own
   copy of the procedure, so there is nothing else to copy.
2. Create `docs/no-fossils-settings.md` in your project with your answers:

   ```markdown
   # NoFossils settings

   - **The owner**:
   - **The tracker**:
   - **Who files tracker entries**:
   - **The main branch**:
   - **The handover folder**: `docs/`
   ```

   The **Project settings** section of `no-fossils.md` explains each line and gives a
   worked example for GitHub Issues. Without this file the skills still run, on cautious
   defaults, and say that it is missing.

Keep your answers in that file and not in `no-fossils.md`: updating the skills replaces
the procedure file.

Install on your main branch. A branch created before the install has no skill files, so
`/deload` and `/preload` are unknown commands there until you merge or rebase it.

Handovers and session-start notes are written to `docs/`. Whether you commit them is up to
you.

## Use

- **At the end of a session:** type `/deload`. Optionally add what the next session is for.
- **At the start of the next session:** type `/preload`. Optionally add a handover path and
  the task for this session.

The very first `/deload` has no session-start note to start from. It says so in its first
line, and the ledger begins with whatever that session left open.

### A VERY IMPORTANT TIP! /clear after preload

Preload reads two long files and runs one lookup per open item. All of that stays in the
session's context, although its only lasting product is the session-start note. On the
originating project a preload used about 75,000 tokens, sometimes more.

To get that back: when preload has reported, clear the session (`/clear` in Claude Code),
then begin your task by pointing the agent at the new session-start note. Give any
correction to the preload before you clear, so it is written into the note's Corrections
section.

## The example

Read the three files in `examples/` in date order. The handover contains one deliberate
mistake: it leaves out a row. The second session-start note shows preload doing its four
jobs:

- confirming a finished row on evidence, so it can leave;
- letting a row go because the tracker now holds it;
- catching the row the handover dropped, and keeping it;
- recording a row as unresolved where it could not check.

## Status

This is an early public release. The rules have had months of daily use on one project. The
generic wording in this repository is newer. It has been run through three full cycles in
scratch projects, and reports of where it is unclear are welcome as issues.

## Credit

The first version of the writing skill began as a local adaptation of the `handoff` skill in
Matt Pocock's skills collection (**[mattpocock/skills](https://github.com/mattpocock/skills)**). Two ideas were borrowed from the `baton` skill by `blader` (**[blader/baton](https://github.com/blader/baton)**):
a short summary at the top of each handover, and recording a current lean beside each open
question. No text from either is included here.

## Licence

MIT. See `LICENSE`.
