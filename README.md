# podrepl

Continuous SQLite replication between nodes and to object storage over
outbound port 443, with a single writer, bounded failover, and honest
commit-watermark acknowledgements. `podrepl` provides durable replicated
state for self-hosted Workers runtimes (D1, KV, and Durable Object state)
in `PodUtils`.

## Status

Skeleton: design and work record only; no release exists (`T-001` to
`T-003`).

## Planned capabilities

* **Commit-watermark coalescing SQLite writer (`GitHub #1`, `T-002`):**
  an authoritative in-memory index paired with a dedicated SQLite writer
  thread that commits coalesced batches, publishes a monotonic commit
  watermark outside every lock, retries locked-database errors without
  stalling reads, and fails closed on corrupt or newer-schema databases.
* **Continuous LTX-style replication and failover (`GitHub #2`, `T-003`):**
  continuous SQLite replication between nodes and to object storage over
  outbound port 443 (`podrepl run --db PATH --peer ... --sink ...`),
  single-writer failover with measured bounded write loss, point-in-time
  restore (`podrepl restore`), and machine-readable status JSON
  (cfb ask `A-X-11`).
* **Static single-binary delivery (`T-001`):** statically linked musl
  binary on Linux with `pod-manual` help and manpages, `pod-lab` host
  verification, a hermetic POSIX installer, `SHA256SUMS.sigstore.json`,
  and `ghcr.io/podutils/podrepl`.

## Relationship to PodUtils

* `PodUtils/podcrates`: supplies shared `pod-*` crates pinned by git tag
  (`v0.86.0` as of 2026-12-01), including `pod-core`, `pod-todo`,
  `pod-manual`, `pod-lab`, `pod-release`, `pod-tls`, `pod-proxy`,
  `pod-ws`, `pod-relay`, `pod-identity`, `pod-session`, and `pod-testkit`.
* Key sibling repositories: `podnet` (egress and tunnels), `podssh`
  (node transport), `podnode` (host agent), `podstat` (liveness and
  replication-stall monitoring), `podsnap` (backup snapshots), and `pods`
  (umbrella installer).

## Documents

* [AGENTS.md](AGENTS.md)
* [docs/HANDOFF.md](docs/HANDOFF.md)
* [docs/decisions.md](docs/decisions.md)
* [docs/hosted-sessions.md](docs/hosted-sessions.md)
* [docs/maintenance.md](docs/maintenance.md)
* [TODO/PROGRESS.md](TODO/PROGRESS.md)
* [TODO/ROADMAP.md](TODO/ROADMAP.md)
* [SECURITY.md](SECURITY.md)

## License

0BSD ([LICENSE](LICENSE)).
