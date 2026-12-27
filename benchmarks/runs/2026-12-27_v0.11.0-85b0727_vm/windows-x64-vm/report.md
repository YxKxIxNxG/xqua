# Windows xqua Wave 1 and Wave 2 benchmark report

Self-contained run record for later analysis. One Windows Cloud VM attempted Wave 1A, Wave 1B, and Wave 2 from personal fork branch `bench/wave0`. None of the three suites produced official result artifacts. No number in this file is a publishable promotion median or speedup.

Companion machine file: `report.json` in this same directory.

## 1. Verdict

| Suite | Requested command finished | Official artifacts | Exit | Stop point |
| --- | --- | --- | --- | --- |
| Wave 1A portable promotion | No | No `promote-*.json` | 1 | S2 cargo pair 1 |
| Wave 1B OSS | No | `oss/` empty | 2 | hexyl `cold_virgin` xqua rep 1 |
| Wave 2 counts | No | no `counts-windows.json`, no `counts-windows.md` | 2 | synthetic workspace baseline `xqua check` |

`git status --porcelain` was empty after the run and again when this report was expanded. Remote is `https://github.com/YxKxIxNxG/xqua.git`. Nothing was committed or pushed. `InTacht/xqua` was not modified.

Missing official outputs:

- Wave 1A `promote-*.json`
- any Wave 1B file under `oss/`
- `counts-windows.json`
- `counts-windows.md`

`compare_os.py` and `bench_counts.py --verify-match` were not run, because the Windows official artifacts do not exist.

## 2. Original task constraints

The run was requested as `yc-xqua-bench-windows` with these constraints:

- Use personal fork branch `bench/wave0` from `https://github.com/YxKxIxNxG/xqua.git`.
- Do not modify, commit to, or push anything to `InTacht/xqua`.
- Clone a clean checkout at `C:\Users\Docker\xqua-bench-repo`.
- Build hook-free `target\release\xqua.exe` from HEAD.
- Run Wave 1A, Wave 1B, and Wave 2 with the commands in section 8.
- Archive outside the checkout.
- End with empty `git status --porcelain`.

The source checkout stayed unmodified. Host-only workarounds are listed in section 9.

## 3. Identity

| Field | Value |
| --- | --- |
| Task | `yc-xqua-bench-windows` |
| Fork | `https://github.com/YxKxIxNxG/xqua.git` |
| Branch | `bench/wave0` |
| Commit | `85b07272263e81b7b8bc774a15b3751cc3970782` |
| Commit subject | `scripts: add Wave 0 cross-OS benchmark harnesses and docs` |
| Checkout | `C:\Users\Docker\xqua-bench-repo` |
| Clone command | `git clone -b bench/wave0 https://github.com/YxKxIxNxG/xqua.git C:\Users\Docker\xqua-bench-repo` |
| Archive | `C:\Users\Docker\bench-archive\windows-20261227T083342Z` |
| Stamp | `20261227T083342Z` = 2026-12-27 08:33:42 UTC = 14:03:42 IST |
| xqua version | `0.11.0` |
| Workspace version in `Cargo.toml` | `0.11.0` |
| `rust-version` | `1.97` |
| Edition | `2024` |
| Repo `rust-toolchain.toml` | `channel = "stable"` |
| Release binary | `C:\Users\Docker\xqua-bench-repo\target\release\xqua.exe` |
| Binary size | 34421760 bytes |
| Binary SHA256 | `7E79FF497DC3316D25CA500539E946E38C4DB93CD5B5F7AD1A8ABADA95C3ABB5` |
| Binary mtime | 2026-12-27 00:33:36 America/Los_Angeles = 14:03:36 IST |
| `XQUA_TEST_` hook strings | zero |
| Dirty tree | false |

Hook check used:

```powershell
$env:PYTHONDONTWRITEBYTECODE = "1"
python -B -I -c "data = open(r'target\release\xqua.exe', 'rb').read(); assert b'XQUA_TEST_' not in data, 'XQUA_TEST_ hook found'; print('ok: zero XQUA_TEST_ hooks')"
```

## 4. Host

