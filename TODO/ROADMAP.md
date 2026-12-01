# Roadmap

The milestones of `podrepl`, in order. Open work is recorded in `TODO/`.

## M0: Bootstrap

Create the Rust workspace (edition 2024), `podrepl-todo` member crate,
static musl CI, dependency audit, release and publish workflows
(`crates-io = false`), `pod-manual`, `pod-lab`, and POSIX installer
(`T-001`).

## M1: Commit-watermark SQLite writer

Implement the single-writer coalescing SQLite persistence engine with
monotonic commit watermarks waited outside every lock, locked-database
retry, and fail-closed database startup (`T-002`).

## M2: Continuous replication and failover

Implement LTX-style continuous SQLite replication between nodes and to
object storage over outbound port 443, single-writer failover with
measured bounded write loss, `podrepl run`, `podrepl restore`, and status
JSON for cfb ask `A-X-11` (`T-003`).

## M3: Release and QA

Verify static musl binaries in `pod-lab` host profiles, run blind QA, and
publish the first beta with `SHA256SUMS`, `SHA256SUMS.sigstore.json`,
`release-index.json`, POSIX installer, and `ghcr.io/podutils/podrepl`.
