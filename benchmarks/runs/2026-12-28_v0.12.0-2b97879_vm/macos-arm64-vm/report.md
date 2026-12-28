# xqua v0.12.0 macOS Harness v2 benchmark report

This document is the complete record of the macOS Apple Silicon rerun of xqua v0.12.0 using Harness v2. It is written so another agent can analyze the results without the original chat, the harness source, or the raw JSON. The authoritative dataset is this archive. Earlier macOS archives are history only.

## 1. Verdict

This run is negative for promotion on this host. Harness v2 did what it was supposed to do: one failed scenario no longer erased the rest of the suite. The product results are still not a pass.

- Wave 1A completed as one command and wrote `promote-20261228T122451367883000Z.json` even though S1, S2, S3, S6, and S7 failed. `publishable=false`, `measurement_valid=false`, `targets_met=false`.
- S0 passed the cold ceiling: xqua/cargo ratio 1.126, bar `xqua <= 1.15 x cargo`.
- S1 was 1.734x faster than cargo and failed the sharing check on all 10 pairs. Each extra worktree still executed 11 units after pair 1.
- S2 failed because `cargo test --workspace` failed `test_cli_toolchain_resolve_show_locked`. The test expects stderr to contain `toolchain.not_installed`.
- S3 failed because `xqua clippy --workspace --all-targets -D warnings` failed on two clippy lints in `crates/xqua-engine/src/exec.rs`.
- S4a was 3.731x slower than cargo. S4b was 1.144x faster. Both semantic checks passed.
- S5 is PARTIAL. It could use only S0, S4a, and S4b. The partial proxy speedup is 0.736, and saved CI minutes per 100 PRs are negative.
- S6 and S7 failed warmup on `test_sibling_child_never_holds_action_lock`. The earlier `XQUA_NO_DAEMON=1` daemon-test failures did not recur.
- S9 reported with 0 semantic failures. Warm no-op held at 2 fsyncs in every cell, including `--read-patch off`.
- Wave 1B completed hexyl, ripgrep, and mdbook in one command. flow skipped for disk. ripgrep `xqua test_cold` failed on repetition 1. Cargo and sccache ripgrep baselines were preserved. `xqua test_replay` was skipped.
- Wave 2 completed. `xqua --json` beats cargo default on compiler failures and loses on test failures. Against `cargo --message-format=short`, mean saving is negative.
- The checkout stayed clean. HEAD is `2b978794b2d6d09322f303bdab43474098a41902`. `git status --porcelain` was empty after the run. Nothing was committed or pushed to `InTacht/xqua`.

## 2. What was measured

xqua is the InTacht developer toolchain CLI. This run used version 0.12.0. It is a content-addressed build and test wrapper around rustc/cargo. The store is keyed by BLAKE3. Builds can share a cache across worktrees. Writes go through a write-ahead log. Sandbox policy on macOS uses the seatbelt backend. Read-patch is reported as `unsupported` on this host when the mode is `auto`.

The benchmark has three parts:

- Wave 1A, `scripts/bench/bench_portable.py --suite promote`. Synthetic corpus from the xqua repository. Compares xqua with cargo on cold build, multi-worktree sharing, affected tests, clippy, incremental edits, derived CI proxy, hermetic test replay, and the sandbox/read-patch cost matrix.
- Wave 1B, `scripts/bench/bench_oss.py`. Real projects: hexyl, ripgrep, mdbook, flow. Tools: cargo, sccache, xqua. Five repetitions.
- Wave 2, `scripts/bench/bench_counts.py --mode all`. Deterministic byte and token counts.

Harness v2 commit `2b97879` changed only `scripts/bench/` and `docs/benchmarks.md` relative to the previous harness commit `dfa0ee6`. The product release underneath is v0.12.0, commit `ed3caa4`. The release binary was reused from the earlier v0.12.0 build. Its sha256 is unchanged.

Harness v2 behavior that matters for this run:

- A failed scenario is recorded and later scenarios continue.
- Results, checkpoints, and logs are written to `--archive-dir`, outside `$XQUA_HOME`.
- `--daemon off` writes `[daemon] enabled = false` in `$XQUA_HOME/config.toml` instead of exporting `XQUA_NO_DAEMON=1`.
- `bench_oss.py` isolates each `(project, case, tool)` and continues after a ripgrep failure.
- `--profile cloud-diagnostic` caps noisy VM quiet waits and stamps the result non-publishable.

This host is a virtualized Apple Silicon VM, not bare-metal Linux. The profile is `cloud-diagnostic`. Timing numbers are real measurements on this VM. They are not a publishable Linux promotion result.

## 3. Host, toolchain, and binary

| Item | Value |
| --- | --- |
| Architecture | `arm64` |
| CPU | Apple M4 Pro (Virtual) |
| Logical CPUs | 6 |
| Memory | 10737418240 bytes (10 GiB) |
| Filesystem | APFS, `/dev/disk3s5` |
| Free disk at start | 45 GiB available of 104 GiB |
| Kernel | Darwin 25.6.0, `xnu-12377.161.14~5/RELEASE_ARM64_VMAPPLE` |
| Virtualization | `virt_kind=apple_hv` |
| Sandbox backend | seatbelt |
| Quiet source | `macos_iostat` |
| Harness toolchain | `1.97.1-aarch64-apple-darwin` |
| rustc | 1.97.1 (8bab26f4f 2026-07-14), LLVM 22.1.6 |
| cargo | 1.97.1 (c980f4866 2026-06-30) |
| clippy | 0.1.97 (8bab26f4f6 2026-07-14) |
| sccache | 0.23.0 |
| xqua | 0.12.0 |
| xqua binary | `/Users/lume/xqua-bench-repo/target/release/xqua` |
| xqua sha256 | `553bc04f14d773118f1c26640b034635e77d2bf15f4255956843dfc90d840ebb` |
| test hooks | `has_test_hooks=false`. Zero `XQUA_TEST_` byte strings. |
| release path | true |

Repository:

- Clone: `/Users/lume/xqua-bench-repo`
- Remote: `https://github.com/YxKxIxNxG/xqua.git`
- Branch: `bench/wave0`
- HEAD: `2b978794b2d6d09322f303bdab43474098a41902`
- Product ancestor: `ed3caa4` (`release: v0.12.0`)
- Dirty: false
- Constraint honored: no modification, commit, or push to `InTacht/xqua`

## 4. Earlier macOS runs, and which dataset to use

Use this archive for the v0.12.0 Harness v2 analysis:

`/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/`

Earlier archives, history only:

- `/Users/lume/bench-archive/macos-20261227T082741Z/` first v0.11.0 run, with harness workarounds.
- `/Users/lume/bench-archive/macos-fixed-20261227T145606Z/` clean v0.11.0 rerun at harness commit `ed250b0`. S0 failed at ratio 1.180. S1 sharing failed. S9 warm `--read-patch off` recompiled. ripgrep `xqua test_cold` failed. mdbook and flow were not reached because the OSS harness aborted.
- `/Users/lume/bench-archive/macos-v0120-20261228T065212Z/` first v0.12.0 run, before Harness v2. The full Wave 1A command aborted at S2. Later scenarios were rerun separately. That archive is not the Harness v2 dataset.