| Field | Value |
| --- | --- |
| Hostname | `WINDOWS-HNMVM3L` |
| User | `windows-hnmvm3l\docker` |
| `USERPROFILE` | `C:\Users\Docker` |
| `HOME` | unset |
| `TEMP` / `TMP` | `C:\Users\Docker\AppData\Local\Temp` |
| OS | Microsoft Windows Server 2022 Datacenter |
| OS version | 10.0.20348 |
| OSArchitecture | X64 |
| Hypervisor | Cloud Hypervisor, model `cloud-hypervisor` |
| CPU | Intel(R) Xeon(R) Platinum 8488C |
| Cores / logical processors | 4 / 4 |
| Max clock | 2400 MHz |
| RAM | 17175719936 bytes, `TotalVisibleMemorySize` 16773164 KiB |
| Disk at first check | `C:` free 255017189376 bytes, about 237.5 GiB |
| Disk at report expansion | about 225.13 GiB free |
| Filesystem | NTFS |
| Shell | Windows PowerShell 5.1.20348.6016 |
| Git | 2.56.1.windows.1 |
| Python | 3.12.10 at `C:\Program Files\Python312\python.exe` |
| Elevation policy | `HKLM:\SOFTWARE\Anyrun\ConsoleUser\Elevation = AdminApproval` |
| Session admin | the interactive shell was not admin; elevated installs used `Start-Process -Verb RunAs` |

Windows Cloud VM results are `measurement_valid: false` and `publishable: false` by project methodology even if a suite completes. The methodology reasons are `host_not_linux` and virtualization.

Quiet-gate note: `bench_portable.py` on Windows samples `Win32_PerfFormattedData_PerfOS_Processor` idle and treats idle `>= 85` as quiet, with up to 90 attempts. Observed idle during Wave 1A was often below 85, including samples of 35, 43, and 69. Official quiet flags were never written because report generation never ran.

## 5. Defender

Real-time protection stayed enabled for the whole run.

| Field | Before exclusions | After exclusions |
| --- | --- | --- |
| `DisableRealtimeMonitoring` | False | False |
| `RealTimeProtectionEnabled` | True | True |
| `AntivirusEnabled` | True | True |
| `ExclusionPath` | non-admin query returned `N/A: Must be an administrator to view exclusions` | `C:\Users\Docker\.cache`, `C:\Users\Docker\xqua-bench-repo` |

Exclusions were added elevated because this is a disposable benchmark VM and the Windows runbook allows that. `bench_portable.py` records Defender posture in host metadata only when it writes a result JSON. No such JSON exists.

## 6. Starting toolchain state and what was installed

At clone time the VM had Git and Python. It did not have `rustc`, `cargo`, `rustup`, `sccache`, `xqua`, Visual Studio, or a Windows SDK.

Installed during this run, outside the git checkout:

| Component | How | Result |
| --- | --- | --- |
| rustup | `rustup-init.exe -y --default-toolchain none --profile minimal` | rustup 1.29.4 |
| stable | auto-installed because repo `rust-toolchain.toml` says `stable` | `stable-x86_64-pc-windows-msvc`, initially minimal, no rustfmt |
| 1.97.1 | `rustup toolchain install 1.97.1-x86_64-pc-windows-msvc --profile minimal --component clippy --component rustfmt` | installed, later became default |
| VS Build Tools | elevated `winget install Microsoft.VisualStudio.2022.BuildTools` with `Microsoft.VisualStudio.Workload.VCTools --includeRecommended` | `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools` |
| MSVC toolset | from that install | `14.44.35207` |
| linker | from that install | `...\VC\Tools\MSVC\14.44.35207\bin\Hostx64\x64\link.exe` |
| Windows SDK | from Build Tools recommended components | `10.0.26100.0` |
| sccache | `winget install Mozilla.sccache` | 0.22.0 |
| rustfmt + clippy on stable | after Wave 1A attempt 2 | both toolchains then had cargo, rustc, rustfmt, clippy |

Versions recorded after install:

| Tool | Version |
| --- | --- |
| rustc 1.97.1 | `rustc 1.97.1 (8bab26f4f 2026-07-14)`, host `x86_64-pc-windows-msvc`, LLVM 22.1.6, commit `8bab26f4f68e0e26f0bb7960be334d5b520ea452` |
| cargo 1.97.1 | `cargo 1.97.1 (c980f4866 2026-06-30)` |
| clippy 1.97.1 | `clippy 0.1.97 (8bab26f4f6 2026-07-14)` |
| rustc stable / 1.101.0 | `rustc 1.101.0 (4fe83d837 2026-12-22)`, LLVM 23.1.8, commit `4fe83d837d4fb63f0c49e9bf5c74ea07cb8ced25` |
| cargo stable / 1.101.0 | `cargo 1.101.0 (6b5fa4792 2026-12-16)` |
| sccache | 0.22.0 |

ATL/MFC headers were not present at `...\MSVC\14.44.35207\atlmfc\include\atlbase.h`. The xqua corpus itself built without them. Later OSS crates were never compiled.

## 7. Release build

`xqua` was not on PATH, so the runbook cold bootstrap was used.

```powershell
Remove-Item Env:XQUA_HOME, Env:RUSTC_WRAPPER, Env:RUSTC -ErrorAction SilentlyContinue
cargo build --release -p xqua-cli
```

Facts:

