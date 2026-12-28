# Windows xqua benchmark report: fixed Wave 0 harness rerun

This is one self-contained document for later analysis. Feed this file alone. Raw artifacts listed at the end are supporting evidence.

Report written: 2026-12-28 00:10 IST, after re-reading the archived artifacts on the same VM.
Remarks added: 2026-12-28 00:45 IST. Section 22 records the engineering remarks that follow from this run.

## 0. How another agent should use this file

1. Treat section 1 as the verdict.
2. Treat sections 2 through 10 as identity, host, and protocol.
3. Treat sections 11 through 13 as the measured results and exact failures.
4. Treat section 14 as the earlier failed run, which used a different commit and different failure modes.
5. Do not invent official Wave 1A medians, S1 disk ratios, ripgrep timings, or mdbook timings. Those artifacts were never written.
6. Do not treat Wave 1A xqua receipt durations as cargo comparisons.
7. Do not treat this Windows Cloud VM run as a publishable bare-metal promotion claim.
8. Treat section 22 as recommended next actions. Those remarks are engineering judgment. They are separate from the measured results in sections 11 through 14.

## 1. Verdict

Overall result: **negative and incomplete**.

| Suite | Exit | Official artifact | Outcome |
| --- | --- | --- | --- |
| Wave 1A portable promotion | 2 | none | S0 and S1 ran. S3 failed on Windows clippy `-D warnings`. S4a, S4b, and S9 did not run. |
| Wave 1B OSS | 2 | hexyl JSON only | hexyl completed. xqua lost 9 of 11 hexyl cases versus cargo. ripgrep failed on xqua `test_cold`. mdbook did not run. |
| Wave 2 counts | 0 | `counts-windows.json` and `counts-windows.md` | Completed. Token savings are mixed. |

`git status --porcelain` was empty after the run and is still empty. Remote is `https://github.com/YxKxIxNxG/xqua.git`. Nothing was committed or pushed. `InTacht/xqua` was not modified.

No junction was used. No `rust-toolchain.toml` was injected by hand. The harness created the sibling workspace directory and the OSS/counts toolchain pins itself.

Positive fragments that did complete:

- The four Wave 0 harness bugs from the first Windows attempt did not recur.
- Wave 1A S0 and S1 produced successful xqua receipts.
- hexyl `second_checkout` xqua median 532 ms versus cargo 7703 ms, speedup 14.479x. p90 is 4531 ms.
- hexyl `undo_edit` xqua median 313 ms versus cargo 968 ms, speedup 3.093x.
- Wave 2 completed and is machine-independent count data.

Negative fragments:

- No official Wave 1A promotion JSON.
- S3 clippy failed on 6 Windows diagnostics treated as errors.
- hexyl xqua lost the other 9 cases, including cold, noop, and incremental edits.
- hexyl second-checkout disk for xqua was 505279063 bytes versus cargo 285540281 bytes.
- All 165 hexyl load samples recorded `quiet: false`. Idle percent ranged from 32 to 75. The OSS Windows quiet threshold is idle `>= 80`.
- ripgrep xqua tests compiled, then 275 integration tests failed because the test harness could not spawn `rg.exe`.
- mdbook never started.

## 2. Original request and constraints

Task name: `yc-xqua-bench-windows`.

Run Wave 1 and Wave 2 on a Windows x64 MSVC VM using personal fork `https://github.com/YxKxIxNxG/xqua.git` branch `bench/wave0`.

Hard constraints:

- Never modify, commit to, or push anything to `InTacht/xqua`.
- Keep the checkout clean.
- Place homes, logs, and archives outside the repository.
- Invoke Python as `python -B -I` with `PYTHONDONTWRITEBYTECODE=1`.
- Build a hook-free release binary and verify zero `XQUA_TEST_` strings.

Later rerun request:

- Pull the fixed harness.
- Verify requested HEAD `ed250b0`.
- Rerun with zero external workarounds: no junctions, no manually injected `rust-toolchain.toml`.
- Skip S2 because `home.relative` on `/xqua` in `crates/` is a test-fixture bug.
- Wave 1A scenarios: `S0,S1,S3,S4a,S4b,S9`.
- Wave 1B projects: `hexyl,ripgrep,mdbook`. Tools: `cargo,sccache,xqua`. Reps: 5.
- Wave 2: `bench_counts.py --mode all`.

## 3. Two facts that differ from the rerun request

1. **`ed250b0` is not on the remote.** `git fetch origin ed250b0` failed with `couldn't find remote ref ed250b0`. After fetch and hard reset, HEAD was `6356d6d5ff4c155dea3f8a6faae6540e0d524401`, subject `scripts: fix Wave 0 harness bugs found on macOS and Windows`, dated 2026-12-27 20:38:08 +0530. Parent is `1d7584e64d10d3334bfe4db5326a1dbc5df16756`, subject `scripts: add Wave 0 cross-OS benchmark harnesses and docs`. The tip changes the same 8 harness/docs files as the earlier `ed250b0` fix commit: `docs/benchmarks.md`, `scripts/bench/bench.sh`, `bench_counts.py`, `bench_oss.py`, `bench_portable.py`, `promote.sh`, `test_bench_portable.py`, `test_oss_and_counts.py`. The earlier first-run commit `85b0727` is also gone from this rewritten history. This rerun used `6356d6d`.

2. **The VM reset during the first attempt of this rerun.** The checkout, Rust, MSVC, sccache, archive, and in-progress Wave 1A home disappeared. Hostname changed from `WINDOWS-HNMVM3L` to `WINDOWS-UHFVC4K`. The old `xqua 0.11.0` binary could not be reused. The binary was rebuilt from `6356d6d` and reports `xqua 0.11.2`.

## 4. Identity

| Field | Value |
| --- | --- |
| Fork | `https://github.com/YxKxIxNxG/xqua.git` |
| Branch | `bench/wave0` |
| Commit used | `6356d6d5ff4c155dea3f8a6faae6540e0d524401` |
| Requested commit | `ed250b0`, not present on the remote |
| Checkout | `C:\Users\Docker\xqua-bench-repo` |
| Dirty tree | false |
| xqua version | `0.11.2` |
| Release binary | `C:\Users\Docker\xqua-bench-repo\target\release\xqua.exe` |
| Binary size | 34499072 bytes |
| Binary SHA256 | `45417B9B95B761CB23172944105BBEC5A1E7B9805EDC3B863A4309A9B45CF1A5` |
| `XQUA_TEST_` strings | none |
| Repo `rust-toolchain.toml` | `channel = "stable"` |
| Release build rustc | `1.101.0 (4fe83d837 2026-12-22)` |
| Bench pin | `1.97.1-x86_64-pc-windows-msvc` |
| clippy-driver for benches | `clippy 0.1.97 (8bab26f4f6 2026-07-14)` |
| Archive | `C:\Users\Docker\bench-archive\windows-fixed-20261227T153908Z` |
| Stamp | `20261227T153908Z` = 2026-12-27 15:39:08 UTC = 21:09:08 IST |
| Portable home | `C:\Users\Docker\.cache\xqua-bench-20261227T153908Z` |
| Harness workspace dir | `C:\Users\Docker\.cache\xqua-bench-20261227T153908Z-promote-ws` |
| OSS work root observed in ripgrep log | `C:\Users\Docker\.cache\xqua-oss-20261227T161239411429Z-1736` |

