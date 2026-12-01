SQLite persistence, commit-watermark acknowledgement, LTX replication,
failover, and object-storage restore entries for `podrepl`.

# T-002: Commit-watermark coalescing SQLite writer and fail-closed receive store (GitHub #1)

**Source:** GitHub #1
**Category:** feature
**Milestone:** M1
**Priority:** P2
**Effort:** M
**Status:** open

## Problem

A replica receiving changesets over a slow or intermittent link must
acknowledge a write only after SQLite commits it durably, while keeping
reads and incoming writes responsive when disk I/O or another SQLite
connection stalls. Applying each write under a shared index lock stalls
readers during `fsync`; acknowledging on receipt loses data on crash;
waiting until no writes are pending starves acknowledgements under steady
load.

GitHub #1 (restated from `sqlpxc/airhand` at `3c5f86326a6624446e0170823265c398d560d6f6`, MIT) defines the receive-store pattern:

* Keep an authoritative in-memory index paired with a dedicated SQLite
  writer thread.
* Assign each accepted write a monotonic sequence counter (`queued`) and
  record dirty entries without touching disk.
* The writer drains the dirty batch and `upto = queued`, commits one
  SQLite transaction, and publishes `committed = max(committed, upto)`
  via a watch channel.
* Callers wait for `committed >= target` outside every lock (`acked(seq,
  timeout)`), so later writes never delay an earlier barrier.
* On commit failure (such as a locked database), restore uncommitted
  entries unless superseded by newer writes and retry after a short
  backoff while reads continue from memory.
* Fail closed on startup when a configured database cannot open, is
  corrupt, has a schema version newer than the binary, or is a directory.
  Allow memory-only mode only by explicit flag.
* Document the SQLite WAL `synchronous` choice (`NORMAL` vs `FULL`) and
  forced-exit loss window. Evaluate whether key coalescing applies to
  metadata/state tables while ordered LTX frames remain append-only.

## Premise

* Read: `GitHub #1` (restated airhand design note and acceptance
  criteria).
* Unverified: whether key coalescing fits LTX changeset frames directly
  or applies only to state/metadata indexes alongside an ordered frame
  log. Measure and record the decision before `T-003`.

## Approach

Implement the persistence store module with:

1. Lock-free watermark barrier (`tokio::sync::watch` or equivalent) taken
   inside the index lock and awaited after releasing the lock.
2. Dedicated writer thread committing batches in a single SQLite
   transaction, restoring failed batches without overwriting newer keys,
   and draining on clean shutdown.
3. Fail-closed open checks for corrupt files, directories, and newer
   schema versions, plus an explicit memory-only option.
4. Table-driven and fault tests matching the acceptance criteria:
   continuous writer thread for 300 ms does not delay an earlier barrier;
   external SQLite write lock keeps `accept` under 100 ms, reads from
   memory, `acked` false until unlock then true; corrupt/newer-schema/dir
   open fails without modifying the file; simulated crash before commit
   produces no ack and no persisted row; 10,000 burst writes across 100
   keys coalesce to at most 100 rows per batch.

## Prove

```sh
cargo test --workspace --all-features -- watermark
```

## Start condition

`T-001` is done.

# T-003: Continuous LTX-style SQLite replication, failover, and object-storage restore for cfb A-X-11 (GitHub #2)

**Source:** GitHub #2
**Category:** feature
**Milestone:** M2
**Priority:** P3
**Effort:** L
**Status:** open

## Problem

Self-hosted Workers runtimes (`origin` nodes under cfb ask `A-X-11`,
moved from `PodUtils/podcrates#35`) need continuous replication of SQLite
databases (D1, KV, and Durable Object state) between nodes and to object
storage over outbound port 443, LTX-style, with a single writer and
failover.

Required CLI and acceptance from `GitHub #2`:

* CLI interface: `podrepl run --db PATH --peer ... --sink ...`,
  `podrepl restore`, and machine-readable status JSON (including progress
  age fields consumable by `podstat`).
* Transport: outbound port 443 only, reusing `PodUtils/podcrates`
  transport and identity crates (`pod-tls`, `pod-proxy`, `pod-ws`,
  `pod-relay`, `pod-identity`).
* Single writer with explicit failover: killing the writer lets a
  follower take over with measured, bounded write loss.
* Object-storage sink and restore: restoring from object storage matches
  the last committed checkpoint verbatim.

## Premise

* Read: `GitHub #2` (cfb ask `A-X-11`, P3, moved from
  `PodUtils/podcrates#35`) and `GitHub #1` (commit-watermark receive
  store).
* Not measured: LTX frame encode/decode crates (`ltx` or pure-Rust LTX
  implementation) static musl footprint and failover latency.

## Approach

1. Design and implement LTX page-frame capture from SQLite WAL, checksum
   verification, and incremental shipping to peer replicas and S3-compatible
   object storage over outbound 443 using `PodUtils/podcrates` TLS/proxy
   primitives.
2. Integrate `T-002`'s commit-watermark barrier so primary nodes advance
   confirmed watermarks and drop buffers only after replica/sink commit.
3. Implement single-writer lease/fencing and follower promotion, plus
   `podrepl restore` from object-storage LTX snapshots and segments.
4. Expose `podrepl run --db PATH --peer ... --sink ...`, `podrepl
   restore`, and `--json` status reporting oldest unacknowledged frame
   age for `podstat`.
5. Prove with offline integration tests using loopback object-storage
   and peer stand-ins: kill writer, promote follower, verify bounded loss
   and byte-exact checkpoint restore.

## Prove

```sh
cargo test --workspace --all-features -- repl
```

## Start condition

`T-002` is done.