- Working directory: `C:\Users\Docker\xqua-bench-repo`
- Active rustc for this build: 1.101.0, because the repo pins `stable`
- `CARGO_TARGET_DIR` unset
- Result: `Finished release profile [optimized] target(s) in 8m 04s`
- Wall time recorded by the shell: 484.9 s
- One warning during the build: unused imports `POLLERR` and `POLLHUP` in `crates\xqua-os\src\sys\vsock.rs:576`
- Output: `target\release\xqua.exe`
- `xqua version` printed `xqua 0.11.0`
- Hook scan passed

The benches themselves pin `1.97.1-x86_64-pc-windows-msvc` inside extracted promote trees. Wave 1A seed receipts show `rustc 1.97.1`.

## 8. Requested commands and paths

Stamp and paths:

```powershell
$Stamp = (Get-Date).ToUniversalTime().ToString("yyyyMMddTHHmmssZ")
$Archive = "$env:USERPROFILE\bench-archive\windows-$Stamp"
$PortableHome = "$env:USERPROFILE\.cache\xqua-bench-$Stamp"
```

Resolved values:

- Stamp: `20261227T083342Z`
- Archive: `C:\Users\Docker\bench-archive\windows-20261227T083342Z`
- Portable home: `C:\Users\Docker\.cache\xqua-bench-20261227T083342Z`

Wave 1A requested environment and command:

```powershell
$env:XQUA_HOME = $PortableHome
$env:XQUA_BIN = "$PWD\target\release\xqua.exe"
$env:PYTHONDONTWRITEBYTECODE = "1"
python -B -I scripts\bench\bench_portable.py --suite promote --scenarios S0,S1,S2,S3,S4a,S4b,S5,S6,S7,S9 --runs 10 --min-quiet 8 --allow-target-loss
```

Wave 1B requested command:

```powershell
python -B -I scripts\bench\bench_oss.py --projects hexyl,ripgrep,mdbook --tools cargo,sccache,xqua --reps 5 --out-dir "$Archive\oss"
```

Wave 2 requested command:

```powershell
python -B -I scripts\bench\bench_counts.py --mode all --out-json "$Archive\counts-windows.json" --out-md "$Archive\counts-windows.md"
```

Harness defaults that applied because they were not overridden:

| Setting | Value | Why |
| --- | --- | --- |
| Wave 1A jobs | 4 | `min(cpu_count, 4)` and this VM has 4 logical CPUs |
| Wave 1A worktrees | 3 | harness default |
| Wave 1A daemon | `off` | harness default, sets `XQUA_NO_DAEMON=1` |
| Wave 1A toolchain | `1.97.1-x86_64-pc-windows-msvc` | harness default from host triple |
| Wave 1A corpus rev | `HEAD` = `85b07272263e81b7b8bc774a15b3751cc3970782` | harness default |
| Wave 1B jobs | 4 | same default |
| Wave 1B daemon | `off` | harness default |
| Wave 1B min free disk | 15 GiB | harness default, host had far more |
| Wave 2 budget | 4096 bytes | harness default |

`XQUA_BIN` was set for Wave 1B and Wave 2 even though the requested command lines did not show it. `xqua` was not on PATH, and both scripts look at `XQUA_BIN` first, then `target\release\xqua.exe`.

## 9. Deviations and operational incidents

These affect interpretation. None of them edited the git checkout.

