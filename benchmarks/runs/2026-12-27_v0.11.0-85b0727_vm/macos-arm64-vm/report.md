# xqua macOS Wave 1 and Wave 2 benchmark report

This document is the complete record of the macOS Apple Silicon benchmark run. It is written so another agent can analyze the results without the original chat, the harness source, or the raw logs. Numbers below come from the archived JSON and Markdown artifacts. Where a scenario produced no result artifact, that absence is stated explicitly.

## 1. Verdict

The requested Mac benchmarks were **not** all created successfully.

| Wave | Requested | Outcome |
| --- | --- | --- |
| Wave 1A portable promotion | S0, S1, S2, S3, S4a, S4b, S5, S6, S7, S9 | Partial. Measured S0, S1, S4a, S4b, S9. S2 and S3 failed. S5, S6, S7 were not run because they depend on the failed test/clippy paths. |
| Wave 1B external OSS | hexyl, ripgrep, mdbook, flow; tools cargo, sccache, xqua; 5 reps | Partial. hexyl and mdbook completed. flow skipped for disk. ripgrep produced no result JSON. |
| Wave 2 deterministic counts | `--mode all` | Completed. `counts-macos.json` and `counts-macos.md` exist. Counts exit code 0. |

The xqua checkout was not modified. Final `git status --porcelain` was empty. Nothing was committed or pushed to `InTacht/xqua` or to the personal fork.

Archive root:

`/Users/lume/bench-archive/macos-20261227T082741Z`

This report:

`/Users/lume/bench-archive/macos-20261227T082741Z/MACOS-BENCH-REPORT.md`

## 2. Task constraints and source identity

- Task name: `yc-xqua-bench-mac`
- Required source: personal fork branch `bench/wave0`
- Clone URL: `https://github.com/YxKxIxNxG/xqua.git`
- Checkout path: `/Users/lume/xqua-bench-repo`
- Commit: `85b07272263e81b7b8bc774a15b3751cc3970782`
- Commit subject: `scripts: add Wave 0 cross-OS benchmark harnesses and docs`
- Branch: `bench/wave0`
- Forbidden target: do not modify, commit to, or push `InTacht/xqua`
- Binary: `/Users/lume/xqua-bench-repo/target/release/xqua`
- Binary version: `xqua 0.11.0`
- Binary sha256: `8a07ab4560bc3358d1ebf76f770076fefef2e06d2d41275229dfea86fd2b3421`
- Release path: true
- Test hooks: false. Verified with `PYTHONDONTWRITEBYTECODE=1 python3 -B -I` that `target/release/xqua` contains zero `XQUA_TEST_` byte strings.

Build path actually used:

1. `xqua` was not on PATH, so `make bootstrap` ran once (`cargo build --release -p xqua-cli --bin xqua`).
2. `xqua build --release -p xqua-cli` first failed with `conformance.sources_missing` because sources were not fetched.
3. `xqua lock --check --json` succeeded (`packages=146`, lock identical).
4. `xqua fetch` fetched 119 crates.
5. `xqua build --release -p xqua-cli` then succeeded.
6. Hook check passed again.

The repository `rust-toolchain.toml` pins `stable`. At build time the active compiler inside the checkout was rustc 1.101.0. Benchmark harnesses that pin a channel used `1.97.1-aarch64-apple-darwin`.

## 3. Host and toolchain

Recorded at archive creation, 2026-12-27T08:27:41Z (13:57:41 IST):

| Item | Value |
| --- | --- |
| OS | Darwin Grok-Build.local 25.6.0, `RELEASE_ARM64_VMAPPLE`, arm64 |
| CPU | Apple M4 Pro (Virtual) |
| Logical CPUs | 6 |
| Memory | 10737418240 bytes (10 GiB) |
| Filesystem | APFS |
| Disk at start | 104 GiB volume, 35 GiB used, 49 GiB available |
| Virtualization | `virt_kind=apple_hv`, not bare metal |
| Sandbox backend recorded by Wave 1A | seatbelt |
| Quiet source | macos_iostat |
| sccache | 0.23.0, installed with Homebrew because Wave 1B requires it and it was absent |
| Rust 1.97.1 | rustc 1.97.1 (8bab26f4f 2026-07-14), cargo 1.97.1 (c980f4866 2026-06-30), clippy 0.1.97, rustfmt installed |
| Default rustc outside a pinned workspace | rustc 1.101.0 (4fe83d837 2026-12-22) after rustup auto-installed stable |
| Python | 3.12.16 |
| Wave 1A jobs | 4 (`min(nproc, 4)`) |
| Wave 1A runs / min-quiet | 10 / 8 |
| Wave 1A worktrees | 3 |
| Wave 1A daemon | off |
| Wave 1B reps / jobs | 5 / 4 |
| Wave 1B daemon | off |

