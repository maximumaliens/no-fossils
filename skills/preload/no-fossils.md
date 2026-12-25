# NoFossils: handovers and the ledger

A handover lets a fresh agent continue **this session's** work. It is written from the
conversation, not from the repository. It guards against two failures, both seen on the
project this procedure came from. First: outstanding items were copied forward through three
handovers without re-examination, and four of them were already dead. Second: items a
session had not touched were left out of its handover and vanished from the record while
still open. The cure for both is the **ledger**: the session-start note's table of
outstanding items. Every row on it carries a verdict from direct evidence at each preload,
and a row leaves the ledger only as done, closed by the owner, or held by the tracker.
Silence is not a verdict.

Two ends, one procedure. `/deload` writes a handover at the end of a session; `/preload`
reads one at the start and writes the **session-start note**. This document owns scope,
location, naming, layout and labels for both; where a skill's text differs, this document wins.

Each skill writes one file: `/deload` the handover, `/preload` the session-start note.
Neither changes anything else. Filing a tracker entry, committing, cleaning up, or acting on
an open item needs the owner's word first.

## Project settings

A project's own answers live in `docs/no-fossils-settings.md` in that project, not in this
file. An installer update replaces this file, and both skills carry a copy of it, so
anything written here would be lost or would have to be written twice.

The settings file answers five things. The rest of this document refers to them by role.

- **The owner**: the person who makes decisions, gives corrections and closes items. Where
  this document says "the owner", an agent never stands in.
- **The tracker**: the project's permanent list of issues and tasks. It can be an issue
  system or a file in the repository. The settings name it and say how an entry is cited
  (an issue number and URL, or an entry ID and line).
- **Who files tracker entries**: whether the agent may open entries itself or whether only
  the owner does. The procedure works either way.
- **The main branch**: the branch that finished work lands on.
- **The handover folder**: `docs/` by default. Where it differs, the paths below change
  with it.

The settings file has this shape:

```markdown
# NoFossils settings

- **The owner**:
- **The tracker**:
- **Who files tracker entries**:
- **The main branch**:
- **The handover folder**: `docs/`
```

Where the file is missing, or a line in it is blank, the skill says so in its report and
uses these defaults: the owner is the person in the session; no tracker is named, so no row
leaves as held by the tracker; the agent asks before it files anything; the main branch is
the repository's default branch; the handover folder is `docs/`.

### Example: GitHub Issues as the tracker

- **Citing an entry**: the issue number and its URL, such as `#41`.
- **One lookup per row**: `gh issue view <number> --json state,stateReason,title,body`.
  A row's lookup reads that one issue and nothing else.
- **Held by the tracker**: an open issue whose title, body and comments carry everything
  the row says, including what remains to be done or decided.
- **Done**: an issue closed as completed, or the commit or pull request that closed it.
- **Superseded**: an issue closed as not planned. That is the owner's closing decision.
- **Access**: the agent needs the `gh` tool installed and signed in, and network access.
  Where it has neither, a tracker lookup is recorded as **unresolved** with that reason. It
  is never guessed.

## What the ledger holds

The ledger holds what has no other home: time-bound steps, decisions not yet in the tracker,
unfiled items, cleanup awaiting the owner's word, questions for the owner, and records that
are wrong or stale and need correcting.

A row is **held by the tracker** when a tracker entry carries everything the row says,
including what remains to be done or decided. Such a row leaves the ledger and the tracker
carries it. A row that says more than the tracker does (a decision, a date, a finding, or a
correction the entry lacks, including "this entry's text is stale") stays on the ledger
until the tracker says it too. When one lookup cannot show that the entry carries all of it,
the row stays. Reason: one preload on the originating project carried 88 rows, closed none,
and found that 25 of them were backlog the tracker already held.

Every row carries a short ID, such as `A3`. The agent gives the ID where the row first
appears: in the handover that raises it, or in the preload that finds it. An ID is never
changed and never reused, even after its row has left. Handovers and notes cite a row by
its ID together with its plain-language name, and preload matches rows across ledgers by
ID, not by wording.

The ledger is an interim record, not a permanent one. Its length shows how much is waiting
for a permanent home. It shrinks when items are filed, decided or finished, never because
a session stopped mentioning them.

## Procedure

1. **Fix the starting point.** This session's session-start note (`docs/session-start-*`,
   written by `/preload`), including its Corrections section. If none was written, the
   opening response after reading the previous handover plus every correction the owner made
   to it. If neither is in reach (compacted away, or the session began without a handover),
   the handover's first line says so.
   Done when the starting point is named in the file.

