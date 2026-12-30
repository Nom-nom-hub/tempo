# 11. Runtime architecture

Everything below is implemented in Blood. This document gives the component
map, the execution model, and the interfaces between parts. Platform specifics
are in `12-platform.md`.

## 11.1 Component map

```
   source (.tempo)
        │
        ▼
 ┌─────────────┐   tokens   ┌─────────────┐   AST    ┌──────────────────┐
 │   Lexer     │──────────▶│   Parser     │─────────▶│ Semantic analysis │
 └─────────────┘            └─────────────┘          │ names, scopes,    │
                                                      │ uses/raises,      │
                                                      │ exhaustiveness,   │
                                                      │ parallel DAGs     │
                                                      └────────┬─────────┘
                                                               ▼
                                                      ┌──────────────────┐
                                                      │   Type checker    │
                                                      └────────┬─────────┘
                                                               ▼
                                                      ┌──────────────────┐
                                                      │ Bytecode compiler │
                                                      └────────┬─────────┘
                                                               ▼
 ┌─────────────────────────────────────────────────────────────────────────┐
 │                    Runtime execution engine (VM)                         │
 │  frames, values, errors, capability context, budgets, tracing           │
 ├───────────────┬───────────────┬───────────────┬─────────────────────────┤
 │ Task scheduler│ Tool registry │ Agent engine  │ Memory subsystem         │
 │ (DAG, pools,  │ (versions,    │ (instances,   │ (kv/table/session, TTL,  │
 │  cancel, join)│  workers, RPC)│  mailbox, ctx)│  policies, backends)     │
 ├───────────────┴───────────────┴───────────────┴─────────────────────────┤
 │ Capability engine (contexts, filters, audit) + Diagnostics/Tracing       │
 ├─────────────────────────────────────────────────────────────────────────┤
 │ Standard library (pure Tempo + built-in capability functions)            │
 ├─────────────────────────────────────────────────────────────────────────┤
 │ Platform abstraction layer (PAL) over Blood std / OS facilities          │
 └─────────────────────────────────────────────────────────────────────────┘
        ▲
        │  tool worker process (tier 1, optional native tools built by Blood)
        └────────────────────────────────────────────────────────────────────
 CLI (`tempo`): new, run, check, test, fmt, tool, agent, memory, trace,
                cap, doctor, serve --mcp, pkg
```

| Component | Responsibility | Stage |
| --- | --- | --- |
| Lexer | UTF-8, tokens, spans (line/column/byte), newline rules, string interpolation parts, durations | proof now, full M1 |
| Parser | Recursive descent + precedence climbing, error recovery at statement boundaries, produces AST with spans | proof now, full M1 |
| AST | Immutable nodes for declarations, statements, expressions, patterns, types, clauses | proof now, full M1 |
| Semantic analysis | Module graph, imports, name resolution, duplicate definitions, `uses`/`raises` row checking, memory/agent/tool reference checks, parallel dependency DAGs and cycle detection, exhaustiveness of `when` | M2 |
| Type system | Bidirectional checking, local inference, generics with built-in constraints, `Outcome`/`maybe` rules, capability rows, tool/agent/memory handle types, schema derivation | M2 |
| Bytecode compiler | Lowers checked AST to a compact register/stack bytecode (functions, tools, workflows, tasks, checks, combinators, capability calls); captures source spans for diagnostics | M3 (M1–M2 use a tree-walking evaluator) |
| Execution engine | Values, heap (Blood-managed with no GC cycles; copy-on-write collections), call frames, failure unwinding for `?`/`raise`, `verify` checks, budgets, step accounting | M1 evaluator, M3 bytecode VM |
| Task scheduler | Structured scopes, dataflow graphs, bounded in-process pool and tool-worker pool, cancellation tokens, joins, deterministic VM mode for tests | M3 |
| Tool registry | Tool cards, versions, fingerprints, invocation pipeline, worker RPC, schema validation, promotion audit | M4 |
| Agent engine | Agent declarations/instances, tasks, mailbox channels, shared task context, lifecycle, budgets | M5 done (step budgets, synchronous tasks) |
| Memory subsystem | Memory declarations, typed kv/table/session stores, TTL, policy checks, backends (memory/file/kv/sqlite), migrations | M3 memory backend; M5 session, migrations, optimistic concurrency; kv/sqlite/remote still planned |
| Capability engine | Context creation, narrowing, checks at every operation, grants/profiles, audit log | M3 (static rows in M2) |
| Diagnostics and observability | Spans, execution reports, JSON diagnostics with codes/spans/hints, `tempo trace`, `--report`, audit log | M3 (basic in M1) |
| Standard library | Pure Tempo modules (text, list, map, json helpers, result helpers, retry, schema) + built-in functions backed by capability RPC | M1 onward |
| Package and module system | `tempo.pkg` manifest, `tempo.lock`, modules/imports, dependency fetch by Git tag or path, package grants | M2 |
| CLI | `tempo` binary: new, run, check, test, tool, agent, memory, trace, cap, doctor, serve, pkg | M1 onward |
| PAL | Filesystem, paths, processes, network, clock, random, threads, sandbox host, data dirs, terminals | M1 onward (M3 isolation) |