Do not mix timings across those archives. Host load and harness profile differ.

## 5. Commands

```text
cd "$HOME/xqua-bench-repo"
git fetch origin bench/wave0
git reset --hard origin/bench/wave0
# HEAD 2b978794b2d6d09322f303bdab43474098a41902, porcelain empty
# reused target/release/xqua, version xqua 0.12.0, zero XQUA_TEST_ strings

ARCHIVE="$HOME/bench-archive/macos-v0120-h2-20261228T122351Z"

PORTABLE_HOME="$(mktemp -d "$HOME/.cache/xqua-portable-XXXXXX")"
XQUA_HOME="$PORTABLE_HOME" XQUA_BIN="$PWD/target/release/xqua" \
  PYTHONDONTWRITEBYTECODE=1 python3 -B -I scripts/bench/bench_portable.py \
  --suite promote --profile cloud-diagnostic --archive-dir "$ARCHIVE" \
  --scenarios S0,S1,S2,S3,S4a,S4b,S5,S6,S7,S9 \
  --runs 10 --min-quiet 8 --allow-target-loss
# then removed PORTABLE_HOME and ${PORTABLE_HOME}-promote-ws

XQUA_BIN="$PWD/target/release/xqua" \
  PYTHONDONTWRITEBYTECODE=1 python3 -B -I scripts/bench/bench_oss.py \
  --profile cloud-diagnostic \
  --projects hexyl,ripgrep,mdbook,flow \
  --tools cargo,sccache,xqua --reps 5 --min-free-gb 15 \
  --out-dir "$ARCHIVE/oss"

XQUA_BIN="$PWD/target/release/xqua" \
  PYTHONDONTWRITEBYTECODE=1 python3 -B -I scripts/bench/bench_counts.py \
  --mode all --out-json "$ARCHIVE/counts-macos-v0120.json" \
  --out-md "$ARCHIVE/counts-macos-v0120.md"
```

Exit codes:

- Wave 1A: 1
- Wave 1B: 1
- Wave 2: 0

## 6. Wave 1A, portable promotion

Source JSON: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/promote-20261228T122451367883000Z.json`

Log: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/portable.log`

| Field | Value |
| --- | --- |
| Started | 2026-12-28T12:24:51Z |
| Ended | 2026-12-28T13:21:59Z |
| Wall clock | 2026-12-28T12:24:29Z to 2026-12-28T13:22:04Z |
| Exit code | 1 |
| profile | cloud-diagnostic |
| runs | 10 |
| jobs | 4 |
| worktrees | 3 |
| min_quiet | 8 |
| daemon_mode | off |
| store_bytes | 115705683 |
| pack_bytes | 64469851 |
| fsync probe before | median 110 us, p90 327 us, max 924 us, n=50 |
| fsync probe after | median 47 us, p90 68 us, max 210 us, n=50 |
| publishable | false |
| measurement_valid | false |
| targets_met | false |

`publishable_reasons` and `measurement_invalid_reasons` are the same list:

- `extra_scenario_failed:S6`
- `extra_scenario_failed:S7`
- `host_not_linux`
- `host_virtualized`
- `profile_not_promote`
- `s5_missing_inputs`
- `s5_missing_source:S1`
- `s5_missing_source:S2`
- `s5_missing_source:S3`
- `scenario_failed:S1`
- `scenario_failed:S2`
- `scenario_failed:S3`
- `scenario_inconclusive:S2`
- `scenario_inconclusive:S3`
- `semantic_check_failed:S1`
- `semantic_check_failed:S2`
- `semantic_check_failed:S3`

Harness log order:

```text
S0 completed
S1 completed
FAIL S2 [baseline_failed/timed_pair]: S2 cargo nonzero on pair 1
S3 started
FAIL S3 [xqua_failed/warmup]: S3 xqua warm clippy failed
S4a completed
S4b completed
FAIL S6 [xqua_failed/warmup]: S6 xqua test warmup failed
FAIL S7 [xqua_failed/warmup]: S7 xqua warmup failed
S9 completed
results written
```

S5 is derived and does not appear as its own log line. The suite continued after each failure. That is the Harness v2 behavior.

### 6.1 Scenario summary

Times are milliseconds. Speedup is `cargo_median / xqua_median`. A speedup below 1 means xqua was slower. Ratio is `xqua_median / cargo_median`.

| Scenario | Verdict | xqua median | cargo median | xqua p90 | cargo p90 | speedup | ratio | Semantic |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S0 cold single-checkout | PASS | 15386 | 13667 | 16339 | 14996 | 0.888x | 1.126 | 10 passed, 0 failed |
| S1 multi-worktree, W=3 | FAIL | 15871 | 27518 | 17557 | 27768 | 1.734x | 0.577 | 0 passed, 10 failed |
| S2 affected tests | FAIL | none | none | none | none | none | none | 0 passed, 1 failed |
| S3 check/build/clippy | FAIL | none | none | none | none | none | none | 0 passed, 1 failed |
| S4a incremental leaf edit | REPORTED | 541 | 145 | 578 | 158 | 0.268x | 3.731 | 10 passed, 0 failed |
| S4b build.rs cutoff | REPORTED | 1328 | 1519 | 1517 | 1562 | 1.144x | 0.874 | 10 passed, 0 failed |
| S5 derived CI proxy | PARTIAL | none | none | none | none | none | none | not a timed scenario |
| S6 hermetic test replay | FAIL | none | none | none | none | none | none | warmup failed |
| S7 no-test-cache comparison | FAIL | none | none | none | none | none | none | warmup failed |
| S9 cost-of-safety matrix | REPORTED | see 6.8 | see 6.8 | | | | | 0 failed |

S0, S1, S4a, and S4b each recorded 10 quiet pairs out of 10 and were conclusive.

### 6.2 S0 raw samples

xqua ms: `22778, 15534, 14083, 15386, 14190, 15479, 15525, 15294, 14311, 16339`

cargo ms: `16229, 14996, 13469, 13667, 13439, 14062, 13925, 13505, 13781, 13654`

The first xqua sample, 22778 ms, is an outlier. The median still passes the 1.15 bar: 15386 / 13667 = 1.126. Semantic checks passed. Every S0 xqua receipt executed 170 units.

### 6.3 S1 raw samples and semantic failure

xqua ms: `15616, 19227, 15431, 16427, 15285, 17557, 16331, 15871, 15354, 16642`

cargo ms: `29105, 27238, 27601, 27518, 27768, 27504, 27283, 27600, 27544, 27110`

The S1 semantic check requires `shared_hits > 0` and `executed_portable == 0` on the remaining worktrees. Every pair failed.

