# xqua Benchmark Archive

Append-only archive of reproducible `xqua` benchmark runs across Linux, macOS Apple Silicon, and Windows.

See **[NOTES.md](NOTES.md)** for the 3-tier publication criteria, Harness v2 architecture notes, token-costing progression, and live upstream issue tracker.

## Layout and Rules

- Every run lives under `runs/<YYYY-MM-DD>_<version>-<shortsha>_<env>/`, where `<env>` is `vm` (virtualized/cloud VM, `publishable: false` for timed wall-clock claims) or `metal` (bare-metal Linux candidate for promotion).
- `.gitattributes` marks `benchmarks/ export-ignore` so `git archive HEAD` (used by `scripts/bench/bench.sh`, `promote.sh`, and `bench_portable.py`) automatically excludes archived runs from benchmark corpus extractions.
- Store structured Markdown and JSON summaries only; omit multi-MB raw `.log` files.
- Never publish `vm` wall-clock numbers on `xqua.dev` (see `website/README.md`).

## Index

| Run Folder | Commit / Version | Environment | Status | Notes |
| --- | --- | --- | --- | --- |
| [`2026-12-27_v0.11.0-85b0727_vm`](runs/2026-12-27_v0.11.0-85b0727_vm/README.md) | `85b0727` (`v0.11.0` + Wave 0) | Cloud VMs (macOS `arm64`, Windows `x64`) | `publishable: false` | First run; surfaced 4 Wave 0 harness bugs and filed `#209`-`#213`. |
| [`2026-12-27_v0.11.2-6356d6d_vm`](runs/2026-12-27_v0.11.2-6356d6d_vm/windows-x64-vm/report.md) | `6356d6d` (`v0.11.2` + Wave 0 fixes) | Cloud VM (Windows `x64`) | `publishable: false` | First Windows `hexyl` + Wave 2 counts; confirmed `ripgrep` `../rg.exe` spawn bug and 6 Windows `xqua-os` clippy lints. |
| [`2026-12-28_v0.12.0-2b97879_vm`](runs/2026-12-28_v0.12.0-2b97879_vm/README.md) | `2b97879` (`v0.12.0` + Harness v2) | Cloud VMs (macOS `arm64`; Windows & Ubuntu pending) | `publishable: false` | First full uninterrupted Harness v2 run; verified `#209`, `#210`, `#212`, `#215` and pinpointed 5 crisp `v0.12.0` issues. |
