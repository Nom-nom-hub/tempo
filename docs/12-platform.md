# 12. Platform abstractions and cross-platform plan

Targets: **Windows x86-64, Linux x86-64, macOS arm64**. Linux arm64 follows
from Blood's support. WebAssembly is a future sandbox tier, not a worker
platform.

## 12.1 Platform abstraction layer (PAL)

All OS contact in the Tempo runtime goes through one PAL interface (a Blood
service, in the style of Blood's `std.sys.*` layers). Components above the PAL
never call OS APIs directly.

| PAL concern | Operations | Backed by (Blood 0.0.26) |
| --- | --- | --- |
| Paths | normalize, join, relative, symlink resolve, case rules, long paths | `std.path`, `std.sys.Fs` real-path helpers, `std.os.physical_path` |
| Files | rooted open/read/write/append/atomic replace/list/stat/remove, locks, mmap | `std.sys.Fs` (`read_text`, `write_atomic`, `AtomicFile`, `with_lock`, `list_lossless`, ...) |
| Processes | spawn (argv, cwd, env allowlist, no shell), stream stdio, wait, kill tree, exit status | `std.sys.Process`, `std.sys.Command`, `spawn_io`, `IoChild`, Windows Job Objects in `std.sys.win_process` |
| Network | TCP connect/listen, UDP (raw only with atom), DNS, poll, non-blocking connect | `std.sys.Net`, `std.sys.Dns`, `std.sys.Poll`/`Uring` |
| Time | wall clock, monotonic clock, sleep, virtual clock for tests | `std.sys.Clock`, `std.tasks.sleep`, `std.tasks.Tasks.Deterministic`/`SimClock` |
| Random | OS random, seeded random for tests | `std.sys.Random`, `std.rand`, `std.sys.Random.Fixed` |
| Threads | work-stealing pool, mutex/atomics, channels | `std.tasks.PoolTasks`, `std.sync.{Atomic, Mutex, Channel, WaitFlag}`, `std.sys.Thread` |
| Sandbox host | worker launch with scrubbed env and limits; terminate worker tree; OS confinement when available | `std.sys.spawn_io` + platform helpers below |
| Data dirs | user config, cache, data, secrets directory with owner-only permissions | `std.sys.Env` (home/data env), `std.sys.Fs` |
| Terminal/stdio | stdout/stderr, is-tty, raw mode helpers (not needed by core) | `std.sys.Stdio`, `std.sys.Tty` |
| Platform info | OS, arch, version, CPU count, locale | `std.os.target()`, `std.os.cpu_count`/`std.cpu` |

The PAL is a Blood service with a `Live` layer per platform and stub layers
for tests (`MemFs`, fixed clock, fixed random, line-buffered stdio), which is
exactly Blood's `provide { ... }` pattern.

## 12.2 Platform differences the PAL hides

### Windows (x86-64)

- Experimental in Blood 0.x. Requires Clang 16+ and `lld-link.exe` on `PATH`
  (or `BLOOD_CC`), MSVC Build Tools with the C++ workload, and a Windows
  10/11 SDK (see `docs/windows-bootstrap.md` in Blood).
- Paths: drive letters and UNC prefixes, `\` separators, case-insensitive
  comparison, reserved device names (`CON`, `NUL`, `COM1`...), trailing dots
  and spaces, alternate data streams (`name:stream`), long paths (`\\?\`).
  The PAL's path layer rejects or rewrites these consistently; capability
  roots are compared case-insensitively after normalization.
- Worker isolation: `std.sys.spawn_io` children are placed in a Job Object
  (unless `detached`), so timeout/cancel kills the whole child tree. Batch
  files are not executed directly; Tempo never needs a shell.
- Console: child processes with no inherited console get `CREATE_NO_WINDOW`
  (Blood's behavior); stdio is piped for workers, so no console windows flash.
- Signals: no POSIX signals; cancellation is cooperative + Job Object
  termination. `Ctrl-C` handling maps to cancelling the root scope.
- Task cancellation: `task.cancel` does not kill the spawned task's process
  group on Windows yet. Task start and cancel run `/bin/sh` with `ps` and
  `kill`, so they need a POSIX shell. The native test for task cancellation is
  skipped on Windows; see §12.4.1.
- Line endings: sources may be CRLF; the lexer normalizes. Output uses `\n`.
- Case-insensitive module paths: `tempo check` warns when two files differ
  only by case.

### Linux (x86-64, arm64)

- Blood release needs glibc 2.27+, Clang 16+ to link native binaries; default
  CPU target is `x86-64-v3` (AVX2). Build with `BLOOD_CPU=generic` for older
  CPUs.
- Worker isolation: new process group per worker (`own_group` in
  `SpawnOptions`), kill the group with `SIGKILL` after the grace period. Where
  available, the sandbox host adds resource limits (`setrlimit`: CPU, address
  space, nofile, nproc) and, when enabled by the build, namespace/seccomp
  confinement. If a required confinement feature is missing for an untrusted
  run, the run fails `Unavailable` instead of running unsandboxed.
- Paths: POSIX bytes, case-sensitive, symlinks resolved with real-path checks;
  `/proc` and `/sys` are denied by default for untrusted code.
- Data dirs follow `XDG_DATA_HOME`/`XDG_CACHE_HOME` with `~/.local/share/tempo`
  and `~/.cache/tempo` defaults, owner-only permissions (`0700`).

### macOS (arm64)

- Blood release needs macOS 15+ on Apple Silicon and Xcode Command Line
  Tools; Intel macOS is cross-compile only in Blood.
- Worker isolation: process group kill; resource limits via `setrlimit`;
  optional `sandbox-exec`-style profile is not a security promise (deprecated
  by Apple) and is not relied on. Untrusted runs use worker processes with
  scrubbed environments; "hardened" confinement on macOS is scheduled for M7
  review with the same fail-closed rule.
- Case-insensitive default filesystem (APFS): same handling as Windows for
  capability root comparison; Unicode normalization (NFD in HFS+, preserved
  in APFS) handled by comparing normalized paths.
- Data dirs: `~/Library/Application Support/tempo` and `~/Library/Caches/tempo`,
  owner-only permissions.

## 12.3 Concurrency primitives cross-platform

- `std.tasks.PoolTasks` is implemented for Linux, macOS, and Windows (Windows
  skips some lending optimizations per Blood's `std/tasks.blood` docs).
- `std.sys.Poll` uses epoll (Linux), kqueue (macOS), `WSAPoll` (Windows);
  `io_uring` is Linux-only with automatic fallback to `Poll`.
- `std.sys.Thread.spawn` uses pthreads (Linux/macOS) and `CreateThread`
  (Windows); stack size default 8 MiB. gated by `.Scheduler`.
- Channels, mutexes, atomics, wait flags are platform-independent in `std.sync`.
- Worker kill: POSIX process groups vs Windows Job Objects — both exist in
  Blood 0.0.26 (`SpawnOptions.own_group`; `IoChild`/Job Object in
  `std.sys.process` and `std.sys.win_process`).
- Timers/sleep: Blood's task sleep is available on all three; VM tests use the
  virtual clock on any host.

## 12.4 Building and running on each platform

### Windows (x86-64)

Windows build and tests were run on the GitHub-hosted `windows-latest`
runner (Windows Server 2025, Blood 0.0.26, Clang 20.1.8), not on a physical
Windows machine. Requirements for the owner to build or test locally: Blood
0.0.26, Clang 16+ (LLVM), and the Windows SDK. Set `$env:BLOOD_CC = "clang"`
if Clang is not on `PATH`.

1. Install Blood 0.0.26 from the release zip with `tools/install/install.ps1`
   (or build from source per `docs/windows-bootstrap.md`; steps summarized in
   `01-research-blood.md` §1.7). Ensure `clang`, `lld-link`, and `blood` are
   on `PATH` or set `$env:BLOOD_CC = "clang"`.
2. In the repo:
   ```powershell
   cd src
   blood check
   blood test --engine vm
   blood build -o tempo.exe
   tempo.exe version
   ```
   The prebuilt 0.1.0 archive (`tempo-0.1.0-windows-x86_64.zip`) contains
   `tempo.exe`; install it with the PowerShell command in `README.md`.
3. The native test suite runs `blood test --engine native`; it reports
   201 picked, 144 executed, 144 passed, 0 failed, 1 skipped, and 57 refused
   on Windows. The one skipped test is explained in §12.4.1. CI requires
   zero failed native tests on every leg.

### Linux

```sh
# Blood (release):
curl -fsSL https://github.com/anomalyco/blood/releases/download/v0.0.26/blood-0.0.26-linux-x86_64.tar.gz -o blood.tar.gz
# verify SHA-256 against SHA256SUMS.txt, extract, put `blood` and `std-store` together
export PATH="$HOME/.local/blood:$PATH"
sudo apt install clang lld            # for native builds
cd proof && blood check && blood test --engine vm
blood run tempo.main -- examples/hello.tempo
```

On the Linux host used for M7 (Blood 0.0.26, Clang 22.1.8) `blood check`, the
VM suite, the native build, and the full native suite pass. The GitHub
`ubuntu-latest` leg (Ubuntu 26.04, Clang 21.1.8) also passes.

### macOS

```sh
# Blood release for macos-arm64 (macOS 15+, Apple Silicon, Xcode CLT)
cd src
blood check
blood test --engine vm
blood build -o tempo
./tempo version
blood test --engine native
```

The GitHub `macos-15` arm64 leg passes `blood check`, the VM suite, the native
build, and the full native suite. The macOS runner is the only macOS
environment tested; no physical macOS machine was used.

### CI matrix results (Windows native test port)

`.github/workflows/ci.yml` runs on `ubuntu-latest`, `macos-15`, and
`windows-latest`: `blood check`, `blood test --engine vm`,
`blood build -o tempo-bin`, and `blood test --engine native`. Blood 0.0.26 is
downloaded from the release and checked against `SHA256SUMS.txt`; Linux adds
Clang/lld with apt, macOS uses the runner Clang, and Windows uses LLVM's
Clang with `BLOOD_CC=clang`. On Windows, a setup step creates junctions from
`C:\tmp`, `D:\tmp`, `C:\bin`, `D:\bin`, `C:\usr`, and `D:\usr` to Git
for Windows paths and copies the built binary into the MSYS temp directory,
so the ported fixtures can use `/tmp`, `/bin/sh`, and the built binary.

The native gate requires zero failed tests and `passed == executed` on every
leg. Linux and macOS require `skipped=0`; Windows requires `skipped=1` for the
documented task-cancellation limit. The Windows job has no known-failure
override: any failure fails the job.

Run [`52776949596`](https://github.com/Nom-nom-hub/tempo/actions/runs/52776949596)
on commit `354fcf0a78f92641d2ee8f661eb30c8faebe6fea`:

| Leg | `blood check` | VM suite | Native build | Native suite | Job |
| --- | --- | --- | --- | --- | --- |
| `ubuntu-latest` (Ubuntu 26.04, Clang 21.1.8) | pass | 202 picked, 170 executed, 170 passed, 0 failed, 0 skipped, 32 refused | pass (`tempo 0.1.0`) | 202 picked, 145 executed, 145 passed, 0 failed, 0 skipped, 57 refused | success |
| `macos-15` (arm64) | pass | 202 picked, 170 executed, 170 passed, 0 failed, 0 skipped, 32 refused | pass (`tempo 0.1.0`) | 202 picked, 145 executed, 145 passed, 0 failed, 0 skipped, 57 refused | success |
| `windows-latest` (Windows Server 2025, Clang 20.1.8) | pass | 201 picked, 170 executed, 170 passed, 0 failed, 1 skipped, 31 refused | pass (`tempo 0.1.0`) | 201 picked, 144 executed, 144 passed, 0 failed, 1 skipped, 57 refused | success |

#### 12.4.1 The 31 Windows native tests

All 31 were test-fixture failures, not Windows build failures. No product
code changed for them. 30 fixtures were rewritten to use native Windows
paths and process APIs, Git for Windows shell tools, and Windows-safe kill
helpers; they pass in the Windows native suite. One test covers a feature
Tempo does not support on Windows yet and is skipped there.

| `m3 bench: scheduler overhead, cancellation latency, real worker kill` | fixture rewritten; passes |
| `m3 real effects: fs through the capability engine, process deadline kill, denied program` | fixture rewritten; passes |
| `m3 real tasks: cancel kills the spawned task's whole process group` | skipped on Windows: task cancellation uses POSIX `ps`/`kill` and does not kill a process group on Windows yet |
| `m3 real tool workers: shipped tool call reaches a real worker and state gate denies` | fixture rewritten; passes |
| `m3 real tool workers: worker crash is detected and replaced on the shipped path` | fixture rewritten; passes |
| `m3 real workers: crash is detected and the worker is replaced` | fixture rewritten; passes |
| `m3 real workers: pipe rpc and state-gated call` | fixture rewritten; passes |
| `m3 real workers: timeout kills the whole process tree and allows replacement` | fixture rewritten; passes |
| `m4 real bench: tool call latency, registry lookup, schema validation, worker reuse` | fixture rewritten; passes |
| `m4 real: MCP server lists and calls an enabled tool over stdio` | fixture rewritten; passes |
| `m4 real: cross-project tool package enable, explicit grants, and denial` | fixture rewritten; passes |
| `m4 real: persistent worker reuse, crash replacement, and pipeline failures` | fixture rewritten; passes |
| `m4 real: table memory field queries and configured backend path and namespace` | fixture rewritten; passes |
| `m5 real bench: agent task start/await, mailbox throughput, memory per backend` | fixture rewritten; passes |
| `m5 real: MCP answers each request on a live stream before stdin closes` | fixture rewritten; passes |
| `m5 real: forced kill mid-run and resume skips committed steps` | fixture rewritten; passes |
| `m5 real: schema migrations run forward, are recorded, and old code gets Conflict` | fixture rewritten; passes |
| `m5 real: workflow, parallel agents, mailbox, memory, budget, stale write, policy and inspect` | fixture rewritten; passes |
| `m6 real bench: gate evaluation overhead and model wrapper overhead` | fixture rewritten; passes |
| `m6 real: candidate runs isolated and cannot read production memory` | fixture rewritten; passes |
| `m6 real: dry-run prints what would run and changes nothing` | fixture rewritten; passes |
| `m6 real: failed gate keeps trusted active, passing candidate promoted, canary rolls back with audit` | fixture rewritten; passes |
| `m6 real: fake local model validates schema, invalid output fails, remote needs grant and secret` | fixture rewritten; passes |
| `m6 real: verified report names checks and retry policy helpers work from a program` | fixture rewritten; passes |
| `m7 real: MCP stream rejects a request line above 1 MiB` | fixture rewritten; passes |
| `m7 real: MCP tools/call needs host grants, not the tool's own uses` | fixture rewritten; passes |
| `m7 real: fs symlink escape is denied` | fixture rewritten; passes |
| `m7 real: fs.delete needs the fs.delete grant, not fs.write` | fixture rewritten; passes |
| `m7 real: github dependency tag cannot inject a shell command` | fixture rewritten; passes |
| `m7 real: process.run child sees only allowlisted PATH, not host secrets` | fixture rewritten; passes |
| `m7 real: tempo doctor prints one line per check and exits non-zero on failure` | fixture rewritten; passes |

The Windows limit in plain language: cancelling a running task does not kill
the spawned task's process group yet. Task start and cancel call `/bin/sh`
with POSIX `ps` and `kill`, so they need a POSIX shell. The cancellation test
is skipped on Windows for this reason.

## 12.5 Blood interop and where Tempo adds its own layer

| Need | Blood 0.0.26 provides | Tempo does |
| --- | --- | --- |
| Compile Tempo runtime/CLI | `blood build` → native exe per OS | Build `tempo` from Blood sources; CI builds on all three OSes |
| Compile native tools | `blood build --emit cdylib`/exe, `@export`, C ABI | Wrap native tools behind the tool-worker RPC; never load them in-process |
| Build tools from scripts | `blood build --json` CLI | Call `blood build` as a subprocess with a scrubbed environment; documented interop request for an in-process API if it becomes a bottleneck |
| Processes/workers | `std.sys.Process`, `spawn_io`, Job Objects/process groups, PTY | Tool worker pool, scrubbed env, kill tree, limits |
| Files | `std.sys.Fs` with atomic writes, locks, tests layers | Capability-rooted FS layer on top, per-OS path rules |
| Sockets | `std.sys.Net`, Poll/Uring, DNS | Capability-checked HTTP/socket layer with host/port/redirect checks |
| Scheduler | `std.tasks` structured concurrency, PoolTasks, Deterministic fibers | Dataflow DAG scheduler, tool-worker pool, budgets, cancellation tree |
| Memory backends | `std.sys.Fs`, `pkg/kv`, `pkg/bsqlite` | Typed memory engine, TTL, policy checks, migrations |
| MCP | `pkg/mcp`, `pkg/jsonrpc` | `tempo serve --mcp` mapping enabled tools to MCP tools |
| TLS | `pkg/tls` (unaudited) | Pluggable transport; trusted default is an audited terminator; no claim that `pkg/tls` is production-safe |
| Sandbox confinement | Not provided by `std` | Platform sandbox host (M3 Windows/Linux, M7 hardening); fail closed if unavailable |

## 12.6 Cross-platform rules for contributors

- No `cfg(os)` branches above the PAL. Platform differences live in PAL
  modules only.
- Every PAL operation has unit tests on all three platforms, including failure
  cases (missing file, denied path, symlink escape, kill tree, partial write).
- Path handling tests use the platform's real filesystem plus MemFs. On
  every platform, `blood check`, the VM suite, the native build, and the
  native test suite must pass in CI with zero failed tests. The only allowed
  skip is the documented Windows task-cancellation limit in §12.4.1; any
  other failure or skip fails the job.
- CI matrix: Linux x86-64 (`ubuntu-latest`), macOS arm64 (`macos-15`), and
  Windows x86-64 (`windows-latest`), each running `blood check`, the VM test
  suite, the native build, and the native test suite. `proof/` VM tests
  remain a separate Linux check.
- Build instructions for all three OSes live in this file and are re-verified
  every milestone ("fresh clone → commands → passing check").