| Pair | executed | executed_portable | shared_hits | per remaining worktree |
| --- | --- | --- | --- | --- |
| 1 | 24 | 4 | 316 | each of 2 worktrees: executed 12, portable 2, shared 158 |
| 2 through 10 | 22 | 2 | 318 | each of 2 worktrees: executed 11, portable 1, shared 159 |

On pair 2, worktree 2, the 11 units that were not shared hits were:

| Unit | shared | scope | duration_ms |
| --- | --- | --- | --- |
| `xqua-test-support 0.12.0 (lib)` | `withheld:checkout_env` | portable | 76 |
| `xqua-eco-rust 0.12.0 (build-script run)` | none | checkout | 229 |
| `xqua-eco-rust 0.12.0 (lib)` | none | checkout | 797 |
| `xqua-intel 0.12.0 (lib)` | none | checkout | 1141 |
| `xqua-daemon 0.12.0 (lib)` | none | checkout | 304 |
| `xqua-prove 0.12.0 (lib)` | none | checkout | 590 |
| `xqua-daemon 0.12.0 (bin xquad)` | none | checkout | 30 |
| `xqua-fetch 0.12.0 (lib)` | none | checkout | 1130 |
| `xqua-bridge 0.12.0 (lib)` | none | checkout | 465 |
| `xqua-engine 0.12.0 (lib)` | none | checkout | 2072 |
| `xqua-cli 0.12.0 (bin xqua)` | none | checkout | 2349 |

The wall-clock speedup is real. It is not a passed sharing result. S5 lists S1 as a missing source because S1 failed.

### 6.4 S2 failure

| Field | Value |
| --- | --- |
| verdict | FAIL |
| kind | failed |
| failure_actor | baseline_failed |
| phase | timed_pair |
| message | S2 cargo nonzero on pair 1 |
| exit | 101 |
| log | `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/logs/fail-cargo-test-cargo.log` |
| command | `cargo test --locked --offline ... --workspace -j 4` |

The failing test is `test_cli_toolchain_resolve_show_locked` in `crates/xqua-cli/tests/fetch_lock.rs`. The suite result was `8 passed; 1 failed`.

```text
thread 'test_cli_toolchain_resolve_show_locked' (195643) panicked at crates/xqua-cli/tests/fetch_lock.rs:532:5:
assertion failed: stderr(&missing).contains("toolchain.not_installed")
```

On the earlier v0.12.0 diagnostic, the same pin `9.9.9-x86_64-unknown-linux-gnu` produced this on this Mac:

```text
xqua: toolchain.host_mismatch: "9.9.9-x86_64-unknown-linux-gnu" targets x86_64-unknown-linux-gnu, but this host is aarch64-apple-darwin
```

That earlier diagnostic is context for the assertion. This Harness v2 log records the assertion failure. It does not reprint the `toolchain.host_mismatch` line in the excerpt above.

No S2 timings were recorded. The suite continued to S3.

### 6.5 S3 failure

| Field | Value |
| --- | --- |
| verdict | FAIL |
| failure_actor | xqua_failed |
| phase | warmup |
| message | S3 xqua warm clippy failed |
| exit | 101 |
| log | `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/logs/fail-xqua-s3-warm-clippy.log` |
| command | `xqua clippy --json --workspace --all-targets -j 4 -- -D warnings` |

The clippy JSON in that log reports 2 errors:

| Code | File | Line | Message |
| --- | --- | --- | --- |
| `clippy::needless_range_loop` | `crates/xqua-engine/src/exec.rs` | 1326 | the loop variable `unit` is used to index `local` |
| `clippy::drop_non_drop` | `crates/xqua-engine/src/exec.rs` | 1831 | call to `std::mem::drop` with a value that does not implement `Drop` |

No S3 timings were recorded. The suite continued to S4a.

### 6.6 S4a raw samples

xqua ms: `978, 513, 493, 551, 528, 578, 520, 544, 541, 545`

cargo ms: `134, 145, 137, 136, 130, 273, 158, 145, 147, 154`

Semantic checks passed. xqua median 541 ms versus cargo median 145 ms, ratio 3.731. Every S4a xqua receipt executed 1 unit.

### 6.7 S4b raw samples

xqua ms: `1184, 1445, 1131, 1517, 1058, 1521, 1328, 1411, 1159, 1507`

cargo ms: `1562, 1519, 1492, 1480, 1518, 1479, 1541, 1519, 1600, 1545`

Semantic checks passed. xqua median 1328 ms versus cargo median 1519 ms, speedup 1.144x.

### 6.8 S5 partial derived proxy

S5 is a derived CI-cost proxy. It needs S0, S1, S2, S3, S4a, and S4b.

| Field | Value |
| --- | --- |
| verdict | PARTIAL |
| present_sources | S0, S4a, S4b |
| missing_sources | S1, S2, S3 |
| conclusive | false |
| assumptions | CI rate 0.008 USD/minute, W=3, events per 100 PRs: S0 10, S1 90, S2 100, S3 100, S4a 200, S4b 50 |

Partial proxy over the present sources only:

| Field | Value |
| --- | --- |
| included events | S0 10, S4a 200, S4b 50 |
| cargo CI minutes per 100 PRs | 4.027 |
| xqua CI minutes per 100 PRs | 5.474 |
| saved CI minutes per 100 PRs | -1.447 |
| cargo USD per 100 PRs | 0.0322 |
| xqua USD per 100 PRs | 0.0438 |
| saved USD per 100 PRs | -0.0116 |
| speedup_x | 0.736 |

The full S5 fields are null. Do not treat the partial proxy as the full S5 result. S1 is missing from the proxy because S1 failed, not because S1 was skipped.

### 6.9 S6 and S7 failures

S6 command: `xqua test --json --workspace -j 4`

S7 command: `xqua test --json --workspace --no-test-cache -j 4`

| Scenario | Log | Exit | Failed test |
| --- | --- | --- | --- |
| S6 | `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/logs/fail-xqua-s6-warm.log` | 101 | `test_sibling_child_never_holds_action_lock` |
| S7 | `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/logs/fail-xqua-s7-warm.log` | 101 | `test_sibling_child_never_holds_action_lock` |

S6 excerpt:

```text
thread 'test_sibling_child_never_holds_action_lock' (259689) panicked at crates/xqua-cli/tests/scheduler.rs:1344:9:
supervised=false: the unit lost its own lock:
test result: FAILED. 14 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 45.49s
```

S7 failed the same test, `14 passed; 1 failed`, in 48.30s.

Daemon-fix outcome: the previous v0.12.0 attempt failed S6 on three daemon tests while the harness exported `XQUA_NO_DAEMON=1`. Those three failures were `test_daemon_version_mismatch_busy_via_ensure_auto`, `test_warm_daemon_failure_context_rpc_and_v1_fallback`, and `test_daemon_secret_file_lifecycle`. They did not appear in this Harness v2 S6 or S7 failure. S6 and S7 still failed, on the scheduler lock test above. No S6 or S7 timings were recorded.