2. **Scope the narrative to this session; carry the whole ledger.** The narrative sections
   (work done, decisions, corrections, failed approaches) hold only what happened here,
   including agreed plans whose implementation never started. The ledger is different: every
   row of this session's session-start note (step 1) is placed in the handover. A row this
   session finished goes under work done; a row the owner closed goes under decisions; every
   other row goes under unfinished work with its preload verdict, marked *untouched* where
   this session did nothing to it. Items this session raised join the ledger there too,
   except an item the tracker already holds (see *What the ledger holds*): it does not become
   a row, and goes under work done with its tracker reference. When no note exists, the
   previous handover's unfinished list is the ledger.
   Done when every narrative item traces to a turn of the conversation and every ledger row
   is placed, none omitted.

3. **Gather evidence already in hand.** The conversation, test results already produced, and
   the artifacts this session wrote or read, which may be reread to quote or check them.
   Permitted reads for the repo-state block: current branch, HEAD, unpushed count,
   `git status`, `git worktree list`. New investigation (re-running suites, opening tracker
   entries the session did not use, diffing the repo) is out of scope; a handover reports the
   need rather than performs it: as a ledger row when it is an open item, or as *unverified*
   at the claim it limits.
   Done when every source cited was already part of the session or is one of those reads.

4. **Write the file** to the location, name and layout below.

5. **Label selectively.** Mark hypotheses, unverified or stale information, agent
   suggestions, and preparation findings with the vocabulary below; confirmed facts and the
   owner's decisions read unmarked. Anything found while preparing the handover, rather than
   during the session, goes in its own section.

6. **Cross-check** the draft against the conversation for unfinished plans, agreed next
   steps and the owner's latest corrections. It also re-reads the files this session edited
   for markers the session wrote saying work is unwritten or unfinished (a `TODO`, a stub, a
   comment such as "not yet written"). Each one is an open item unless a row already covers
   it. Each thing the re-read finds goes in one of three places. An open item becomes a
   ledger row under unfinished work. A claim the session could not check is marked
   *unverified* where it is made, saying what was not read or run. A question for the owner
   goes under unresolved questions. There is no separate list of gaps.
   Done when nothing the re-read found is left outside those three places.

7. **Report the path.** The owner decides whether the file is committed.

## Location and name

`docs/handover-<YYYY-MM-DD>-<topic-slug>.md`, local date of writing, slug of two to six
words naming what the session did. Look at the newest one or two files in `docs/handover-*`
for layout only. Outstanding items reach the new handover through this session's ledger
(procedure step 2), never by copying from an older handover.

## Layout

Sections in this order; omit an empty one. Actionable continuity first, chronology last.

1. Title: `# Handover — <project>, <slug in words> (<date range>)`.
2. **Summary**: one to three sentences saying what the session did, where the work stands,
   and the single next action.
3. **Written for** and the starting point (procedure step 1), by path when it is a
   session-start note. Note any tool that was unavailable. The opening block also states,
   when they exist, the **Top priority** (the owner's standing decision, with its date) and the
   **Time-bound** steps with their dates.
4. **Goal** the session was working toward.
5. **Repo state at write**: branch, HEAD, unpushed count, tree cleanliness, worktrees.
6. **The owner's requirements and corrections**, in the owner's wording where it matters.
7. **Work done**, with test results as recorded, and the files touched.
8. **Decisions by status**: approved (with date), tentative, deferred, rejected. Each with
   its rationale and dependencies.
9. **Unfinished work and next steps**, in order: every ledger row still open or unresolved,
   each with its preload verdict and *untouched* where this session did nothing to it, agreed
   plans not yet started, and the items this session raised.
10. **Unresolved questions** for the owner. Each may carry the agent's current lean, marked
    as an agent suggestion, so the owner can answer with one word.
11. **Failed approaches**, with the lesson.
12. **Found while preparing this handover**, kept apart from what the session discussed.
13. **Suggested skills** for the next session.
14. **Pointers** to artifacts; reference by path rather than restating (specs, tracker
    entries, decision records, commits, diffs).

## Labels

- **Confirmed** (unmarked): supported by evidence observed in the session, or by the owner's
  explicit decision. An assertion in an agent-written artifact is not enough on its own.
  Report test results as historical observations. Include counts, commit or working-tree
  state, and date where recorded; mark missing details as unknown without further
  investigation.
- **Hypothesis**: inferred, not observed. Say what would confirm it.
- **Agent suggestion**: marked, so it never reads as the owner's decision.
- **Unverified** or **stale**: carried without re-checking, or older than the session. Also a
  claim this session could not check; say what was not read or run.
- **Untouched**: a ledger row this session did nothing to, carried with the verdict and
  evidence its preload recorded. Neither stale nor confirmed by this session.
- **Preparation finding**: discovered while writing the handover.

Redact credentials and personal data.

## Preload

`/preload [path]` runs at the start of a session. It reads, checks and records; it starts no
inherited task.

1. **Select and read.** The handover at the given path, otherwise the newest
   `docs/handover-*.md` by the date in its name. Read it in full before any repo read. Then
   read the ledger it was written from: the session-start note its starting point names
   (procedure step 1), or, when its first line says no note existed, the previous handover's
   unfinished list.
   Done when the handover's repo-state block, next steps and the owner's corrections are in
   hand, and so is the previous ledger.

2. **Repo state now.** The five reads (current branch, HEAD, unpushed count, `git status`,
   `git worktree list`), compared with the handover's repo-state block. Drift (HEAD moved,
   a branch gone, unpushed count changed, tree dirty) is reported item by item.
   Done when every field of the handover's block has a "same" or a "changed to" beside it.