1. Wave 1A attempt 1 used the requested home with no junction and failed in setup with `target_dir.unsafe_root`.
2. Later Wave 1A attempts kept `XQUA_HOME=C:\Users\Docker\.cache\xqua-bench-20261227T083342Z` and added junction `C:\Users\Docker\.cache\xqua-bench-20261227T083342Z\promote` -> `C:\Users\Docker\.cache\xqua-bench-20261227T083342Z-promote-ws`. `xqua` canonicalized workspace paths to the junction target, which is outside `XQUA_HOME`.
3. Wave 1A logs used `cmd /c` redirection. An earlier PowerShell `*>` capture wrapped Python stderr as `NativeCommandError`. The attempt 1 log still contains that PowerShell wrapper.
4. A probe script used `$home`, which is a read-only PowerShell variable. That made one probe run with `XQUA_HOME=C:\Users\Docker` and created xqua home directories in the user profile. Those directories were deleted. A junction accidentally created at `C:\Users\Docker\promote` was also removed. Later probes used a non-reserved variable.
5. One Wave 1A retry failed immediately because a sidecar file concatenated `PortableHome` and `PromoteWs` onto one line. That retry never started a real suite. The sidecar was rewritten before attempt 3.
6. After attempt 2, rustfmt and clippy were added to stable so the S2 cargo oracle could see two toolchains with rustfmt.
7. Wave 1B and Wave 2 ran after Wave 1A failed. They were not skipped.
8. After Wave 1A, the portable home and junction target were deleted. Partial receipts were copied into the archive first. The requested post-step of copying `$PortableHome\results\*.json` had nothing to copy, because `results\` stayed empty.

## 10. Timeline

Times below are IST unless marked UTC.

| When IST | Event |
| --- | --- |
| 13:48 | Task started |
| 13:49 | Clean clone of `bench/wave0` at `85b0727` |
| 13:50 | Host check: no Rust, no MSVC, Defender RTP on, about 237.5 GiB free |
| 13:51 to 13:55 | rustup, 1.97.1, VS Build Tools, sccache installed |
| 13:55 | Defender exclusions added for `.cache` and the checkout |
| 13:55 to 14:03 | Cold release build, 8m 04s, hook scan passed |
| 14:03:42 | Stamp `20261227T083342Z`, archive created |
| 14:03:47 to 14:04:00 | Wave 1A attempt 1 failed setup, exit 2 |
| 14:05 | Junction workaround prepared |
| 14:05:22 | Broken retry, exit 1, bad `XQUA_HOME` from sidecar parse |
| 14:05:32 to 15:13:40 | Wave 1A attempt 2: S0 and S1 ran, S2 cargo failed on missing stable rustfmt, exit 1 |
| 15:14 | rustfmt and clippy added to stable, home recreated with junction |
| 15:14:18 to 15:51:42 | Wave 1A attempt 3: S0 and S1 ran, S2 cargo failed on `home.relative`, exit 1 |
| 15:52 | Partial Wave 1A artifacts archived, portable homes deleted |
| 15:52:30 to 15:53:21 | Wave 1B failed on hexyl xqua build, exit 2 |
| 15:54:09 to 15:54:10 | Wave 2 failed on synthetic baseline check, exit 2 |
| 18:51 onward | Report written, then expanded for complete context |

UTC anchors from the shell transcripts:

- Attempt 3 start: `2026-12-27T09:44:18.526Z`
- Attempt 3 end: `2026-12-27T10:21:42.184Z`
- Wave 1B start: `2026-12-27T10:22:30.085Z`
- Wave 1B end: `2026-12-27T10:23:21.038Z`
- Wave 2 start: `2026-12-27T10:24:09.389Z`
- Wave 2 end: `2026-12-27T10:24:10.323Z`

## 11. What each suite was supposed to measure

### Wave 1A scenarios

From `docs/benchmarks.md` and `bench_portable.py`:

| Scenario | Intended measurement |
| --- | --- |
| S0 | Cold single-checkout `check`. Bar: `xqua <= 1.15 x cargo`. Disk-gated. |
| S1 | Multi-worktree shared-store reuse and fair disk ratio. Default `W=3`. |
| S2 | Leaf edit, `xqua test --affected` vs `cargo test --workspace`. |
| S3 | Warm `check -> build -> clippy` alternation. |
| S4a | Leaf edit in `wire.rs`, expected executed units `1..=2`. |
| S4b | `build.rs` comment edit early cutoff, expected executed units `2..=3`. |
| S5 | Derived 100-PR CI minutes and USD proxy from S0 through S4b. |
| S6 | Warm hermetic `TestResultRecord` replay vs `cargo test --workspace`. Replay is unsupported on Windows in this harness. |
| S7 | Full uncached `xqua test --workspace --no-test-cache` vs `cargo test --workspace`. |
| S9 | Cost-of-safety matrix across `--sandbox off\|auto\|require` and `--read-patch off\|auto`. `--sandbox require` is skipped on Windows. |

Requested flags: `--runs 10 --min-quiet 8 --allow-target-loss`. `--allow-target-loss` changes exit code on a valid S0 ratio loss. It does not hide a semantic failure. A cargo nonzero exit is a semantic failure and exits 1.

### Wave 1B projects and cases

| Project | URL | Rev | Resolved commit observed during a later shallow clone |
| --- | --- | --- | --- |
| hexyl | `https://github.com/sharkdp/hexyl.git` | `v0.17.0` | `8eb6d4771ce1ec7af65d06bd335457783b77d557` |
| ripgrep | `https://github.com/BurntSushi/ripgrep.git` | `14.1.1` | annotated tag peeled to `4649aa9700619f94cf9c66876e9549d83420e16c` |
| mdbook | `https://github.com/rust-lang/mdBook.git` | `v0.5.4` | `2ea30c00f00647d2b3f4c0f79b3e0e1eabc0b66d` |

Requested tools: `cargo`, `sccache`, `xqua`. Requested reps: 5.

Build cases the harness would have run: `cold_virgin`, `cold_warm_vendor`, `noop`, `edit_top`, `edit_top_immediate`, `edit_top_settled`, `edit_base`, `undo_edit`, `second_checkout`. Test cases: `test_cold`, `test_replay`.

`flow` was not requested.