Wave 1A fsync probe, 50 samples of 4 KiB write plus `os.fsync`:

| Phase | n | median_us | p90_us | max_us |
| --- | ---: | ---: | ---: | ---: |
| before | 50 | 58 | 90 | 155 |
| after | 50 | 65 | 198 | 217 |

Disk gate threshold in the harness is 5000 us. Both probes are far below that.

This host cannot produce a publishable bare-metal Linux promotion claim. The harness recorded `measurement_valid=false` and `publishable=false` with reasons including `host_not_linux` and `host_virtualized`.

## 4. How to read the numbers

- All wall times are milliseconds unless marked otherwise.
- Wave 1A `speedup_x` is cargo median divided by xqua median. Greater than 1 means xqua was faster. `ratio_xqua_over_cargo` is the inverse.
- Wave 1B tables report medians over 5 repetitions. `xqua/cargo` greater than 1 means xqua took longer than cargo.
- Wave 1A S0 bar is `xqua <= 1.15 x cargo`.
- P0-A refers to the warm no-op fsync budget. The documented invariant is 2 fsyncs on a warm no-op build.
- These Mac numbers are engineering measurements on a virtualized host. They are not bare-metal promotion evidence.

## 5. Deviations from the exact requested commands

The exact commands failed on this host. Measured reruns used external workarounds. The xqua git checkout was left unmodified. An analyzing agent must treat the measured numbers as coming from those reruns, not from the unmodified exact commands.

### 5.1 Wave 1A worktree location

Exact command failed before any scenario ran.

Error:

```text
target_dir.unsafe_root
.../promote/seed/target is unsafe as target-dir (resides inside xqua home ...)
```

Cause: `bench_portable.py` extracts seed and scenario worktrees under `$XQUA_HOME/promote/...`. xqua 0.11.0 refuses a workspace `target/` inside the xqua home unless the workspace is a session worktree under `<home>/sessions/`.

Workaround used for measurement: `$XQUA_HOME` stayed at `$HOME/.cache/xqua-portable-*`, and `$XQUA_HOME/promote` was a symlink to a sibling `$HOME/.cache/xqua-portable-wt-*` directory. CAS, vendor, and results stayed in `XQUA_HOME`. After realpath, worktree `target/` directories were outside the home.

### 5.2 Wave 1A shared-store reset

After the symlink workaround, S0 pair 1 still failed.

Observed failures:

```text
error[build.store_write]: ... Permission denied (os error 13)
xqua supervisor: failed to run ".../build-script-build": Permission denied (os error 13)
```

Cause: shared-store directories are mode 0555. `bench_portable.rmtree_force` chmods only the failing path to `stat.S_IREAD|stat.S_IWRITE` (0600). On Unix that strips the directory execute bit, and unlink still fails because the parent directory is not writable. Cold reset therefore left the seed store in place. S0 then reused seed artifacts and failed.

Workaround used for measurement: an external runner replaced `rmtree_force` with the walk-and-chmod used by `bench_oss.py` (directories get execute, files get write). After that, S0 completed.

### 5.3 Wave 1B toolchain pin

Exact Wave 1B command failed on the first xqua build:

```text
xqua: toolchain.no_channel: no Rust toolchain is selected for this workspace
```

Cause: `bench_oss.py` does not pin a Rust channel. The cloned OSS trees had no `rust-toolchain.toml` and no `xqua.lock`. Cargo would otherwise have used the host default, which was not the 1.97.1 bench toolchain.

Workaround used for measurement: an external wrapper wrote `rust-toolchain.toml` with channel `1.97.1-aarch64-apple-darwin` when the clone had no existing pin, and set `RUSTUP_TOOLCHAIN` for cargo, sccache, and xqua.

### 5.4 Wave 1B color environment

After the toolchain pin, hexyl `test_cold` cargo failed. Color tests including `colors::binary_colors`, `colors::groupsize_colors`, and `colors::hex_colors` received uncolored output even with `--color=always`.

Cause: the agent shell exported `NO_COLOR=1`, `FORCE_COLOR=0`, and `TERM=dumb`.

Workaround used for measurement: unset `NO_COLOR` and `FORCE_COLOR`, set `TERM=xterm-256color`.

### 5.5 Wave 1B ripgrep edit injection

First ripgrep attempt failed on `edit_base` cargo rep 1:

```text
error: missing documentation for a constant
crates/matcher/src/lib.rs
pub const XQUA_OSS_BASE_EDIT: u64 = 3001;
#![deny(missing_docs)]
```

