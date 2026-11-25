# Descriptor metadata port: release-alignment report

## Scope and pinned sources

This port evaluates **snapshot restoration**, not arbitrary wallet recovery. Metadata records `last_revealed` and derivation indexes with historical transaction outputs. Those indexes are not BDK's temporary `mark_used()` reservations and are not limited to currently unspent outputs. Sparse restoration retains the logical frontier and materializes the configured lookahead plus snapshot-known outputs. No post-snapshot discovery, dense sync fallback, on-demand discovery materialization, or new metadata fields are implemented.

| Repository | Upstream release / commit | Port branch / current code commit |
|---|---|---|
| `bdk` | `chain-0.23.4` / `5dc6e959379982a1661e8f57c3ee7af334627ca5` | `research/sparse-keychain-restoration-chain-0.23.4` / `8ce24550f48f3818fa33cc73780c67e730b34f97` |
| `bdk_wallet` | `wallet-3.2.1` / `1e3fedf6111cca5c8f6c350294832661c4e0b6ed` | `research/spk-benchmark-v2-wallet-3.2.1` / `2787696c11ee59d5eae627e1f619cfe983954128` (code port before this report commit) |

The two port worktrees are siblings. Wallet and benchmark manifests explicitly patch `bdk_chain` and `bdk_core` to the release-based chain port; the checked-in standalone lockfile resolves chain 0.23.4 and core 0.6.4. The exact chain port is also available as `../../descriptor-metadata-port-artifacts/bdk-chain-snapshot-port.bundle`; it requires the upstream chain tag as a prerequisite.

## Migration summary

- Chain changes were ported in two commits: sparse `KeychainTxOutIndex` state/API/tests, followed by SQLite schema v2/v3 persistence. Release per-keychain frontier-aware full-scan behavior, `SpkIterator` overflow fixes, and upstream chain code remain intact.
- Wallet changes add `SpkMetadata`, the dense reference application, sparse snapshot application, metadata-assisted snapshot sync, encoding/decoding, and targeted tests. The release update-verification and wallet changeset/persistence paths were kept. A test confirms temporary reservations are not exported as historical output indexes.
- The original Criterion fixture matrix, IDs, batching, structural assertions, and timer boundaries were transplanted without scenario changes. The standalone `Cargo.lock` was recorded. Release-compatible dev clients are pinned (`bdk_electrum 0.24.1`, `bdk_esplora 0.22.3`) to avoid testing against clients that do not include the chain release's scan behavior.
- No article draft was found in the inspected repositories; no article was edited.

## Validation so far

Run with the wallet's pinned toolchain file (`rustc 1.96.0`, `cargo 1.96.0`, host `aarch64-apple-darwin`):

| Command / check | Result |
|---|---|
| `cd bdk_chain-0.23.4 && cargo test -p bdk_chain --features rusqlite --lib` | 12 passed |
| `... cargo test -p bdk_chain --features rusqlite --test test_keychain_txout_index` | 24 passed |
| `... cargo test -p bdk_chain --features rusqlite --test test_indexed_tx_graph sparse_restored_high_index_recognizes_only_materialized_outputs` | 1 passed |
| `... cargo test -p bdk_chain --features rusqlite --test test_indexed_tx_graph -- --skip relevant_conflicts` | 4 passed, 1 skipped (environment-incompatible test) |
| `cd bdk_wallet-3.2.1 && cargo check --features 'rusqlite file_store test-utils elias-fano'` | passed |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' --lib` | 196 passed, 3 ignored |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' test_spk_metadata` | 24 passed |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' sparse` | 3 passed |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' test_apply_spk_metadata` | 3 passed |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' --test persisted_wallet sparse_spk_metadata_persists_before_sync` | 1 passed |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' --test wallet test_next_unused_address` | 1 passed |
| `... cargo test --manifest-path descriptor_research/Cargo.toml` | 8 fixture tests passed |
| `... cargo bench --manifest-path descriptor_research/Cargo.toml --no-run` | compiled benchmark executable |