## 11.2 Execution model

- **M1–M2 evaluator:** tree-walking over the checked AST, with a scope table
  per frame and tagged values. Simple, debuggable, fast enough for scripts and
  tests. This is the shape proven in `proof/`.
- **M3 bytecode VM:** compile each function/tool/workflow/task to bytecode
  with source-span tables; a stack VM executes it. Values live on a
  Blood-managed heap with copy-on-write lists/maps and interned text; closures
  capture by value. The VM calls the runtime for capabilities, tasks, checks,
  and budget accounting. The evaluator stays for `--eval` debugging and for
  `tempo fmt`-like tools that need only the parser.
- **Caching:** parsed/compiled modules are cached by content hash under the
  user data dir (`~/.tempo/cache`). `tempo run` reuses compiled bytecode when
  the source hash, compiler version, and manifest fingerprint match.
- **Structured checks:** `requires` runs before the body starts; `ensures`,
  output validation, and `verify` run before success propagates. A task's
  outcome is recorded only after all its checks settle.
- **No host-language leaks:** Tempo errors never surface as Blood traps to
  users; every Blood trap in runtime or worker code is caught at the boundary
  (worker process boundary for tier 1, guarded calls for tier 0) and converted
  to `Failure.Internal` with a diagnostic id.
- **Failure values:** compiled code uses an internal `Outcome`-shaped return
  (tag + payload) so `?` is a test-and-branch, not an exception.

## 11.3 Concurrency runtime

The scheduler is described in `06-parallel.md`. Implementation shape:

- A **scope** owns a cancel token, a set of child tasks, and a join point.
  Scopes form a tree; a task always belongs to exactly one scope.
- A **task** has: id, scope, state (`queued`, `running`, `waiting`,
  `cancelling`, `done`), continuation (bytecode frame or a native closure for
  runtime work), result slot, budget counters, trace span, capability context.
- **In-process pool:** built on Blood's `PoolTasks` work-stealing pool and
  `std.sync` primitives (`Channel`, `Atomic`, `Mutex`, `WaitFlag`). One pool
  per runtime; width from the profile.
- **Tool worker pool:** Blood manages a pool of child processes via
  `std.sys.spawn_io` (stdin/stdout RPC, stderr log) with `SpawnOptions` and
  timeouts. Each worker runs the Tempo tool RPC loop, enforces limits, and is
  terminated by process-group kill (POSIX) or Job Object termination (Windows)
  on deadline/cancel.
- **Deterministic mode (`tempo test`):** tasks run as cooperative fibers with a
  virtual clock, seeded randomness, and single-threaded scheduling; this mirrors
  Blood's VM test engine and makes `race`/`timeout`/`retry` tests reproducible.
  The proof uses this mode.