Cause: the harness appends `#[allow(dead_code)] pub const XQUA_OSS_BASE_EDIT` and does not allow `missing_docs`.

Workaround on the retry: the external wrapper rewrote that injected attribute to `#[allow(dead_code, missing_docs)]`. The retry got past `edit_base`, then failed later. See section 8.

### 5.6 Wave 2 synthetic workspace pin

Exact Wave 2 command failed immediately:

```text
baseline 3-crate synthetic workspace failed clean xqua check: toolchain.no_channel
```

Cause: `bench_counts.py` materializes a synthetic workspace with no `rust-toolchain.toml`.

Workaround used for measurement: an external wrapper wrote the 1.97.1 pin into that synthetic workspace and set `RUSTUP_TOOLCHAIN`.

### 5.7 Other operational deviations

- `sccache` was installed because Wave 1B requires it and it was not on PATH.
- Wave 1A and Wave 1B were run under tmux, with logs written to the archive.
- Two Wave 1A attempts were interrupted by VM reboot/hibernation. Those attempts produced no final promote JSON. Partial pair JSON was kept under `wave1a-interrupted-0911/` and `wave1a-partial-*`.
- One S1 attempt recorded `anyhow` build-script `SIGKILL` shortly before a VM reboot. The later measured S1 run completed all 10 pairs.
- After S2 and S3 failed, the measured Wave 1A command was narrowed to `--scenarios S0,S1,S4a,S4b,S9`.
- After the combined OSS command stopped on ripgrep, mdbook and flow were run as a separate invocation, then ripgrep was retried alone.

## 6. Wave 1A results

Measured run:

- Start: 2026-12-27T10:09:30Z (15:39:30 IST)
- End: 2026-12-27T10:46:08Z (16:16:08 IST)
- Exit code: 1
- Result: `/Users/lume/bench-archive/macos-20261227T082741Z/promote-20261227T100930656376000Z.json`
- Log: `/Users/lume/bench-archive/macos-20261227T082741Z/portable.log`
- `dirty=false`
- `publishable=false`
- `measurement_valid=false`
- `targets_met=false`
- Reasons: `extra_scenario_failed:S9`, `host_not_linux`, `host_virtualized`, `scenario_failed:S1`, `semantic_check_failed:S1`, `semantic_check_failed:S9`
- store_bytes: 115616214
- pack_bytes: 64308935

### 6.1 Scenario status

| Scenario | Requested | Status | Notes |
| --- | --- | --- | --- |
| S0 | yes | measured, PASS | 10/10 quiet pairs, semantic 10/10 |
| S1 | yes | measured, FAIL | Timing completed. Semantic check failed on all 10 pairs. |
| S2 | yes | failed, no final scenario record | cargo workspace test failed. xqua pair 1 succeeded. |
| S3 | yes | failed, no final scenario record | xqua warm clippy failed under `-D warnings`. |
| S4a | yes | measured, REPORTED | semantic 10/10 |
| S4b | yes | measured, REPORTED | semantic 10/10 |
| S5 | yes | not run | Derived from S0 through S4b. S2 and S3 missing. |
| S6 | yes | not run | Uses `cargo test --workspace`, same failure class as S2. |
| S7 | yes | not run | Uses `cargo test --workspace`, same failure class as S2. |
| S9 | yes | measured, FAIL | All 6 cells conclusive. Warm semantic check failed on the three `read_patch=off` cells. |

### 6.2 Timing summary

| Scenario | xqua median ms | xqua p90 ms | cargo median ms | cargo p90 ms | ratio xqua/cargo | speedup_x | verdict |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| S0 | 14841 | 17963 | 14063 | 15794 | 1.055 | 0.948 | PASS |
| S1 | 16105 | 20575 | 28125 | 32103 | 0.573 | 1.746 | FAIL |
| S4a | 465 | 485 | 133 | 153 | 3.496 | 0.286 | REPORTED |
| S4b | 1147 | 1249 | 1495 | 1570 | 0.767 | 1.303 | REPORTED |

S0 bar: xqua <= 1.15 x cargo. Measured ratio 1.055. PASS.

### 6.3 Per-pair samples

S0 xqua_ms: 18478, 16010, 15313, 14841, 14580, 14742, 14577, 14842, 14753, 17963

S0 cargo_ms: 17145, 15794, 14479, 14175, 14103, 13840, 13967, 14063, 13762, 13956

S1 xqua_ms: 16267, 15734, 16105, 20575, 21103, 18007, 18561, 15473, 15520, 15849

S1 cargo_ms: 27043, 28839, 31162, 28949, 35177, 32103, 28125, 28049, 27425, 26871