The complete initial chain test command hit the host architecture limitation: the upstream `relevant_conflicts` test tries to execute an x86_64 `bitcoind` fixture and fails with `Bad CPU type in executable (os error 86)` on this ARM Mac. The targeted graph tests excluding that fixture pass. This is an environment limitation, not a sparse test failure. `cargo fmt --all -- --check` passed for both worktrees (stable rustfmt warned that repository nightly-only formatting options are ignored); targeted `cargo clippy` on `bdk_chain` and `bdk_wallet` passed with `-D warnings`.

## Benchmark protocol and comparability

The harness keeps its two distinct measurements:

1. `restore/tail`: starting index construction excluded via Criterion batched setup; times sparse versus dense indexer restoration.
2. `recovery/density`: fresh wallet construction, synthetic-history lookups, and output-update application are timed for metadata-assisted snapshot handling versus descriptor-only stop-gap discovery.

Fixtures remain `LR=100,000`, lookahead `20`, stop-gap `10`, densities `1/5/10/25/50/75/100%`, with the existing bounded/unconstrained profiles. Bounded 1%/5% remain not applicable. Unconstrained stop-gap cases below 100% can be incomplete and are not speedup comparisons. The equal 100% fixtures are not independent. These are deterministic in-memory TxOut fixtures, not live chain synchronization, full-transaction signature validation, or proof of network recovery performance.

The checked-in Criterion defaults are 1 s warm-up / 1 s measurement / 10 samples. The historical report describes an override of 5 s / 300 s / 10, but the original invocation and source of every archived `base`/`new` artifact are not independently established. A release-port run was started with the documented historical override, a fresh `CRITERION_HOME`, and a separate run directory, then interrupted by the user during the first benchmark's sample collection. No benchmark case completed; the new Criterion directory is empty and no new timing or structural CSV is reportable. Historical artifacts under the original worktree remain untouched. Any future result with changed dependency resolution, host, or sampling configuration must be labeled not strictly comparable; partial stop-gap recovery is never described as a speedup over complete restoration.

**Interrupted-run record:** `20261125T195422Z`; intended command: `CRITERION_HOME="$PWD/descriptor_research/target/runs/20261125T195422Z/criterion" cargo bench --manifest-path descriptor_research/Cargo.toml --bench descriptor_metadata -- --warm-up-time 5 --measurement-time 300 --sample-size 10`; Rust 1.96.0 / Cargo 1.96.0, optimized bench profile, Apple ARM64; stopped during the first 300-second sample collection. This is not a result set. No source revision, fixture, timed boundary, dependency, or Criterion setting was changed for the attempted run.

## Deferred limitations and follow-ups

- This contract restores only the supplied snapshot. It intentionally does not discover outputs at previously unknown indexes or reconcile later activity. The tests assert only recognition/indexing for outputs explicitly included in metadata.
- Wallet snapshot sync queries known-used SPKs; it is not a general revealed-range or full-wallet sync. Consumers needing future discovery must choose an explicit later workflow.
- Old binary file-store compatibility for the expanded serialized chain changeset was not claimed or redesigned. SQLite schema migration and wallet SQLite reload are the validated persistence path.
- Sparse snapshot knowledge is monotonic. A known-used index cannot be converted back into a temporary unused reservation by `unmark_used()`; that is consistent with the snapshot's historical-output meaning and differs from address reservation semantics.
- The harness's structural CSV uses a fixed path inside its own target directory. Do not run concurrent benchmark jobs in the same checkout; each run must keep an isolated worktree/target and Criterion home.

## Blogpost impact

Keep claims explicitly about **restoring exact supplied descriptor metadata**, not recovering arbitrary wallets or detecting activity omitted from that metadata. Define “used” as historically observed transaction outputs, not unspent outputs or temporary address reservations. State that results use synthetic in-memory TxOut fixtures and compare complete recovery only for bounded cases where stop-gap reaches every used index; the unconstrained cases below 100% can terminate incomplete. Report the release-pinned rerun separately from historical timings and do not claim changes in speed are caused solely by sparse restoration until dependency, host, and measurement differences are controlled.