- **Thread-safety:** shared state is limited to channels, atomics, the memory
  engine's per-key locks, and the registry's read-mostly tables.

## 11.4 Worker protocol (tier 1)

- Transport: length-prefixed frames over stdin/stdout (MessagePack via Blood
  `bind.Pack` or length-prefixed JSON; chosen in M3). stderr is captured as a
  bounded log.
- Messages: `hello` (protocol version, limits, capability manifest), `call`
  (tool name/version, encoded input, deadline, budget, capability tokens),
  `result` (encoded output or failure, usage counters, checks), `cancel`,
  `log`, `shutdown`.
- Capability RPC: the worker has no ambient authority. It asks the host for
  each capability operation (fs, net, process, secret, memory, model) over the
  same channel; the host checks the intersection with the task's capability
  context before acting. This makes every worker operation auditable and
  prevents a worker from bypassing filters even if the worker itself is
  compromised.
- A worker serves one call at a time; after a timeout kill, crash, or
  high-water mark it is discarded and replaced. Native tools (Blood-built
  binaries or shared libraries wrapped by an executable) speak the same
  protocol; the runtime does not load native libraries in-process.

## 11.5 Diagnostics and observability

- **Diagnostics** (parse, check, runtime) carry: stable code (`E####`), kind,
  message, primary span, secondary spans, hint, and fix suggestions where
  known. `--json` emits `{ "diagnostics": [ ... ] }` with `severity`, `code`,
  `message`, `file`, `line`, `column`, `length`, `hint`.
- **Trace:** every task, call, tool, capability operation, memory op, check,
  agent event, message, budget event, and worker lifecycle becomes a span in a
  JSON-lines trace (ring buffer in memory, optional file `--trace <path>`).
- **Report:** `verified` blocks and `--report <path>` produce the `Report`
  record defined in `04-semantics.md` §4.5.
- **Audit log:** capability uses, denials, grants, secret reveals, promotions,
  rollbacks, and worker kills go to an append-only log in the data directory,
  independent of trace settings.
- **`tempo doctor`:** prints Blood runtime version, platform, worker isolation
  availability (job objects/process groups/sandbox), backend status, compiler
  version, and any degraded feature with its reason.

## 11.6 Standard library

- **Pure Tempo modules** (work without capabilities): text/list/map utilities,
  JSON encode/decode helpers, `Outcome`/`maybe` combinators, `retry`, schema
  helpers, time formatting.
- **Built-in capability functions** (implemented in the runtime in Blood):
  `print`, `sleep`, `len`, `str`, `decode<T>`, `encode`, `secret`, `fs.*`,
  `net.*`, `process.*`, `env.*`, `clock.*`, `random.*`, `memory` handles,
  `registry.*`, `agent.*`, `model.*`.
- **Rule:** a stdlib function that touches the OS declares its `uses` in its
  signature; calling it from pure code is a static error.

## 11.7 Packages and modules

- Modules are files; imports are explicit (`import app.helpers as helpers`).
  The compiler resolves module paths from the package root; cycles are
  compile errors.
- `tempo.pkg` is a single Tempo record in a const context (no capabilities):
  package name, version, entry, dependencies (path or `github:owner/repo@tag`),
  enabled tools, and grants for dependencies. `tempo.lock` pins resolved
  sources and fingerprints.
- `tempo pkg add/remove/fetch/lock` manage dependencies; `tempo pkg vendor`
  copies a dependency into the project for offline use. No central registry
  is required; a Git tag + lockfile is enough, as in Blood.
- Tool packages are ordinary packages with `tool` declarations. Enabling a
  package's tools is an explicit manifest action because tools carry
  capabilities (§7.6).

## 11.8 Repository layout (planned for M1+)

