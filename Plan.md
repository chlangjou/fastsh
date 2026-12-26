# WSL and SSH connection pool

Status after pool refinement (based on `5fea515`) on Windows with 12 logical processors.

## Completed

- [x] Added WSL and SSH targets and a persistent MCP connection pool in `7392f9d`. Each channel runs one command at a time and expires after 60 seconds idle.
- [x] Documented [target syntax](README.md#run-commands-in-wsl-and-over-ssh) and [PowerShell, native, CLI and MCP benchmarks](BENCHMARKS.md#4-wsl-and-ssh) in `0fcf3ef`.
- [x] Updated `install --with-rules` in `5fea515`. Agents now pass the Linux command directly to `run` or `run_batch` with `target`. Serialized Windows shortcut operations in tests after a parallel test crash (`0xc0000409`) and adjusted timing tests for process startup under load.
- [x] Passed 866 tests at default parallelism and ran the one ignored timing test separately. Clippy, Release build and doctor passed. Verified the installed binary's SHA-256 and all five generated rule and skill files. The installer skipped a symlink for Antigravity IDE. Its destination was updated and verified.
- [x] After restart, verified the running MCP server and Codex rules. The same WSL and SSH child PIDs remained present from the first through the tenth individual call.
- [x] **Pool refinement for sysadmin inventory:**
  - Raised global pool cap from `8` to `32` (`MAX_WORKERS = 32`, matching `run_batch` max concurrency) in `src/remote_pool.rs` to prevent cross-target eviction during multi-host inventory checks.
  - Added per-target concurrency cap (`MAX_PER_TARGET = 4`) with bounded `Condvar` wait (`WAIT_FOR_SLOT = 2s`) before falling back to one-shot execution, plus aggregate zero-PII counters (`reused`, `spawned`, `waited`, `overflow`).
  - Allowed WSL DAG `after` jobs that do not reference `$FILE_<id>` to export `$OUT_<id>` in the script preamble and reuse the warm pool (`src/remote.rs`); only `$FILE_<id>` jobs still use one-shot `WSLENV=.../p`.
  - Omitted the misleading `"remote channel closed before response completed"` line on `"ready"` handshake exits (e.g. SSH exit `255` auth failures).
  - Updated `AGENTS.md` and `README.md` to match the new pool defaults.
- [x] Verified after `fastsh install` + MCP restart (installed binary SHA-256 `ce5cde29f32a74f384f64c44bc8942aea7d481636c28b5709dce1360f4ae0c18`):
  - `cargo clippy --all-targets -- -D warnings` passed (0 warnings).
  - `cargo test --locked` passed (`868 passed; 0 failed; 1 ignored`).
  - `cargo build --release --locked` and `fastsh doctor` passed (`wsl` and `ssh` ready; built-in median `0.09 ms`).
  - Live WSL DAG chain (`j1` no `after`, `j2` ordering-only `after`, `j3` reading `$OUT_j2`, `j4` reading `$FILE_j3`): total `454 ms` → **`188 ms`** (`j2`: `163 ms` → **`8 ms`**, `j3`: `147 ms` → **`9 ms`**, `j4`: `165 ms` expected one-shot `WSLENV=/p`).
  - Live 12-job parallel WSL `echo ok` burst: opened only 4 channels total (cap enforced), 9 jobs waited and reused warm channels (`1–6 ms`), total **`132 ms`**, zero errors.

## Codex measurements

Each workload ran `echo ok` ten times on `wsl:Ubuntu-22.04` and ten times on one SSH target. All commands returned `ok`. The outer timer measured elapsed time around Codex MCP tool calls. The inner timer came from fastsh. Neither includes model reasoning. The local stdio measurements in BENCHMARKS.md use a different timing boundary.

| Workload, in execution order | MCP calls | fastsh batch duration | Total tool time | Speedup vs individual calls |
| --- | ---: | ---: | ---: | ---: |
| Alternating individual `run` calls | 20 | See below | 59.433 s | 1× |
| One `run_batch`, two parallel chains of ten jobs using `after` | 1 | 1.179 s | 4.925 s | 12.07× |
| One `run_batch`, 20 independent jobs | 1 | 2.529 s | 9.773 s | 6.08× |
| Two successive batches, ten independent jobs per target | 2 | 0.245 + 1.102 s | 7.872 s | 7.55× |

| Target | First individual call, fastsh | Mean of next nine, fastsh | Ten individual calls, outer timer | One target-only batch, outer timer |
| --- | ---: | ---: | ---: | ---: |
| WSL | 2,055 ms | ~0.981 ms | 31.114 s | 2.909 s |
| SSH | 976 ms | ~1 ms | 28.319 s | 4.963 s |

The fastest observed batch cut total tool time by 91.7%. Each layout was measured once. Individual calls included first connections, and subsequent batches inherited different pool states. The displayed times lose sub-millisecond precision at 1 ms and above. These results support batching but do not establish which layout is consistently fastest or isolate Codex scheduling overhead.

## Findings and next steps

1. **Completed — Pool decision counters.** Added aggregate zero-PII counters (`reused`, `spawned`, `waited`, `overflow`) in [remote_pool.rs](src/remote_pool.rs). Exposing them via `doctor`/diagnostics can be added later if needed.
2. **Completed — WSL dependencies.** Only WSL jobs that actually reference `$FILE_<id>` bypass the pool for `WSLENV=.../p`. Ordering-only `after` jobs and `$OUT_<id>` jobs now reuse warm WSL channels (`8–9 ms` vs `147–163 ms`).
3. **Completed — Bounded waiting & per-target cap.** Raised `MAX_WORKERS` to `32` and added `MAX_PER_TARGET = 4` with a `2 s` bounded `Condvar` wait before one-shot fallback.
4. **Repeat the SSH+WSL benchmark.** Rotate layouts over multiple rounds on real multi-host inventory workloads, separate cold and warm pools, and report median and p95 for both timers. Update `BENCHMARKS.md` after confirming the results.
5. **Next feature — SFTP file transfer.** Plan and implement SFTP upload/download integration on top of Windows OpenSSH key authentication.
6. **Optional hardening — Remote orphan-pipe guard.** Handle scripts that spawn background daemons without closing stdout/stderr inside [remote_pool.rs](src/remote_pool.rs)'s `WORKER` so channels do not wait until timeout.
