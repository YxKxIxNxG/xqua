# Run Summary: `2026-12-27_v0.11.0-85b0727_vm`

- **Source commit:** `85b07272263e81b7b8bc774a15b3751cc3970782` (`bench/wave0`, built on `0d134fc` / `v0.11.0`)
- **Publishable (timed wall-clock):** `false` (`host_virtualized`, `host_not_linux`)
- **Environments archived:**
  - [macOS Apple Silicon VM (`macos-arm64-vm/report.md`)](macos-arm64-vm/report.md): Wave 1A partial (`S0`, `S1`, `S4a`, `S4b`, `S9`), Wave 1B partial (`hexyl`, `mdbook`; `flow` skipped for `< 60 GiB` free disk; `ripgrep` exited `101`), Wave 2 completed (`counts-macos.md` inside report).
  - [Windows Server 2022 VM (`windows-x64-vm/report.md`)](windows-x64-vm/report.md): Stopped on Wave 0 harness bugs (`target_dir.unsafe_root`, `toolchain.no_channel`) and Windows `/xqua` test fixture bug (`home.relative`); partial receipt telemetry recorded (`S0` ~29.1s, `S1` warm ~13.2s with `162/173` shared hits, `S2` `xqua test --affected` passed 11 tests).
  - Ubuntu Linux VM: still running; will be added in a follow-up update or new run folder.

## Key Outcomes

- **P0-A APFS fsync fix verified on macOS:** Warm no-op hit `2` fsyncs on `S9` (`read_patch=auto`), `hexyl`, and `mdbook`.
- **Harness bugs fixed after this run (`6356d6d` on `bench/wave0`):** `target_dir.unsafe_root` sibling workspace dir, `rmtree_force` `0700`/`0600` pre-walk, automatic `rust-toolchain.toml` pinning in `bench_oss.py` and `bench_counts.py`, `NO_COLOR`/`FORCE_COLOR` stripping, `missing_docs` edit injection, and full `fail-<label>.log` + `FAILED` excerpt retention.
- **Open product/test/perf items tracked as GitHub Issue drafts:**
  1. `crates/xqua-os/src/sys/unix.rs:4`: unused `MetadataExt` breaks macOS `clippy -D warnings` (`S3`).
  2. `crates/xqua-cli/src/lock.rs:1977`: Linux-only `/run/systemd/resolve` test fails on macOS (`S2`).
  3. Hardcoded `XQUA_HOME="/xqua"` fixtures in `xqua-cas`, `xqua-fetch`, and `xqua-record` fail `home.relative` on Windows (`S2`).
  4. `crates/xqua-engine/src/exec.rs:6573`: `--read-patch off` deletes local `Target::Run` slots (`23` fsyncs, `17` executed, `~10x` slower warm check on macOS `S9`).
  5. `xqua test --json` failure payloads emit `2.2x-3.2x` more tokens than `cargo` default in Wave 2 `bench_counts.py`.