```
tempo/
  docs/            specs (this folder)
  examples/        Tempo syntax examples (design samples)
  proof/           stage 1 Blood vertical slice (works now)
  src/             Blood sources for the tempo CLI and runtime (M1+)
    cmd/tempo/     CLI entry (Blood package "tempo")
    lexer/ parser/ ast/ check/ types/ bytecode/ vm/
    sched/ registry/ agents/ memory/ caps/ trace/ std/ pkg/ pal/
  tests/           unit, integration, failure tests (Blood test files + .tempo fixtures)
  bench/           benchmark suites and comparison drivers (M4+)
  scripts/         only where a platform requires it (install packaging)
```

M2 layout: `src/` is one Blood package `tempo` with `base.blood` (lexer),
`ast.blood`, `parser*.blood`, `modules.blood` (module linker), `pkg.blood`
(manifest, lock, fingerprints), `pkg_cmd.blood` (package commands),
`checker*.blood`, `eval*.blood`, `tool_schema.blood`, `registry.blood`,
`bench_lib.blood`, `cli.blood` (pure command functions plus a thin `std.sys`
shell and `main`), and `*_tests.blood` / `m2_*_tests.blood`. The
`cmd/tempo/...` split above is the target layout from M3 on. M2 verbs are
`run`, `check`, `test`, `tool schema`, `pkg add`, `pkg fetch`, `pkg lock`,
`version`, and `help`; `tempo new`, `--json`, `--report`, `--seed`, and
`tempo doctor` are deferred. Diagnostics are plain text
`path:line:col: error[CODE]: message`.

M2 package behavior: `tempo check/run/test <dir>` on a directory with
`tempo.pkg` reads the manifest, resolves `path:` dependencies, verifies
`tempo.lock`, links modules, and runs the checker with the manifest grants.
`github:` dependencies parse and lock but cannot be fetched in M2; the CLI
reports a clear `E_PKG` message. `tempo pkg add/fetch/lock` operate in the
current package directory using `std.sys.write_text`. The package fixture in
`tests/fixtures/pkg/` (also `examples/package/`) is the runnable M2 package.

## 11.9 Testing strategy (every component)

- **Unit tests** in Blood (`*_tests.blood`) for lexer, parser (including error
  recovery), checker, bytecode, VM ops, scheduler states, registry, memory
  backend, capability filters, schema validation. Run on the VM engine by
  default (`blood test --engine vm`), so they work without Clang.
- **Integration tests**: run real `.tempo` scripts through the `tempo` binary
  on native builds: CLI exit codes, worker process kill, file/network
  capability boundaries, memory persistence, MCP server.
- **Failure tests**: for each component, explicit cases for malformed input,
  denial, timeout, cancellation, crash, budget exhaustion, and resource
  exhaustion. A component is not done until its failure tests pass.
- **Benchmarks** where they apply: parser/checker throughput, VM dispatch,
  scheduler overhead, tool-call latency through a worker, memory throughput,
  registry lookup. Results are recorded with machine/commit/version; no
  performance claim without numbers.
- **Docs**: every public component has a doc page and `--help` text updated in
  the same change. The spec docs in `docs/` are updated when semantics change.

## 11.10 Dependencies

- Blood 0.0.26+ toolchain to build; `std` provides filesystem, processes,
  sockets, threads, sync, JSON, scheduling, testing.
- First-party Blood packages used on merit: `bind`/`json` (worker protocol,
  reports), `schedule` (retry/backoff), `kv` and/or `bsqlite` (memory
  backends), `mcp` + `jsonrpc` (MCP server), `verify` (tests of scheduler and
  memory invariants). No package is added without a test and a capability
  review; TLS/crypto packages are not used for trusted paths while unaudited.


## M3 implementation notes (2026-12-30)

All M3 runtime modules are pure Blood in `src/` (`runtime_caps.blood`,
`runtime_sched.blood`, `runtime_workers.blood`, `runtime_memory.blood`,
`runtime_report.blood`, `bytecode.blood`, `eval_m3.blood`) so `blood test
--engine vm` runs them without Clang or OS effects.

