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

### Windows (owner's primary machine)

1. Install Blood 0.0.26+ from the release zip with `tools/install/install.ps1`
   (or build from source per `docs/windows-bootstrap.md`; steps summarized in
   `01-research-blood.md` §1.7). Ensure `clang`, `lld-link`, and `blood` are
   on `PATH` or set `$env:BLOOD_CC`.
2. In the repo:
   ```powershell
   cd proof
   blood check
   blood test --engine vm
   blood run tempo.main -- examples\hello.tempo     # native; needs Clang
   ```
3. M1+ will add `tempo.exe` built with `blood build tempo.main -o tempo.exe`
   (or `--target x86_64-pc-windows-msvc` from Linux/macOS with the MSVC SDK
   available, as Bloodblocks did with `xwin`).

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

In this sandbox Clang is absent, so only `blood check` and
`blood test --engine vm` run (see `01-research-blood.md` §1.2).

### macOS

```sh
# Blood release for macos-arm64 (macOS 15+, Apple Silicon, Xcode CLT)
cd proof && blood check && blood test --engine vm
blood run tempo.main -- examples/hello.tempo
```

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
- Path handling tests use the platform's real filesystem plus MemFs; Windows
  tests run in CI (Blood's Windows CI is experimental, so Tempo CI runs
  Windows tests as allowed-to-fail until Blood's Windows job is stable, and
  never blocks a release while hiding a known failure: failures are reported
  in the release notes).
- CI matrix (M1+): Linux x86-64 (VM tests always; native tests with Clang),
  macOS arm64 (native), Windows x86-64 (VM tests always; native when Clang is
  present in the runner). `proof/` VM tests are a required check on Linux.
- Build instructions for all three OSes live in this file and are re-verified
  every milestone ("fresh clone → commands → passing check").