S4a xqua_ms: 594, 465, 462, 470, 485, 454, 460, 453, 465, 477

S4a cargo_ms: 137, 167, 132, 139, 133, 135, 131, 133, 133, 153

S4b xqua_ms: 1060, 1347, 1247, 1249, 1047, 1170, 1080, 1130, 1147, 1149

S4b cargo_ms: 1570, 1495, 1767, 1516, 1489, 1491, 1511, 1499, 1489, 1484

All of those pairs were quiet.

### 6.4 S1 semantic failure

S1 was faster than cargo, and every pair failed the semantic check.

Pair 1 detail:

- executed: 24
- executed_portable: 4
- shared_hits: 316
- per extra worktree: executed 12, executed_portable 2, shared_hits 158

Pairs 2 through 10:

- executed: 22
- executed_portable: 2
- shared_hits: 318
- per extra worktree: executed 11, executed_portable 1, shared_hits 159

The timing win and the semantic failure are both real. Do not treat S1 as a clean shared-store reuse pass.

### 6.5 S2 failure

Log: `portable-s2-cargo-fail.log` and `wave1a-s2-fail/`.

Sequence: S0 and S1 completed, S2 warmup started, pair 1 failed with `S2 cargo nonzero on pair 1`.

xqua S2 pair 1: ok, exit 0, affected packages `xqua-sim-packs` only, 11 tests passed.

cargo `test --workspace` failed:

```text
lock::tests::test_lock_sandbox_offline_vs_online
panicked at crates/xqua-cli/src/lock.rs:1977:9
assertion failed: online.optional_ro_paths.contains(&PathBuf::from("/run/systemd/resolve"))
test result: FAILED. 92 passed; 1 failed
```

That assertion is Linux-specific. The test is not gated to Linux in this commit. Because S2 requires cargo to exit 0, the scenario cannot complete on this macOS host without a source change. The checkout was not changed.

### 6.6 S3 failure

Log: `portable-s3-clippy-fail.log` and `wave1a-s3-fail/`.

S3 runs clippy with `--workspace --all-targets -- -D warnings`. xqua warm clippy exited 101:

```text
error: unused import: `std::os::unix::fs::MetadataExt`
crates/xqua-os/src/sys/unix.rs:4:5
note: `-D unused-imports` implied by `-D warnings`
```

The same unused import is only a warning under ordinary check/build. S3 cannot complete on this commit while that import remains and clippy denies warnings.

### 6.7 S9 cost-of-safety matrix

Verdict FAIL. Conclusive true. Semantic failures: 30. All 30 are warm runs in the three `read_patch=off` cells, each with `executed=17`. The three `read_patch=auto` cells did not contribute those semantic failures.

macOS reported `read_patch_backend=unsupported` for `read_patch=auto`.

| Cell | cold median ms | cold p90 ms | cold fsyncs | warm median ms | warm p90 ms | warm fsyncs | cold ratio vs off/off | warm ratio vs off/off |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sandbox=off, read_patch=off | 13418 | 14350 | 175 | 1431 | 1473 | 23 | 1.000 | 1.000 |
| sandbox=off, read_patch=auto | 14676 | 15505 | 962 | 119 | 141 | 2 | 1.094 | 0.083 |
| sandbox=auto, read_patch=off | 13928 | 14592 | 175 | 1488 | 1555 | 23 | 1.038 | 1.040 |
| sandbox=auto, read_patch=auto | 14961 | 16476 | 962 | 157 | 183 | 2 | 1.115 | 0.110 |
| sandbox=require, read_patch=off | 14775 | 16695 | 175 | 1555 | 1596 | 23 | 1.101 | 1.087 |
| sandbox=require, read_patch=auto | 20804 | 23615 | 962 | 147 | 168 | 2 | 1.550 | 0.103 |

Default cell `sandbox=auto, read_patch=auto`: cold 14961 ms, warm 157 ms, cold ratio 1.115, warm ratio 0.110 versus the off/off baseline.

## 7. P0-A fsync counts

| Source | Case | fsyncs | executed | Notes |
| --- | --- | ---: | ---: | --- |
| Wave 1A S9 | warm, read_patch=auto, all three sandbox modes | 2 | not the failing off cells | Matches the 2-fsync warm no-op budget |
| Wave 1A S9 | warm, read_patch=off, all three sandbox modes | 23 | 17 | Semantic check failed |
| Wave 1A S9 | cold, read_patch=off | 175 | | |
| Wave 1A S9 | cold, read_patch=auto | 962 | | backend unsupported on macOS |
| Wave 1B hexyl | xqua noop | 2 | 0 | |
| Wave 1B hexyl | xqua test_replay | 3 | 0 | |
| Wave 1B mdbook | xqua noop | 2 | 0 | |
| Wave 1B mdbook | xqua test_replay | 3 | 0 | |