- Bytecode: `compile_program(program)` returns `CompileOut { ok, ops, reason }`;
  `vm_exec` runs the stack VM; `run_program_auto(program, prefer_vm)` chooses
  bytecode or tree-walk and records `engine` and `fallback` in `RunReport`.
  Bytecode covers pure statements/expressions only; impure or unsupported
  constructs fail compilation with a reason and fall back to tree-walk.
- Capability enforcement: `cap_check(grants, uses, atom, target)` is the single
  enforcement point; `fs` paths are normalized per OS (Linux, macOS, Windows)
  before the glob check; `memory` is part of the same atom set. The evaluator
  calls `ev_narrow` on fn/tool entry (runtime attenuation) and re-checks every
  capability call. Static `E_CAP` denies calls not covered by the caller's
  `uses` row.
- Host effects go through `HostOps` (`src/runtime_host.blood`): `HostOps.Sim`
  is the deterministic `HostSim` used by VM tests (`host_sim_workflow()` seeds
  `docs/guide.md`, `api.example.test:443`, `echo`, `/bin/echo`); `HostOps.Real`
  is used by native `tempo run` and performs real `fs.read/write/exists/delete/
  list`, `process.run` (piped output, exit code, deadline kills process tree),
  `net.get/post` over TCP sockets (HTTP 200 only), `env.read`, `clock.now`,
  `random.next`, `secret.get` (`***`), and `spawn`/`await`/`cancel`.
- Real tasks: `spawn` starts a child `tempo run --no-vm` process with
  `TEMPO_TASK_SPAWN=<ordinal>`, result in a file under
  `/tmp/tempo-m3-tasks-<pid>/`; `await` polls that file; `cancel` sends
  `SIGKILL` to the child pid only (not its process group). Real `tempo run`
  forces tree-walk and reports `HostOps.now_ns()` duration.
- Worker pool: `src/runtime_workers.blood` is the pure request/response model;
  `src/runtime_workers_real.blood` spawns `/bin/sh <script>` workers with a
  line protocol (hello/gate/call/result/shutdown), state gating, crash
  detect/replace, and abort-group kill on deadline. It is tested natively
  (`m3_real_tests.blood`) and wired into evaluator tool calls on native runs:
  a tool call spawns a real worker process for the tool, passes the state gate
  (`TEMPO_WORKER_GATE`), and replaces a crashed worker once. In-process
  dispatch stays only behind `TEMPO_INPROC_TOOLS=1` or on the VM engine.
- Memory declarations: `memory` and `session memory` are parsed, checked and
  evaluated (`put`, `get`, `delete`/`remove`, `keys`/`query`) with capability
  checks (`memory.read/write/delete/query`) and engine policy/TTL checks. On
  native runs the store is a file per namespace under `/tmp/tempo-m3-memory/`;
  kind `table` is accepted but uses the KV methods (field queries are open).
- CLI: `tempo run --report` prints spans and the JSON report;
  `--vm`/`--no-vm` choose the engine preference. Real `tempo run` always uses
  the real host path. `net.*` was tested only against a local loopback HTTP
  server; `examples/workflow` reports `status: offline` because
  `api.example.test:443` does not resolve here.


## M4 implementation notes (2026-12-30)

- **Registry and tool path**: `src/m4.blood` (pure JSON/Value conversion,
  schema validation, `ToolRec`/`M4Registry`, cards, grants, MCP builders) and
  `src/m4_disk.blood` (disk registry at `$TEMPO_REGISTRY_DIR/registry-v1.txt`,
  CLI `tool` commands, persistent worker, pipeline, MCP server, bench). CLI
  wiring is in `src/cli.blood`; package enable/grant checks in
  `src/pkg_cmd.blood`; GitHub tag dependency clone in `read_pkg_dir`.