### Wave 2

`--mode all` means standing context, 10 planted failure scenarios, and repository lookup queries. Failures mode creates a synthetic 3-crate workspace, warms it with `xqua check --workspace --all-targets`, then plants failures. Lookup mode queries the xqua repo with `xqua intel`.

## 12. Wave 1A attempt 1: requested layout

Exit 2. Log: `portable-attempt1-unsafe-root.log`.

Observed log:

```text
bench_portable: fetching corpus lock (sole network step)
bench_portable: resolving vendor directory
bench_portable: setup seed xqua check failed
```

Fetch succeeded: 119 crates. Seed check JSON, observed before the home was deleted:

```json
{"command":"check","error":{"code":"target_dir.unsafe_root","detail":{},"message":"C:\\Users\\Docker\\.cache\\xqua-bench-20261227T083342Z\\promote\\seed\\target is unsafe as target-dir (resides inside xqua home C:\\Users\\Docker\\.cache\\xqua-bench-20261227T083342Z)"},"ok":false,"v":1}
```

Cause:

- `bench_portable.py` sets `base_dir = os.path.join(xqua_home, "promote")` and extracts the seed to `$XQUA_HOME/promote/seed`.
- Default target dir is `<workspace>/target`.
- `crates/xqua-bridge/src/target_dir.rs` refuses a target dir inside `XQUA_HOME` unless it is inside an active session worktree under `<home>/sessions/`.
- Probe: a tiny locked workspace outside `XQUA_HOME` checked successfully. The same workspace inside `XQUA_HOME` failed with the same `target_dir.unsafe_root` code.
- A junction from a home subdirectory to an outside directory made the canonical path fall outside the home, and `check` succeeded.

Linux `promote.sh` uses the same `$H/promote` layout. This Windows run did not retest Linux.

Code pointers:

- `scripts/bench/bench_portable.py` `PortableRunner.__init__`, `setup_promote_base`
- `crates/xqua-bridge/src/target_dir.rs` around the `<home>` containment check
- `crates/xqua-cli/tests/target_dir.rs` documents `$XQUA_HOME/sub` as `target_dir.unsafe_root`

## 13. Wave 1A attempt 2: junction, S2 blocked by missing stable rustfmt

Junction used. S0 wrote 20 pair receipts. S1 ran. S2 xqua pair 1 succeeded. S2 cargo pair 1 failed.

```text
test test_resolve_tool_rustfmt_and_declared_rustup_toolchain ... FAILED
need at least 2 installed rustup toolchains with ["rustfmt", "cargo"], found ["1.97.1-x86_64-pc-windows-msvc"]
test result: FAILED. 7 passed; 1 failed
error: test failed, to rerun pass `-p xqua-build --test keys`
```

Cause: rustup auto-installed stable with the minimal profile. Stable had cargo and rustc, not rustfmt. `crates/xqua-build/tests/keys.rs` `two_installed_toolchains` requires two installed toolchains that both provide the requested tools. Only 1.97.1 had rustfmt.

Evidence: `portable-attempt2-cargo.log`, `portable-attempt2-s2-pair-1.json`, `portable-attempt2-s2-cargo-fail.log`.

## 14. Wave 1A attempt 3: junction plus rustfmt on stable

Exit 1 after 2243658 ms. Logs: `portable.log`, `portable-attempt3-s2-cargo-fail.log`, `wave1a-partial\s2-cargo.log`.

Final log:

```text
bench_portable: fetching corpus lock (sole network step)
bench_portable: resolving vendor directory
bench_portable: S0: cold single-checkout anchor (target 10 quiet disk-gated pairs)
bench_portable: S1: warming wt1
warning: in the working copy of 'rust-toolchain.toml', CRLF will be replaced by LF the next time Git touches it
warning: in the working copy of 'rust-toolchain.toml', CRLF will be replaced by LF the next time Git touches it
bench_portable: S2: warming intel index and test builds
bench_portable: FAIL S2 cargo nonzero on pair 1
```

### Setup

| Item | Value |
| --- | --- |
| Fetch | 119 packages, 119 downloaded, 4855 blobs, 158729065 bytes, root `6046c5a03da903cb0af92e7833c90469`, 8.54 s |
| Seed `xqua check -j 4` | ok, exit 0, native engine, executed 173, executed_portable 163, fresh 0 |
| Seed receipt duration | 34152 ms, from receipt `started_at`/`ended_at` |
| Seed jobs | 4 |
| Seed sandbox | `windows-restricted-v2` |
| Seed read-patch | mode `auto`, backend `unsupported`, untraced 57 |
| Seed rustc | 1.97.1 |
| Seed toolchain_id | `c28f8f160ad438809e161e1e911ca468730870451ae4bd824d64d9f52782e5d5` |
| Seed warning | unused imports `POLLERR` and `POLLHUP` in `crates/xqua-os/src/sys/vsock.rs` |
| Seed canonical root | `C:\Users\Docker\.cache\xqua-bench-20261227T083342Z-promote-ws\seed` |
| Seed target dir | `...\seed\target` under the junction target, outside `XQUA_HOME` |
| `xqua check --via cargo` | ok, exit 0, cargo 1.97.1, vendor_id `ae91432235620ff6364af88939fc9113` |
| Vendor dir | `C:\Users\Docker\.cache\xqua-bench-20261227T083342Z\build\vendor\dirs\ae91432235620ff6364af88939fc9113` |