3. **Bounded review of the ledger.** The ledger at preload is the union of the handover's
   unfinished and next lists, its unresolved questions and the previous ledger's rows. For
   each item, one lookup against direct evidence that answers done, superseded (the owner's
   closing decision included), held by the tracker (evidence: the tracker reference), or
   still open: a commit on the main branch, a branch's merge state, a file's presence, a
   named tracker entry's status. One lookup per item; a lookup that would mean re-running a
   suite, reading into tracker entries the handover does not name, or more than a minute of
   digging is recorded as **unresolved** with the reason. A previous-ledger row the handover
   does not carry is reviewed like any other and marked *omitted by the handover*, so the
   drop is visible and the row stays on the ledger. Done when every item in the union carries
   one of the five verdicts (done, superseded, held by the tracker, still open, unresolved)
   and its evidence or reason. Rows with the first three verdicts leave the ledger.

4. **Direction.** If the invocation names the task for this session, record it as the
   direction. If it does not and the handover's next steps make the task unambiguous, record
   that. Otherwise write the question for the owner. A direction, supplied or inferred, is
   context for the note: it authorises no implementation, planning or research.
   When the note ends with a question, the question names the top priority beside whatever
   else it offers.
   Done when the note has a direction or a question, never both.

5. **Write the session-start note** to `docs/session-start-<YYYY-MM-DD>-<slug>.md`, local
   date of writing, slug naming the direction. Sections in this order:
   1. Title: `# Session start — <project>, <slug in words> (<date>)`, and the handover read,
      by path. The opening also carries the top priority and the time-bound steps from the
      handover.
   2. **Repo state now** and drift (step 2).
   3. **Outstanding items reviewed** (step 3): one row per item with its ID (see *What
      the ledger holds*), a plain-language line saying what it is and what remains to be done or decided,
      the verdict, and the evidence or reason. The plain-language line is written from the
      evidence step 3 already gathered; it never prompts a further lookup. This table is the
      ledger the next handover carries (procedure step 2); rows marked *omitted by the
      handover* keep the mark. A row that first appears at this preload is marked *new*. A row whose
      verdict differs from the previous ledger's shows the previous verdict beside the new
      one. These two marks describe this preload only; the next handover does not carry
      them. Rows leaving at this preload (done, superseded, held by the
      tracker) are listed once in their own table with their evidence and are not carried
      again.
   4. **Direction** or **question** (step 4).
   5. **Corrections**: empty at write. The owner's corrections during the session are
      appended here as they arrive, each dated. Nothing else is appended: progress belongs in
      the next handover, so the starting record stays a starting record.

6. **Report the path and stop.** The reply names the note's path and then gives, in this
   order: the top priority; the time-bound steps; drift; what changed since the last preload
   (rows that left and why, rows whose verdict changed, new rows); the direction or question.
   It does not list unchanged rows; the full table is in the note. Everything in the reply
   is read from the note: the reply states nothing the note does not carry. A row ID never appears
   without its plain-language name. The preload checks above and the saved note are the
   whole of the skill's work. Await the owner's next instruction; the direction recorded in
   step 4 is not that instruction.

The labels above apply. A verdict from step 3 is confirmed only when its evidence is a direct
observation; "the handover says so" is the handover's claim, not evidence.