- **Worker path on tools**: a normal `tempo run` tool call still uses the M3
  real worker path (`cmd_tool_worker_path` / `runtime_workers_real.blood`);
  the M4 registry path uses its own persistent worker per tool version
  (`cmd_m4_worker` under `/tmp/tempo-m4-workers/<hash>/`, file queue polled
  every 1 ms). Both respect `TEMPO_WORKER_GATE`; the M4 worker also accepts
  package sources, loads the full package with `pcmd_load_program`, and finds
  module-mangled tool names (`m__name`).
- **MCP**: `tempo serve --mcp` is implemented in `src/m4_disk.blood`
  (`cmd_m4_serve_mcp`), reading stdin to EOF and answering the five tested
  JSON-RPC methods. M5 makes it answer each newline-terminated request as it
  arrives (see M5 notes below); only Linux native was run.
- **Memory**: table memory evaluation uses the same `HostOps.mem_op` file
  backend with JSON-encoded record values; `TEMPO_MEMORY_DIR` and
  `TEMPO_MEMORY_NS_PREFIX` configure the path/namespace from host env. The
  full native test count is 99 executed (57 VM-fiber tests refused); VM 142
  executed (14 native-only refused). Tool benchmark numbers are in
  `docs/13-roadmap.md` M4 status (Linux x86_64, AMD Ryzen 7 3800X, 2 vCPUs,
  Blood 0.0.26, commit `b050f7a7061e4dc5ab03a9135ead6a2f5b366a6e`).
- **Not tested**: Windows/macOS native builds, interactive MCP clients,
  non-GitHub dependency fetch, worker behavior under long-running concurrent
  load.

## M5 implementation notes (2026-12-30)

- **Workflows and journal** (`src/m5.blood`, `src/m5_eval.blood`,
  `src/m5_disk.blood`, `src/eval_run.blood`): `step <name> { ... }` in a
  workflow commits a marker to `<state_dir>/journal-<run>.txt`; `tempo run`
  reloads the journal and skips committed steps, so a killed run resumes from
  the last committed step. `tempo workflow list` and `tempo workflow show
  <name>` read the journal (`interrupted` when a run has no `done` marker).
  State dir is `TEMPO_STATE_DIR`, else `TEMPO_MEMORY_DIR`, else
  `/tmp/tempo-m3-memory`; run id is `TEMPO_WORKFLOW_RUN` (default `default`).
- **Agents** (`src/m5.blood`, `src/m5_eval.blood`, `src/m5_disk.blood`):
  agent instances, lifecycle (`start`/`status`/`stop`), synchronous task
  calls returning `Task` records, budget accounting with `Limit` stop,
  `send`/`receive` FIFO mailboxes with timeout, shared context via
  `ctx_set`/`ctx_get`, `mailbox_post`/`mailbox_take`, and `gather`/`first_ok`
  aggregation. State files live in the state dir (`agents.txt`, `mailbox-*.txt`,
  `context-*.txt`) under `Fs.with_lock` on `.state.lock`. `tempo agent list`
  and `tempo agent show <name>` read the real state.
- **Durable memory** (`src/memory_lang.blood`): file backend locking via
  `.memory.lock`, run-scoped session memory (`session_<run>_<ns>`),
  `version`/`migrate A -> B` forward-recorded migrations (`.meta`,
  `.migrations` sidecars), `put_if_version`/`version_of` optimistic
  concurrency with `Conflict` on stale writes or newer stored schemas,
  `remember`/`forget` aliases, and `E_MIGRATE` static validation.
  `tempo memory list` and `tempo memory show <namespace>` read the file
  backend.
- **MCP live streaming** (`src/m4_disk.blood`): `cmd_m4_serve_mcp` now reads
  stdin in chunks, buffers partial lines, and answers each complete line
  immediately; a native test verifies two `ping` replies arrive before stdin
  closes, and EOF still exits 0.
- **New builtins and diagnostics**: `gather`, `first_ok`, `ctx_set`, `ctx_get`,
  `mailbox_post`, `mailbox_take`; diagnostic codes `E_AGENT`, `E_WORKFLOW`,
  `E_MIGRATE` (each has a failure test).
