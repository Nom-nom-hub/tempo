# 1. Blood research: what exists, what it can do, what it cannot

Status: stage 1 findings. Everything marked **verified** was run or read in this
workspace on 2026-12-29. Nothing here is guessed about Blood.

## 1.1 What was checked

- Cloned `https://github.com/anomalyco/blood` (shallow, default branch `dev`,
  commit `33e92d6`, 2026-12-29) and `https://github.com/Nom-nom-hub/bloodblocks`
  (shallow, commit `e15337e`, 2026-12-29).
- Read the repository's own docs: `README.md`, `AGENTS.md`, `docs/targets.md`,
  `docs/windows-bootstrap.md`, `docs/compiler-workflow.md`, `docs/invariants.md`,
  `docs/blood-defaults.md`, `docs/guide/{language,ownership,effects,concurrency,testing,perf,packages,ffi,traps}.md`,
  `skills/blood/SKILL.md`, `skills/blood/references/packages.md`,
  `.github/SECURITY.md`, `compiler/README.md`, `std/README.md`.
- Read source for the parts Tempo depends on: `std/tasks.blood`,
  `std/sys.blood`, `std/sys/{process,net,fs,thread,host}.blood`, `std/sys/poll`,
  `std/sync/*`, `compiler/package.blood`, `pkg/core/package.blood`,
  `pkg/schedule/package.blood`, `pkg/lua/README.md`, `pkg/mcp/README.md`,
  `pkg/http/README.md`, `compiler/drive/with_timeout_e2e_tests.blood`.