The sibling directory is created by `resolve_work_dir` in `bench_portable.py`. It is a real directory, not a junction. Seed receipt root was `C:\Users\Docker\.cache\xqua-bench-20261227T153908Z-promote-ws\seed`, outside `XQUA_HOME`.

After the suites finished, the runbook cleanup removed the portable home, the sibling workspace, and the OSS work trees. At report time `C:\Users\Docker\.cache` is empty. The archive remains.

## 5. Host

| Field | Value |
| --- | --- |
| Hostname | `WINDOWS-UHFVC4K` |
| User profile | `C:\Users\Docker` |
| OS | Microsoft Windows Server 2022 Datacenter, 10.0.20348, 64-bit |
| CPU | Intel(R) Xeon(R) Platinum 8488C |
| Cores / logical processors | 4 / 4 |
| Max clock | 2400 MHz |
| RAM | `TotalVisibleMemorySize` 16773164 KiB |
| Disk at report time | about 225.46 GiB free on `C:` |
| hexyl recorded free disk | 227.58 GiB, required 15.0 GiB |
| Python | 3.12.10 |
| Shell | Windows PowerShell 5.1 |
| Filesystem | NTFS, `C:` |

This is a virtualized Windows Cloud VM. `docs/benchmarks.md` marks Windows and virtualized hosts `measurement_valid: false` and `publishable: false` even when a suite completes. Reasons that would apply: `host_not_linux` and `host_virtualized`.

## 6. Defender

Real-time protection stayed on.

| Field | Value |
| --- | --- |
| `RealTimeProtectionEnabled` | True |
| `AntivirusEnabled` | True |
| `AMServiceEnabled` | True |
| `DisableRealtimeMonitoring` | False |
| Exclusions added elevated | `C:\Users\Docker\.cache`, `C:\Users\Docker\xqua-bench-repo` |

## 7. Toolchain reinstalled after the VM reset

The reset machine again had Git and Python only. Reinstalled:

| Component | Value |
| --- | --- |
| rustup | reinstalled, default toolchain `1.97.1-x86_64-pc-windows-msvc` |
| rustc 1.97.1 | `1.97.1 (8bab26f4f 2026-07-14)`, LLVM 22.1.6 |
| cargo 1.97.1 | `1.97.1 (c980f4866 2026-06-30)` |
| stable, used only for the release build | rustc `1.101.0 (4fe83d837 2026-12-22)`, cargo `1.101.0 (6b5fa4792 2026-12-16)` |
| rustfmt and clippy | present on 1.97.1; also added to stable |
| MSVC | Visual Studio 2022 Build Tools, toolset 14.44.35207 |
| Windows SDK | 10.0.26100.0 |
| sccache | 0.22.0 |

Release build command: `cargo build --release -p xqua-cli`, with `XQUA_HOME`, `RUSTC_WRAPPER`, and `RUSTC` unset. It finished in 8m 34s. One warning: unused imports `POLLERR` and `POLLHUP` in `crates\xqua-os\src\sys\vsock.rs:576`. The same unused import later failed S3 clippy under `-D warnings`.

## 8. Methodology that applies to this run

From `docs/benchmarks.md` at `6356d6d`:

- Matched `-j 4`.
- Daemon off. Harnesses export `XQUA_NO_DAEMON=1`.
- Offline vendor after one fetch.
- sccache uses `RUSTC_WRAPPER=sccache` and `CARGO_INCREMENTAL=0`.
- Wave 1A Windows quiet gate: `Win32_PerfFormattedData_PerfOS_Processor` idle `>= 85`. Disk gate `fsync_before_us < 5000` for S0 and S1. `--runs 10 --min-quiet 8`.
- Wave 1B Windows quiet gate: same CIM idle counter, threshold idle `>= 80`. `wait_for_quiet_gate` tries 12 times, then proceeds with the last sample even if `quiet` is false.
- S0 bar, if a promotion JSON existed: `xqua <= 1.15 x cargo`.
- `--allow-target-loss` only changes exit code for a valid S0 ratio miss. It does not hide semantic failures.
- Count benchmarks are valid from any clean checkout. They do not depend on wall clock.

Scenario meanings:

| ID | Meaning |
| --- | --- |
| S0 | Cold single-checkout `check`. Bar `<= 1.15x` cargo. |
| S1 | W-worktree shared-store reuse plus fair disk ratio. This run used W=3. |
| S2 | Leaf edit `test --affected` versus `cargo test --workspace`. Skipped by request. |
| S3 | Warm `check -> build -> clippy` alternation, `<= 2` fsyncs per step. |
| S4a | Leaf edit in `wire.rs`, expected `1..=2` executed units. |
| S4b | `build.rs` comment edit early-cutoff, expected `2..=3` executed units. |
| S5 | Derived 100-PR CI minutes. Not requested. |
| S9 | Cost-of-safety matrix. `--sandbox require` is skipped on Windows. |

OSS cases:

| Case | Meaning |
| --- | --- |
| `cold_virgin` | Brand-new home, first CAS/vendor population. |
| `cold_warm_vendor` | Target and shared store deleted, vendor/CAS packages remain. |
| `noop` | Warm no-op rebuild. |
| `edit_top` | Edit the top file, here `src/main.rs`. |
| `edit_top_immediate` | Same edit with zero settle sleep. |
| `edit_top_settled` | Same edit after 1.2 s settle. |
| `edit_base` | Edit the base file, here `src/lib.rs`. |
| `undo_edit` | Revert the edit and rebuild. |
| `second_checkout` | Second checkout of the same project, plus disk totals. |
| `test_cold` | Cold `test --no-fail-fast`. |
| `test_replay` | Warm test replay. |

Preset revs: hexyl `v0.17.0`, ripgrep `14.1.1`, mdbook `v0.5.4`.