- **Tests** (Linux x86_64, Blood 0.0.26): full VM run 155 executed, 155
  passed, 0 failed, 19 native-only refused; full native run 117 executed, 117
  passed, 0 failed, 57 VM-fiber tests refused; `-k "m5 unit"` 13/13 on VM;
  `-k "m5 real"` 5/5 native (workflow/agents/mailbox/memory/budget/stale/
  policy/inspect, forced kill + resume, migrations + Conflict, live MCP,
  bench).
- **Benchmarks** (`tempo m5-bench`, Linux x86_64, AMD Ryzen 7 3800X, 2 vCPUs,
  Blood 0.0.26, code commit `8fa69b7de656b999e200a371e1640f32be5be4a4`;
  numbers vary with host load):
  agent lifecycle start→budget use→status→stop 14.3–20.5 ms/instance,
  gather + first_ok over 100 tasks 0.46–0.65 ms/op, mailbox send+receive
  6.0–9.5 ms/message (105–166 messages/sec), file memory put 1.97–10.57 ms
  and get 2.48–5.46 ms, in-memory backend put 16–21 µs and get 17–22 µs.
  Detailed table and method are in `docs/13-roadmap.md` M5 status.
- **Not tested**: Windows/macOS native builds; VM-engine runs use the
  tree-walk fallback with a stub host (real files, locks, workers, and live
  streaming need the native build) except for pure unit tests; model
  providers; drain/cancel/wall budgets; kv/sqlite/remote memory backends;
  MCP methods other than the five implemented; long-running concurrent load.

## M6 implementation notes (2026-12-30)

- **Modules:** `src/m6.blood` (pure gate evaluation on `M6GateCtx`, promote and
  rollback spec checks, bench/canary statistics, audit JSON, fake model answer
  generation and schema validation, static `revise` checks), `src/m6_check.blood`
  (`model.ask` static checks), `src/m6_eval.blood` (`model.ask` evaluation,
  `retry` policy block, verified check collection and report building),
  `src/m6_disk.blood` (CLI `tool revise`, `tool approve`, `tool canary`,
  `m6-bench`, hidden `m6-suite`, candidate sandbox suite runner and
  sandboxed candidate worker, audit/approval/canary/armed state files).
  Checker/evaluator hooks are in `src/checker_walk*.blood`,
  `src/checker_lib.blood`, `src/eval_core.blood`, `src/eval_ops.blood`,
  `src/eval_run.blood`, with AST/parser support in `src/ast.blood` and
  `src/parser_expr.blood`. The package source walk skips a `candidates/`
  directory so candidate files are not merged into the main package program.
- **CLI:** `tempo tool revise <name> [--dry-run] [--candidate <label>] [path]`,
  `tempo tool approve <name> <version> <reviewer> [reason]`, `tempo tool
  canary <name> <ok|fail|unverified|latency:ms>`, `tempo m6-bench`, hidden
  `tempo m6-suite <path> <suite>`. Registry state adds `audit.log`,
  `approvals.txt`, `canary-<tool>.txt`, `revise-state.txt`, and
  `candidates/<tool>/<version>/{mem,state,fs}` under `$TEMPO_REGISTRY_DIR`.
- **Tests:** `src/m6_tests.blood` has 11 VM/native unit tests (gate
  pass/fail on evidence, rollback conditions, stats, audit JSON/schema diff,
  fake model answer + validation failures, retry helpers, verified report
  checks, parser/checker acceptance, CLI parsing, E_REVISE and E_MODEL failure
  cases). `src/m6_real_tests.blood` has 6 native tests (dry-run no writes;
  rejected gate keeps trusted active + reason; approval + promotion audit;
  canary rollback audit with both moves; candidate isolation from production
  memory; fake local model valid/invalid/remote gate; verified report + retry;
  m6-bench keys). Full runs: VM 191 picked, 166 executed, 166 passed, 0
  failed, 25 native-only refused; native 191 picked, 134 executed, 134 passed,
  0 failed, 57 VM-fiber refused. `-k "m6 unit"` 11/11; `-k "m6 real"` 6/6.
