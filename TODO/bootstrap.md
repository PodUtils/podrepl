Repository bootstrap, workspace scaffolding, CI gates, manual, lab, and
installer tasks for `podrepl`.

# T-001: Bootstrap podrepl workspace, static musl CI, release workflows, manual, lab, and installer

**Source:** Skeleton setup (2026-12-01)
**Category:** chore
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

`podrepl` has no Cargo workspace, no `podrepl-todo` CLI wrapper, no
static musl CI workflow, no `cargo deny` check, no release and dedicated
publish workflow (`crates-io = false`), no `pod-manual` command model, no
`pod-lab` profile checks, and no POSIX installer from
`PodUtils/podcrates`.

## Premise

* Read: `AGENTS.md`, `docs/decisions.md`, and `PodUtils/podcrates` at
  `v0.86.0` (`22d1a7557c982b8eb5bef5b8c0e030f5ac54f6ef`).
* `PodUtils/podcrates` provides `pod-todo`, `pod-core`, `pod-manual`,
  `pod-lab`, `pod-release`, `PodUtils/podcrates:scripts/check-static.sh`,
  `PodUtils/podcrates:scripts/check-workflows.py`, and the POSIX
  installer core.
* Not measured: musl static build times for bundled SQLite on target
  architectures.

## Approach

Create the Rust workspace (edition 2024, `rust-toolchain.toml`,
`rustfmt.toml`, `deny.toml`) with `podrepl-todo` calling `pod_todo::main`
and a skeleton `podrepl` binary crate wired to `pod-manual` and
`pod-core`. Pin `PodUtils/podcrates` dependencies by git tag `v0.86.0` (or
latest tag). Add CI workflows for fmt, clippy, tests, static musl check,
`cargo deny`, workflow lint, release (`SHA256SUMS`,
`SHA256SUMS.sigstore.json`, `release-index.json`,
`ghcr.io/podutils/podrepl`, POSIX installer), and dedicated publish
workflow with `crates-io = false`.

## Prove

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo todo check
```