## 9. Commands actually run

Wave 1A:

```powershell
$env:XQUA_HOME = "C:\Users\Docker\.cache\xqua-bench-20261227T153908Z"
$env:XQUA_BIN = "C:\Users\Docker\xqua-bench-repo\target\release\xqua.exe"
$env:PYTHONDONTWRITEBYTECODE = "1"
python -B -I scripts\bench\bench_portable.py --suite promote --scenarios S0,S1,S3,S4a,S4b,S9 --runs 10 --min-quiet 8 --allow-target-loss
```

Wave 1B:

```powershell
$env:XQUA_BIN = "C:\Users\Docker\xqua-bench-repo\target\release\xqua.exe"
python -B -I scripts\bench\bench_oss.py --projects hexyl,ripgrep,mdbook --tools cargo,sccache,xqua --reps 5 --out-dir "C:\Users\Docker\bench-archive\windows-fixed-20261227T153908Z\oss"
```

Wave 2:

```powershell
$env:XQUA_BIN = "C:\Users\Docker\xqua-bench-repo\target\release\xqua.exe"
python -B -I scripts\bench\bench_counts.py --mode all --out-json "C:\Users\Docker\bench-archive\windows-fixed-20261227T153908Z\counts-windows.json" --out-md "C:\Users\Docker\bench-archive\windows-fixed-20261227T153908Z\counts-windows.md"
```

`XQUA_BIN` was set because `xqua` was not on PATH. Harness defaults: jobs 4, worktrees 3, daemon off.

Logs were captured with `cmd /c` redirection to the requested log paths.

The repository Windows runbook in `docs/benchmarks.md` uses the full scenario list `S0,S1,S2,S3,S4a,S4b,S5,S6,S7,S9`. This rerun used the later requested subset `S0,S1,S3,S4a,S4b,S9`.

## 10. Timeline

| UTC | IST | Event |
| --- | --- | --- |
| 2026-12-27 14:54 | 20:24 | First attempt of this rerun started. HEAD was then `ed250b0`. |
| about 15:25 | 20:55 | VM reset. Checkout, toolchain, binary, and Wave 1A progress were lost. |
| 15:26 to 15:39 | 20:56 to 21:09 | Recloned, found HEAD `6356d6d`, reinstalled toolchain, rebuilt `xqua 0.11.2`. |
| 15:39:11 to 16:11:49 | 21:09 to 21:41 | Wave 1A ran and failed at S3 clippy. |
| 16:12:38 to 17:12:10 | 21:42 to 22:42 | Wave 1B ran. hexyl finished. ripgrep xqua tests failed. |
| 17:12:43 to 17:13:23 | 22:42 to 22:43 | Wave 2 completed. |

## 11. Harness fixes that were present

Confirmed in the `6356d6d` tree:

- `bench_portable.py` `resolve_work_dir` places promote workspaces at `<XQUA_HOME>-promote-ws`, outside the home.
- `rmtree_force` pre-walks and clears read-only attributes before deletion.
- `bench_oss.py` writes `rust-toolchain.toml` when the workspace has no pin.
- `bench_oss.py` strips `NO_COLOR` and `FORCE_COLOR`.
- OSS edit injection uses `#[allow(dead_code, missing_docs)]`.
- Failed OSS commands write `fail-<label>.log` and a `FAILED` excerpt.
- `bench_counts.py` writes `rust-toolchain.toml` into the synthetic workspace.

These fixes worked for the failures they targeted. The remaining failures are different.

## 12. Wave 1A

Log:

```text
bench_portable: fetching corpus lock (sole network step)
bench_portable: resolving vendor directory
bench_portable: S0: cold single-checkout anchor (target 10 quiet disk-gated pairs)
bench_portable: S1: warming wt1
bench_portable: S3: warming check -> build -> clippy
bench_portable: S3 xqua warm clippy failed
```

Exit 2. No `promote-*.json` was written, because the runner aborted before report generation. Official S0/S1 medians, cargo comparisons, quiet-pair counts, and S1 disk ratios do not exist.

`cargo.log` shows cargo worktrees under the sibling directory, for example `...\s1\cargo\wt3`. The last cargo line is `Finished dev profile [unoptimized + debuginfo] target(s) in 32.90s`. That is one cargo invocation, not an official S1 median.

### Setup

| Item | Value |
| --- | --- |
| Fetch | 119 crates, 158729065 bytes, root `2bcb5dcd78f4897b0f059739337ebd9e`, 12.42 s |
| Seed `xqua check -j 4` | ok, exit 0, executed 173, receipt 38324 ms |
| Seed rustc | 1.97.1 |
| Seed sandbox | `windows-restricted-v2` |
| Seed read-patch | mode `auto`, backend `unsupported` |
| Vendor materialization | ok, vendor_id `dfa28e32521924b31b2dc7aa45b2140d` |

The previous `target_dir.unsafe_root` failure did not recur.

### S0 and S1 receipt telemetry, not official medians

These are xqua receipt `ended_at - started_at` values. They exclude cargo and are not quiet-gated pair medians.

S0: 10 receipts, all ok, executed 173, fresh 0. S0 pair 1 receipt jobs 4, sandbox `windows-restricted-v2`.

| Pair | Receipt ms |
| --- | --- |
| 1 | 32215 |
| 2 | 32688 |
| 3 | 32838 |
| 4 | 32921 |
| 5 | 32134 |
| 6 | 31621 |
| 7 | 31739 |
| 8 | 31953 |
| 9 | 31605 |
| 10 | 32277 |

S0 receipt median 32174.5 ms, min 31605, max 32921.

S1 warm wt1: ok, 24487 ms, executed 98, shared_hits 75.

| Pair | wt2 ms | wt3 ms | executed | shared_hits |
| --- | --- | --- | --- | --- |
| 1 | 24679 | 24397 | 98 | 75 |
| 2 | 14989 | 14970 | 11 | 162 |
| 3 | 15014 | 15135 | 11 | 162 |
| 4 | 15197 | 14927 | 11 | 162 |
| 5 | 14863 | 14757 | 11 | 162 |
| 6 | 14736 | 14641 | 11 | 162 |
| 7 | 15087 | 14720 | 11 | 162 |
| 8 | 14955 | 14605 | 11 | 162 |
| 9 | 14535 | 14167 | 11 | 162 |
| 10 | 14369 | 14192 | 11 | 162 |

S1 pair-receipt median 14895.0 ms, min 14167, max 24679. Pair 1 is the cold shared-store fill. Later pairs execute 11 units and record 162 shared hits.

### S3 failure