The 2-fsync warm no-op holds on this Mac for S9 `read_patch=auto` and for OSS noop. It does not hold for S9 `read_patch=off`, where warm fsyncs were 23 and 17 units still executed.

## 8. Wave 1B results

Requested projects: hexyl v0.17.0, ripgrep 14.1.1, mdbook v0.5.4, flow HEAD.

Requested tools: cargo, sccache, xqua.

Requested reps: 5. min-free-gb: 15. flow additionally requires 60 GiB free.

### 8.1 Project status

| Project | Status | Artifact |
| --- | --- | --- |
| hexyl | completed after toolchain pin and color-environment fix | `oss/oss-project-hexyl-20261227T110809742473Z-63253.json` |
| ripgrep | failed, no result JSON | first failure `oss-ripgrep-missing-docs-fail.log`; retry failure `oss-ripgrep-xqua-test-fail.log` |
| mdbook | completed | `oss/oss-project-mdbook-20261227T112851998893Z-95222.json` |
| flow | skipped | `insufficient_free_disk`, available 48.31 GiB, required 60.0 GiB |

Resolved commits:

- hexyl: `8eb6d4771ce1ec7af65d06bd335457783b77d557` (`v0.17.0`)
- mdbook: `2ea30c00f00647d2b3f4c0f79b3e0e1eabc0b66d` (`v0.5.4`)

mdbook/flow suite window: 2026-12-27T11:28:51Z to 2026-12-27T12:13:22Z. Suite exit 0 because flow was a clean skip and mdbook completed.

### 8.2 hexyl medians

| Case | cargo median | cargo p90 | sccache median | sccache p90 | xqua median | xqua p90 | xqua/cargo | xqua speedup vs cargo |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| cold_virgin | 3425 | 3540 | 3577 | 4125 | 6632 | 7758 | 1.936 | 0.516 |
| cold_warm_vendor | 3288 | 4111 | 3415 | 3596 | 4588 | 4821 | 1.395 | 0.717 |
| noop | 43 | 46 | 50 | 70 | 87 | 397 | 2.023 | 0.494 |
| edit_top | 280 | 322 | 373 | 404 | 813 | 868 | 2.904 | 0.344 |
| edit_top_immediate | 210 | 215 | 332 | 340 | 732 | 765 | 3.486 | 0.287 |
| edit_top_settled | 242 | 252 | 347 | 376 | 779 | 818 | 3.219 | 0.311 |
| edit_base | 310 | 319 | 505 | 528 | 990 | 1448 | 3.194 | 0.313 |
| undo_edit | 289 | 316 | 351 | 391 | 116 | 136 | 0.401 | 2.491 |
| second_checkout | 3247 | 3386 | 1874 | 2441 | 589 | 667 | 0.181 | 5.513 |
| test_cold | 5767 | 5862 | 5721 | 6738 | 7810 | 9984 | 1.354 | 0.738 |
| test_replay | 340 | 349 | 347 | 373 | 236 | 624 | 0.694 | 1.441 |

hexyl samples, ms:

- cold_virgin cargo `[3540, 3382, 3395, 3437, 3425]`, sccache `[4125, 3661, 3510, 3577, 3539]`, xqua `[6755, 6632, 6504, 7758, 6360]`
- noop xqua `[89, 397, 63, 67, 87]`. The 397 ms sample pulls p90 up. Median remains 87.
- test_replay xqua `[216, 236, 624, 228, 245]`. The 624 ms sample pulls p90 up. Median remains 236.

hexyl xqua telemetry:

| Case | fsyncs | executed | shared_hits | racy | vendor_verify_ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| cold_virgin | 455 | 46 | 0 | 0 | 1500 |
| cold_warm_vendor | 307 | 46 | 0 | 0 | 16 |
| noop | 2 | 0 | 0 | 0 | 19 |
| edit_top | 10 | 1 | 0 | 1 | 16 |
| edit_top_immediate | 10 | 1 | 0 | 1 | 16 |
| edit_top_settled | 15 | 1 | 0 | 0 | 22 |
| edit_base | 22 | 2 | 0 | 0 | 18 |
| undo_edit | 5 | 0 | 1 | 0 | 17 |
| second_checkout | 117 | 0 | 46 | 0 | 18 |
| test_cold | 472 | 73 | 0 | 0 | 15 |
| test_replay | 3 | 0 | 0 | 0 | 19 |

