# Index

Each entry of the work record, one row each, sorted by id. The entry is in
the area file that its row links.

`TODO/PROGRESS.md` has the only work order. `TODO/RULES.md` gives the
rules of the record. `TODO/issues.md` maps each GitHub issue to its
entries.

## Values

**Priority.**

- **P0**: correctness fails, data is lost, or the process stops.
- **P1**: foundation or blocking work.
- **P2**: core feature or design requirement.
- **P3**: follow-on capability or ask.

**Effort.** S is less than one day. M is some days. L is one week.

**Status.** `open`, `partial`, `blocked`, or `done` (`TODO/RULES.md`).

**Milestone.** `M0` to `M3`, as in `TODO/ROADMAP.md`.

**Category.** `defect`, `feature`, `measurement`, `release`, `chore`,
`research`, or `docs`.

## Entries

**3 entries: 3 open, 0 partial, 0 blocked, 0 done.**

| Priority | open | partial | blocked | done | total |
| --- | --- | --- | --- | --- | --- |
| P0 | 0 | 0 | 0 | 0 | 0 |
| P1 | 1 | 0 | 0 | 0 | 1 |
| P2 | 1 | 0 | 0 | 0 | 1 |
| P3 | 1 | 0 | 0 | 0 | 1 |
| **All** | 3 | 0 | 0 | 0 | 3 |

| ID | Priority | Effort | Milestone | Category | Status | Item |
| --- | --- | --- | --- | --- | --- | --- |
| [T-001](bootstrap.md) | P1 | M | M0 | chore | open | Bootstrap podrepl workspace, static musl CI, release workflows, manual, lab, and installer |
| [T-002](replication.md) | P2 | M | M1 | feature | open | Commit-watermark coalescing SQLite writer and fail-closed receive store (GitHub #1) |
| [T-003](replication.md) | P3 | L | M2 | feature | open | Continuous LTX-style SQLite replication, failover, and object-storage restore for cfb A-X-11 (GitHub #2) |