| Warm step | Result | Receipt ms | executed | fresh | shared_hits |
| --- | --- | --- | --- | --- | --- |
| check | ok, exit 0 | 22996 | 98 | 0 | 75 |
| build | ok, exit 0 | 73616 | 133 | 39 | 0 |
| clippy | failed, exit 101 | 4562 | 10 | 141 | 3 |

Clippy argv from the receipt:

```text
xqua clippy --workspace --all-targets -j 4 -- -D warnings
```

Root: `C:\Users\Docker\.cache\xqua-bench-20261227T153908Z-promote-ws\s3\xqua`.
Target: `...\s3\xqua\target`.
rustc: 1.97.1.
sandbox: `windows-restricted-v2`.
read-patch: mode `auto`, backend `unsupported`.
Diagnostics: errors 6, warnings 0, total_raw 10, deduplicated 4.

All six items are `level: error` because `-D warnings` is implied. All six are in unit `xqua-os 0.11.2 (lib test)`. All six fixes are `machine_applicable`.

| Code | File | Line | Message | duplicate_count | Why this is Windows-path code |
| --- | --- | --- | --- | --- | --- |
| `clippy::needless_return` | `crates/xqua-os/src/real.rs` | 782 | unneeded `return` statement | 2 | Line 782 is `return Err(last_err);` inside the `#[cfg(windows)]` body of `replace_file`. |
| `unused_imports` | `crates/xqua-os/src/sharing.rs` | 242 | unused import: `super::*` | 1 | `#[cfg(test)] mod tests` imports `super::*`. The only test in that module is `#[cfg(unix)]`, so on Windows the import is unused. |
| `unused_imports` | `crates/xqua-os/src/sharing.rs` | 243 | unused import: `crate::RealFs` | 1 | Same test module. `RealFs` is used by the unix-only test. |
| `unused_imports` | `crates/xqua-os/src/sys/vsock.rs` | 576 | unused imports: `POLLERR` and `POLLHUP` | 2 | Inside `#[cfg(windows)] mod imp`. The same warning appeared during the release build. |
| `clippy::manual_slice_size_calculation` | `crates/xqua-os/src/sys/watch_windows.rs` | 508 | manual slice size calculation | 2 | Windows watcher. Clippy wants `std::mem::size_of_val(buf)`. |
| `clippy::manual_is_multiple_of` | `crates/xqua-os/src/sys/watch_windows.rs` | 527 | manual implementation of `.is_multiple_of()` | 2 | Windows watcher. Source is `name_bytes % 2 != 0`. |

Engine log ends with `error: aborting due to 6 previous errors`.

No `fail-*.log` was written for this Wave 1A failure. Evidence is `portable.log`, `wave1a-partial\run\s3-warm-clippy.json`, and `wave1a-partial\run\engine.log`.

S2 was skipped by request. S4a, S4b, and S9 did not start. S9 `--sandbox require` skip on Windows was not observed.

## 13. Wave 1B

Exit 2. hexyl completed and wrote an official project JSON. The harness pinned `1.97.1-x86_64-pc-windows-msvc`.

| Field | Value |
| --- | --- |
| name | hexyl |
| url | `https://github.com/sharkdp/hexyl.git` |
| requested_rev | `v0.17.0` |
| resolved_commit | `8eb6d4771ce1ec7af65d06bd335457783b77d557` |
| toolchain_channel | `1.97.1-x86_64-pc-windows-msvc` |
| toolchain_pinned_by_harness | true |
| skipped | false |
| edit_targets | base `src/lib.rs`, top `src/main.rs` |
| reps | 5 |
| JSON | `oss\oss-project-hexyl-20261227T161239411429Z-1736.json` |

`speedup_vs_cargo_x` above 1 means faster than cargo. Below 1 means slower. `ratio_over_cargo` is the inverse direction: xqua median divided by cargo median.

### hexyl medians

| Case | cargo median / p90 ms | sccache median / p90 ms | xqua median / p90 ms | xqua ratio | xqua speedup |
| --- | --- | --- | --- | --- | --- |
| cold_virgin | 8828 / 8984 | 10875 / 11079 | 12094 / 12172 | 1.370 | 0.730 |
| cold_warm_vendor | 7843 / 7922 | 9844 / 10047 | 8219 / 8282 | 1.048 | 0.954 |
| noop | 110 / 141 | 125 / 141 | 188 / 203 | 1.709 | 0.585 |
| edit_top | 1016 / 1063 | 1093 / 1172 | 1343 / 1359 | 1.322 | 0.757 |
| edit_top_immediate | 782 / 860 | 1063 / 1125 | 1140 / 1266 | 1.458 | 0.686 |
| edit_top_settled | 828 / 906 | 1062 / 1125 | 1187 / 1234 | 1.434 | 0.698 |
| edit_base | 1000 / 1015 | 1422 / 1469 | 1547 / 1594 | 1.547 | 0.646 |
| undo_edit | 968 / 1016 | 1047 / 1078 | 313 / 344 | 0.323 | 3.093 |
| second_checkout | 7703 / 7797 | 3610 / 5031 | 532 / 4531 | 0.069 | 14.479 |
| test_cold | 13484 / 14375 | 16875 / 17500 | 13516 / 13734 | 1.002 | 0.998 |
| test_replay | 391 / 438 | 390 / 437 | 609 / 640 | 1.558 | 0.642 |

xqua wins: `second_checkout`, `undo_edit`. xqua losses: the other 9 cases. `test_cold` is a near tie, 0.998x. sccache beats cargo only on `second_checkout` (2.134x) and is essentially tied on `test_replay` (1.003x).

### hexyl raw samples, ms

| Case | cargo | sccache | xqua |
| --- | --- | --- | --- |
| cold_virgin | 8891, 8797, 8984, 8719, 8828 | 10921, 10671, 10875, 10766, 11079 | 12094, 11985, 12172, 12110, 12078 |
| cold_warm_vendor | 7750, 7703, 7922, 7843, 7875 | 9844, 9766, 9922, 9797, 10047 | 8282, 8156, 8250, 8219, 8094 |
| noop | 109, 125, 141, 110, 109 | 125, 109, 141, 125, 125 | 172, 188, 203, 188, 188 |
| edit_top | 1063, 1046, 985, 984, 1016 | 1172, 1109, 1078, 1062, 1093 | 1359, 1297, 1359, 1297, 1343 |
| edit_top_immediate | 766, 860, 812, 782, 750 | 1125, 1125, 1062, 1047, 1063 | 1125, 1140, 1266, 1172, 1125 |
| edit_top_settled | 906, 828, 797, 781, 829 | 1125, 1062, 1094, 1047, 1031 | 1234, 1171, 1187, 1125, 1187 |
| edit_base | 1015, 1015, 1000, 1000, 984 | 1469, 1453, 1390, 1422, 1422 | 1500, 1547, 1563, 1594, 1531 |
| undo_edit | 1016, 953, 968, 1000, 953 | 1047, 1016, 1047, 1078, 1062 | 297, 312, 313, 313, 344 |
| second_checkout | 7765, 7797, 7703, 7672, 7610 | 5031, 3610, 3828, 3547, 3578 | 4531, 828, 531, 532, 531 |
| test_cold | 13922, 13407, 14375, 13203, 13484 | 17500, 16937, 16859, 16532, 16875 | 13516, 13688, 13734, 13485, 13391 |
| test_replay | 391, 438, 391, 375, 390 | 375, 390, 406, 437, 390 | 593, 609, 625, 640, 593 |