### 6.10 S9 cost-of-safety matrix

Default cell is `sandbox=auto, read_patch=auto`.

| Default metric | Value |
| --- | --- |
| cold median | 14681 ms |
| warm median | 127 ms |
| cold ratio over `off/off` | 1.100 |
| warm ratio over `off/off` | 1.000 |
| semantic failures | 0 |

`read_patch=auto` reports backend `unsupported`. `read_patch=off` reports backend `off`.

| Cell | cold median ms | cold p90 ms | cold fsyncs | warm median ms | warm p90 ms | warm fsyncs | cold ratio vs off/off | warm ratio vs off/off |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| sandbox=off, read_patch=off | 13341 | 15815 | 175 | 127 | 150 | 2 | 1.000 | 1.000 |
| sandbox=off, read_patch=auto | 14368 | 14608 | 962 | 120 | 152 | 2 | 1.077 | 0.945 |
| sandbox=auto, read_patch=off | 13304 | 13690 | 175 | 126 | 157 | 2 | 0.997 | 0.992 |
| sandbox=auto, read_patch=auto | 14681 | 15093 | 962 | 127 | 135 | 2 | 1.100 | 1.000 |
| sandbox=require, read_patch=off | 13332 | 13609 | 175 | 137 | 150 | 2 | 0.999 | 1.079 |
| sandbox=require, read_patch=auto | 14575 | 14965 | 962 | 133 | 143 | 2 | 1.092 | 1.047 |

Every warm cell recorded 2 fsyncs. The earlier v0.11.0 failure, where warm `--read-patch off` recompiled and took about 1.45 s, did not recur.

### 6.11 Receipt timing breakdown

`setup_ms`, `finish_ms`, and `publish_ms` are per-unit receipt fields. They are not top-level receipt keys. The sums below add those unit fields across the receipt.

S0, 10 receipts:

| Field | Median | Min | Max |
| --- | --- | --- | --- |
| crates_write_ms | 0 | 0 | 0 |
| crates_wait_ms | 0 | 0 | 0 |
| crates_check_ms | 24.5 | 20 | 65 |
| coordinator_ms | 560.5 | 463 | 5069 |
| io.flushes | 961 | 961 | 1268 |
| io.flush_ms | 6418.5 | 4815 | 12553 |
| io.fsyncs | 961 | 961 | 1268 |
| executed | 170 | 170 | 170 |
| unit setup_ms sum | 294.5 | 276 | 352 |
| unit finish_ms sum | 239 | 191 | 332 |
| unit publish_ms sum | 5373.5 | 3959 | 7526 |

S4a, 10 receipts:

| Field | Median | Min | Max |
| --- | --- | --- | --- |
| crates_write_ms | 0 | 0 | 0 |
| crates_wait_ms | 0 | 0 | 0 |
| crates_check_ms | 24.5 | 22 | 31 |
| coordinator_ms | 52 | 47 | 150 |
| io.flushes | 10 | 10 | 12 |
| io.flush_ms | 129 | 84 | 474 |
| io.fsyncs | 10 | 10 | 12 |
| executed | 1 | 1 | 1 |
| unit setup_ms sum | 1.5 | 1 | 4 |
| unit finish_ms sum | 0.5 | 0 | 1 |
| unit publish_ms sum | 40 | 34 | 50 |

S0 coordinator max 5069 ms and flush_ms max 12553 ms are outliers relative to the medians. S4a still executed 1 unit and paid a median 52 ms of coordinator time plus 129 ms of flush time, against a cargo median of 145 ms for the whole incremental check.

## 7. Wave 1B, external OSS

Log: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/oss.log`

Report: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/oss/oss-bench-20261228T132219973287Z-58279.md`

Wall clock: 2026-12-28T13:22:19Z to 2026-12-28T18:29:39Z. Exit code 1.

The harness completed hexyl, ripgrep, and mdbook in one command. A ripgrep xqua failure did not stop mdbook. flow was skipped.

Ratio in the OSS tables is tool median / cargo median. A ratio above 1 means the tool was slower than cargo.

### 7.1 hexyl, completed

JSON: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/oss/oss-project-hexyl-20261228T132219973287Z-58279.json`

| Field | Value |
| --- | --- |
| requested rev | `v0.17.0` |
| resolved commit | `8eb6d4771ce1ec7af65d06bd335457783b77d557` |
| status | ok |
| available free disk | 44.85 GiB |
| repetitions | 5 |

| Case | cargo median | sccache median | xqua median | sccache/cargo | xqua/cargo |
| --- | --- | --- | --- | --- | --- |
| cold_virgin | 3430 | 3716 | 6490 | 1.083 | 1.892 |
| cold_warm_vendor | 3229 | 3354 | 4409 | 1.039 | 1.365 |
| noop | 55 | 57 | 87 | 1.036 | 1.582 |
| edit_top | 287 | 348 | 775 | 1.213 | 2.700 |
| edit_top_immediate | 210 | 324 | 706 | 1.543 | 3.362 |
| edit_top_settled | 231 | 337 | 762 | 1.459 | 3.299 |
| edit_base | 330 | 511 | 1038 | 1.548 | 3.145 |
| undo_edit | 293 | 361 | 162 | 1.232 | 0.553 |
| second_checkout | 3335 | 2080 | 1008 | 0.624 | 0.302 |
| test_cold | 5927 | 5606 | 9197 | 0.946 | 1.552 |
| test_replay | 329 | 355 | 214 | 1.079 | 0.650 |

hexyl xqua wins: undo edit, second checkout, test replay. hexyl xqua losses: both cold builds, no-op, all four edit cases, and cold test.

#### hexyl raw samples, milliseconds

cold_virgin:

- cargo: `4097, 3423, 3430, 3431, 3382`
- sccache: `4136, 3716, 3527, 3762, 3645`
- xqua: `6454, 7168, 6447, 6490, 6587`

cold_warm_vendor:

- cargo: `3150, 3410, 3229, 3273, 3194`
- sccache: `3354, 3338, 3395, 3343, 3426`
- xqua: `4409, 4339, 4419, 4313, 4438`

edit_base:

- cargo: `330, 385, 312, 340, 310`
- sccache: `481, 552, 519, 486, 511`
- xqua: `942, 1038, 954, 1093, 1076`

edit_top:

- cargo: `285, 287, 281, 304, 307`
- sccache: `356, 348, 338, 357, 332`
- xqua: `746, 779, 775, 782, 751`

edit_top_immediate:

- cargo: `214, 211, 207, 210, 208`
- sccache: `320, 324, 324, 325, 327`
- xqua: `706, 722, 700, 735, 701`

edit_top_settled:

- cargo: `231, 232, 231, 217, 214`
- sccache: `335, 340, 361, 332, 337`
- xqua: `774, 763, 752, 740, 762`

noop:

- cargo: `50, 358, 64, 55, 40`
- sccache: `57, 36, 45, 62, 66`
- xqua: `81, 104, 87, 245, 83`

second_checkout:

- cargo: `3468, 3312, 6224, 3249, 3335`
- sccache: `2370, 2291, 1747, 1747, 2080`
- xqua: `1008, 796, 1033, 1150, 790`

test_cold:

- cargo: `7143, 5744, 5927, 6512, 5774`
- sccache: `6381, 5508, 5663, 5606, 5398`
- xqua: `9949, 8195, 9197, 9831, 8149`

test_replay:

- cargo: `316, 322, 334, 340, 329`
- sccache: `595, 782, 321, 355, 304`
- xqua: `216, 210, 257, 196, 214`

undo_edit:

- cargo: `293, 314, 288, 280, 299`
- sccache: `349, 339, 368, 361, 377`
- xqua: `166, 143, 153, 162, 177`

#### hexyl xqua causal telemetry

| Case | fsyncs | executed | shared_hits | racy | vendor_verify_ms |
| --- | --- | --- | --- | --- | --- |
| cold_virgin | 454 | 46 | 0 | 0 | 1496 |
| cold_warm_vendor | 307 | 46 | 0 | 0 | 17 |
| edit_base | 22 | 2 | 0 | 0 | 18 |
| edit_top | 10 | 1 | 0 | 1 | 20 |
| edit_top_immediate | 10 | 1 | 0 | 1 | 18 |
| edit_top_settled | 15 | 1 | 0 | 0 | 23 |
| noop | 2 | 0 | 0 | 0 | 20 |
| second_checkout | 117 | 0 | 46 | 0 | 20 |
| test_cold | 472 | 73 | 0 | 0 | 15 |
| test_replay | 3 | 0 | 0 | 0 | 22 |
| undo_edit | 5 | 0 | 1 | 0 | 15 |

hexyl no-op recorded 2 fsyncs and 0 executed units. second_checkout executed 0 units and took 46 shared hits.

#### hexyl second-checkout disk accounting

| Tool | scope | total_bytes | logical_bytes | target_dirs_bytes | cache_or_build_bytes | xqua_shared_bytes | xqua_vendor_bytes | sccache_dir_bytes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cargo | target_dirs | 256967908 | 562559938 | 562559938 | 0 | 0 | 0 | 0 |
| sccache | sccache_dir_plus_target_dirs | 212602088 | 212602088 | 195220654 | 17381434 | 0 | 0 | 17381434 |
| xqua | xqua_home_build_plus_target_dirs | 524889126 | 528449862 | 11867438 | 516582424 | 215011137 | 128134941 | 0 |

### 7.2 ripgrep, completed with xqua test failure

JSON: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/oss/oss-project-ripgrep-20261228T132219973287Z-58279.json`

