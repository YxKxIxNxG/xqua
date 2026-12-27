# xqua Benchmark Archive

Append-only archive of reproducible `xqua` benchmark runs across Linux, macOS Apple Silicon, and Windows.

## Layout and Rules

- Every run lives under `runs/<YYYY-MM-DD>_<version>-<shortsha>_<env>/`, where `<env>` is `vm` (virtualized/cloud VM, `publishable: false` for timed wall-clock claims) or `metal` (bare-metal Linux candidate for promotion).
- `.gitattributes` marks `benchmarks/ export-ignore` so `git archive HEAD` (used by `scripts/bench/bench.sh`, `promote.sh`, and `bench_portable.py`) automatically excludes archived runs from benchmark corpus extractions.
- Store structured Markdown and JSON summaries only; omit multi-MB raw `.log` files.
- Never publish `vm` wall-clock numbers on `xqua.dev` (see `website/README.md`).

## Index

| Run Folder | Commit / Version | Environment | Status | Notes |
| --- | --- | --- | --- | --- |
| [`2026-12-27_v0.11.0-85b0727_vm`](runs/2026-12-27_v0.11.0-85b0727_vm/README.md) | `85b0727` (`v0.11.0` + Wave 0 harnesses) | Cloud VMs (macOS `arm64`, Windows `x64`; Ubuntu pending) | `publishable: false` | Surfaced 4 Wave 0 harness bugs (fixed in `6356d6d`) and 5 `xqua` product/test/perf findings. |