### S0

12 xqua pair receipts, all `ok: true`, all executed 173, fresh 0, jobs 4, sandbox `windows-restricted-v2`.

| Pair | xqua receipt ms |
| --- | --- |
| 1 | 29258 |
| 2 | 29050 |
| 3 | 29431 |
| 4 | 29124 |
| 5 | 29125 |
| 6 | 30219 |
| 7 | 29169 |
| 8 | 29151 |
| 9 | 29039 |
| 10 | 29023 |
| 11 | 28974 |
| 12 | 29392 |

Median 29138 ms, min 28974, max 30219. These are xqua receipt durations only. Cargo times and quiet flags were not archived.

S0 asked for 10 quiet disk-gated pairs and may try up to 20 pairs. Attempt 3 wrote 12 pair receipts, then moved on to S1. Attempt 2 wrote 20 S0 pair receipts. Without `pairs.ndjson`, the quiet and disk-gate decisions cannot be reconstructed.

### S1

Warm wt1 and 10 pairs completed. Each pair wrote `wt2` and `wt3` receipts. All listed receipts are `ok: true`.

| Receipt | ms | executed | shared_hits |
| --- | --- | --- | --- |
| s1-warm-wt1 | 21869 | 98 | 75 |
| pair 1 wt2 | 21696 | 98 | 75 |
| pair 1 wt3 | 21364 | 98 | 75 |
| pairs 2 through 10, both worktrees | 13017 to 13393 | 11 | 162 |

Across the 20 pair receipts: median 13232 ms, min 13017, max 21696. Pair 1 is the cold shared-store fill. Later pairs show fewer executed units and more shared hits. This is receipt telemetry, not the official S1 disk ratio or cargo comparison.

### S2

| Step | Result |
| --- | --- |
| `xqua intel index` | ok, 482 files, 20142 symbols, 27 packages, parser `syn-3.0.10-js-v3-go-v2-members-v2` |
| `xqua intel impact --files Cargo.toml` | written, `s2-intel-impact.json` |
| xqua warmup | ok, receipt 8574 ms |
| xqua pair 1 `test --affected` | ok, exit 0, receipt 9575 ms |
| cargo pair 1 `cargo test --workspace` | failed |

S2 pair 1 affected selection:

- changed files: 1, the planted `wire.rs` nonce edit
- selected package: `xqua-sim-packs`
- selected targets: lib `xqua_sim_packs`, test `s3_campaign`, doctest `xqua_sim_packs`
- `widened`: `none`
- tests passed: 11
- tests failed: 0
- suites executed: 3
- test sandbox: `off`
- cache withheld because read-patch was untraced

S2 re-initialized git in the extracted trees and committed `corpus-base`. The intel `base_commit` `ae800faf7dc609e43ee5a9f888f36b4e4a612029` is that extracted commit, not the source commit `85b0727`.

Cargo failure:

```text
Running unittests src\lib.rs (...\promote\s2\cargo-target\debug\deps\xqua_cas-....exe)
test cas::tests::test_scan_pack_returns_last_valid_frame ... ok
test cas::tests::test_retain_write_patch_keys_rejects_bad_manifest_and_missing_child ... FAILED
test cas::tests::test_with_shared_blob_path_existing_and_missing ... FAILED
test cas::tests::test_retain_write_patch_keys_preserves_manifest_and_children_across_gc ... FAILED
resolve: Error { code: "home.relative", message: "/xqua is not an absolute path", exit: 3, detail: {} }
test result: FAILED. 1 passed; 3 failed
error: test failed, to rerun pass `-p xqua-cas --lib`
```

Cause: `sim_home` in `crates/xqua-cas/src/cas.rs` sets `XQUA_HOME=/xqua` and calls `Home::resolve`. `crates/xqua-home/src/lib.rs` rejects a non-absolute path with `home.relative`. On Windows, `/xqua` is not absolute.

The same fixture string was found at:

- `crates/xqua-cas/src/cas.rs:2528`
- `crates/xqua-cas/tests/cas.rs:36`
- `crates/xqua-cas/tests/journal.rs:42`, `:976`, `:1254`, `:1312`, `:1690`
- `crates/xqua-record/src/events.rs:407`
- `crates/xqua-record/src/receipts.rs:295`
- `crates/xqua-record/tests/record.rs:62`, `:82`
- `crates/xqua-fetch/tests/crash.rs:37`

`cargo test --workspace` stopped at the first failing test binary. Later crates were not reached. xqua S2 ran `--affected` and did not execute the `xqua-cas` tests.

S3, S4a, S4b, S5, S6, S7, and S9 did not run. S9 `--sandbox require` skip was therefore not observed.

## 15. Wave 1B

Exit 2 after about 51 s. Log: `oss.log`. `oss/` contains 0 files.

```text
bench_oss: hexyl cold_virgin xqua rep 1 failed with exit 2: C:\Users\Docker\xqua-bench-repo\target\release\xqua.exe build -j 4
xqua: toolchain.no_channel: no Rust toolchain is selected for this workspace: run `xqua toolchain resolve --channel stable` (or another installed channel) to record one in xqua.lock, or add a rust-toolchain.toml
```

`XQUA_HOME` was unset. With no `XQUA_HOME`, `bench_oss.py` uses `%USERPROFILE%\.cache\xqua-oss-<stamp>` and deletes that scratch tree on exit. The cache directory was empty afterward.

Toolchain pin check on the requested revs:

| Project | Rev | `rust-toolchain.toml` | `rust-toolchain` | `xqua.lock` |
| --- | --- | --- | --- | --- |
| hexyl | v0.17.0 | absent | absent | absent |
| ripgrep | 14.1.1 | absent | absent | not present in the shallow clone root listing used for this check |
| mdbook | v0.5.4 | absent | absent | not present in the shallow clone root listing used for this check |

`bench_oss.py` never sets `RUSTUP_TOOLCHAIN` and never writes `rust-toolchain.toml`. `xqua` `toolchain::resolve` returns `toolchain.no_channel` when the workspace has no channel file and no recorded lock pin. Cargo and sccache cases did not start. No OSS timing exists.

Wave 1B layout is `work/<project>/tools/<tool>/ws1` beside `.../tools/xqua/xqua_home`, so the Wave 1A inside-home `target/` refusal is not the Wave 1B failure.

## 16. Wave 2

Exit 2 after 934 ms. Log: `counts.log`. Requested outputs were not created.

```text
bench_counts: baseline 3-crate synthetic workspace failed clean xqua check: {"command":"check","error":{"code":"toolchain.no_channel","detail":{},"message":"no Rust toolchain is selected for this workspace: run `xqua toolchain resolve --channel stable` (or another installed channel) to record one in xqua.lock, or add a rust-toolchain.toml"},"ok":false,"v":1}
```

`run_failures_part` creates `%TEMP%\xqua-counts-ws-*\synthetic_ws`, writes the baseline files, runs `git init`, then `xqua intel index` and `xqua check --workspace --all-targets --json`. The synthetic file map does not include `rust-toolchain.toml` or `xqua.lock`. After `git init`, toolchain discovery cannot climb above that git root. The xqua repo pin does not apply.

Lookup mode was not reached. A lookup-only run against the xqua repo was not substituted for `--mode all`.

Scratch for counts would have been `C:\Users\Docker\.cache\xqua-counts-<stamp>-<pid>`. The cache directory was empty after the failure.

## 17. Failure index

| ID | Suite | Code | Blocking on this VM | What would have to change |
| --- | --- | --- | --- | --- |
| F1 | Wave 1A setup | `target_dir.unsafe_root` | Yes, on the requested home layout | Harness workspace location, or product rule for promote trees inside a home |
| F2 | Wave 1A S2 cargo, attempt 2 | keys test assertion | Yes, until stable had rustfmt | Host toolchain only. Fixed on this VM after attempt 2. |
| F3 | Wave 1A S2 cargo, attempt 3 | `home.relative` | Yes | Test fixtures that pass `/xqua` as `XQUA_HOME` |
| F4 | Wave 1B | `toolchain.no_channel` | Yes | Harness pin, or a toolchain file in each OSS tree |
| F5 | Wave 2 | `toolchain.no_channel` | Yes | Synthetic workspace pin |

## 18. Partial numbers and how to read them

Official medians, p90s, speedups, disk ratios, quiet-pair counts, and S5 cost proxies do not exist.

The only timings in the archive are xqua receipt `ended_at - started_at` values from attempt 3. They exclude cargo, exclude quiet gating, and are not the harness pair wall clock.

| Set | n | median ms | min ms | max ms |
| --- | --- | --- | --- | --- |
| Seed check | 1 | 34152 | 34152 | 34152 |
| S0 xqua check receipts | 12 | 29138 | 28974 | 30219 |
| S1 pair worktree receipts | 20 | 13232 | 13017 | 21696 |
| S2 xqua warmup | 1 | 8574 | 8574 | 8574 |
| S2 xqua affected test | 1 | 9575 | 9575 | 9575 |