| Field | Value |
| --- | --- |
| requested rev | `14.1.1` |
| resolved commit | `4649aa9700619f94cf9c66876e9549d83420e16c` |
| status | failed |
| failure count | 1 |

| Case | cargo median | sccache median | xqua median | sccache/cargo | xqua/cargo |
| --- | --- | --- | --- | --- | --- |
| cold_virgin | 5079 | 4355 | 11521 | 0.857 | 2.268 |
| cold_warm_vendor | 4765 | 4209 | 6380 | 0.883 | 1.339 |
| noop | 50 | 65 | 101 | 1.300 | 2.020 |
| edit_top | 601 | 1037 | 1841 | 1.725 | 3.063 |
| edit_top_immediate | 481 | 989 | 1777 | 2.056 | 3.694 |
| edit_top_settled | 539 | 989 | 1782 | 1.835 | 3.306 |
| edit_base | 670 | 1376 | 2266 | 2.054 | 3.382 |
| undo_edit | 641 | 1007 | 1848 | 1.571 | 2.883 |
| second_checkout | 5015 | 1810 | 2400 | 0.361 | 0.479 |
| test_cold | 7573 | 6988 | FAIL | 0.923 | n/a |
| test_replay | 1178 | 1155 | SKIP | 0.980 | n/a |

ripgrep xqua won only second checkout, and even that case executed 2 units with 2 racy units and 43 shared hits. undo_edit also executed 2 units. This is not the clean hexyl undo path, where undo executed 0 units and took 1 shared hit.

#### ripgrep raw samples, milliseconds

cold_virgin cargo/sccache/xqua medians are 5079 / 4355 / 11521. Full sample arrays are in the project JSON.

test_cold:

- cargo: `10207, 7573, 7406, 7585, 7434`, status ok
- sccache: `6988, 7151, 7103, 6986, 6916`, status ok
- xqua: failed on repetition 1, no samples

test_replay:

- cargo: `1139, 1169, 1192, 1228, 1178`, status ok
- sccache: `1156, 1133, 1155, 1122, 1176`, status ok
- xqua: skipped after the test_cold failure

#### ripgrep xqua failure

| Field | Value |
| --- | --- |
| Case | `test_cold` |
| Tool | xqua |
| Repetition | 1 |
| Exit | 101 |
| Command | `/Users/lume/xqua-bench-repo/target/release/xqua test -j 4 --no-fail-fast` |
| Full log | `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/oss/fail-ripgrep_test_cold_xqua_rep_1.log` |
| Result line | `tests: suites=2 passed=122 failed=290 ignored=0 doctests=0/0` |

```text
Running tests/tests.rs (.../build/engine/dirs/.../debug/deps/integration-5aad42731965dfb5)
tests/util.rs:319 binary::after_match1_explicit
thread 'binary::after_match1_explicit_count' (905217) panicked at tests/util.rs:319:44:
called `Result::unwrap()` on an `Err` value: Os { code: 2, kind: NotFound, message: "No such file or directory" }
```

The compile finished. Unit tests in the same log include a passing block of 114 tests. The integration tests spawn `rg` and the path lookup fails. Cargo `test_cold` passed all 5 repetitions. An earlier direct `cargo test` of ripgrep 14.1.1 on this host also passed: `298 passed; 0 failed`.

#### ripgrep xqua causal telemetry

| Case | fsyncs | executed | shared_hits | racy |
| --- | --- | --- | --- | --- |
| cold_virgin | 765 | 45 | 0 | 0 |
| cold_warm_vendor | 294 | 45 | 0 | 0 |
| edit_base | 45 | 6 | 0 | 0 |
| edit_top | 11 | 2 | 0 | 2 |
| edit_top_immediate | 11 | 2 | 0 | 2 |
| edit_top_settled | 11 | 2 | 0 | 0 |
| noop | 2 | 0 | 0 | 0 |
| second_checkout | 117 | 2 | 43 | 2 |
| undo_edit | 7 | 2 | 0 | 0 |

`test_cold` and `test_replay` have no successful xqua telemetry in this project record.

#### ripgrep second-checkout disk accounting