hexyl second-checkout disk:

| Tool | scope | total_bytes | target_dirs_bytes | cache_or_build_bytes |
| --- | --- | ---: | ---: | ---: |
| cargo | target_dirs | 256967941 | 562559971 | 0 |
| sccache | sccache_dir_plus_target_dirs | 212601300 | 195220648 | 17380652 |
| xqua | xqua_home_build_plus_target_dirs | 524791792 | 11867438 | 516485090 |

xqua shared bytes 215008515, vendor bytes 128134941. The harness `total_bytes` and `target_dirs_bytes` are not the same accounting view. Use the JSON fields as recorded. Do not recompute a single disk winner from one column without reading `scope`.

### 8.3 mdbook medians

| Case | cargo median | sccache median | xqua median | sccache/cargo | xqua/cargo |
| --- | ---: | ---: | ---: | ---: | ---: |
| cold_virgin | 19563 | 18540 | 35021 | 0.948 | 1.790 |
| cold_warm_vendor | 18089 | 18338 | 27952 | 1.014 | 1.545 |
| noop | 124 | 119 | 196 | 0.960 | 1.581 |
| edit_top | 1207 | 1198 | 3448 | 0.993 | 2.857 |
| edit_top_immediate | 524 | 989 | 3286 | 1.887 | 6.271 |
| edit_top_settled | 526 | 1066 | 3390 | 2.027 | 6.445 |
| edit_base | 1455 | 2783 | 5050 | 1.913 | 3.471 |
| undo_edit | 1296 | 1099 | 314 | 0.848 | 0.242 |
| second_checkout | 18370 | 8491 | 2402 | 0.462 | 0.131 |
| test_cold | 34617 | 33129 | 67867 | 0.957 | 1.961 |
| test_replay | 6399 | 6325 | 8751 | 0.988 | 1.368 |

mdbook samples, ms:

- cold_virgin cargo `[19563, 18985, 18423, 20235, 19815]`, sccache `[18540, 18776, 18611, 18343, 18524]`, xqua `[36276, 34194, 33787, 35021, 36217]`
- test_cold xqua `[102444, 70057, 67867, 59514, 57699]`. High spread. Median 67867.
- second_checkout xqua `[2895, 2306, 2402, 2886, 2300]`

mdbook xqua telemetry:

| Case | vendor_verify_ms | fsyncs | executed | racy | shared_hits |
| --- | ---: | ---: | ---: | ---: | ---: |
| cold_virgin | 10199 | 3193 | 232 | 0 | 0 |
| cold_warm_vendor | 85 | 1559 | 232 | 0 | 0 |
| noop | 58 | 2 | 0 | 0 | 0 |
| edit_top | 45 | 10 | 1 | 1 | 0 |
| edit_top_immediate | 63 | 10 | 1 | 1 | 0 |
| edit_top_settled | 61 | 15 | 1 | 0 | 0 |
| edit_base | 42 | 59 | 7 | 0 | 0 |
| undo_edit | 40 | 5 | 0 | 0 | 1 |
| second_checkout | 67 | 610 | 0 | 0 | 232 |
| test_cold | 52 | 1887 | 284 | 0 | 0 |
| test_replay | 63 | 3 | 0 | 0 | 0 |

mdbook second-checkout disk, as printed by the harness:

| Tool | scope | Total Bytes | Target Dirs Bytes | Cache or Build Bytes |
| --- | --- | ---: | ---: | ---: |
| cargo | target_dirs | 1990690915 | 4725394607 | 0 |
| sccache | sccache_dir_plus_target_dirs | 1835608706 | 1526852369 | 308756337 |
| xqua | xqua_home_build_plus_target_dirs | 3309001679 | 82687566 | 3239636945 |

### 8.4 ripgrep failure on the retry

Retry window: 2026-12-27T12:15:35Z to 2026-12-27T12:31:30Z. Exit 2. No `oss-project-ripgrep-*.json`.

Failure line:

```text
bench_oss: ripgrep test_cold xqua rep 1 failed with exit 101: .../target/release/xqua test -j 4 --no-fail-fast
```

The harness log retained only the tail of the test output. That tail shows a passing suite: `114 passed; 0 failed`. The failing test name is not in the archived log. Do not invent it. A later analysis needs a fresh `xqua test` of ripgrep 14.1.1 on this host, with the same 1.97.1 pin, to identify the failing suite.

Because the project aborted, there are no ripgrep medians.

### 8.5 flow skip

```text
Skipped: insufficient_free_disk (available 48.31 GiB < required 60.0 GiB).
```

This skip is the documented macOS behavior when free disk is below 60 GB. It is not a build failure.