`second_checkout` xqua samples were `[4531, 828, 531, 532, 531]`. The median is 532 ms, but p90 is 4531 ms because the first sample was slow. Later samples sit near 531 ms.

### hexyl second-checkout disk

| Tool | total_bytes | logical_bytes | target_dirs_bytes | cache_or_build_bytes | shared | vendor | sccache_dir | scope |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cargo | 285540281 | 360104201 | 360104201 | 0 | 0 | 0 | 0 | `target_dirs` |
| sccache | 248071306 | 309820764 | 292161339 | 17659425 | 0 | 0 | 17659425 | `sccache_dir_plus_target_dirs` |
| xqua | 505279063 | 505279063 | 5092448 | 500186615 | 170701006 | 128172449 | 0 | `xqua_home_build_plus_target_dirs` |

On this single-project second-checkout measurement, xqua used more disk than cargo. That matches methodology note 7: single-checkout disk is expected to be larger because CAS, shared units, and vendor trees are stored in addition to uplifted outputs.

### hexyl xqua causal telemetry

These are untimed `--json --why-rerun` post-pass records, one per case.

| Case | ok | executed | fresh | shared_hits | racy | fsyncs | vendor_verify_ms | why_rerun |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cold_virgin | true | 47 | 0 | 0 | 0 | 3528 | 3622 | 47 `cold_slot` |
| cold_warm_vendor | true | 47 | 0 | 0 | 0 | 217 | 115 | 47 `cold_slot` |
| noop | true | 0 | 47 | 0 | 0 | 1 | 73 | none |
| edit_top | true | 1 | 46 | 0 | 1 | 7 | 105 | 1 `input_changed` |
| edit_top_immediate | true | 1 | 46 | 0 | 1 | 7 | 64 | 1 `input_changed` |
| edit_top_settled | true | 1 | 46 | 0 | 0 | 10 | 114 | 1 `input_changed` |
| edit_base | true | 2 | 45 | 0 | 0 | 15 | 105 | 1 `input_changed`, 1 `pre_changed` |
| undo_edit | true | 0 | 46 | 1 | 0 | 5 | 117 | 1 `input_changed` |
| second_checkout | true | 0 | 0 | 47 | 0 | 117 | 69 | 47 `cold_slot` |
| test_cold | true | 74 | 0 | 0 | 0 | 334 | 115 | 74 `cold_slot`, 4 `test_read_patch_unsupported` |
| test_replay | true | 0 | 74 | 0 | 0 | 2 | 139 | 4 `test_read_patch_unsupported` |

Read-patch backend was `unsupported` on every hexyl xqua case. That is expected on this Windows host.

How to read the two xqua wins:

- `second_checkout` executed 0 units and recorded 47 shared hits. The first sample at 4531 ms is the outlier. Later samples around 531 ms are the shared-store hit path.
- `undo_edit` executed 0 units and recorded 1 shared hit. xqua restored the previous unit instead of recompiling.

How to read the losses:

- Cold cases still execute all 47 units. `cold_virgin` paid 3528 fsyncs and 3622 ms of vendor verify.
- `noop` executed 0 units and still took 188 ms versus cargo 110 ms. Methodology note 3 expects a warm no-op floor from journal/evidence fsyncs. This receipt recorded 1 fsync.
- Top and base edits recompile the changed crate. Methodology note 2 expects this when incremental rustc is off.

### hexyl quiet-gate samples

165 load samples were recorded, 55 per tool. Every sample has `quiet: false`, source `windows_cim_processor`. Idle percent min 32, median 69, max 75. The OSS Windows quiet rule is idle `>= 80`. `wait_for_quiet_gate` tries 12 times and then continues. These hexyl timings were collected on a host that never reached the OSS quiet threshold.

### ripgrep failure

ripgrep compile succeeded. The failure is test execution.

```text
Finished test [57 compiled, 0 cached, 0 fresh] in 16.13s
Running tests/tests.rs (...\debug\deps\integration-c3695ee07652dc96.exe)
Running unittests crates/core/main.rs (...\debug\deps\rg-119f365fc84cf478.exe)
tests: suites=2 passed=131 failed=275 ignored=0 doctests=0/0
integration: FAILED. 17 passed; 275 failed; finished in 1.07s
unit tests: ok. 114 passed; 0 failed
exit=101 enginekey=21657ccc5db4c376 units=57 executed=57 fresh=0 racy=0
```

Harness line:

```text
bench_oss: ripgrep test_cold xqua rep 1 failed with exit 101: C:\Users\Docker\xqua-bench-repo\target\release\xqua.exe test -j 4 --no-fail-fast
```

Panic, repeated across the integration tests:

```text
thread 'binary::after_match1_explicit' (6820) panicked at tests\util.rs:319:44:
called `Result::unwrap()` on an `Err` value: Os { code: 2, kind: NotFound, message: "The system cannot find the file specified." }
```

ripgrep 14.1.1 `tests/util.rs` line 319 is:

```rust
let mut output = self.cmd.output().unwrap();
```

`Dir::bin()` builds that command from:

```rust
let rg = self.root.join(format!("../rg{}", env::consts::EXE_SUFFIX));
```

`Dir::new` sets `root` to the parent of `env::current_exe()`. The integration test executable ran from `...\debug\deps\integration-....exe`, so the harness looks for `...\debug\rg.exe`. `Command::output()` returning OS error 2 means that path did not resolve to a spawnable file. The OSS work tree was deleted after the failure, so the missing file was not re-checked on disk. The log does show that xqua compiled `bin rg` and `bin-test rg` before running the integration tests.

Cargo and sccache ripgrep cases were not reached. mdbook did not start. The previous `toolchain.no_channel` failure did not recur.