| Tool | total_bytes | logical_bytes | target_dirs_bytes | cache_or_build_bytes | xqua_shared_bytes | xqua_vendor_bytes |
| --- | --- | --- | --- | --- | --- | --- |
| cargo | 649077605 | 1866965577 | 1866965577 | 0 | 0 | 0 |
| sccache | 411140462 | 411140462 | 364915869 | 46224593 | 0 | 0 |
| xqua | 614592323 | 618543411 | 30173352 | 588370059 | 139235555 | 105559187 |

### 7.3 mdbook, completed

JSON: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/oss/oss-project-mdbook-20261228T132219973287Z-58279.json`

| Field | Value |
| --- | --- |
| requested rev | `v0.5.4` |
| resolved commit | `2ea30c00f00647d2b3f4c0f79b3e0e1eabc0b66d` |
| status | ok |
| available free disk | 44.77 GiB |

| Case | cargo median | sccache median | xqua median | sccache/cargo | xqua/cargo |
| --- | --- | --- | --- | --- | --- |
| cold_virgin | 23217 | 19427 | 40780 | 0.837 | 1.756 |
| cold_warm_vendor | 18164 | 18587 | 28909 | 1.023 | 1.592 |
| noop | 132 | 112 | 205 | 0.848 | 1.553 |
| edit_top | 1191 | 1075 | 3372 | 0.903 | 2.831 |
| edit_top_immediate | 499 | 941 | 3120 | 1.886 | 6.253 |
| edit_top_settled | 514 | 999 | 3143 | 1.944 | 6.115 |
| edit_base | 1530 | 2547 | 4693 | 1.665 | 3.067 |
| undo_edit | 1248 | 1042 | 309 | 0.835 | 0.248 |
| second_checkout | 18535 | 8067 | 3160 | 0.435 | 0.170 |
| test_cold | 35152 | 33308 | 102774 | 0.948 | 2.924 |
| test_replay | 6680 | 6477 | 9177 | 0.970 | 1.374 |

mdbook xqua wins: undo edit and second checkout. mdbook xqua losses: both cold builds, no-op, all four edit cases, cold test, and test replay. The mdbook xqua test_replay p90 is 39197 ms because of sample `39197`. The median is 9177 ms.

#### mdbook raw samples, milliseconds

cold_virgin:

- cargo: `19971, 23290, 23463, 20261, 23217`
- sccache: `19427, 24624, 19372, 19141, 21439`
- xqua: `45055, 36072, 51258, 40780, 33615`

cold_warm_vendor:

- cargo: `20558, 20643, 18164, 17734, 17772`
- sccache: `18307, 18587, 18776, 18505, 21569`
- xqua: `29175, 28909, 27491, 33344, 26542`

edit_base:

- cargo: `1444, 1960, 1559, 1369, 1530`
- sccache: `5160, 2527, 2788, 2545, 2547`
- xqua: `5146, 4693, 4702, 4646, 4612`

edit_top:

- cargo: `2987, 1164, 1191, 1147, 1243`
- sccache: `1139, 1188, 1075, 1071, 1007`
- xqua: `3530, 3415, 3348, 3278, 3372`

edit_top_immediate:

- cargo: `996, 500, 477, 473, 499`
- sccache: `965, 941, 940, 932, 963`
- xqua: `3356, 3223, 3120, 3060, 3097`

edit_top_settled:

- cargo: `506, 514, 492, 535, 539`
- sccache: `1011, 1020, 999, 983, 992`
- xqua: `3261, 3173, 3143, 3105, 3115`

noop:

- cargo: `119, 132, 137, 113, 141`
- sccache: `99, 112, 111, 116, 116`
- xqua: `213, 439, 205, 196, 182`

second_checkout:

- cargo: `18535, 20077, 17411, 21041, 17757`
- sccache: `10617, 11125, 8035, 8067, 7878`
- xqua: `3685, 2716, 3160, 4317, 2881`

test_cold:

- cargo: `35896, 35152, 34358, 33689, 35927`
- sccache: `33308, 33228, 34523, 33669, 33069`
- xqua: `109444, 103889, 101864, 102774, 102315`

test_replay:

- cargo: `8296, 6680, 6207, 6311, 7954`
- sccache: `6209, 6780, 6477, 6173, 7967`
- xqua: `9177, 9151, 8737, 10230, 39197`

undo_edit:

- cargo: `1248, 1265, 1279, 1222, 1247`
- sccache: `995, 1128, 1053, 1042, 1029`
- xqua: `309, 300, 295, 424, 325`

#### mdbook xqua causal telemetry

| Case | fsyncs | executed | shared_hits | racy | vendor_verify_ms |
| --- | --- | --- | --- | --- | --- |
| cold_virgin | 3192 | 232 | 0 | 0 | 6754 |
| cold_warm_vendor | 1559 | 232 | 0 | 0 | 99 |
| noop | 2 | 0 | 0 | 0 | 68 |
| edit_top | 10 | 1 | 0 | 1 | 37 |
| edit_top_immediate | 10 | 1 | 0 | 1 | 60 |
| edit_top_settled | 15 | 1 | 0 | 0 | 63 |
| edit_base | 57 | 7 | 0 | 0 | 35 |
| undo_edit | 5 | 0 | 1 | 0 | 46 |
| second_checkout | 610 | 0 | 232 | 0 | 76 |
| test_cold | 1887 | 284 | 0 | 0 | 99 |
| test_replay | 3 | 0 | 0 | 0 | 345 |

#### mdbook second-checkout disk accounting

| Tool | total_bytes | logical_bytes | target_dirs_bytes | cache_or_build_bytes | xqua_shared_bytes | xqua_vendor_bytes |
| --- | --- | --- | --- | --- | --- | --- |
| cargo | 1990691101 | 4725394793 | 4725394793 | 0 | 0 | 0 |
| sccache | 1835606497 | 1835606497 | 1526853151 | 308753346 | 0 | 0 |
| xqua | 3309401055 | 3322723887 | 82687566 | 3240036321 | 1747526720 | 197806492 |

### 7.4 flow

Skipped: `insufficient_free_disk` (available `44.75 GiB` < required `60.0 GiB`). No timings.

## 8. Wave 2, deterministic counts

JSON: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/counts-macos-v0120.json`

Markdown: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/counts-macos-v0120.md`

Log: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/counts.log`

Wall clock: 2026-12-28T18:29:53Z to 2026-12-28T18:31:10Z. Exit code 0.

Mode `all`, measured. Tokenizer `xqua_code_bpe_v1`. Context budget 4096 bytes. Host recorded as Darwin arm64 and excluded from `--verify-match`.

### 8.1 Standing agent context tax

| Component | UTF-8 bytes | Lines | BPE approx tokens |
| --- | --- | --- | --- |
| `.agents/rules/xqua.md` | 1285 | 14 | 440 |
| `xqua mcp` `tools/list` (7 tools, cap 8192 B) | 5728 | 1 | 2270 |
| Combined standing tax | 7013 | 15 | 2710 |

