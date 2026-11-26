# Descriptor metadata port: release-alignment report

## Scope and pinned sources

This port evaluates **snapshot restoration**, not arbitrary wallet recovery. Metadata records `last_revealed` and derivation indexes with historical transaction outputs. Those indexes are not BDK's temporary `mark_used()` reservations and are not limited to currently unspent outputs. Sparse restoration retains the logical frontier and materializes the configured lookahead plus snapshot-known outputs. No post-snapshot discovery, dense sync fallback, on-demand discovery materialization, or new metadata fields are implemented.

| Repository | Upstream release / commit | Port branch / current code commit |
|---|---|---|
| `bdk` | `chain-0.23.4` / `5dc6e959379982a1661e8f57c3ee7af334627ca5` | `research/sparse-keychain-restoration-chain-0.23.4` / `8ce24550f48f3818fa33cc73780c67e730b34f97` |
| `bdk_wallet` | `wallet-3.2.1` / `1e3fedf6111cca5c8f6c350294832661c4e0b6ed` | `research/spk-benchmark-v2-wallet-3.2.1` / `2787696c11ee59d5eae627e1f619cfe983954128` (code port before this report commit) |

The two port worktrees are siblings. Wallet and benchmark manifests explicitly patch `bdk_chain` and `bdk_core` to the release-based chain port; the checked-in standalone lockfile resolves chain 0.23.4 and core 0.6.4. The exact chain port is also available as `../../../descriptor-metadata-port-artifacts/bdk-chain-snapshot-port.bundle`; it requires the upstream chain tag as a prerequisite.

## Migration summary

- Chain changes were ported in two commits: sparse `KeychainTxOutIndex` state/API/tests, followed by SQLite schema v2/v3 persistence. Release per-keychain frontier-aware full-scan behavior, `SpkIterator` overflow fixes, and upstream chain code remain intact.
- Wallet changes add `SpkMetadata`, the dense reference application, sparse snapshot application, metadata-assisted snapshot sync, encoding/decoding, and targeted tests. The release update-verification and wallet changeset/persistence paths were kept. A test confirms temporary reservations are not exported as historical output indexes.
- The original Criterion fixture matrix, IDs, batching, structural assertions, and timer boundaries were transplanted without scenario changes. The standalone `Cargo.lock` was recorded. Release-compatible dev clients are pinned (`bdk_electrum 0.24.1`, `bdk_esplora 0.22.3`) to avoid testing against clients that do not include the chain release's scan behavior.
- No article draft was found in the inspected repositories; no article was edited.

## Validation so far

Run with the wallet's pinned toolchain file (`rustc 1.96.0`, `cargo 1.96.0`, host `aarch64-apple-darwin`):