## 14. Wave 2

Exit 0. Started `2026-12-27T17:12:43Z`, ended `2026-12-27T17:13:23Z`. Repo path recorded: `C:\Users\Docker\xqua-bench-repo`. Full official markdown follows.

```markdown
# Deterministic Agent Context and Count Benchmark Report

- Mode: `all` (`measured`)
- Tokenizer: `xqua_code_bpe_v1` (pure-stdlib offline mode)
- Context budget: `4096 bytes`
- Host recorded (excluded from `--verify-match`): `Windows AMD64`

## Standing Agent Context Tax (Release 1 / Roadmap Phase 3)

| Component | Source | UTF-8 Bytes | Lines | BPE Approx Tokens |
| --- | --- | --- | --- | --- |
| `.agents/rules/xqua.md` | repository rule | 1285 | 14 | 440 |
| `xqua mcp` `tools/list` (7 tools, cap 8192 B) | `live_xqua_mcp` | 5728 | 1 | 2270 |
| **Combined Standing Tax** | rules + MCP catalog | **7013** | **15** | **2710** |

## Part A: Planted Failure Diagnostics (Catalogue #2)

| Scenario | Kind | `xqua --json` (B / tok) | `xqua` plain (B / tok) | `cargo` default (B / tok) | `cargo` short (B / tok) | Saved vs `cargo` default (tok) | Saved vs `cargo` short (tok) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `01_type_mismatch` | `check` | 824 / 359 | 2428 / 1185 | 1133 / 442 | 569 / 227 | 83 | -132 |
| `02_signature_cascade_70` | `check` | 1327 / 553 | 65634 / 31473 | 21853 / 8173 | 4160 / 1589 | 7620 | 1036 |
| `03_unused_import_lint` | `clippy` | 536 / 227 | 1366 / 665 | 653 / 257 | 391 / 156 | 30 | -71 |
| `04_missing_trait_bound` | `check` | 612 / 257 | 2394 / 1169 | 1005 / 397 | 463 / 180 | 140 | -77 |
| `05_lifetime_borrow_error` | `check` | 527 / 220 | 1864 / 879 | 758 / 279 | 457 / 175 | 59 | -45 |
| `06_unit_test_assert_diff` | `test` | 4613 / 1947 | 2495 / 1001 | 1646 / 647 | 1484 / 571 | -1300 | -1376 |
| `07_integration_test_failure` | `test` | 3870 / 1662 | 2191 / 859 | 1120 / 438 | 958 / 362 | -1224 | -1300 |
| `08_doctest_failure` | `test` | 3727 / 1627 | 2601 / 1067 | 1953 / 769 | 1792 / 694 | -858 | -933 |
| `09_build_rs_failure` | `check` | 253 / 103 | 259 / 117 | 451 / 194 | 339 / 144 | 91 | 41 |
| `10_stale_cargo_lock` | `lock_check` | 175 / 73 | 109 / 43 | 210 / 63 | 210 / 63 | -10 | -10 |

- Break-even vs `cargo` default: `6` failures (exact `5.85`, mean saved `463.1` tok/failure against `2710` standing tok).
- Break-even vs `cargo --message-format=short`: `None` failures (exact `None`, mean saved `-286.7` tok/failure).

## Part B: Code Lookup and Impact Cost (Catalogue #5)

### Symbol and Context Queries

| Query | Full Files (B / tok) | `git grep` (B / tok) | `xqua intel` symbols+context (tok) | Saved Tokens | Ratio (intel / baseline) |
| --- | --- | --- | --- | --- | --- |
| `compute_impact` | 24976 / 9261 | 1586 / 672 | 3500 | 6433 | 0.352 |
| `tools_list_value` | 132992 / 49930 | 376 / 159 | 2921 | 47168 | 0.058 |
| `FrameReader` | 12468 / 4666 | 1052 / 430 | 5354 | -258 | 1.051 |
| `split_argv` | 195970 / 74370 | 2722 / 1175 | 4185 | 71360 | 0.055 |

### Conservative Affected-Target Impact Queries

| Changed File | Widened | Selected / Total Targets | Ratio | Impact JSON (B / tok) |
| --- | --- | --- | --- | --- |
| `crates/xqua-sim-packs/src/wire.rs` | `none` | 3 / 156 | 0.019 | 828 / 367 |
| `crates/xqua-mcp/src/framing.rs` | `none` | 55 / 156 | 0.353 | 6778 / 2935 |
| `crates/xqua-os/src/lock.rs` | `none` | 139 / 156 | 0.891 | 17343 / 7552 |

## Reference Input-Token Cost Projection (as of `2026-12-01`)

| Model | USD / 1M Input Tok | Standing Context USD | Net Saved / 100 Failures vs `cargo` default (USD) | Lookup Suite Saved (USD) |
| --- | --- | --- | --- | --- |
| `claude_opus_4` | $15.00 | $0.040650 | $0.654000 | $1.870545 |
| `claude_sonnet_4` | $3.00 | $0.008130 | $0.130800 | $0.374109 |
| `gemini_2_5_pro` | $1.25 | $0.003388 | $0.054500 | $0.155879 |
| `gpt_4_1` | $2.00 | $0.005420 | $0.087200 | $0.249406 |
```

MCP tools in the standing catalog: `xqua_discover`, `xqua_intel`, `xqua_build`, `xqua_fmt`, `xqua_session`, `xqua_gate`, `xqua_workspace`.

How to read Wave 2:

- Standing tax is 2710 tokens before any query.
- `xqua --json` saves tokens on compiler checks. The 70-error cascade saves 7620 tokens versus cargo default.
- Test and doctest failures cost more tokens in `xqua --json` than in cargo.
- Break-even versus cargo default is 6 failures.
- Versus `cargo --message-format=short`, mean savings are negative, so there is no break-even.
- Lookup saves tokens for `compute_impact`, `tools_list_value`, and `split_argv`. `FrameReader` costs 258 more tokens than the baseline.
- `wire.rs` impact selects 3 of 156 targets. `lock.rs` selects 139 of 156.
- Count numbers are the only Wave 2 claim that can be compared across machines with `--verify-match`. No second-machine JSON was available on this VM.

## 15. Earlier failed run, for context only

The first Windows attempt, before the harness fixes, used commit `85b0727` and `xqua 0.11.0` on hostname `WINDOWS-HNMVM3L`. It failed for different reasons:

- Wave 1A setup: `target_dir.unsafe_root`, because promote workspaces lived inside `XQUA_HOME`. A temporary junction was used as a workaround on that first attempt.
- Wave 1A S2 cargo: first a missing second rustfmt toolchain, then `home.relative` because tests set `XQUA_HOME=/xqua`.
- Wave 1B and Wave 2: `toolchain.no_channel`, because OSS trees and the synthetic counts workspace had no toolchain pin.

Those failures are not the failures of this rerun. This rerun got past all four of those harness bugs, with zero junctions and zero manual toolchain pins. Its remaining failures are S3 clippy and ripgrep test execution.

The first-run archive was lost in the VM reset. Do not mix first-run numbers with this rerun.

## 16. Failure index

| ID | Suite | What failed | Status |
| --- | --- | --- | --- |
| R1 | Wave 1A S3 | `xqua clippy` exit 101, 6 Windows diagnostics under `-D warnings` | Open. Product/lint issue on Windows paths. |
| R2 | Wave 1B ripgrep | xqua `test_cold` exit 101, 275 failed integration tests, `NotFound` at `tests\util.rs:319` while spawning `../rg.exe` | Open. Compile succeeded. Test spawn failed. |
| R3 | Wave 1B quiet gate | All 165 hexyl samples `quiet: false` | Measurement caveat. Timings still recorded. |
| H1 | earlier Wave 1A | `target_dir.unsafe_root` | Fixed on this rerun. |
| H2 | earlier Wave 1B and Wave 2 | `toolchain.no_channel` | Fixed on this rerun. |
| H3 | earlier Wave 1A S2 | `/xqua` `home.relative` | Not retested. S2 was skipped by request. |
| H4 | earlier Wave 1A S2 | missing second rustfmt toolchain | Host was repaired before the first run continued. Not retested here because S2 was skipped. |

## 17. What a later agent should not conclude

- There is no official Wave 1A S0 speedup or S1 disk ratio.
- hexyl is the only completed OSS comparison. It is not a three-project result.
- xqua receipt durations from Wave 1A are not cargo comparisons.
- A Windows Cloud VM result is not a publishable bare-metal promotion claim.
- `second_checkout` median 532 ms should be read with p90 4531 ms.
- hexyl timings were collected while the OSS quiet gate never passed.
- Wave 2 token savings are not uniform across failure kinds.
- The ripgrep failure is not a compile failure. 57 units compiled. Unit tests passed 114/114. Integration tests failed 275/292.

## 18. Questions for the next analysis

1. Are the six S3 clippy errors present on Linux and macOS for `xqua 0.11.2`, or only on Windows paths? Source inspection says all six sit on Windows-only code or on a Windows test build of `sharing.rs`.
2. Where did xqua place `rg.exe` relative to `debug\deps\integration-....exe`? The test looks for `debug\rg.exe`.
3. Does cargo `test_cold` for ripgrep pass on this same VM?
4. After S3 is fixed, do S4a, S4b, and S9 complete on Windows?
5. Does S2 still fail on `home.relative` at `6356d6d`?
6. Why is hexyl `second_checkout` xqua first sample 4531 ms when later samples are about 531 ms?
7. Why did the OSS quiet gate never see idle `>= 80` on this 4-vCPU VM?
8. Do Wave 2 counts match a Linux or macOS `counts-*.json` under `--verify-match`?

## 19. Artifact inventory

Archive root: `C:\Users\Docker\bench-archive\windows-fixed-20261227T153908Z`