### 8.2 Planted failure diagnostics

Saved tokens are positive when `xqua --json` is smaller than the cargo baseline.

| Scenario | Kind | xqua --json B / tok | xqua plain B / tok | cargo default B / tok | cargo short B / tok | Saved vs default | Saved vs short |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 01_type_mismatch | check | 824 / 359 | 2378 / 1154 | 1133 / 442 | 569 / 227 | 83 | -132 |
| 02_signature_cascade_70 | check | 1327 / 553 | 65264 / 31250 | 21853 / 8173 | 4160 / 1589 | 7620 | 1036 |
| 03_unused_import_lint | clippy | 536 / 227 | 1326 / 640 | 653 / 257 | 391 / 156 | 30 | -71 |
| 04_missing_trait_bound | check | 612 / 257 | 2364 / 1150 | 1005 / 397 | 413 / 156 | 140 | -101 |
| 05_lifetime_borrow_error | check | 527 / 220 | 1834 / 860 | 758 / 279 | 457 / 175 | 59 | -45 |
| 06_unit_test_assert_diff | test | 2617 / 1088 | 2430 / 942 | 1593 / 608 | 1431 / 532 | -480 | -556 |
| 07_integration_test_failure | test | 2287 / 967 | 2333 / 899 | 1095 / 417 | 933 / 341 | -550 | -626 |
| 08_doctest_failure | test | 2268 / 972 | 2538 / 1009 | 1903 / 732 | 1741 / 656 | -240 | -316 |
| 09_build_rs_failure | check | 253 / 103 | 259 / 116 | 453 / 192 | 341 / 142 | 89 | 39 |
| 10_stale_cargo_lock | lock_check | 175 / 73 | 109 / 43 | 210 / 63 | 210 / 63 | -10 | -10 |

Totals across the 10 failures:

| Format | total UTF-8 bytes | total BPE tokens | mean BPE tokens |
| --- | --- | --- | --- |
| xqua --json | 11426 | 4819 | 481.9 |
| xqua plain | 80835 | 38063 | 3806.3 |
| cargo default | 30656 | 11560 | 1156.0 |
| cargo short | 10646 | 4037 | 403.7 |

Break-even against the 2710-token standing tax:

- Versus cargo default: mean saved 674.1 tokens per failure. Exact break-even 4.02 failures, ceiling 5.
- Versus cargo short: mean saved -78.2 tokens per failure. No break-even.

`xqua --json` beats cargo default on the compiler and clippy cases, and loses on the three test-failure cases. Against cargo short, only the cascade and the build.rs failure save tokens.

Compared with the v0.11.0 clean counts, the three test-failure JSON sizes fell: unit test 3954/1660 to 2617/1088, integration test 3870/1661 to 2287/967, doctest 3723/1629 to 2268/972. They are still larger than both cargo formats.

### 8.3 Symbol and context lookup

| Query | Full files B / tok | git grep B / tok | xqua intel tok | Saved vs full files | Ratio intel/full files |
| --- | --- | --- | --- | --- | --- |
| compute_impact | 24976 / 9261 | 1586 / 672 | 3488 | 6445 | 0.351 |
| tools_list_value | 133051 / 49952 | 376 / 159 | 2909 | 47202 | 0.058 |
| FrameReader | 12468 / 4666 | 1052 / 430 | 5342 | -246 | 1.048 |
| split_argv | 197994 / 75084 | 2722 / 1175 | 4525 | 71734 | 0.059 |

`git grep` is smaller than xqua intel on every one of these four queries. xqua intel beats full-file reads on three queries and loses on `FrameReader`.

### 8.4 Conservative affected-target impact

| Changed file | Widened | Selected / total | Ratio | Impact JSON B / tok |
| --- | --- | --- | --- | --- |
| `crates/xqua-sim-packs/src/wire.rs` | none | 3 / 157 | 0.019 | 828 / 363 |
| `crates/xqua-mcp/src/framing.rs` | none | 56 / 157 | 0.357 | 6894 / 2979 |
| `crates/xqua-os/src/lock.rs` | none | 140 / 157 | 0.892 | 17459 / 7596 |

### 8.5 Reference input-token cost projection

Prices are the harness reference table as of 2026-12-01. They are not a bill. The failure saving uses the cargo-default comparison.

| Model | USD / 1M input tok | Standing context USD | Net saved / 100 failures vs cargo default USD | Lookup suite saved USD |
| --- | --- | --- | --- | --- |
| claude_opus_4 | 15.00 | 0.040650 | 0.970500 | 1.877025 |
| claude_sonnet_4 | 3.00 | 0.008130 | 0.194100 | 0.375405 |
| gemini_2_5_pro | 1.25 | 0.003388 | 0.080875 | 0.156419 |
| gpt_4_1 | 2.00 | 0.005420 | 0.129400 | 0.250270 |

## 9. Full contents of counts-macos-v0120.md

