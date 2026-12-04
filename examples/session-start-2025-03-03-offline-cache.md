# Session start — Tidewatch, build the offline cache (2025-03-03)

> Invented example. Tidewatch is a made-up tide-table app; every commit, issue and date
> here is fictional. This is the note the example handover was written from.

Handover read: `docs/handover-2025-02-28-station-search-rewrite.md`.

**Top priority** (the owner's standing decision): the offline cache ships before anything else.
**Time-bound:** the tide-data API key expires 2025-03-20 (row T1).

## Repo state now (2025-03-03, 09:10) and drift

| Field | Handover said | Now |
|---|---|---|
| Branch | `main` | same |
| HEAD | `4c1d9e2` | same |
| Unpushed | 0 | same |
| Tree | clean | same |
| Worktrees | one | same |

## Outstanding items reviewed

| # | Item | Verdict | Evidence or reason |
|---|---|---|---|
| T1 | **Tide-data API key expires 2025-03-20.** The owner must renew it; nothing for an agent to do. | still open | `config/keys.example` still names the old key's expiry date |
| A1 | **Station search returns duplicates.** A fix was agreed but not started. | still open | no commit on `main` touches `search/dedupe.py` since the handover |
| A2 | **Offline cache for tide tables.** Design approved; no code yet. | still open | no `offline-cache` branch exists |
| B1 | **Timezone label is wrong for stations across the date line.** Found last session, not filed. | still open (unfiled) | no tracker issue mentions the date line |
| B2 | **Does export need CSV as well as JSON?** Question for the owner, unanswered. | still open (question) | no answer in the previous note's Corrections |
| C1 | **Was the staging server restarted after the config change?** | unresolved | needs a read on the staging host, which this session cannot reach |

No rows left the ledger at this preload.

## Direction

Build the offline cache (row A2), as the owner named in the invocation.

## Corrections

- 2025-03-03: the owner asked for the duplicates fix (A1) to go first, because it is small.