| Command / check | Result |
|---|---|
| `cd pinned/chain-0.23.4 && cargo test -p bdk_chain --features rusqlite --lib` | 12 passed |
| `... cargo test -p bdk_chain --features rusqlite --test test_keychain_txout_index` | 24 passed |
| `... cargo test -p bdk_chain --features rusqlite --test test_indexed_tx_graph sparse_restored_high_index_recognizes_only_materialized_outputs` | 1 passed |
| `... cargo test -p bdk_chain --features rusqlite --test test_indexed_tx_graph -- --skip relevant_conflicts` | 4 passed, 1 skipped (environment-incompatible test) |
| `cd pinned/wallet-3.2.1 && cargo check --features 'rusqlite file_store test-utils elias-fano'` | passed |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' --lib` | 196 passed, 3 ignored |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' test_spk_metadata` | 24 passed |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' sparse` | 3 passed |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' test_apply_spk_metadata` | 3 passed |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' --test persisted_wallet sparse_spk_metadata_persists_before_sync` | 1 passed |
| `... cargo test --features 'rusqlite file_store test-utils elias-fano' --test wallet test_next_unused_address` | 1 passed |
| `... cargo test --manifest-path descriptor_research/Cargo.toml` | 8 fixture tests passed |
| `... cargo bench --manifest-path descriptor_research/Cargo.toml --no-run` | compiled benchmark executable |

The first full chain test attempt downloaded/executed an x86_64 `bitcoind` and failed with `Bad CPU type in executable (os error 86)`. I inspected `/Users/ybarbara/dotfiles` (the requested `dotfilesZXC` path does not exist); its `bdk-test` wrapper selects native Nix services. Retrying with that wrapper and an isolated target directory selected arm64 Core 32.1, but upstream `relevant_conflicts` still failed during process startup (`Remaining attempts 2`, exit status 256); the underlying service-startup cause was not established. The 4 other graph tests, including sparse high-index recognition, pass. `cargo fmt --all -- --check` passed for both worktrees (stable rustfmt warned that repository nightly-only formatting options are ignored); targeted `cargo clippy` on `bdk_chain` and `bdk_wallet` passed with `-D warnings`.

## Benchmark protocol and comparability

The harness keeps its two distinct measurements:

1. `restore/tail`: starting index construction excluded via Criterion batched setup; times sparse versus dense indexer restoration.
2. `recovery/density`: fresh wallet construction, synthetic-history lookups, and output-update application are timed for metadata-assisted snapshot handling versus descriptor-only stop-gap discovery.

Fixtures remain `LR=100,000`, lookahead `20`, stop-gap `10`, densities `1/5/10/25/50/75/100%`, with the existing bounded/unconstrained profiles. Bounded 1%/5% remain not applicable. Unconstrained stop-gap cases below 100% can be incomplete and are not speedup comparisons. The equal 100% fixtures are not independent. These are deterministic in-memory TxOut fixtures, not live chain synchronization, full-transaction signature validation, or proof of network recovery performance.

The checked-in Criterion defaults are 1 s warm-up / 1 s measurement / 10 samples. The preserved historical Criterion data is `../../../old-unpinned/bdk_wallet/descriptor_research/target/runs/20261014T211640Z/criterion`; its `base`/`new` estimates cover all 36 matching benchmark IDs. The historical report gives a 5 s warm-up / 300 s target / 10 samples, but the original invocation and full environment are not recorded. The accompanying pipeline document names source `ff60f57d` (commit time 2026-10-17), later than the timestamped estimates (2026-10-14), so the historical source-to-result pairing cannot be verified. Treat this as a useful historical comparison, not a controlled before/after attribution.

The release-port matrix completed on 2026-11-26 with the same 5 s / 300 s / 10 settings. Exact command: `CRITERION_HOME="$PWD/descriptor_research/target/runs/20261126T011956Z/criterion" cargo bench --manifest-path descriptor_research/Cargo.toml --bench descriptor_metadata -- --warm-up-time 5 --measurement-time 300 --sample-size 10`. Code revision was wallet `782ece5dbf1e0e314f3760bff5a458ed40d2bf14` plus chain `8ce24550f48f3818fa33cc73780c67e730b34f97`; compiler/cargo 1.96.0, optimized bench profile, Apple M4 Pro / macOS ARM64. `Cargo.lock` SHA-256: `eaf6e6232c3b0306e793896dd6baf2fe82027de95b5ff21a5c5529b3d67d9143`. Criterion emitted estimates for all 36 cases; it warned that several costly cases exceeded their 300-second estimate, but still wrote their result artifacts. The structural CSV is byte-identical to the preserved historical CSV (SHA-256 `151a64ea612c5942924138d84984bac65f0d53029b0bc16ad8a1ccd7155296a2`).

Mean-time comparison for complete `gap_bounded` cases (historical → release-port):

| Density | Metadata | Stop-gap | Stop-gap / metadata (historical → port) |
|---:|---:|---:|---:|
| 10% | 0.575 → 0.894 s | 10.048 → 15.643 s | 17.46× → 17.50× |
| 25% | 1.412 → 2.254 s | 10.013 → 16.119 s | 7.09× → 7.15× |
| 50% | 2.913 → 4.480 s | 10.211 → 15.674 s | 3.51× → 3.50× |
| 75% | 4.283 → 6.647 s | 10.204 → 15.757 s | 2.38× → 2.37× |
| 100% | 5.783 → 8.882 s | 10.254 → 16.091 s | 1.77× → 1.81× |

The release-port absolute times are about 1.5–1.6× higher across both strategies, while within-run speedup ratios remain close. Given the historical provenance discrepancy, do not attribute this common shift to the port. Unconstrained stop-gap cases below 100% remain incomplete and are not valid speedup comparisons; the two 100% profiles are duplicate fixture distributions. Full estimates and confidence intervals for all 36 matched cases are versioned in `results/20261126T011956Z/comparison.csv`; the structural CSV is beside it. Raw Criterion samples/plots remain locally under `descriptor_research/target/runs/20261126T011956Z/`. The original result tree was not modified.

## Deferred limitations and follow-ups

- This contract restores only the supplied snapshot. It intentionally does not discover outputs at previously unknown indexes or reconcile later activity. The tests assert only recognition/indexing for outputs explicitly included in metadata.
- Wallet snapshot sync queries known-used SPKs; it is not a general revealed-range or full-wallet sync. Consumers needing future discovery must choose an explicit later workflow.
- Old binary file-store compatibility for the expanded serialized chain changeset was not claimed or redesigned. SQLite schema migration and wallet SQLite reload are the validated persistence path.
- Sparse snapshot knowledge is monotonic. A known-used index cannot be converted back into a temporary unused reservation by `unmark_used()`; that is consistent with the snapshot's historical-output meaning and differs from address reservation semantics.
- The harness's structural CSV uses a fixed path inside its own target directory. Do not run concurrent benchmark jobs in the same checkout; each run must keep an isolated worktree/target and Criterion home.

## Blogpost impact

Keep claims explicitly about **restoring exact supplied descriptor metadata**, not recovering arbitrary wallets or detecting activity omitted from that metadata. Define “used” as historically observed transaction outputs, not unspent outputs or temporary address reservations. State that results use synthetic in-memory TxOut fixtures and compare complete recovery only for bounded cases where stop-gap reaches every used index; the unconstrained cases below 100% can terminate incomplete. Report the release-pinned rerun separately from historical timings and do not claim changes in speed are caused solely by sparse restoration until dependency, host, and measurement differences are controlled.