| Path | Bytes | SHA256 | Role |
| --- | --- | --- | --- |
| `REPORT.md` | this file | recompute after write | This document |
| `portable.log` | 317 | `71295e9d7e4bfbbd8b64522d69f329acc5d595f1caa27bac5bd2f659ece73e66` | Wave 1A log |
| `wave1a-partial\run\` | 39 files | see directory | Setup, S0, S1, and S3 receipts and logs |
| `wave1a-partial\run\s3-warm-clippy.json` | 136986 | `9d44a31d24cbfff7dff0e6e00c7fb65c1a8a0cd362821d1e1fb82e886968185f` | Exact S3 clippy JSON |
| `wave1a-partial\run\engine.log` | 33773 | `f44a5b83b2b28d9d492461a03d38eeb8df5a155e932ff06dc970efabda2702b1` | xqua engine log, includes clippy text |
| `wave1a-partial\run\cargo.log` | 227080 | `311d851d0d53f4ba6051fc4c820ed17a1013d127e06efbf7ba92106068a9a2a5` | cargo side of Wave 1A |
| `oss.log` | 3178 | `812ed674c58fdb15b4c443407ea4f9981c69981e37d6d49f7ada5c5b5aa83da9` | Wave 1B log and FAILED excerpt |
| `oss\oss-project-hexyl-20261227T161239411429Z-1736.json` | 80409 | `619805c6af1ef6516c03189be171c8a06012ffddf36a001c22705f980d6a77f2` | Official hexyl result |
| `oss\fail-ripgrep_test_cold_xqua_rep_1.log` | 113487 | `77cb6a40ec09d63a3db4c877e3158288b358f3b2ef41b4b2b6e01b308488013a` | Full ripgrep xqua test failure log |
| `counts.log` | 214 | `6db463601f347942d2efe224241b0ab0d5e6688c6622f033993c17b783d51a2f` | Wave 2 log |
| `counts-windows.json` | 37317 | `6831a824d865e1e4964288450b3562c160b9d1548b9d9aaaa2bdb2b862a89a56` | Official Wave 2 JSON |
| `counts-windows.md` | 3620 | `a1fcb4bffbbde2d4922e798f8fea0a7d264e548c7847c6a5372acec8a6575265` | Official Wave 2 markdown |

Not present: Wave 1A `promote-*.json`, ripgrep project JSON, mdbook project JSON.

## 20. Source pointers at `6356d6d`

| Topic | Path |
| --- | --- |
| Sibling workspace dir | `scripts/bench/bench_portable.py` `resolve_work_dir` |
| Wave 1A Windows quiet gate | `scripts/bench/bench_portable.py` `check_quiet_once`, idle `>= 85` |
| OSS toolchain pin, fail logs, quiet gate | `scripts/bench/bench_oss.py` |
| OSS Windows quiet threshold | `scripts/bench/bench_oss.py` `sample_host_load`, idle `>= 80` |
| Counts toolchain pin | `scripts/bench/bench_counts.py` |
| S3 clippy diagnostics | `wave1a-partial\run\s3-warm-clippy.json` |
| Windows `replace_file` | `crates/xqua-os/src/real.rs` |
| sharing test imports | `crates/xqua-os/src/sharing.rs` lines 240-243 |
| vsock unused imports | `crates/xqua-os/src/sys/vsock.rs` line 576 |
| Windows watcher clippy sites | `crates/xqua-os/src/sys/watch_windows.rs` lines 508 and 527 |
| ripgrep spawn site | ripgrep 14.1.1 `tests/util.rs` lines 177 and 319 |
| Methodology | `docs/benchmarks.md` |

## 21. Machine-readable summary

```json
{
  "report": "windows-fixed-wave0-rerun",
  "verdict": "negative_and_incomplete",
  "commit": "6356d6d5ff4c155dea3f8a6faae6540e0d524401",
  "requested_commit_missing": "ed250b0",
  "branch": "bench/wave0",
  "remote": "https://github.com/YxKxIxNxG/xqua.git",
  "xqua_version": "0.11.2",
  "binary_sha256": "45417B9B95B761CB23172944105BBEC5A1E7B9805EDC3B863A4309A9B45CF1A5",
  "host": "WINDOWS-UHFVC4K",
  "os": "Windows Server 2022 Datacenter 10.0.20348",
  "cpu": "Intel Xeon Platinum 8488C",
  "logical_processors": 4,
  "measurement_valid_expected": false,
  "publishable_expected": false,
  "dirty": false,
  "wave1a": {
    "exit": 2,
    "scenarios_requested": ["S0", "S1", "S3", "S4a", "S4b", "S9"],
    "s2_skipped_by_request": true,
    "official_promote_json": false,
    "s0_receipts_ok": 10,
    "s0_receipt_median_ms": 32174.5,
    "s1_later_pair_executed": 11,
    "s1_later_pair_shared_hits": 162,
    "s3_check_ok": true,
    "s3_build_ok": true,
    "s3_clippy_exit": 101,
    "s3_clippy_errors": 6
  },
  "wave1b": {
    "exit": 2,
    "hexyl_completed": true,
    "hexyl_commit": "8eb6d4771ce1ec7af65d06bd335457783b77d557",
    "hexyl_xqua_wins": ["second_checkout", "undo_edit"],
    "hexyl_xqua_losses": 9,
    "hexyl_second_checkout_xqua_median_ms": 532,
    "hexyl_second_checkout_xqua_p90_ms": 4531,
    "hexyl_undo_edit_xqua_speedup": 3.093,
    "hexyl_quiet_samples": 0,
    "hexyl_load_samples": 165,
    "ripgrep_completed": false,
    "ripgrep_failure": "xqua test_cold integration tests NotFound spawning ../rg.exe",
    "mdbook_started": false
  },
  "wave2": {
    "exit": 0,
    "standing_tax_tokens": 2710,
    "break_even_vs_cargo_default": 6,
    "break_even_vs_cargo_short": null
  },
  "remarks_section": 22
}
```

## 22. Engineering remarks

These remarks were added after the measured report. They are recommended next actions. They do not change the verdict in section 1.

Fix correctness first, then rerun. Do not spend another cycle quoting hexyl timings from this VM.

### 22.1 Make Windows clippy green

S3 died on 6 machine-applicable lints in `xqua-os`. The declared gate in `xqua.toml` is already `xqua clippy --workspace --all-targets -- -D warnings`. Linux CI runs that command in the `ubuntu-24.04 (full gate)` job. The Windows portable job does not, which is why this shipped. Fix the six sites, then add that clippy command to the Windows job. Until that lands, Wave 1A cannot finish.

The six sites:

| File | Line | Fix |
| --- | --- | --- |
| `crates/xqua-os/src/real.rs` | 782 | Drop the needless `return` in the Windows `replace_file` path. |
| `crates/xqua-os/src/sharing.rs` | 242-243 | Gate the test imports, or use them, so the Windows test build does not warn. |
| `crates/xqua-os/src/sys/vsock.rs` | 576 | Drop unused `POLLERR` and `POLLHUP`. The same warning already appeared on the release build. |
| `crates/xqua-os/src/sys/watch_windows.rs` | 508 | Use `std::mem::size_of_val(buf)`. |
| `crates/xqua-os/src/sys/watch_windows.rs` | 527 | Use `!name_bytes.is_multiple_of(2)`. |

### 22.2 Put the built binary where cargo tests look for it

ripgrep compiled all 57 units and the 114 unit tests passed. The 275 integration failures are `tests/util.rs` spawning `current_exe()/../rg.exe`. xqua ran the integration binary from the engine dir:

`...\build\engine\dirs\21657ccc5db4c376\debug\deps\integration-....exe`

so the test looks for `...\debug\rg.exe` beside that `deps` folder. Cargo puts the test in `target\debug\deps` and the bin in `target\debug`. xqua sets `CARGO_BIN_EXE_rg` to the uplifted workspace target path, and ripgrep never reads that env var. Either run integration tests from a cargo-shaped `target\debug\deps`, or also place the uplifted bin at `<engine>\debug\rg.exe`. Add a regression test that finds the bin the ripgrep way, with no `CARGO_BIN_EXE`.

### 22.3 Fix the Windows `/xqua` fixtures before anyone reruns S2

`PathBuf::is_absolute()` is false for `/xqua` on Windows, so `xqua-home` returns `home.relative`. Skipping S2 hid the bug. It is still in `crates/`. Tests that set `XQUA_HOME=/xqua` need a platform-absolute fake home on Windows.

### 22.4 Treat this hexyl table as a contaminated engineering sample

All 165 load samples were `quiet: false`. Idle sat between 32 and 75. The OSS gate wants idle `>= 80`, then continues after 12 misses. The two xqua wins are real in kind: `second_checkout` hit 47 shared units, `undo_edit` restored a unit. The nine losses match the project's own expected-loss cases: cold CAS fill, warm no-op floor, whole-crate rebuilds with incremental off. Quote those as direction, not as a Windows result.

### 22.5 After 22.1 and 22.2, rerun the missing work in this order

1. S3 through S9 on Windows.
2. Cargo and sccache `test_cold` for ripgrep on the same VM, so the suite itself is known to pass.
3. mdbook.
4. S2, after the `/xqua` fixture fix.

Keep the archive. Do not clean it.

### 22.6 Leave Wave 2 as a separate product issue

Compiler `--json` is the win. Test and doctest `--json` is larger than cargo, so there is no break-even against `cargo --message-format=short`. `FrameReader` lookup also lost. That is agent-context work, and it does not block the Windows build/test rerun.

### 22.7 Next useful action

The next useful action is the six clippy fixes plus the Windows CI clippy step, then the ripgrep layout fix. After that, a correctness rerun on this VM is worth doing. A performance rerun needs a quieter host.