- Installed the official release `v0.0.26` (Linux x86-64 tarball, SHA-256
  checked by Blood's own installer) and ran the compiler. See 1.2.

Repository size (from the clone): 7,998 tracked files, 6,761 `.blood` files,
4,728,440 lines of Blood, 92 first-party package directories under `pkg/`.

Blood self-describes as **early pre-alpha**, with **no backward compatibility
before 1.0**. Its README and SECURITY.md warn that the ownership checker has
known gaps and that `std.crypto`, BLAKE3, and all TLS packages are unaudited.
Windows support is **experimental** throughout 0.x.

## 1.2 Toolchain in this environment (verified)

| Item | Result |
| --- | --- |
| Preinstalled `blood` | No |
| Installed from release | Yes: `blood-0.0.26-linux-x86_64.tar.gz`, installed by `tools/install/install.sh` into `/tmp/blood-home` (261 MB with std-store) |
| `blood --version` | `blood 0.0.26 (#9278c48e, store vintage #33f2e756)` |
| `blood check` | Works on a scratch package |
| `blood test --engine vm` | Works. A scratch test of `all`, `race`, `fork` + `Task.join_ok` inside `scope`, and `with_timeout` (caught `std.tasks.Timeout`) ran 4 of 4 tests green on the VM engine |
| `blood test` / `blood run` (native) | **Refused**: `could not start clang; ... Blood requires Clang 16+`. This sandbox has `gcc` only, no `clang`/`lld`, no root, and no apt package lists |
| Zig as a Clang substitute | Tried `zig cc` (Zig 0.17.1) behind a wrapper: compile flags could be translated, but linking failed (`unsupported linker arg: --push-state`). Not usable; native builds were not produced here |
| `gh` CLI | Not installed; GitHub work used the connected account instead |
| Host | Linux x86-64, glibc 2.39, AVX2 present (Blood's default x86-64 target is `x86-64-v3`) |

So: **Blood is usable in this environment through its release binary and its
VM test engine**, and `blood check` works. **Native binaries could not be built
here** because Clang 16+ is missing and cannot be installed without root. The
proof in `proof/` therefore runs with `blood test --engine vm`.

Release v0.0.26 was built from commit `5e39bf1`. The cloned `dev` branch is
newer. `docs/targets.md` says `blood run`/`blood build` invoke Clang 16+ for
linking; WebAssembly also needs `wasm-ld`.

## 1.3 Platforms Blood supports

| Target | Status (from `docs/targets.md`, README) | Needs |
| --- | --- | --- |
| `linux-x64` (`x86_64-unknown-linux-gnu`) | Tested in CI, release binary | glibc 2.27+, Clang 16+, Haswell/Zen or newer (AVX2); `BLOOD_CPU=generic` for older CPUs |
| `linux-arm64` | Release CI, QEMU-smoked | glibc 2.27+, Clang 16+, Graviton2 / Raspberry Pi 5 class |
| `macos-arm64` | Tested in CI, release binary | macOS 15+, Apple Silicon, Xcode CLT |
| `macos-x64` | Cross-compile only | macOS 15+ floor |
| `windows-x64` | **Experimental**, tested in CI | Windows 10/11 x64, Clang 16+, `lld-link`, MSVC Build Tools + Windows SDK, PowerShell 7 |
| `windows-arm64` | **Experimental**, cross-compile only | ABI checks only; not run in CI |
| `wasm32-unknown-unknown`, `wasm32-wasip1` | Tested / cross-compile | `wasm-ld`; single thread; WASI has `Stdio` only |
| Linux musl, Apple mobile, Android | Cross-compile only | Clang + SDKs |

Windows details (from `docs/windows-bootstrap.md`): on 22 December 2026 CI
built the compiler on Windows until two stages matched byte for byte and ran a
new program; desktop apps and full test suites had passed on an earlier
compiler but had not been rerun at that time. A release zip
`blood-0.0.26-windows-x86_64.zip` exists.

## 1.4 What Blood can do, area by area

### Compiler and language

- Self-hosting compiler written in Blood (native host bindings where needed).
  Pipeline: `syntax/`, `ingest/`, `resolve/`, `check/`, `derive/`, `eval/`,
  `comptime/`, `cfg/`, `own/`, `prove/`, `bir/`, `ir/`, `codegen/`, `emit/`,
  `llvm/`, `asm/`, `link/`, `store_v2/`, `drive/`, `diag/`, `lint/`, `lsp/`.
- Proof it scales: 4.7 million lines of Blood in the repo, including the
  compiler itself. Writing Tempo's compiler in Blood is therefore realistic.
- Builds executables, shared libraries (`cdylib`), static libraries
  (`staticlib`), LLVM IR (`--emit ir`), WebAssembly; `@export`/`@c_fn` and
  C ABI support exist for library interop.
- Language features Tempo's compiler can use: algebraic enums with payloads,
  `Option`/`Result`, pattern matching, traits/generics (no `dyn`, no associated
  types, no generic trait methods), closures, `@derive`, ownership with
  `mut`/`move` at call sites and linear types, `needs`/`fails` effects,
  `try`/`catch`, `?`/`??`, `defer`/`errdefer`, compile-time code, property
  tests and `pkg/verify` model checking.
- A Blood package `compiler/package.blood` (`name: "blood"`, `trust: .Compiler`,
  `caps: [.Net]`) depends on `verify`, `diff`, `binfmt`, `blood_core`. **There
  is no documented API for embedding the Blood compiler as a library.** Its
  public interface is the `blood` CLI (`check`, `test`, `build`, `run`,
  `--json`, `--emit ir`) and the C ABI of built libraries. Interop need: if
  Tempo wants in-process compilation, Blood must expose a documented entry
  point, or Tempo drives `blood build` as a subprocess.

### Concurrency and scheduling (`std.tasks`, `std.sync`, `std.sys.Thread`)

- Structured concurrency is built into the language: `scope { }`,
  `scope(max_concurrency = N)`, `fork { }`, `all { }`, `race`, `race_ok`,
  `with_timeout(d) { }`. A scope waits for its tasks before it returns. `Task`
  handles are linear (`Task.join`, `join_ok`, `cancel`). `all` cancels siblings
  on failure; `race` cancels and joins the losers; `with_timeout` cancels,
  joins, and fails `Timeout`.
- Schedulers are swappable service layers: `std.tasks.Tasks.Deterministic`
  (cooperative fibers; virtual time in VM tests), `std.tasks.PoolTasks`
  (work-stealing pool over OS threads, 8 MiB stacks, width from CPU count or
  `BLOOD_THREADS` in `1..=4096`, carrier limit documented as ~254 slots on
  1–16 CPUs up to 4096), and `std.rt.OffPoolTasks`.
- Dynamic parallelism: `par_map`, `par_for`, `par_map_dynamic`,
  `par_for_chunks_mut`, `for_n_bounded` / `for_n_unordered` (max 64 workers
  per the concurrency guide), `all_n`, `race_n_ok`, `run_workers`.
- Sync primitives: `Atomic<T>`, `Mutex<T>`, `Shared<T>` (atomic RC), `Channel<T>`
  (MPMC), `Sink`, `WaitFlag`, `Semaphore`, `Latch`, `Barrier`, `WaitAny`,
  `SingleFlight`. Dedicated OS threads: `std.sys.Thread.spawn/join`
  (capability `.Scheduler`, `shareable` services only, default 8 MiB stack).
- Limits that matter for Tempo:
  - Cancellation is **cooperative** at cancel-aware points (`sleep`, channel
    ops, cancel waits, native net waits). Blocking C/OS calls hold a pool
    carrier and cannot be interrupted from inside the thread.
  - There is no preemptive kill of a task or thread, no per-task CPU/memory/
    wall budget, no per-task capability context, and no durable checkpointing.
  - WebAssembly is single-threaded (`Tasks.width() == 1`, `PoolTasks` inline).
  - VM tests (`--engine vm`) refuse real services and `PoolTasks` forks.
  - `scope(max_concurrency = N)` takes an integer literal.
- What this means for Tempo: Blood gives Tempo a proven structured-concurrency
  substrate and a deterministic VM for testing. Tempo's scheduler must add
  dynamic dependency graphs, bounded pools per workflow/tool, hard timeouts via
  isolated worker processes, per-task capability scopes, budgets, and traces.

### Sockets and networking

- `std.sys.Net` service: `socket`, `listen`, `accept`, `accept_nonblocking`,
  `connect`, `connect_start`/`connect_finish`, `set_nonblocking`, `send`,
  `recv`, `recv_upto`, `sendfile`, vectored send, UDP bind/dial, `shutdown_write`,
  `local_port`, `local_addrs`, `readable`, `close`. Capability `.Net`.
- `std.sys.Poll` (epoll on Linux, kqueue on macOS, `WSAPoll` on Windows) and
  Linux `io_uring` (returns `.None` when blocked; fall back to `Poll`);
  `std.sys.Dns`; `std.sys.Uring`.
- First-party packages: `http` (HTTP/1.1 and HTTP/2 clients and servers,
  routing, OpenAPI, SSE, WebSocket), `tls` / `tls.io` (TLS 1.3, self-written,
  **unaudited**, no TLS 1.2, no revocation checks), `quic` (ngtcp2 + OpenSSL,
  early), `grpc`, `jsonrpc`, `mcp` (Model Context Protocol server/client,
  including the 2026-07-28 protocol version, with stdio and HTTP transports),
  `redis`, `pg`.
- Limits: `std.sys.Net.Live` opens any socket the OS allows; Blood caps are
  package-level only. There are no per-host allowlists or network quotas.
  TLS is not production-safe yet. WASI has no sockets.
- Tempo plan: use `std.sys.Net`/`pkg/http` for the runtime's own networking;
  add a Tempo capability-checked HTTP/socket layer that enforces host, port,
  scheme, byte, and time quotas; keep TLS pluggable and do not depend on
  `pkg/tls` for the trusted path until audited.

### Filesystem

- `std.sys.Fs` service with `Live` (`SystemFs`) and test layers (`MemFs`,
  `Empty`): `read`, `read_text`, `write`, `write_text`, `write_atomic`,
  `write_durable`, `list`, `list_lossless`, `open`, `create_dir`,
  `make_dir_all`, `remove_all`, `stat`/`lstat`, `copy_file`, `mmap_ro_*`,
  locks (`with_lock`, `Fs.Lock`), bounded reads, and symlink-aware helpers.
  Capability `.Fs`. Windows PAL in `std/sys/pal/win/fs.blood`.
- `std.r#test.TempDir`, `MemFs` and `Fs.Empty` make filesystem tests easy.
- Limits: `SystemFs` is unrestricted for the process user. There is no path
  sandbox, root jail, or write allowlist inside `std.sys.Fs`.
- Tempo plan: a capability-scoped filesystem handle (rooted paths, normalized
  and symlink-checked, read/write/create/delete split, quotas) implemented on
  top of `std.sys.Fs`; OS-level separation for untrusted execution.

### Process spawning

- `std.sys.Process` service, capability `.Process`.
  - `std.sys.Command { program, args, cwd, env, stdout, stderr, timeout_ns }`,
    built with `std.sys.command`, `arg`, `in_dir`.
  - Run and capture: `Process.run` → `Output { status, stdout, stderr, timed_out, elapsed_ms }`,
    fails `Nonzero`; `run_bytes` (exact bytes, bounded);
    `run_batch` / `run_capture_batch` / `run_argvs` (parallel batches, width up
    to 16); each captured stream is capped at 128 MiB by default.
  - Stream and control: `spawn_io(cmd, SpawnOptions)` → `IoChild` (stdin,
    stdout, stderr streaming; abort/kill; own process group; timeout kill),
    `spawn_stdin`, `spawn_stdout_raw`, `run_raw_inherit`, `exec_replace`, `which`.
  - Windows: pure-Blood `std.sys.win_process` and `pal/win`; launches `.exe`
    and `.com` directly, never `.bat`/`.cmd` (use `shell_command` explicitly);
    non-detached children use Job Objects so timeouts kill child trees.
  - `pkg/pty`: pseudo-terminals on Linux/macOS (`pty.c`) and pure-Blood ConPTY
    on Windows (Job Object termination).
- Limits: spawned children run with the parent's OS rights. There is no
  sandbox (no seccomp, namespaces, filesystem jail, or user drop) in `std`.
- Tempo plan: every tool subprocess and every untrusted-code run goes through a
  Tempo "sandbox host" that sets cwd, environment allowlist, resource limits,
  capability-derived restrictions, and kill-on-timeout using these primitives;
  platform-specific OS confinement is a PAL concern.

### WebAssembly

- `wasm32-unknown-unknown` and `wasm32-wasip1` targets (need `wasm-ld`),
  `exe`/`cdylib`; SIMD128; JS host bindings via `@export`/imports; `ui.web`
  (Canvas 2D) works — Bloodblocks ships a browser build this way.
- Limits: 1 thread, no task pools, WASI exposes only `Stdio`, no sockets or
  filesystem through WASI in the Blood build. `cdylib` plus JS host works.
- Tempo plan: a future sandbox tier for untrusted agent code (capabilities
  passed as host imports). Not in the stage 1–3 critical path.

### Packaging and modules

- `package.blood` per package; `workspace.blood` groups members (`pkg/**`,
  `apps/*`); `package.lock` pins fetched packages by content digest; no central
  registry — `blood pkg add github:owner/repo@tag`, `.Blood` (first-party at
  the compiler's release tag), `.Path`, `.Git`; `blood pkg search` offline
  catalog; `blood toolchain` pins compiler versions; packages fetched from Git
  start with **no capabilities and no C calls** until the root manifest grants
  them (`Dep { caps }`, `Grant { via, caps }`, `allow_ffi`, `allow_callbacks`).
- Limits for Tempo's design: `allow_ffi` is trusted native code with full
  process rights, not a sandbox; workspace members without `caps` are
  unrestricted; `.Blood` deps require a Blood release tag. Tempo needs its own
  package and tool registry format; Blood's model (content pins + explicit
  grants) is the reference, not a dependency.

### Standard library and first-party packages (reuse candidates)

- `std`: text, bytes, JSON, URL, MIME, encodings, math, bigint, SIMD, hash
  (use `std.SecureMap` for untrusted keys), sort, iterators, btree, arena,
  sync, tasks, time, path, compress (gzip/deflate/zstd), CLI parsing, logging,
  test helpers.
- `pkg/` highlights: `jsonrpc`, `http`, `grpc`, `mcp` (+ `mcp.stdio`),
  `sql`/`bsqlite`/`pg`, `kv`, `cache`, `pool`, `ratelimit`, `schedule`
  (retry/backoff/jitter/cron), `regex`, `toml`/`yaml`/`csv`/`xml`/`proto`,
  `zip`/`tar`/`lz4`/`xz`, `verify` (property tests, model checking,
  simulation), `otel`/`metrics`/`log`, `git`, `walk`/`watch`, `pty`,
  `lua` (a sandboxed Lua 5.1 interpreter in pure Blood with `caps: []`),
  `ui`/`tui`/`terminal`, `image`/`audio`/`pdf`/`md`.
- `pkg/lua` matters: it proves a sandboxed, zero-capability interpreter written
  in pure Blood is practical (step limits, host function layer, deterministic
  hashing). Tempo's interpreter is a similar shape, with agent-native
  primitives instead of Lua's table model.

### Verification, diagnostics, benchmarking

- `blood check` (types, ownership, effects, service wiring) with `--json`
  reports; `blood test` with VM and native engines, seeds, `--fuzz`, `--replay`,
  `--trace`, `--timeout`, `--list`; `pkg/verify` for property tests, model
  checking and simulation; `std.test` helpers (`TempDir`, `MemFs`,
  `Assert`); `assert` and `requires`/`ensures` (runtime contracts).
- `blood bench` runs `bench_*` functions statistically with `--compare`,
  `--save`; `blood profile` (CPU, alloc, heap-live, asm, `--against` rival
  command, `--compare` baseline); `std.perf` counters; `@budget` (compile-time
  and runtime step/alloc/copy budgets per function), `@overflow(wrap)`.
- Limits: runtime traps abort the process (exit 101); `defer` does not run on
  traps; there is no per-task trap isolation on native targets today (a trap in
  an OS thread aborts the process; C-library builds catch traps at the export
  boundary). `requires`/`ensures` are runtime checks, not proofs.
- Tempo plan: reuse the testing style and bench tooling patterns; Tempo needs
  per-task failure isolation (worker processes), structured execution reports,
  and tool-level test/benchmark gates as runtime features.

### Stage 1 proof notes (verified while building `proof/`)

- `blood check` and `blood test --engine vm` pass on the proof package: 14
tests, 0 failed, 0 refused. They cover the lexer, parser, evaluator,
`parallel`, `all`, `race`, `timeout`, `sequence`, `verify`, tool clauses,
parse errors, and runtime errors.
- Verified Blood 0.0.26 VM limit: a function that calls itself inside its own
`fork`, `race`, `all`, or `for_n_bounded` closure fails to link with
`unsupported link: bad_callback`. The workaround, used in
`proof/tempo.blood`, is a one-line wrapper: the closure calls the wrapper,
and the wrapper calls the recursive function directly. Two or more hops
between closure and recursive function still fail. Blood's own
`bench/scheduler-eval/README.md` records the same limit for `fork`.
- `for_n_bounded`, `race`, and `with_timeout` run on the VM deterministic
engine with virtual time. The proof's parallel example uses 40 ms of virtual
time (5 ms race + 20 ms parallel + 15 ms timeout); without cancellation and
timeout it would use 140 ms. This is virtual time, not a wall-clock benchmark.
- Cancellation is cooperative. Inside a cancelled arm, `sleep` returns at once
and the arm then returns normally; the enclosing `race` or `with_timeout` has
already picked its result. Code before the next cancel point still runs. A
runtime cannot rely on the victim to stop side effects; that is why Tempo
runs tools and untrusted code behind process isolation.
- `std.sys.Stdio.eprintln` does not fail and takes no `?? ()`; `write_out`
fails `IoError` and does. `try expr` (no `catch`) and `??` differ: `??` works
on `Option` and failing calls, not on a `Result` value.
- The native runner `tempo.main` is only type-checked by `blood check` here;
no Clang 16+ means it was not linked or run.

## 1.5 What Blood cannot do (and how Tempo covers it)

| Gap in Blood (verified) | Impact | Tempo plan |
| --- | --- | --- |
| VM linker rejects self-recursive callbacks (`unsupported link: bad_callback`); a one-line wrapper fixes it | A tree-walking interpreter with task combinators must route calls through wrappers | Proof uses wrapper functions; re-test on Blood's native engine on Windows |
| Pre-alpha, no back-compat before 1.0 | Compiler source churn | Pin a Blood version; keep Blood-specific code thin and behind small modules; re-verify on upgrades |
| Windows x64 experimental, arm64 cross-only | Owner's PC is Windows | Follow `docs/windows-bootstrap.md`; test early on Windows; keep PAL isolated; optional WSL2 fallback |
| Ownership checker has known gaps; no `dyn`/associated types/generic trait methods | Careful code; no trait objects | Concrete enums and services; untrusted Tempo code is isolated anyway |
| Cooperative cancellation only; no thread kill; blocking calls hold a carrier | Hard timeouts on tools | Run tools in isolated worker processes; kill the process on timeout; cooperative cancel inside the runtime |
| Caps are compile-time, per-package; no path/host allowlists; `allow_ffi` is unsandboxed | Not enough for untrusted code | Tempo capability contexts checked at runtime at every boundary plus worker-process isolation |
| No documented embeddable compiler API | Building tools from scripts | Drive `blood build` as a subprocess (with `--json` diagnostics) or precompile; request an in-process entry from Blood only if needed |
| Wasm is single-threaded; WASI = Stdio only | No worker pool on Wasm | Future sandbox tier with capability host imports; not used for parallel workloads |
| TLS/crypto unaudited | Production HTTPS unsafe | Keep transport pluggable; terminate TLS in front or use audited native libs; state this in docs |
| Native builds need Clang 16+ | Install friction | `tempo doctor` checks; document Windows and Linux prerequisites; VM engine for `tempo test` on packages |
| Hash maps unseeded | HashDoS on untrusted keys | Use `std.SecureMap` or keyed hashing in registry/memory |
| Rigid `all`/`race`/`scope` are language forms; dynamic fan-out uses `for_n_bounded` etc. | Scheduler design | Tempo's scheduler is a runtime service with dataflow graphs built on tasks/channels/threads |
| No durable workflow state | Resumable workflows | Stage 5 feature: checkpoint log in Tempo memory backend |
| Runtime traps abort the process; tasks share it | Failure isolation | Worker-process boundary per tool/untrusted task; report traps as structured failures |

## 1.6 Bloodblocks as a working example

- One Blood package, three source files: `src/game.blood` (423 lines, pure
  rules, no UI), `src/game_tests.blood` (338 lines, 14 tests), `src/app.blood`
  (604 lines, UI + WebAssembly exports). Same code builds a Windows GUI
  executable (`pkg/ui`: Direct3D 12 + DirectWrite) and a browser WebAssembly
  `cdylib` (`ui.web`: Canvas 2D).
- `package.blood` uses `Dep { name: "ui", source: .Blood, allow_ffi: true,
  allow_callbacks: ["blood_ui_live_relayout_cb"] }` and `ui.web`, plus an `ffi`
  block for its own surface functions. This shows how Blood grants work in
  practice: pulls and callbacks are explicit.
- Its README states the tests ran with `blood test --engine vm` (14 pass)
  because the native test engine could not link in its build container — the
  same fallback used by this stage's proof.
- The Windows executable in the repo was cross-compiled on Linux with
  Clang/LLVM 18 + `lld-link` + `xwin` (MSVC headers/libs); the latest build has
  not been run on Windows. Lessons: (1) one package, two backends works;
  (2) cross-compiling to Windows from Linux needs real SDK setup, so the
  owner's Windows PC with Clang + MSVC Build Tools is the simpler path;
  (3) keep pure logic in its own file so tests run without the UI stack.
- License: MIT. Last commit at research time: `e15337e` (2026-12-29, Teck).

## 1.7 Exact path to build on the owner's Windows PC

### A. Install Blood 0.0.26 (or newer) on Windows

1. Install prerequisites: 64-bit Windows 10/11, LLVM/Clang 16+ with
   `lld-link.exe` on `PATH`, Visual Studio Build Tools ("Desktop development
   with C++") with a Windows 10/11 SDK, PowerShell 7 (`pwsh`). Put `clang` and
   `blood` on `PATH` or set `$env:BLOOD_CC` to `clang.exe`.
2. Fast path: download the release `blood-0.0.26-windows-x86_64.zip` and
   `SHA256SUMS.txt` from `anomalyco/blood` releases, inspect, then run
   `pwsh -File tools/install/install.ps1` (from the repo or the release).
   This installs into `%LOCALAPPDATA%\Programs\Blood` and adds `bin` to the
   user `PATH`. Open a new terminal and run `blood --version`.
3. Build-from-source path (if no zip matches or the zip fails): per
   `docs/windows-bootstrap.md`:
   - On Linux/macOS/WSL2 with Blood already working:
     `blood load --stage-only .` then
     `blood build blood.drive.main --emit-ir --target x86_64-pc-windows-msvc -o ir-win`.
   - Copy `ir-win` to Windows, open an "x64 Native Tools" prompt, run
     `powershell -File ir-win\bootstrap.ps1` → `ir-win\blood0.exe`.
   - In a Windows checkout with LF endings:
     `.\ir-win\blood0.exe load --stage-only .`;
     `.\ir-win\blood0.exe build blood.drive.main -o .\blood.exe`;
     `.\blood.exe build --std-store .\std-store`;
     set `BLOOD_STD_STORE` to that folder; build `bdev.main` and run
     `bdev bootstrap --seed .\blood.exe --out-dir .\target\bootstrap`.

### B. Run Tempo's proof on Windows

```powershell
git clone https://github.com/Nom-nom-hub/tempo.git
cd tempo\proof
blood check
blood test --engine vm          # works without Clang
blood run tempo.main -- examples\hello.tempo      # native; needs Clang 16+ on PATH
```

If the native build fails to find Clang, set
`$env:BLOOD_CC = "C:\Program Files\LLVM\bin\clang.exe"` (or your path).

### C. Recommended Windows development setup for Tempo

- Keep the native Windows toolchain as the primary target (owner's machine).
- Keep WSL2 Ubuntu 24.04 as a secondary target for Linux-native CI parity.
- Use `blood test --engine vm` for fast unit tests with capability stubs; use
  native tests for process, socket, and sandbox integration tests.

## 1.8 Interoperability requests for Blood (only where needed)

Tempo does not assume any Blood API that does not exist today. Two needs are
documented rather than worked around:

1. **In-process compiler entry point** (optional): a documented Blood library
   function to compile a package and return diagnostics, if Tempo wants to
   compile tools without spawning `blood`. Until then, Tempo calls
   `blood build --json`.
2. **Per-task trap isolation on native targets** (optional): today a trap in a
   forked task aborts the process. Tempo plans worker-process isolation for
   untrusted or tool code, so this is not a blocker.

Everything else Tempo needs (structured concurrency, sockets, filesystem,
processes, channels, threads, benchmarking, VM tests) exists in Blood 0.0.26
and is listed above with the exact APIs read from source.
