# xqua Benchmark Notes, Publication Criteria, and Issue Tracker

Living engineering notes tracking `xqua` benchmark evolution, publication bars, token-costing findings, and cross-OS correctness issues across `v0.11.0`, `v0.11.2`, and `v0.12.0`.

Methodology and CLI runbooks live on `bench/wave0` (`docs/benchmarks.md`, PR [#208](https://github.com/InTacht/xqua/pull/208)).

---

## 1. Three-Tier Publication Criteria

Per `website/README.md` and `docs/benchmarks.md`, no numbers appear on `xqua.dev` without archived, reproducible artifacts that satisfy the tier rules below:

| Tier | What It Publishes | Hardware Required | Exact Gate Criteria |
| --- | --- | --- | --- |
| **Tier 1: Deterministic Counts (Wave 2)** | Token savings (`xqua --json` vs `cargo`), standing MCP context tax, `xqua intel` lookup ratios, `intel impact` pruning ratios | Any clean machine (Cloud VMs qualify) | `dirty == false`, hook-free release binary, and `bench_counts.py --verify-match` exits `0` across 2 distinct machines on the same `xqua` commit. |
| **Tier 2: Headline Wall-Clock Claims** | Official `xqua.dev` speedups (`S0..S5` promotion suite + `hexyl`, `ripgrep`, `mdbook`, `flow`) | Unvirtualized bare-metal Linux (e.g. AWS Nitro `c7i.metal` / `c6i.metal`) | `promote_report.py` emits `publishable: true`: `bare_metal_linux == true`, `dirty == false`, `smoke == false`, `profile == "promote"`, zero `XQUA_TEST_*` hooks, `min_quiet >= 8`, disk-gated `fsync < 5000 us`, `semantic_checks.failed == 0`, `S0 <= 1.15 x cargo`, and raw JSON archived publicly. |
| **Tier 3: Real-World Dev & Cloud-Agent Experience** | Local Apple Silicon laptop + Cloud Agent VMs (Cursor Ubuntu, macOS, Windows) | Real local Mac + Cursor Cloud VMs | `0` correctness/semantic failures first; full `median`, `p90`, `min..max` spread and host/virt metadata disclosed; explicitly labeled `"Measured on local Apple Silicon Mac"` or `"Measured on Cursor Cloud Agent VMs (shared hypervisor)"`, never mixed into bare-metal Linux headline claims. |

---

## 2. Harness Evolution (`Wave 0` -> `Harness v2`)

All benchmark scripts (`bench_portable.py`, `promote_report.py`, `bench_oss.py`, `bench_counts.py`, `compare_os.py`, `promote.sh`, `bench.sh`) now share `scripts/bench/bench_common.py` (`2b97879` on `bench/wave0`):

1. **Out-of-home workspaces (`target_dir.unsafe_root`):** Extracted workspaces live in `<XQUA_HOME>-<suite>-ws` strictly outside `realpath(XQUA_HOME)`.
2. **Read-only cleanup (`rmtree_force`):** Two-pass pre-walk applies `0700` on Unix directories and `0600` on regular files (never following symlinks) and clears Windows `ReadOnly` attributes.
3. **Automatic toolchain pinning (`toolchain.no_channel`):** `bench_oss.py` and `bench_counts.py` write `rust-toolchain.toml` (`1.97.1-<host_triple>`) when absent and propagate `RUSTUP_TOOLCHAIN`.
4. **Fault-isolated evaluation + incremental checkpoints:** `bench_portable.py` isolates every scenario (`S0..S9`), flushes `pairs.ndjson` and `checkpoints/scenario-<id>.json` after every scenario, always writes `promote-*.json`, and exits `1` on failures. `bench_oss.py` isolates each `(project, case, tool)`, preserving `cargo`/`sccache` baselines and continuing past `ripgrep` failures.
5. **Failure attribution (`baseline_failed` vs `xqua_failed`):** Distinguishes red `cargo` baselines from `xqua` failures and retains `xqua_observed` telemetry.
6. **External `--archive-dir`:** Stores `promote-*.json`, `pairs.ndjson`, checkpoints, `engine.log`, `cargo.log`, and `fail-*.log` outside `$XQUA_HOME` so cleanup never deletes failure evidence.
7. **Non-leaking `--daemon off`:** Configures `[daemon] enabled = false` in `$XQUA_HOME/config.toml` instead of exporting `XQUA_NO_DAEMON=1`, eliminating all 3 child daemon integration-test failures in `S6`/`S7`.
8. **Unified quiet gate (`idle >= 85`, `1s` retry sleep):** Shared across `bench_portable.py` and `bench_oss.py`; `bench_oss.py` tracks `quiet_reps`, `total_reps`, and `conclusive` per `(case, tool)`.
9. **Partial `S5` degradation:** Emits `verdict: "PARTIAL"`, `conclusive: false`, `present_sources`, `missing_sources`, and `partial_proxy` while keeping full-proxy top-level totals `null`.
10. **Evaluation profiles (`--profile promote|cloud-diagnostic`):** `cloud-diagnostic` caps noisy VM quiet waits at `15s` and always forces `measurement_valid: false` and `publishable: false` (`profile_not_promote`).

---

## 3. Token Costing Progression (`v0.11.0` / `v0.11.2` -> `v0.12.0`)

Measured with `scripts/bench/bench_counts.py --mode all` (`xqua_code_bpe_v1`, standing agent context tax = **`2,710` tokens**: `440` `.agents/rules/xqua.md` + `2,270` `xqua mcp` 7-tool catalog):

| Format / Metric | macOS `v0.11.0` (`85b0727`) | Windows `v0.11.2` (`6356d6d`) | macOS `v0.12.0` (`2b97879`) |
| --- | ---: | ---: | ---: |
| `xqua --json` total (10 failures) | 6,722 tok | 7,028 tok | **4,819 tok** |
| `xqua` plain total (10 failures) | 38,018 tok | 38,458 tok | 38,063 tok |
| `cargo` default total (10 failures) | 11,560 tok | 11,659 tok | 11,560 tok |
| `cargo --message-format=short` total | 4,061 tok | 4,161 tok | 4,037 tok |
| `06_unit_test_assert_diff` (`xqua --json`) | 1,951 tok | 1,947 tok | **1,088 tok** (`-44%`) |
| `07_integration_test_failure` (`xqua --json`) | 1,362 tok | 1,662 tok | **967 tok** |
| `08_doctest_failure` (`xqua --json`) | 1,617 tok | 1,627 tok | **972 tok** (`-40%`) |
| Mean saved vs `cargo` default | +483.8 tok/fail | +463.1 tok/fail | **+674.1 tok/fail** |
| Break-even vs `cargo` default | 6 (`5.60`) | 6 (`5.85`) | **5 (`4.02`)** |
| Mean saved vs `cargo` short | -266.1 tok/fail | -286.7 tok/fail | **-78.2 tok/fail** |
| Net saved / 100 failures vs `cargo` default (Sonnet 4 `$3/1M`) | `$0.1370` | `$0.1308` | **`$0.1941`** |
| Code lookup suite saved (Sonnet 4 `$3/1M`) | `$0.3742` | `$0.3741` | **`$0.3754`** |

Key takeaways:
- **Never feed `xqua` plain terminal output to an agent** (`3.3x` larger than `cargo` default). Always use `xqua --json` or `xqua mcp`.
- `v0.12.0` (`#215`) cut failing test JSON by ~35-44%, pulling `xqua --json` close to `cargo --message-format=short` (`-78.2` tok/failure) and improving break-even vs `cargo` default from 6 to **5 failures**.
- `xqua intel` code lookups save **62-94%** vs full-file reads on `compute_impact`, `tools_list_value`, and `split_argv` (only small file `FrameReader` loses: `5,342` vs `4,666` tokens).

---

## 4. Performance Summary (macOS `v0.12.0` VM, `cloud-diagnostic`, Non-Publishable)

- **Clear wins:**
  - `second_checkout`: **3.31x** (`hexyl`), **5.87x** (`mdbook`), **2.09x** (`ripgrep`) faster than `cargo`; **2.55x** faster than `sccache` on `mdbook`.
  - `undo_edit`: **1.81x** (`hexyl`) and **4.04x** (`mdbook`) faster than `cargo`.
  - `S0` cold single-checkout: **1.126x** vs `cargo` (**PASS**, inside `<= 1.15x` ceiling).
  - `S4b` `build.rs` early cutoff: **1.14x faster** than `cargo`.
  - `S9` cost-of-safety matrix: **0 semantic failures**, **2 fsyncs** warm no-op across all 6 cells (`120-137 ms`), confirming `#212` fix.
- **Clear gaps:**
  - Single-file edits (`S4a`: `541 ms` vs `145 ms` cargo = **3.73x slower**; `hexyl`/`mdbook`: **2.7x-6.3x slower**). New `v0.12.0` receipt breakdown for `S4a` (1 unit executed): `io.flush_ms = 129 ms` (`10` fsyncs), `coordinator_ms = 52 ms`, `publish_ms = 40 ms`, `crates_check_ms = 24.5 ms`.
  - `mdbook` `test_replay`: `9,177 ms` vs `6,680 ms` cargo (`1.37x` slower, `p90` `39,197 ms` outlier).

---

## 5. Issue Status Tracker (`InTacht/xqua`)

### Closed / Shipped in `v0.12.0`
- `#209` (`CLOSED`): macOS `clippy -D warnings` unused `MetadataExt` in `xqua-os` (`#214`).
- `#210` (`CLOSED`): macOS `lock.rs` `/run/systemd/resolve` assertion (`#214`).
- `#211` (`CLOSED`): Windows `/xqua` `home.relative` test fixtures (`#214`).
- `#212` (`CLOSED`): `--read-patch off` deleting local `Target::Run` slots (`#214`, `#218`).

### Open Upstream
- `#208` (`OPEN` PR): `scripts: add cross-OS benchmark harnesses and docs` (`YxKxIxNxG:bench/wave0` @ `2b97879`).
- `#213` (`OPEN`): `perf(cli): xqua test --json failure payloads` (improved by `#215` in `v0.12.0`, still larger than `cargo` on the 3 test scenarios).

### Verified Open on `v0.12.0` (`ed3caa4`, Ready to File After Ubuntu & Windows v2 Land)
1. **`ripgrep 14.1.1` `xqua test` layout bug (`bug`):** `cargo test_cold` passes 5/5 (direct `cargo test`: `298/298`), while `xqua test` fails 290 integration tests on macOS (and 275/292 on Windows `0.11.2`) with `NotFound` at `tests/util.rs:319` spawning `../rg`.
2. **`S3` 2 new `v0.12.0` clippy lints (`bug`):** `crates/xqua-engine/src/exec.rs:1326` (`clippy::needless_range_loop`) and `crates/xqua-engine/src/exec.rs:1831` (`clippy::drop_non_drop`).
3. **4 remaining Windows `xqua-os` clippy lints (`bug`):** `crates/xqua-os/src/real.rs:782` (`needless_return`), `crates/xqua-os/src/sharing.rs:242-243` (`unused_imports`), `crates/xqua-os/src/sys/watch_windows.rs:508,527` (`manual_slice_size_calculation`, `manual_is_multiple_of`).
4. **`S2` macOS test (`bug`):** `crates/xqua-cli/tests/fetch_lock.rs:532` (`test_cli_toolchain_resolve_show_locked`) expects `toolchain.not_installed` on macOS for a Linux pin `9.9.9-x86_64-unknown-linux-gnu` instead of `toolchain.host_mismatch`.
5. **`S6`/`S7` macOS scheduler test (`bug`):** `crates/xqua-cli/tests/scheduler.rs:1344` (`test_sibling_child_never_holds_action_lock`) failed (`supervised=false: the unit lost its own lock`).
6. **`S1` multi-worktree sharing miss (`bug`/`perf`):** `xqua-test-support 0.12.0 (lib)` is `withheld:checkout_env` (portable), cascading into 10 downstream checkout-scoped rebuilds (~8.6 s per extra worktree).