## 9. Wave 2 results

- Start: 2026-12-27T12:38:24Z (18:08:24 IST)
- End: 2026-12-27T12:38:54Z (18:08:54 IST)
- Exit code: 0
- JSON: `/Users/lume/bench-archive/macos-20261227T082741Z/counts-macos.json`
- Markdown: `/Users/lume/bench-archive/macos-20261227T082741Z/counts-macos.md`
- Mode: all, measured
- Tokenizer: `xqua_code_bpe_v1`
- Context budget: 4096 bytes
- Host recorded: Darwin arm64
- Repo path recorded: `/Users/lume/xqua-bench-repo`
- Synthetic workspace crates: `core_types`, `engine_mid`, `app_top`

Headline counts:

- Standing tax: 7013 UTF-8 bytes, 2710 BPE approx tokens
- Break-even vs cargo default: 6 failures, exact 5.60, mean saved 483.8 tokens per failure
- Break-even vs cargo short: none, mean saved -266.1 tokens per failure
- Failure totals, xqua JSON: 15801 bytes, 6722 tokens
- Failure totals, xqua plain: 80637 bytes, 38018 tokens
- Failure totals, cargo default: 30656 bytes, 11560 tokens
- Failure totals, cargo short: 10696 bytes, 4061 tokens

Full counts Markdown follows, copied from `counts-macos.md`.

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
| `01_type_mismatch` | `check` | 824 / 359 | 2378 / 1156 | 1133 / 442 | 569 / 227 | 83 | -132 |
| `02_signature_cascade_70` | `check` | 1327 / 553 | 65264 / 31252 | 21853 / 8173 | 4160 / 1589 | 7620 | 1036 |
| `03_unused_import_lint` | `clippy` | 536 / 227 | 1326 / 642 | 653 / 257 | 391 / 156 | 30 | -71 |
| `04_missing_trait_bound` | `check` | 612 / 257 | 2364 / 1152 | 1005 / 397 | 463 / 180 | 140 | -77 |
| `05_lifetime_borrow_error` | `check` | 527 / 220 | 1834 / 862 | 758 / 279 | 457 / 175 | 59 | -45 |
| `06_unit_test_assert_diff` | `test` | 4613 / 1951 | 2426 / 952 | 1593 / 608 | 1431 / 532 | -1343 | -1419 |
| `07_integration_test_failure` | `test` | 3211 / 1362 | 2143 / 822 | 1095 / 417 | 933 / 341 | -945 | -1021 |
| `08_doctest_failure` | `test` | 3723 / 1617 | 2534 / 1019 | 1903 / 732 | 1741 / 656 | -885 | -961 |
| `09_build_rs_failure` | `check` | 253 / 103 | 259 / 118 | 453 / 192 | 341 / 142 | 89 | 39 |
| `10_stale_cargo_lock` | `lock_check` | 175 / 73 | 109 / 43 | 210 / 63 | 210 / 63 | -10 | -10 |

- Break-even vs `cargo` default: `6` failures (exact `5.60`, mean saved `483.8` tok/failure against `2710` standing tok).
- Break-even vs `cargo --message-format=short`: `None` failures (exact `None`, mean saved `-266.1` tok/failure).

## Part B: Code Lookup and Impact Cost (Catalogue #5)

### Symbol and Context Queries

| Query | Full Files (B / tok) | `git grep` (B / tok) | `xqua intel` symbols+context (tok) | Saved Tokens | Ratio (intel / baseline) |
| --- | --- | --- | --- | --- | --- |
| `compute_impact` | 24976 / 9261 | 1586 / 672 | 3492 | 6441 | 0.352 |
| `tools_list_value` | 132992 / 49930 | 376 / 159 | 2913 | 47176 | 0.058 |
| `FrameReader` | 12468 / 4666 | 1052 / 430 | 5346 | -250 | 1.049 |
| `split_argv` | 195945 / 74361 | 2722 / 1175 | 4177 | 71359 | 0.055 |

### Conservative Affected-Target Impact Queries

| Changed File | Widened | Selected / Total Targets | Ratio | Impact JSON (B / tok) |
| --- | --- | --- | --- | --- |
| `crates/xqua-sim-packs/src/wire.rs` | `none` | 3 / 154 | 0.019 | 828 / 365 |
| `crates/xqua-mcp/src/framing.rs` | `none` | 54 / 154 | 0.351 | 6666 / 2885 |
| `crates/xqua-os/src/lock.rs` | `none` | 137 / 154 | 0.890 | 17099 / 7446 |

## Reference Input-Token Cost Projection (as of `2026-12-01`)