## 19. What a later agent should not conclude

- There is no Windows S0 speedup, S1 disk ratio, or S5 CI-minute result.
- There is no cargo versus sccache versus xqua OSS comparison.
- There is no counts token or byte table.
- Partial xqua receipt durations are not official medians.
- The junction run is not the unmodified requested Wave 1A layout.
- A completed Windows Cloud VM suite would still be `measurement_valid: false`.
- Absence of later S2 cargo failures does not mean those tests pass on Windows. Cargo stopped at `xqua-cas`.

## 20. Questions for the next analysis

1. Does this `xqua` revision refuse `$XQUA_HOME/promote/.../target` on Linux too?
2. Should `bench_portable.py` put scenario workspaces outside `XQUA_HOME`?
3. Which remaining tests still pass `/xqua` on Windows, and do they fail before or after `xqua-cas`?
4. Should `bench_oss.py` and `bench_counts.py` write `rust-toolchain.toml` with `1.97.1-<host_triple>` the way `bench_portable.py` does?
5. After F3 is fixed, does `cargo test --workspace` pass on Windows MSVC for this corpus?
6. If Wave 1A is rerun, should the official command stay unmodified and fail at F1, or should the report continue to disclose the junction?

## 21. Artifact inventory

Archive root: `C:\Users\Docker\bench-archive\windows-20261227T083342Z`

| Path | Role |
| --- | --- |
| `REPORT.md` | This report |
| `report.json` | Machine-readable summary |
| `portable.log` | Final Wave 1A log, attempt 3 |
| `portable-attempt1-unsafe-root.log` | Attempt 1 |
| `portable-attempt2-s2-cargo-fail.log` | Attempt 2 summary |
| `portable-attempt2-cargo.log` | Attempt 2 cargo output |
| `portable-attempt2-s2-pair-1.json` | Attempt 2 xqua S2 pair 1 |
| `portable-attempt3-s2-cargo-fail.log` | Copy of the final Wave 1A log |
| `wave1a-junction-workaround.txt` | Junction note |
| `wave1a-partial\run\fetch.log` | Attempt 3 fetch |
| `wave1a-partial\run\setup-seed.json` | Attempt 3 seed check receipt |
| `wave1a-partial\run\setup-via-cargo.json` | Attempt 3 vendor materialization receipt |
| `wave1a-partial\run\s0-pair-1.json` through `s0-pair-12.json` | Attempt 3 S0 xqua receipts |
| `wave1a-partial\run\s1-warm-wt1.json` | Attempt 3 S1 warm |
| `wave1a-partial\run\s1-pair-*-wt2.json` and `s1-pair-*-wt3.json` | Attempt 3 S1 receipts, pairs 1 through 10 |
| `wave1a-partial\run\s2-intel-index.json` | S2 index |
| `wave1a-partial\run\s2-intel-impact.json` | S2 impact |
| `wave1a-partial\run\s2-warm.json` | S2 xqua warmup |
| `wave1a-partial\run\s2-pair-1.json` | S2 xqua pair 1 |
| `wave1a-partial\run\engine.log` | xqua stderr from the harness |
| `wave1a-partial\run\cargo.log` | cargo output, includes the S2 failure |
| `wave1a-partial\s2-cargo.log` | copy of that cargo log |
| `oss.log` | Wave 1B |
| `oss\` | empty directory |
| `counts.log` | Wave 2 |

Not present: `counts-windows.json`, `counts-windows.md`, `promote-*.json`, OSS JSON or Markdown, `pairs.ndjson`.

## 22. Source pointers in the checkout

These paths are in `C:\Users\Docker\xqua-bench-repo` at commit `85b0727`.

| Topic | Path |
| --- | --- |
| Windows runbook | `docs/benchmarks.md` section `Windows (x86_64-pc-windows-msvc)` |
| Portable harness | `scripts/bench/bench_portable.py` |
| OSS harness | `scripts/bench/bench_oss.py` |
| Counts harness | `scripts/bench/bench_counts.py` |
| Home absolute-path check | `crates/xqua-home/src/lib.rs` `Home::resolve` |
| Target dir home refusal | `crates/xqua-bridge/src/target_dir.rs` |
| Toolchain no-channel error | `crates/xqua-eco-rust/src/toolchain.rs` `resolve` |
| Two-toolchain test | `crates/xqua-build/tests/keys.rs` `two_installed_toolchains` |
| `/xqua` sim home | `crates/xqua-cas/src/cas.rs` `sim_home` |
| Promote workspace pin | `scripts/bench/bench_portable.py` `write_pin_toolchain` |