- **Benchmarks** (`tempo m6-bench`, code commit `ed322558c7f64ed0d25f0d415fb500ba9a4eed6f`, Linux x86_64,
  AMD Ryzen 7 3800X, 2 vCPUs, 3.8 GiB RAM, Blood 0.0.26, Clang 22.1.8, three
  runs): gate expression evaluation 0.86–1.23 µs/gate; model validation
  3.24–3.66 µs, `Outcome` construction 3.11–3.53 µs, model wrapper overhead
  (validation + outcome, fake provider time excluded) 6.47–7.19 µs/call;
  fake provider answer synthesis 2.22–2.44 µs; total 8.72–9.50 µs.
- **Providers tested:** fake local provider (deterministic answer derived from
  the output type and `TEMPO_FAKE_MODEL_OUTPUT` override) is tested, plus the
  remote grant/secret gate using `TEMPO_MODEL_SECRET` and a fake answer. No
  real local model endpoint was reachable in this sandbox (no `ollama` or
  `llama-server`; `127.0.0.1:11434` refused). No remote transport is
  implemented.
- **Not tested:** Windows/macOS native builds; real local or remote model
  transport; registry-backed revise commands on the VM engine (pure gate and
  model logic is unit-tested on VM, and `examples/m6` runs on VM, but the
  `tool revise/approve/canary` commands that touch the registry need the
  native host).

## M7 implementation notes (2026-12-30)

- **Modules:** `src/m7.blood` (`m7_doctor` checks and result formatting),
  `Command.Doctor` in `src/cli.blood`, `src/m7_tests.blood` (4 VM unit
  tests), `src/m7_real_tests.blood` (7 native tests), `path_os_current()` in
  `src/runtime_caps.blood` / host call sites. Security fixes are in
  `src/runtime_caps.blood`, `src/checker_walk.blood`, `src/checker_lib.blood`,
  `src/runtime_host.blood`, `src/m4_disk.blood`, and `src/cli.blood`; details
  and open items are in `docs/14-security-review.md`.
- **Doctor:** six lines, one per check (Blood, Clang, native build path,
  registry, memory store, model provider). Each failing line names a next
  step; a failed required check makes `tempo doctor` exit 1. It is run from
  the repository root and is covered by the native M7 test.
- **Platform hardening:** real host path rules follow the current target OS
  (`PathOs`, selected by `path_os_current()`); kill helpers use portable
  `ps -A -o pid=,ppid=` and detect zombies with `ps -o stat= -p` where `/proc`
  is absent. `m5_disk.blood` releases the state lock between mailbox receive
  polls instead of holding it across the wait. `.gitattributes` forces LF.
- **Tests and CI:** local Linux run: `blood check` ok; VM 202 picked, 170
  executed, 170 passed, 0 failed, 32 refused; native 202 picked, 145 executed,
  145 passed, 0 failed, 57 refused; `-k "m7 unit"` 4/4, `-k "m7 real"` 7/7.
  GitHub Actions run
  [`52758173519`](https://github.com/Nom-nom-hub/tempo/actions/runs/52758173519)
  on commit `5e205d66`: Ubuntu and macOS pass all four steps (170 VM, 145
  native); Windows passes check, VM (170/170), and build and reports 31
  documented POSIX-fixture native failures (114/145 passed). See
  `docs/12-platform.md` §12.4.
- **Release:** version string `tempo 0.1.0`; archives built by
  `.github/workflows/release.yml` on tag `v0.1.0`
  (`tempo-0.1.0-linux-x86_64.tar.gz`, `tempo-0.1.0-macos-arm64.tar.gz`,
  `tempo-0.1.0-windows-x86_64.zip` plus `.sha256`); docs site under `site/`
  published to `gh-pages` by `.github/workflows/pages.yml` at
  https://nom-nom-hub.github.io/tempo/.