| Model | USD / 1M Input Tok | Standing Context USD | Net Saved / 100 Failures vs `cargo` default (USD) | Lookup Suite Saved (USD) |
| --- | --- | --- | --- | --- |
| `claude_opus_4` | $15.00 | $0.040650 | $0.685050 | $1.870890 |
| `claude_sonnet_4` | $3.00 | $0.008130 | $0.137010 | $0.374178 |
| `gemini_2_5_pro` | $1.25 | $0.003388 | $0.057087 | $0.155908 |
| `gpt_4_1` | $2.00 | $0.005420 | $0.091340 | $0.249452 |

Count benchmarks are intended to be machine-independent. This run did not execute `--verify-match` against another machine's JSON. Cross-machine identity is therefore unverified here.

## 10. Analysis notes for the next agent

Use these as constraints, not as conclusions to rubber-stamp.

1. Do not publish these Mac wall-clock numbers as bare-metal promotion results. The host is a virtualized Apple Silicon VM, and the harness marked the Wave 1A run not measurement-valid.
2. Separate timing from semantic validity. S1 xqua was faster than cargo (speedup 1.746x) and still failed every semantic check. S9 produced a full matrix and still failed 30 warm semantic checks on `read_patch=off`.
3. S0 passed its 1.15x cold-check bar. xqua was slightly slower than cargo: 14841 ms vs 14063 ms, ratio 1.055.
4. S4a is a clear xqua loss on this host: 465 ms vs 133 ms. S4b is an xqua win: 1147 ms vs 1495 ms.
5. On hexyl and mdbook, xqua lost cold builds, noop, and most edit cases. xqua won second checkout on both projects, and won hexyl undo_edit and hexyl test_replay. mdbook test_replay was an xqua loss.
6. P0-A 2-fsync warm noop is visible in S9 `read_patch=auto` and in OSS noop telemetry. S9 `read_patch=off` did not show a no-op: 17 units executed and 23 fsyncs.
7. macOS `read_patch=auto` reported backend `unsupported`. Do not interpret S9 auto cells as Linux ReadPatch measurements.
8. Several failures are harness or corpus portability bugs, not xqua timing results: worktrees inside `XQUA_HOME`, shared-store chmod, missing toolchain pins, ripgrep `missing_docs` edit injection, and the Linux-only `/run/systemd/resolve` unit test.
9. The unused `MetadataExt` import is a real clippy `-D warnings` failure on this commit for macOS S3.
10. ripgrep xqua `test_cold` failed with exit 101, and the archived log does not name the failing test.
11. flow was skipped only because free disk was 48.31 GiB, below the 60 GiB requirement.
12. Wave 2 counts completed and are the only fully successful requested wave. They still used a toolchain-pin workaround for the synthetic workspace.
13. Compare against Windows or Linux only after matching commit, toolchain, jobs, reps, and the workaround list. Unmodified exact commands did not produce these Mac artifacts.

## 11. Artifact index

Archive: `/Users/lume/bench-archive/macos-20261227T082741Z`

Primary results:

- `promote-20261227T100930656376000Z.json`
- `oss/oss-project-hexyl-20261227T110809742473Z-63253.json`
- `oss/oss-project-mdbook-20261227T112851998893Z-95222.json`
- `oss/oss-bench-20261227T112851998893Z-95222.json`
- `oss/oss-bench-20261227T112851998893Z-95222.md`
- `counts-macos.json`
- `counts-macos.md`

Logs and failure evidence:

- `host.txt`
- `portable.log`
- `portable.exit` (1)
- `oss.log`
- `oss.exit` (2, first combined OSS attempt after the color fix, stopped on ripgrep)
- `oss-rest.exit` (0, mdbook plus flow)
- `oss-ripgrep.exit` (2)
- `counts.log`
- `counts.exit` (0)
- `wave1a-workarounds.txt`
- `portable-exact-layout-error.txt`
- `portable-exact-layout-failed.log`
- `portable-s2-cargo-fail.log`
- `portable-s3-clippy-fail.log`
- `oss-exact-toolchain-fail.log`
- `oss-hexyl-nocolor-fail.log`
- `oss-ripgrep-missing-docs-fail.log`
- `oss-ripgrep-xqua-test-fail.log`
- `wave1a-s2-fail/`
- `wave1a-s3-fail/`
- `wave1a-s1-fail/`
- `wave1a-interrupted-0911/`
- `wave1a-partial-s0-s1/`
- `wave1a-partial-s0-s1-rerun/`

Checkout verification at report time: `/Users/lume/xqua-bench-repo` on `bench/wave0` at `85b07272263e81b7b8bc774a15b3751cc3970782`, `git status --porcelain` empty.