```markdown
# Deterministic Agent Context and Count Benchmark Report

- Mode: `all` (`measured`)
- Tokenizer: `xqua_code_bpe_v1` (pure-stdlib offline mode)
- Context budget: `4096 bytes`
- Host recorded (excluded from `--verify-match`): `Darwin arm64`

## Standing Agent Context Tax (Release 1 / Roadmap Phase 3)

| Component | Source | UTF-8 Bytes | Lines | BPE Approx Tokens |
| --- | --- | --- | --- | --- |
| `.agents/rules/xqua.md` | repository rule | 1285 | 14 | 440 |
| `xqua mcp` `tools/list` (7 tools, cap 8192 B) | `live_xqua_mcp` | 5728 | 1 | 2270 |
| **Combined Standing Tax** | rules + MCP catalog | **7013** | **15** | **2710** |

## Part A: Planted Failure Diagnostics (Catalogue #2)

| Scenario | Kind | `xqua --json` (B / tok) | `xqua` plain (B / tok) | `cargo` default (B / tok) | `cargo` short (B / tok) | Saved vs `cargo` default (tok) | Saved vs `cargo` short (tok) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `01_type_mismatch` | `check` | 824 / 359 | 2378 / 1154 | 1133 / 442 | 569 / 227 | 83 | -132 |
| `02_signature_cascade_70` | `check` | 1327 / 553 | 65264 / 31250 | 21853 / 8173 | 4160 / 1589 | 7620 | 1036 |
| `03_unused_import_lint` | `clippy` | 536 / 227 | 1326 / 640 | 653 / 257 | 391 / 156 | 30 | -71 |
| `04_missing_trait_bound` | `check` | 612 / 257 | 2364 / 1150 | 1005 / 397 | 413 / 156 | 140 | -101 |
| `05_lifetime_borrow_error` | `check` | 527 / 220 | 1834 / 860 | 758 / 279 | 457 / 175 | 59 | -45 |
| `06_unit_test_assert_diff` | `test` | 2617 / 1088 | 2430 / 942 | 1593 / 608 | 1431 / 532 | -480 | -556 |
| `07_integration_test_failure` | `test` | 2287 / 967 | 2333 / 899 | 1095 / 417 | 933 / 341 | -550 | -626 |
| `08_doctest_failure` | `test` | 2268 / 972 | 2538 / 1009 | 1903 / 732 | 1741 / 656 | -240 | -316 |
| `09_build_rs_failure` | `check` | 253 / 103 | 259 / 116 | 453 / 192 | 341 / 142 | 89 | 39 |
| `10_stale_cargo_lock` | `lock_check` | 175 / 73 | 109 / 43 | 210 / 63 | 210 / 63 | -10 | -10 |

- Break-even vs `cargo` default: `5` failures (exact `4.02`, mean saved `674.1` tok/failure against `2710` standing tok).
- Break-even vs `cargo --message-format=short`: `None` failures (exact `None`, mean saved `-78.2` tok/failure).

## Part B: Code Lookup and Impact Cost (Catalogue #5)

### Symbol and Context Queries

| Query | Full Files (B / tok) | `git grep` (B / tok) | `xqua intel` symbols+context (tok) | Saved Tokens | Ratio (intel / baseline) |
| --- | --- | --- | --- | --- | --- |
| `compute_impact` | 24976 / 9261 | 1586 / 672 | 3488 | 6445 | 0.351 |
| `tools_list_value` | 133051 / 49952 | 376 / 159 | 2909 | 47202 | 0.058 |
| `FrameReader` | 12468 / 4666 | 1052 / 430 | 5342 | -246 | 1.048 |
| `split_argv` | 197994 / 75084 | 2722 / 1175 | 4525 | 71734 | 0.059 |

### Conservative Affected-Target Impact Queries

| Changed File | Widened | Selected / Total Targets | Ratio | Impact JSON (B / tok) |
| --- | --- | --- | --- | --- |
| `crates/xqua-sim-packs/src/wire.rs` | `none` | 3 / 157 | 0.019 | 828 / 363 |
| `crates/xqua-mcp/src/framing.rs` | `none` | 56 / 157 | 0.357 | 6894 / 2979 |
| `crates/xqua-os/src/lock.rs` | `none` | 140 / 157 | 0.892 | 17459 / 7596 |

## Reference Input-Token Cost Projection (as of `2026-12-01`)

| Model | USD / 1M Input Tok | Standing Context USD | Net Saved / 100 Failures vs `cargo` default (USD) | Lookup Suite Saved (USD) |
| --- | --- | --- | --- | --- |
| `claude_opus_4` | $15.00 | $0.040650 | $0.970500 | $1.877025 |
| `claude_sonnet_4` | $3.00 | $0.008130 | $0.194100 | $0.375405 |
| `gemini_2_5_pro` | $1.25 | $0.003388 | $0.080875 | $0.156419 |
| `gpt_4_1` | $2.00 | $0.005420 | $0.129400 | $0.250270 |
```

## 10. Findings an analyzing agent should not collapse

1. Harness v2 worked. S2, S3, S6, and S7 failed, and the suite still wrote a promote JSON, checkpoints, and failure logs. The first v0.12.0 attempt aborted at S2 and wrote no promote JSON.
2. A faster median is not a pass when the semantic check fails. S1 is the example. xqua median 15871 ms versus cargo 27518 ms, and every pair still executed 22 or 24 units.
3. S0 passing at 1.126 does not make the promotion result publishable. The host is Darwin and virtualized, and the profile is `cloud-diagnostic`.
4. S9 passing means the warm `--read-patch off` no-op held on this run. It does not repair S2, S3, S6, S7, or ripgrep.
5. The daemon harness change removed the earlier `XQUA_NO_DAEMON` failures. S6 and S7 still failed on `test_sibling_child_never_holds_action_lock`.
6. hexyl and mdbook second checkout remain the clear xqua wins. Incremental edits on those projects remain losses. ripgrep second checkout was faster than cargo, but xqua still executed 2 units.
7. ripgrep `cargo test_cold` passed. `xqua test_cold` failed 290 integration tests at `tests/util.rs:319` with `NotFound`. `xqua test_replay` was skipped, not measured.
8. Wave 2 token savings depend on the cargo baseline. Against cargo default, compiler diagnostics pay back the 2710-token standing tax after 5 failures. Against cargo short, `xqua --json` costs more tokens on average.
9. S5 partial proxy uses only S0, S4a, and S4b. Its negative saving is dominated by S4a, where xqua was 3.731x slower. It is not a full-suite CI claim.
10. flow has no result. The skip is a disk gate, not a build failure.

## 11. Artifact index

Archive root: `/Users/lume/bench-archive/macos-v0120-h2-20261228T122351Z/`

- `MACOS-V0120-H2-REPORT.md` (this document)
- `host.txt`
- `portable.log`
- `portable.exit`
- `promote-20261228T122451367883000Z.json`
- `checkpoints/scenario-S0.json`
- `checkpoints/scenario-S1.json`
- `checkpoints/scenario-S2.json`
- `checkpoints/scenario-S3.json`
- `checkpoints/scenario-S4a.json`
- `checkpoints/scenario-S6.json`
- `checkpoints/scenario-S7.json`
- `checkpoints/scenario-S9.json`
- `run-20261228T122451367883000Z/` pair JSON, `pairs.ndjson`, setup JSON
- `logs/cargo.log`
- `logs/engine.log`
- `logs/fail-cargo-test-cargo.log`
- `logs/fail-xqua-s3-warm-clippy.log`
- `logs/fail-xqua-s6-warm.log`
- `logs/fail-xqua-s7-warm.log`
- `oss.log`
- `oss.exit`
- `oss/oss-bench-20261228T132219973287Z-58279.json`
- `oss/oss-bench-20261228T132219973287Z-58279.md`
- `oss/oss-project-hexyl-20261228T132219973287Z-58279.json`
- `oss/oss-project-ripgrep-20261228T132219973287Z-58279.json`
- `oss/oss-project-mdbook-20261228T132219973287Z-58279.json`
- `oss/fail-ripgrep_test_cold_xqua_rep_1.log`
- `counts.log`
- `counts.exit`
- `counts-macos-v0120.json`
- `counts-macos-v0120.md`

There is no `checkpoints/scenario-S4b.json` and no `checkpoints/scenario-S5.json` in the archive listing. S4b results are in the promote JSON. S5 is derived.

Timestamps in the harness JSON and logs are UTC. The operator timezone for this task is Asia/Calcutta, UTC+5:30.

- Wave 1A 2026-12-28T12:24:29Z to 13:22:04Z is 17:54:29 IST to 18:52:04 IST.
- Wave 1B 2026-12-28T13:22:19Z to 18:29:39Z is 18:52:19 IST to 23:59:39 IST.
- Wave 2 2026-12-28T18:29:53Z to 18:31:10Z is 23:59:53 IST to 2026-12-29 00:01:10 IST.
