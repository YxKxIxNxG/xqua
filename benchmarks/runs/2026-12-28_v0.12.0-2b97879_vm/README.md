# Run Summary: `2026-12-28_v0.12.0-2b97879_vm`

- **Source commit:** `2b978794b2d6d09322f303bdab43474098a41902` (`bench/wave0` Harness v2, built on `ed3caa4` / `v0.12.0`)
- **Publishable (timed wall-clock):** `false` (`host_virtualized`, `host_not_linux`, `profile_not_promote`)
- **Environments archived:**
  - [macOS Apple Silicon VM (`macos-arm64-vm/report.md`)](macos-arm64-vm/report.md): Complete uninterrupted Harness v2 run (`S0..S9`, `hexyl`, `ripgrep`, `mdbook`, `flow` disk skip, Wave 2 `counts-macos-v0120`).
  - Windows Server 2022 VM: pending completion of Harness v2 `v0.12.0` run.
  - Ubuntu Linux VM: pending completion of Harness v2 `v0.12.0` run.

## Key Outcomes (macOS `v0.12.0`)

- **Harness v2 verified:** Zero discarded evidence across `S0..S9` and all OSS projects; `[daemon] enabled = false` in `config.toml` removed all 3 `XQUA_NO_DAEMON=1` daemon-test failures in `S6`/`S7`.
- **Shipped `v0.12.0` fixes verified:**
  - `#212` (`--read-patch off`): all 6 `S9` cells hit `2` fsyncs, `120-137 ms`, `0` semantic failures.
  - `#215` (`xqua test --json`): test-failure tokens dropped 35-44% (`4,819` total across 10 failures; break-even vs `cargo` default improved from `6` -> `5` failures, `+674.1` tok/failure mean).
- **5 crisp `v0.12.0` issues pinpointed:**
  1. `ripgrep 14.1.1`: `cargo test_cold` passed 5/5 while `xqua test_cold` failed 290 integration tests (`NotFound` at `tests/util.rs:319`).
  2. `crates/xqua-engine/src/exec.rs:1326,1831`: 2 new `v0.12.0` clippy lints (`needless_range_loop`, `drop_non_drop`) failing `S3`.
  3. `crates/xqua-cli/tests/fetch_lock.rs:532`: `test_cli_toolchain_resolve_show_locked` expects `toolchain.not_installed` on macOS for a Linux pin (`S2`).
  4. `crates/xqua-cli/tests/scheduler.rs:1344`: `test_sibling_child_never_holds_action_lock` failed (`supervised=false: the unit lost its own lock`) in `S6`/`S7`.
  5. `S1`: `xqua-test-support 0.12.0 (lib)` is `withheld:checkout_env`, cascading into 10 checkout-scoped rebuilds per extra worktree.
