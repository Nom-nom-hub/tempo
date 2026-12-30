# 13. Roadmap, risks, and deliverables

Rule for every milestone: **it ends in a working language you can run.** No
milestone adds features that cannot be executed, tested, and demonstrated
end to end. A stage 1 proof already runs on Blood's VM engine (`proof/`).

## 13.1 Milestones

### M0 — Stage 1: research and architecture (this turn)

- Deliver: Blood research report, full spec set (`docs/`), five syntax
  samples (`examples/`, kept unchanged in `docs/samples/`), and a Blood proof slice: lexer, parser, evaluator
  that runs a hello script and a parallel example (`parallel`, `all`, `race`,
  `timeout`, `sequence`, `verify`) with 14 tests on `blood test --engine vm`.
- Runnable result: `cd proof && blood test --engine vm` (verified green in
  this sandbox). Native runner (`tempo.main` in `proof/tempo.blood`) needs
  Clang 16+; not available in this sandbox.
- Exit criteria: owner approves the name, syntax, and roadmap.

### M1 — Walking skeleton (first usable Tempo)

- Blood package `tempo` with CLI `tempo run`, `tempo check` (syntax + names),
  `tempo new`, JSON diagnostics with spans; full M1 grammar: functions, `let`,
  assignment, `if`/`else`, `when`, records, enums, lists, maps, text
  interpolation, loops, `Outcome`/`maybe` with `?`/`??`, `raises`,
  `verify`/`raise`; tree-walking evaluator; stdlib v0 (text, list, map, json,
  math, retry-free core).
- Runnable result: `tempo run hello.tempo`, recursive fib, records/enums,
  list processing on Windows, Linux, macOS natively; `tempo test` runs
  `test "..."` blocks on the VM engine without Clang.
- Tests: lexer, parser (incl. error recovery), evaluator unit tests; CLI
  integration; failure tests (parse errors, uncaught raise, exit codes).
- Docs: README quickstart, CLI help, language guide draft.
- **Status: implemented in `src/`** (29 tests on `blood test --engine vm`;
  native `tempo.main` compiled with `blood check` only, not linked, because
  this sandbox has no Clang 16+). M1 scope as built, with gaps recorded in
  `docs/03-grammar.md` §3.5, `docs/04-semantics.md` §4.13, and
  `docs/05-types.md` §5.10:
  - full M1 grammar and checker for functions, tools, workflows, records,
    enums, type aliases, constants, `test` blocks, `when`/`is`, loops,
    `Outcome`/`maybe` with `?`/`??`, `raises`, `verify`/`verified`,
    `parallel`/`all`/`race`/`timeout`/`sequence`, and the error kinds;
  - tree-walking evaluator with real `std.tasks` concurrency and a
    deterministic VM path; `tempo run`, `check`, `test`, `version`, `help`
    as pure functions in `src/cli.blood` plus the `std.sys` shell;
  - five runnable examples in `examples/` with documented output; the
    original syntax samples moved unchanged to `docs/samples/`;
  - deferred from the M1 bullet above: `tempo new`, JSON diagnostics with
    spans, `--report`, `--seed`, stdlib json/math modules beyond the M1
    builtins, static `uses`/`raises` rows, generics, modules/imports, tool
    workers, and the target `cmd/tempo/...` layout. The checker is in M1 and
    M2 work continues on rows, generics, and modules.

### M2 — Types, modules, packages, and tools as declarations

- Static type checker per `05-types.md`: inference, generics with built-in
  constraints, exhaustiveness, `uses`/`raises` rows, `Outcome` rules, memory
  and agent reference checks, parallel dependency DAG validation; modules and
  imports; `tempo.pkg`/`tempo.lock`; `tempo pkg add/fetch/lock`; `tool`
  declarations with generated JSON Schema; tool registry in declared state;
  tool tests (`test tool "..."`) with stub capabilities.
- Runnable result: typed multi-file package with declared tools, unit tests,
  schema export (`tempo tool schema`), and static capability checking — all
  running on Windows/Linux/macOS.
- Tests: checker accept/reject fixtures, schema snapshots, package resolution
  and lock integrity, failure tests for every diagnostic code.
- Benchmarks: parse + check throughput on a generated corpus (numbers
  recorded, no claims).
- **Status: implemented in `src/`** (93 tests on `blood test --engine vm`;
  native `tempo.main` compiled with `blood check` only, not linked, because
  this sandbox has no Clang 16+). M2 scope as built, with gaps recorded in
  `docs/03-grammar.md` §3.6, `docs/04-semantics.md` §4.14,
  `docs/05-types.md` §5.11, and `docs/07-tools.md` §7.7:
  - static checker: generic functions/tools/workflows/records/enums/aliases
    with inference and explicit type arguments, built-in constraints
    (`Orderable`, `Textual`, `Equatable`, `Hashable`), custom error types in
    `Outcome`, `uses` and `raises` row checking with filter narrowing,
    package grant enforcement, tool-test stub rows, parallel/all dependency
    graph validation, and memory/agent reference checks (`E_REF`);
  - modules and imports: `module`, `import ... as ...`, pure linker in
    `src/modules.blood`, multi-file packages;
  - packages: `tempo.pkg`, `tempo.lock`, `tempo pkg add/fetch/lock`, lock
    integrity verification with `E_LOCK`, path dependencies; `github:`
    dependencies parse and lock but fetching them is deferred (clear
    `E_PKG` error);
  - tools: JSON Schema generation (`src/tool_schema.blood`, `tempo tool
    schema`), declared-state registry (`src/registry.blood`) with
    fingerprints and conflict refusal, `test tool "..."` tests with stub
    capabilities (shown as `[stubs: ...]` in `tempo test`);
  - runnable package: `examples/package/` and `tests/fixtures/pkg/`
    (`checkout`: two files plus a path dependency, a declared tool with
    `uses fs.read("docs/**")`, grants, lock, two tool tests, schema export,
    and an `E_CAP` capability check when the grant is removed);
  - tests: 93 VM tests (`src/m2_checker_tests.blood`,
    `src/m2_module_tests.blood`, `src/m2_pkg_tests.blood`,
    `src/m2_tool_tests.blood`, `src/m2_eval_tests.blood`,
    `src/m2_cli_tests.blood`, `src/m2_bench_tests.blood`), with fixtures in
    `tests/fixtures/` for checker accept/reject cases, package, and schema
    snapshots, and failure tests for every new diagnostic code (`E_CAP`,
    `E_RAISE`, `E_CONSTRAINT`, `E_OUTCOME`, `E_REF`, `E_DAG`, `E_MODULE`,
    `E_PKG`, `E_LOCK`, `E_TOOL`);
  - benchmarks (measured 2026-12-30 on Linux x86_64, AMD Ryzen 7 3800X with
    2 vCPUs in the sandbox, Blood 0.0.26 VM test engine, not a native build):
    `src/bench_lib.blood` generates a 10-group corpus of 5,370 bytes
    (records, enums, generic functions, `when` functions, tools). Command:
    `cd src && BLOOD_NO_VERDICT_CACHE=1 blood test --engine vm -k "m2 bench"
    --slowest 5`, three runs. Parse: 40 iterations = 214,800 bytes; times
    2922, 3018, 2992 ms (median 2992 ms) = **70.1 KiB/s** median (69.5-71.8
    KiB/s). Check: 2 iterations = 10,740 bytes; times 2305, 1958, 2000 ms
    (median 2000 ms) = **5.2 KiB/s** median (4.5-5.4 KiB/s). The VM test
    engine stops at a 1,000,000 allocation cap, so the check loop is small;
    these are VM-engine measurements only, no native throughput is claimed;
  - still open in M2: `github:` dependency fetch; `fn` and `Tool<In, Out>`
    types, `Task`/`Channel`/`Stream`/`any`, `spawn`/`cancel`/`await`/`with`,
    `raise` statement row checking; memory/agent declarations (their
    references fail with `E_REF`); persistent registry, active versions, and
    worker isolation (M4); bytecode VM and scheduler (M3); native binary
    build (no Clang here); `tempo new`, JSON diagnostics, `--report`,
    `--seed`, `tempo doctor`.

### M3 — Runtime engine, scheduler, capabilities, memory, reports

- Bytecode compiler + VM; scheduler with `parallel(limit:)`, `all`, `race`,
  `timeout`, `sequence`, `spawn`/`await`/`cancel`, structured scopes,
  cancellation, deterministic VM mode; capability engine with contexts,
  grants/profiles, attenuation and runtime checks for `fs`, `net`, `process`,
  `env`, `clock`, `random`, `secret`, `memory`; tool worker pool with RPC and
  kill-tree on timeout; `verified` blocks, traces, reports, audit log;
  memory subsystem with `memory`/`file` backends, TTL, policies; stdlib
  capability functions (`fs.*`, `net.*`, `process.*`).
- Runnable result: a workflow with `race` + `parallel` calling real tools
  under scoped capabilities (read `docs/**`, call one allowed host, run one
  allowed program), producing a verified report; a runaway tool call is
  killed at its deadline; `tempo run --report` shows spans.
- Tests: scheduler state-machine unit tests (VM deterministic), cancellation
  and race/failure matrix, capability denial tests for every atom, path
  escape tests per OS, worker crash/kill/replace tests, memory TTL/policy
  tests, report schema tests.
- Benchmarks: scheduler overhead and cancellation latency; first comparison
  table vs baselines per `06-parallel.md` §6.12 (published with numbers or not
  published at all).

### M4 — Tool system and registry

- Registry: register/activate, find/inspect/call, versions, fingerprints,
  schema validation, invocation pipeline, tool cards; reuse across projects
  through packages with explicit enable + grants; `tempo tool list|show|test|
  bench|schema`; tool tests with stubs and coverage of failure paths;
  `tempo serve --mcp` (MCP tools from enabled tools); benchmark suite for
  tools.
- Runnable result: install a tool package from a Git tag, inspect its card,
  run its tests, call it from a workflow and from an MCP client; a tool with
  missing grants is denied before side effects.
- Tests: registry unit tests (version/fingerprint conflicts), pipeline stage
  tests, worker protocol tests, MCP conformance tests, failure tests
  (invalid input/output, precondition, postcondition, crash, timeout).
- Benchmarks: tool-call latency (in-process pure tool vs worker tool),
  registry lookup, schema validation.

### M5 — Workflows, agents, durable memory

- `workflow` steps with checkpoint/resume (memory-backed journal);
  agents: `agent` declarations, instances, `start`/`stop` lifecycle, tasks,
  delegation, mailboxes, shared task context, budgets, aggregation
  (`gather`, `first_ok`); session memory, table memory with migrations and
  optimistic concurrency; `tempo agent`/`tempo memory` inspect commands.
- Runnable result: a coordinator runs two agent instances in parallel, one
  sends a mailbox message, both write to table memory and session memory; the
  workflow resumes after a forced kill and finishes without repeating a
  committed step.
- Tests: agent lifecycle state tests, mailbox ordering/timeout tests, budget
  propagation tests, checkpoint/resume crash tests, migration tests, policy
  denial tests.
- Benchmarks: agent task spawn/await, mailbox throughput, memory put/get
  throughput per backend.

### M6 — Tool evolution, verification polish, optional models (done, see M6 status)

- `revise` blocks with gates (`tests`, `bench`, `verified`, `permissions`,
  `review_approved`, canary), candidate isolation, promotion audit, rollback;
  `verified` report polish; `retry` policy helpers; model capability adapters
  (local provider default, remote optional behind grants + secrets) and
  `model.ask` with schema-validated output; `tempo tool revise` dry-run.
- Runnable result: a candidate tool that fails a gate leaves the trusted
  version active; a passing candidate is promoted with an audit record and
  rolled back by a canary signal; an optional local-model agent performs a
  task using the same tools with identical checks.
- Tests: gate evaluation unit tests, candidate isolation tests (no production
  memory access), promotion/rollback audit tests, model adapter contract tests
  with a local fake, failure tests for invalid model output.
- Benchmarks: gate evaluation overhead, model-call wrapper overhead (excluding
  model time).

### M7 — Hardening, cross-platform release 0.1 (done, see M7 status)

- Security review against `10-security.md` (path escapes, DNS rebinding and
  redirect checks, worker escape attempts, secret leakage in traces/errors);
  OS confinement for untrusted runs on Windows and Linux (fail closed where
  unavailable); performance pass with before/after numbers; installers and
  `tempo doctor`; docs site (static, generated from `docs/`); complete
  examples gallery; CI matrix on all three OSes; full test and benchmark runs
  recorded.
- Runnable result: Tempo 0.1 release archives for Windows x86-64, Linux
  x86-64, macOS arm64; a fresh clone builds with the documented commands on
  each OS.

### M8 — After 0.1 (planned, not committed)

- WebAssembly sandbox tier for untrusted pure code; signed registry/publishing
  workflow; editor support (LSP, syntax highlighting); richer stdlib; remote
  runners with capability leases; refinements and type classes.

## 13.2 Deliverables → where they live

| Deliverable | Stage 1 | Later milestone |
| --- | --- | --- |
| Language spec | `docs/02`–`docs/05` | updated each milestone |
| Architecture | `docs/11`, `docs/12` | M1+ `src/` layout |
| Grammar definition | `docs/03-grammar.md` + `proof/` subset | full parser M1 |
| Runtime spec | `docs/04-semantics.md`, `docs/11-runtime.md` | bytecode VM M3 |
| Compiler | proof lexer/parser/evaluator (`proof/`) | M1 grammar, checker, evaluator (`src/`); M2 rows/generics/modules/packages/tools; bytecode M3 |
| Parallel engine | proof `parallel`/`all`/`race`/`timeout`/`sequence` | full scheduler M3 |
| Native tool system | spec `docs/07-tools.md`, sample `docs/samples/tool.tempo` | M2 (declared), M4 (registry/workers/MCP), M6 (gated `revise`, audit, rollback) done |
| Agent primitives | spec `docs/08-agents.md`, sample `docs/samples/agent.tempo` | M5 done (subset), M6 `model.ask` adapter (fake local + gated remote stub), see M6 status |
| Memory subsystem | spec `docs/09-memory.md`, sample `docs/samples/memory.tempo` | M3 (kv/file), M4 (table field queries + path/prefix config), M5 (session/migrations) |
| Security model | `docs/10-security.md` | enforcement M3, hardening M7 |
| Stdlib | spec `docs/11-runtime.md` §11.6 | M1 onward |
| CLI | proof runner (test-based) | M1 `tempo run/check/test`; M2 `tool schema`, `pkg add/fetch/lock`; native binary per milestone |
| Examples and docs | `examples/` (M1 runnable), `examples/package/` (M2 package), `docs/samples/` (approved samples), `docs/`, `proof/examples/` | expanded each milestone |
| Test suite | `proof/tempo_tests.blood` (14 tests), `src/*_tests.blood` (29 M1 tests), `src/m2_*_tests.blood` (M2 tests; 93 total on VM) | unit/integration/failure tests per milestone; M7 adds 4 VM unit + 7 native tests (202 picked, 170 VM executed, 145 native executed) |
| Benchmark suite | measurement plan `docs/06-parallel.md` §6.12 | M2 parse/check corpus in `src/bench_lib.blood`, M3 scheduler, M4 tool/memory, M5 agent/mailbox/memory, M6 gate/model wrapper (`tempo m6-bench`) |
| Cross-platform build instructions | `docs/12-platform.md`, `docs/01` §1.7 | M7 GitHub Actions matrix on Ubuntu, macOS 15 arm64, and Windows Server 2025; Linux/macOS full pass, Windows 31 documented native fixture failures |
| Release and docs site | `README.md`, `docs/CHANGELOG.md`, `docs/14-security-review.md`, `site/` | M7: 0.1.0 archives in `.github/workflows/release.yml`; static docs site at https://nom-nom-hub.github.io/tempo/ |


### M3 status (2026-12-30)

M3 runtime pieces that run on the Blood VM engine and `blood check`:

- Bytecode compiler and stack VM in `src/bytecode.blood`. Covered on bytecode:
  integer/bool/text literals, interpolation, lists, variables/assignment,
  unary and binary operators except `and`/`or`, `??`, `if`/`else`, `while`,
  pure functions and pure builtins/methods. Every other construct emits
  `Op.Fail`, `compile_program` reports `ok:false` with a reason, and
  `run_program_auto` runs the tree-walk evaluator instead. `RunReport` records
  `engine` and `fallback`; `tempo run --vm/--no-vm/--report` select and show it.
- Deterministic scheduler in `src/runtime_sched.blood`: worker limit, dependency
  graph, failed-dependency skip, per-task timeout, cooperative cancel, hard
  cancel with grace, `race` with `cancel_except`, scope cancel. `parallel(limit:)`,
  `race`, `timeout`, `sequence`, `tools`, `verified` run in the evaluator and
  fall back to tree-walk. `spawn`/`await`/`cancel`/`with` and `Task<T>`, `any`,
  `fn(...)` values are accepted by checker and evaluator; `spawn` runs eagerly
  and `cancel` on a value is a no-op (real cancellation lives in the scheduler
  model and in `parallel`/`race`/`timeout`). `Channel`, `Stream`, `Tool`,
  `Session`, `Table` remain `E_UNSUPPORTED` in M3.
- Capability engine in `src/runtime_caps.blood`: one `cap_check(grants, uses,
  atom, target)` for `fs`, `net`, `process`, `env`, `clock`, `random`, `secret`,
  `memory`; deny by default, empty uses = no authority, attenuation by
  intersection, per-OS path normalization, glob filters, audit log. Static check
  (`E_CAP`) and static row narrowing for `fs.*`, `net.*`, `process.run`,
  `env.read`, `clock.now`, `random.next`, `secret.get`; runtime re-checks the
  narrowed row. Host effects go through `HostOps` (`src/runtime_host.blood`):
  `HostOps.Sim` is deterministic (VM tests); `HostOps.Real` performs real OS
  `fs.*` (inside grant root only; escapes and ungranted paths denied),
  `process.run` (real args/output/exit, deadline kill of process tree),
  `net.get/post` over TCP sockets (HTTP 200 only; tested against a local
  loopback server only), `env.read`, `clock.now`, `random.next`, `secret.get`.
  `tempo run` always uses the real host and tree-walk engine.
- Tasks: `spawn`/`await`/`cancel` are real in native runs: child
  `tempo run --no-vm` process, result file, poll await, `SIGKILL` of the direct
  child pid and its process group plus direct children on cancel; a native
  test covers a task whose child starts its own child.
- Tool worker pool: `src/runtime_workers.blood` is the request/response model;
  `src/runtime_workers_real.blood` spawns real `/bin/sh` workers with piped
  line RPC, state gate, crash detect/replace, and timeout kill of the worker
  process group. Covered by 4 native tests (`src/m3_real_tests.blood`).
  On native runs evaluator tool calls go to a real worker process
  (`HostOps.Real.tool_call`); the state gate is checked and a crashed worker is
  replaced once. In-process stays only behind `TEMPO_INPROC_TOOLS=1`.
- Reports and audit in `src/runtime_report.blood`: schema v1, spans, verified
  checks, JSON escaping, audit entries; `tempo run --report` prints spans.
- Memory engine in `src/runtime_memory.blood`: memory and file backends
  (`MemFs`), TTL, policies, conditional put, delete, query, serialization.
  The `memory` language declaration is still rejected with `E_UNSUPPORTED`
  (not wired into parser/checker/evaluator in M3).
- Stdlib capability functions `fs.read/write/list/exists/delete`, `net.get/post`,
  `process.run/spawn` exist in the evaluator and route through `HostOps`
  (real on native `tempo run`, simulated in VM tests).
- Example: `examples/workflow/` uses `parallel(limit: 2)`, `race`, `timeout`
  and `verified` with scoped grants; on native `tempo run --report` it reads
  real `docs/03-grammar.md` (18,528 bytes) and `docs/05-types.md` (14,117
  bytes), runs `/bin/echo`, kills a runaway at its deadline, and verifies the
  report (`verified: true`, `steps: 137`, real span duration). Simulator
  coverage remains in `src/m3_eval_tests.blood`.
- Tests: 136 on the Blood VM engine (`blood check` ok; `blood test --engine
  vm`: 136 passed, 0 failed; 9 native-only tests refused). Native full run:
  88 executed, 88 passed, 0 failed, 57 VM-fiber tests refused; `-k "m3 real"`
  8/8 passed; `-k "m3 bench"` passed. `src/m3_bench_tests.blood` is in the repo.
  Benchmark numbers are Linux x86_64 only.
- Benchmarks: first M3 numbers are in `docs/06-parallel.md` §6.12 (commit
  `67e15d4`): spawn+run 8,591 ns/task, model cancel 7,188 ns/task, real worker
  hard kill at 30 ms deadline 30.764630 ms (3 samples, Linux x86_64, AMD Ryzen
  7 3800X, 2 vCPUs, Blood 0.0.26). No Go/Tokio/Node/Python comparison numbers
  (not installed).
- Not done / not tested: table-kind field queries; memory file backend config;
  `net.*` only tested against local loopback; benchmark numbers Linux x86_64
  only (no Windows/macOS native run); no memory-per-task, fan-out, race-overhead
  or VM-vs-native throughput numbers; no Go/Tokio/Node/Python comparison runs.

### M4 status (2026-12-30)

M4 tool system and registry that runs on `blood check`, the Blood VM engine,
and the native build:

- **Registry on disk** (`src/m4.blood`, `src/m4_disk.blood`): file
  `registry-v1.txt` under `$TEMPO_REGISTRY_DIR` (default
  `$HOME/.tempo/registry/registry-v1.txt`) stores every version with purpose,
  schemas, uses, raises, tests, state, source, func name, and 64-bit FNV-1a
  fingerprint. `m4_reg_register` refuses same name+version with a different
  fingerprint (`E_TOOL`); same fingerprint is idempotent. `activate` moves
  the active pointer and flips states; `find`, `inspect`, `versions`, encode,
  and decode are covered by VM unit tests.
- **CLI** (`src/cli.blood`, `src/m4_disk.blood`): `tempo tool register|list|
  show|activate|call|test|bench|schema`, `tempo serve --mcp`, hidden
  `m4-worker`. `tool schema <name>` reads the registry; `tool schema <path>
  <tool>` keeps the M2 file/package form. `tool bench` runs on native builds
  and writes `/tmp/m4_bench_result.txt`.
- **Pipeline**: parse/validate input JSON against params (`E_INPUT`), check
  caller grants (`E_CAP`), send to persistent worker (requires -> body ->
  ensures; `E_PRE`, `E_POST`, `E_CRASH`, `E_TIMEOUT`), validate output JSON
  against the return type (`E_OUTPUT`). Input and grant failures return before
  a worker starts; a precondition failure returns before body side effects
  (native test checks the side-effect file does not exist).
- **Persistent worker per tool version**: detached `tempo m4-worker` process
  keyed by source+func+version+fingerprint under `/tmp/tempo-m4-workers/`,
  file queue (`req`, `resp.<id>`, `pid`, `ready`, `stop`), poll 1 ms. Reused
  across calls (native test asserts the same pid); crashed worker (detected
  as gone or zombie via `/proc/<pid>/stat`) is cleaned and replaced on the
  next call; timeout kills the tree and returns E_TIMEOUT.
- **Tool cards**: `m4_card_json` includes name, version, description, state,
  fingerprint, capabilities, tests, source, input_schema, output_schema;
  `tempo tool show` prints the card and `tempo tool list` a summary line.
- **Cross-project reuse**: package manifests gained `enabled_tools` +
  `grants`; `pcmd_load_program` checks each enabled tool exists (`E_TOOL`) and
  its `uses` are covered by grants (`E_CAP`) before running. The path from
  `examples/tooluser` enables `examples/toolpkg`'s `shout`; native test
  proves run/test/register/call and denial after removing grants. Dependencies
  with `github:owner/repo@tag` clone with `git clone --depth 1 --branch` into
  `.tempo/pkg-cache/<dep>/<tag>`; `pkg lock`, `pkg fetch`, and `pkg add`
  handle `github:` deps too, and dependency lock walks exclude `.git` and
  `.tempo` (the tag install lock fingerprint matches the path install).
- **MCP**: `tempo serve --mcp` handles `initialize`,
  `notifications/initialized`, `ping`, `tools/list`, `tools/call` over
  stdin/stdout JSON-RPC 2.0, listing active registry tools with name,
  description, version, fingerprint, and `inputSchema`. M4 read lines until
  EOF then wrote responses; M5 makes it answer each request immediately (see
  M5 status below).
- **Memory gaps fixed**: `kind table` supports field-keyed `get` (maybe<V>),
  `put(value, ttl:)`, `put_if_absent`, `remove`, `find(field: value, limit:)`,
  `list(limit:, after:)`, `count`, `keys`; values are stored as JSON and
  decoded back to the declared record type in `src/memory_lang.blood`.
  `TEMPO_MEMORY_DIR` sets the file backend directory and
  `TEMPO_MEMORY_NS_PREFIX` prefixes stored namespaces (native test checks
  `demo_team_owners.mem` appears under the configured dir). `docs/samples/
  memory.tempo` checks and runs.
- **Example packages**: `examples/toolpkg` (tool `shout`, own test, uses
  `clock.now`, enabled+granted) and `examples/tooluser` (imports
  `toolpkg.src.shout`, enabled_tools `shout`, grants `clock.now`, calls it
  from a function and prints `M4!`). The tag `toolpkg-v1.0.0` is a package-only commit
  holding the `examples/toolpkg` tree, so `github:Nom-nom-hub/tempo@toolpkg-v1.0.0`
  installs it; `.git` and `.tempo` are excluded from dependency lock walks.
- **Tests**: `src/m4_tests.blood` (6 tests) and `src/m4_real_tests.blood`
  (5 tests). Every new diagnostic code has a failure path: E_INPUT (invalid
  input), E_CAP (missing grant, before worker), E_PRE (precondition with
  side-effect check), E_POST (postcondition/Unverified), E_OUTPUT (invalid
  output schema), E_CRASH (worker crash + replacement), E_TIMEOUT (deadline
  kill), E_TOOL (registry fingerprint conflict and unknown version). Full VM:
  142 executed, 142 passed, 14 native-only refused; full native: 99 executed,
  99 passed, 57 VM-fiber refused; `-k "m4 real"` 5/5; `-k "m4 unit"` 6/6.
- **Benchmarks** (`tempo tool bench`, commit `b050f7a7061e4dc5ab03a9135ead6a2f5b366a6e`,
  Linux x86_64, AMD Ryzen 7 3800X, 2 vCPUs, Blood 0.0.26, tool `add1`,
  ns/call): registry lookup 511; schema validation 1971; in-process tool call
  4474; persistent worker call 8,122,681 (~8.1 ms); fresh worker call
  14,937,164 (~14.9 ms); persistent is 1.83x faster than fresh (ratio
  `worker_reuse_ratio_x100=183`). Three runs gave 6.8-8.3 ms persistent vs
  12.4-14.9 ms fresh; host load shifts absolute numbers.
- **Not done / not tested**: Windows and macOS native builds; MCP methods
  beyond the five above (live streaming was added in M5) and MCP conformance beyond
  the tested handshake/list/call; dependency fetch tested only with GitHub
  tags/network; the tool worker queue polls files (not a socket); persistent
  workers are detached and reaped only by cleanup/zombie check; no comparison
  numbers against other runtimes.

### M5 status (2026-12-30)

M5 workflows, agents, and durable memory that runs on `blood check`, the Blood
VM engine (pure unit tests and tree-walk fallback), and the native build
(Linux):

- **Workflow steps and journal** (`src/m5.blood`, `src/m5_eval.blood`,
  `src/eval_run.blood`, `src/m5_disk.blood`): `step <name> { ... }` in a
  `workflow` is committed to `<state_dir>/journal-<run>.txt` (`start`, `step
  <name> committed`, `done`). `tempo run` reloads the journal and skips
  committed steps, so a killed run resumes from the last committed step
  without repeating it. `tempo workflow list` and `tempo workflow show <name>`
  read the real journal state (`running`/`interrupted`/`done`). State dir:
  `TEMPO_STATE_DIR`, else `TEMPO_MEMORY_DIR`, else `/tmp/tempo-m3-memory`; run
  id: `TEMPO_WORKFLOW_RUN` (default `default`).
- **Agents** (`src/m5.blood`, `src/m5_eval.blood`, `src/m5_disk.blood`):
  `agent Name { task ...; fn ... }` declarations; `Name.start(name:, steps:)`
  returns a handle and records the instance; `status()` and `stop()` implement
  the lifecycle (`running`/`stopped`, plus pure-state-machine `created`,
  `draining`, `failed`); task calls execute synchronously, return a `Task`
  record, charge the instance step budget, and stop the instance with
  `Err(Limit(... budget exhausted ...))` when the budget runs out; one agent's
  task can call another's (delegation); `send(msg)` and `receive(duration)`
  use FIFO file-backed mailboxes (`mailbox-<inst>.txt`) with timeout `none`;
  `mailbox_post`/`mailbox_take` operate on the same queues; `ctx_set`/
  `ctx_get` share task context (`context-<run>.txt`); `gather` waits for all
  tasks and propagates errors, `first_ok` returns the first success. State is
  written under `Fs.with_lock` on `.state.lock`. `tempo agent list` and `tempo
  agent show <name>` read `agents.txt` and the mailbox.
- **Durable memory** (`src/memory_lang.blood`): file backend locking
  (`.memory.lock`); `version N` and `migrate A -> B { add|set field = literal
  | remove field }` forward, recorded migrations (`.meta` version sidecar,
  `.migrations` log); `put_if_version(value, version: int) -> Outcome<unit,
  Failure>` with `version_of(key)` and clear `Conflict(stale write: key '...'
  expected version N)` on stale writes; stored schema newer than declared
  fails `Conflict(...)`; run-scoped session memory (`session_<run>_<ns>`);
  `remember`/`forget` aliases; `E_MIGRATE` validation. `tempo memory list` and
  `tempo memory show <namespace>` read the real file backend.
- **M4 MCP gap fixed** (`src/m4_disk.blood`): `tempo serve --mcp` now buffers
  partial stdin and answers each newline-terminated JSON-RPC line immediately
  instead of waiting for EOF. The change was small. A native test starts the
  server, writes two `ping` lines, and reads both replies before closing stdin;
  EOF still exits 0.
- **Runnable example** (`examples/m5/`): a coordinator workflow starts two
  worker agents in parallel (`parallel(limit: 2)`), worker-1 sends worker-2 a
  mailbox message, both write table memory (`put_if_version`/`version_of`) and
  session memory, then the workflow checks a budget-stopped agent, a stale
  write error, and a policy denial. Demo command on native:
  `TEMPO_STATE_DIR=/tmp/m5-state TEMPO_MEMORY_DIR=/tmp/m5-mem tempo run
  examples/m5`. A native test starts the workflow, kills the process after the
  first committed step, runs again, and proves the committed step body does
  not run twice and the workflow reaches `done`.
- **Tests** (`src/m5_tests.blood` 13 unit tests, `src/m5_real_tests.blood` 5
  native tests): lifecycle state transitions, mailbox ordering and timeout,
  budget stop, checkpoint/resume after forced kill, migrations and newer-schema
  conflict, optimistic concurrency stale write, policy denial, inspect
  commands, live MCP, bench. Failure tests exist for every new diagnostic code:
  `E_AGENT`, `E_WORKFLOW`, `E_MIGRATE`. Full VM run: 155 executed, 155 passed,
  0 failed, 19 native-only refused (174 picked). Full native run: 117
  executed, 117 passed, 0 failed, 57 VM-fiber tests refused (174 picked).
  `-k "m5 unit"` 13/13 on VM; `-k "m5 real"` 5/5 native.
- **Benchmarks** (`tempo m5-bench`, code commit
  `8fa69b7de656b999e200a371e1640f32be5be4a4`, Linux x86_64, AMD Ryzen 7
  3800X, 2 vCPUs, 3.8 GiB RAM, Blood 0.0.26, three runs on a shared VM):

  | Metric | Measured | Method |
  | --- | --- | --- |
  | Agent start + await cycle | 14.3–20.5 ms/instance | real host ops: start, task/budget use, status, stop with file lock |
  | `gather` + `first_ok` over 100 tasks | 0.46–0.65 ms/op | in-process aggregation of 100 completed Task records |
  | Mailbox send + receive | 6.0–9.5 ms/msg; 105–166 msg/s | file-backed FIFO send then blocking receive |
  | File memory put / get | put 1.97–10.57 ms, get 2.48–5.46 ms | real file backend with lock |
  | In-memory backend put / get | put 16–21 µs, get 17–22 µs | in-memory engine backend |

  Absolute values vary with host load; the commit above is the code commit
  that produced them.
- **Not done / not tested**: Windows and macOS native builds (Linux only
  here); VM-engine runs of real effects (VM uses the stub host / tree-walk
  fallback, so files, locks, workers, and live MCP need the native build) except
  pure unit tests; `kv`, `sqlite`, `remote` memory backends; model providers;
  agent drain, wall-clock budget, cancellation, and `ask`; agent `fn` helpers
  are not callable unqualified from task bodies (call top-level helpers);
  migration literals are JSON text; the shared VM's parallel test run showed
  one flaky failure once (a re-run and the full run passed 117/117) in an
  existing real test.

### M6 status (2026-12-30)

M6 tool evolution, verification polish, and optional model adapter that run on
`blood check`, the Blood VM engine (pure logic; `examples/m6` runs), and the
native build (Linux):

- **`revise` and gates** (`src/m6.blood`, `src/m6_disk.blood`,
  `src/parser_expr.blood`, `src/checker_walk2.blood`): `revise <tool>` blocks
  are parsed and checked (`E_REVISE`) and evaluated by `tempo tool revise
  <name> [--dry-run] [--candidate <label>] [path]`. Every gate uses real
  evidence: `tests("suite")` and `verified("suite")` run the candidate suite in
  a sandboxed child `tempo m6-suite` process (verified also requires at least
  one contract on the candidate tool), `bench("suite")` compares measured
  candidate sandboxed-worker wall time against the trusted worker pipeline
  (1 warmup + 5 samples, nearest-rank p50/p95/p99), `permissions(c) within
  permissions(t)` compares declared `uses`, `review_approved` reads an
  approval bound to name+version+fingerprint from `tempo tool approve`, and
  `canary("name")` computes `error_rate`, `latency_p95`, `verified_rate` from
  signals recorded by `tempo tool canary <name> <ok|fail|unverified|latency:ms>`.
  Gate evaluation has unit tests for pass and fail on each evidence type.
- **Candidate isolation:** candidate suites run in
  `<registry>/candidates/<tool>/<version>/{mem,state,fs}` with those dirs as
  `TEMPO_MEMORY_DIR`, `TEMPO_STATE_DIR`, `TEMPO_M4_FS_ROOT`,
  `TEMPO_WORKFLOW_RUN=candidate`, empty grants, and in-process candidate tool
  calls; candidate bench workers use separate directories under
  `/tmp/tempo-m6-cand-workers/`. Native test `m6 real: candidate runs isolated
  and cannot read production memory` writes a production memory value, runs a
  candidate whose tool tries to read it, gets `isolated` (suite passes and
  candidate promotes), confirms the value is absent from the candidate sandbox,
  and confirms production memory still holds it.
- **Promotion, rejection, rollback, audit:** failed gate -> `rejected` JSON
  line in `<registry>/audit.log` with gate results/bench/schema diff/reason,
  trusted active version unchanged, CLI exit 1. Passing candidate + promote
  condition -> candidate activated (`promoted` audit line) and rollback armed
  in `<registry>/revise-state.txt`. `tempo tool canary <name> fail` for an
  armed tool -> activates trusted version, appends `rolled_back` audit line,
  clears the armed line; the log shows both moves. Native tests assert the
  audit actions, active tool call outputs before/after, and the armed line.
- **Dry-run:** `tempo tool revise <name> --dry-run` prints trusted version,
  candidate, each gate, promote/else/rollback lines, and `dry-run: no changes
  made`; native test asserts the registry file is byte-identical and no audit,
  candidate, or state files are created.
- **Verification polish:** `verified` reports fill `checks` with
  `verify@L<line>:C<col>` and `tool:<name>` entries carrying `passed`; unit
  tests cover success and first-failed-check marking; native test runs a
  program whose report contains `verify@L...`, `tool:ping`, and
  `passed: true`. `retry(attempts:, backoff:, base:, on:) { ... }` returns an
  `Outcome` and retries retryable/`on: "all"` failures; `retry_delay` and
  `is_retryable` are typed built-ins usable from Tempo code (unit + native
  retry test proves a fail-once function succeeds on attempt 2 and prints
  delays `10ms 20ms 0ns`).
- **Model adapter:** `model.ask(prompt, output: Type [, provider: ...])` uses
  the local fake provider by default, generates/accepts a JSON answer, and
  validates it against the declared output type before the program sees it;
  invalid JSON, missing/unknown fields, and wrong types return
  `Err(InvalidOutput(...))` (unit failure tests + native program test).
  Remote providers require `model.use` in uses/package grants (`E_MODEL`
  checks, `Err(Denied)` without it or without non-empty `TEMPO_MODEL_SECRET`)
  and are off by default; remote transport is not implemented (with the
  secret, `TEMPO_FAKE_MODEL_OUTPUT` is validated, else
  `Err(Unavailable(... no endpoint configured))`). Agent `model` clauses are
  checked; `examples/m6` runs an agent task that calls the checked tool and
  `model.ask` and prints `agent: trusted/ok/1`.
- **Example:** `examples/m6/` (`tempo run examples/m6` with scratch state/mem;
  registry demo with `TEMPO_REGISTRY_DIR`): `tool register` -> `revise
  --dry-run` -> rejected bad candidate (active stays 1.0.0) -> first good
  revise registers candidate but fails `review_approved` -> `tool approve` ->
  good revise promotes 2.0.0-rc.2 -> `tool call` returns `"candidate"` ->
  `tool canary classify fail` rolls back -> `tool call` returns `"trusted"`.
- **Tests:** `src/m6_tests.blood` 11 unit tests, `src/m6_real_tests.blood` 6
  native tests. New diagnostic codes `E_REVISE` and `E_MODEL` each have
  failure tests (8 and 6 invalid-source cases respectively). Full VM run: 191
  picked, 166 executed, 166 passed, 0 failed, 25 native-only refused. Full
  native run: 191 picked, 134 executed, 134 passed, 0 failed, 57 VM-fiber
  refused. `-k "m6 unit"` 11/11 (VM), `-k "m6 real"` 6/6 (native).
- **Benchmarks** (`tempo m6-bench`, code commit `ed322558c7f64ed0d25f0d415fb500ba9a4eed6f`, Linux x86_64,
  AMD Ryzen 7 3800X, 2 vCPUs, 3.8 GiB RAM, Blood 0.0.26, Clang 22.1.8, three
  runs on a shared VM):

  | Metric | Measured | Method |
  | --- | --- | --- |
  | Gate expression evaluation | 0.86–1.23 µs/gate | 2000 evaluations of `tests("bench_cases").all_pass` over `M6GateCtx` |
  | Model validation | 3.24–3.66 µs/call | 1000 `m4_json_parse` + `m4_jval_to_value` runs on a generated record answer |
  | `Outcome` construction | 3.11–3.53 µs/call | 1000 success/error outcome builds |
  | Model wrapper overhead (model time excluded) | 6.47–7.19 µs/call | validation + outcome, excluding provider answer synthesis |
  | Fake provider answer synthesis | 2.22–2.44 µs/call | 1000 `m6_fake_answer_json` calls |
  | Model call total (fake provider) | 8.72–9.50 µs/call | wrapper + fake provider |

  The fake provider has no real model latency; the wrapper overhead is the
  number to compare when a real provider is added. Absolute values vary with
  host load; the code commit above produced them.
- **Providers tested / not tested:** fake local provider (default; generated
  answer and `TEMPO_FAKE_MODEL_OUTPUT` override) is tested; the remote gate is
  tested with `TEMPO_MODEL_SECRET` and a fake answer. No real local model was
  reachable (`ollama`/`llama-server` absent; `127.0.0.1:11434` refused), and no
  remote provider transport is implemented. Windows and macOS native builds
  were not tested here.
- **Limits:** one candidate evaluated per `revise` invocation (select with
  `--candidate`, default first); competing candidates are not ranked;
  registry-backed `tool revise/approve/canary` need the native build (VM tests
  cover pure logic and the example runs on the VM engine); `bench` gate input
  is synthesized from parameter types; `canary` signals are recorded by CLI
  command (no live traffic router); model output validation supports declared
  records, enums, aliases, and primitive types (no anonymous record schemas).

### M7 status (2026-12-30)

M7 hardening, security review, and 0.1.0 release. Release code commit:
`2d4ccde4a3650813e1415959f2f9e707b3cdc94c`. Commits after the security-fix
commit `1bd7b2cbb00c459e67882f2e5a612bfeefb36176` add portable kill/zombie
helpers, `path_os_current()` test updates, the M5 mailbox lock fix, CI
workflows, and `.gitattributes`; no language features were added in M7.

- **Security review** (`docs/14-security-review.md`): claim-by-claim check of
  `docs/10-security.md` (capabilities, path sandbox, tool permissions,
  registry fingerprints, candidate isolation, audit log, secrets, MCP
  endpoint/stream, process kill, worker isolation). Fixed findings F1–F6 and
  P1, each with a test that fails before the fix and passes after (4 VM unit
  tests in `src/m7_tests.blood`, 7 native tests in `src/m7_real_tests.blood`):
  symlink escape denied by physical containment (F1); `fs.delete` needs the
  `fs.delete` atom (F2); MCP `tools/call` needs host grants from
  `TEMPO_MCP_GRANTS`, default empty (F3); MCP request lines capped at
  `M4_MCP_MAX_LINE` = 1,048,576 bytes with a JSON-RPC error and exit 1 (F4);
  `github:` dependency names/tags validated and `git` started without a shell
  (F5); `process.run` child environment is `PATH` only (F6); real host call
  sites choose path rules with `path_os_current()` (P1). `pkg/tls` is not
  imported or called in `src/`; no TLS transport exists. The MCP stream
  review found F3 and F4. Open items O1–O11 (no HTTPS/DNS/redirects, no OS
  confinement, missing output/memory/fd limits, stub secrets, FNV-1a
  fingerprints, in-memory capability audit, CLI `tool call` default grants,
  path case handling, no grant files/profiles/`--ask`, fake-only model
  provider, unlocked registry state) are listed with mitigations in
  `docs/14-security-review.md` §14.4.
- **`tempo doctor`** (`src/m7.blood`, `Command.Doctor` in `src/cli.blood`):
  six one-line checks, each with pass/fail and a next step; exits 1 when a
  required check fails. Real output on the Linux test host with
  `BLOOD_CC=/tmp/zigbin/clang`, run from the repository root:

  ```
  [PASS] blood: blood 0.0.26 (#9278c48e, store vintage #33f2e756)
  [PASS] clang: /tmp/zigbin/clang: clang version 22.1.8
  [PASS] native: build path ok: src/package.blood, entry tempo.main
  [PASS] registry: not created yet (/workspace/homes/a8b661c8b75cb683cb72b080/.tempo/registry/registry-v1.txt)
  [PASS] memory: writable (/tmp/tempo-m3-memory)
  [PASS] model: local fake provider ready; remote off
  ```

  Exit code was 0. From an empty directory the same binary reports the
  native build path `[FAIL]` with a "run from the repository root" next step
  and exits 1 (tested). The native test `m7 real: tempo doctor prints one line
  per check and exits non-zero on failure` covers both cases.
- **Cross-platform CI matrix** (`.github/workflows/ci.yml`, Blood 0.0.26
  pinned with SHA-256 verification): run
  [`52763216321`](https://github.com/Nom-nom-hub/tempo/actions/runs/52763216321)
  on commit `2d4ccde4`:

  | Leg | `blood check` | VM suite | Native build | Native suite |
  | --- | --- | --- | --- | --- |
  | `ubuntu-latest` (Ubuntu 26.04, Clang 21.1.8) | pass | 202 picked, 170 executed, 170 passed, 0 failed, 32 refused | pass (`tempo 0.1.0`) | 202 picked, 145 executed, 145 passed, 0 failed, 57 refused |
  | `macos-15` (arm64) | pass | 202 picked, 170 executed, 170 passed, 0 failed, 32 refused | pass (`tempo 0.1.0`) | 202 picked, 145 executed, 145 passed, 0 failed, 57 refused |
  | `windows-latest` (Windows Server 2025, Clang 20.1.8) | pass | 202 picked, 170 executed, 170 passed, 0 failed, 32 refused | pass (`tempo 0.1.0`) | 202 picked, 145 executed, 114 passed, 31 failed, 0 skipped, 57 refused |

  All three jobs completed `success`. On Windows the 31 native failures are
  documented POSIX-fixture failures: the tests call `/bin/sh`, `/tmp`,
  `ps`/`kill`/signals, or Unix symlink/permission helpers. The workflow prints
  the failing names, emits a warning, marks the native row as `known failures`
  in the job summary, and still requires check, VM, and build to pass. The
  exact 31 test names and reasons are in `docs/12-platform.md` §12.4. The
  Windows build was run on the GitHub-hosted runner only, not on a physical
  Windows machine. The owner needs Blood 0.0.26 and Clang 16+ (LLVM) to build
  or run it locally; set `BLOOD_CC=clang` if Clang is not on `PATH`.
  After this run, the 31 Windows native fixtures were ported and the
  known-failure override was removed; current CI results and the one remaining
  Windows skip (task cancellation) are in `docs/12-platform.md` §12.4.
- **Fixes found during CI validation:** kill helpers use `ps -A -o pid=,ppid=`
  (no `--ppid`), detect zombies with `ps -o stat= -p` where `/proc` is absent
  (macOS), and `path_os_current()` replaced hardcoded `PathOs.Linux` in tests.
  `m5_disk.blood` now releases the shared state lock between mailbox receive
  polls instead of holding the exclusive lock for the whole wait, so a sender
  is not blocked by a receiver's timeout. `.gitattributes` forces LF line
  endings. The M5 real workflow test now passes reliably on Linux and macOS
  and no longer hits the 30 s per-case timeout. The M4 persistent-worker
  native test now cleans only its own worker directories instead of deleting
  `/tmp/tempo-m4-workers`, which raced with other parallel native tests on
  macOS.
- **Release 0.1.0:** `tempo version` prints `tempo 0.1.0`;
  `docs/CHANGELOG.md` has the milestone history and 0.1.0 notes.
  `.github/workflows/release.yml` builds three archives on tag `v0.1.0` with
  `.sha256` files and creates the GitHub release:
  `tempo-0.1.0-linux-x86_64.tar.gz`, `tempo-0.1.0-macos-arm64.tar.gz`, and
  `tempo-0.1.0-windows-x86_64.zip` (contains `tempo.exe`). Release:
  https://github.com/Nom-nom-hub/tempo/releases/tag/v0.1.0.
- **Docs site:** static site in `site/`, published to the `gh-pages` branch
  by `.github/workflows/pages.yml` and served by GitHub Pages at
  https://nom-nom-hub.github.io/tempo/. Pages checked in a browser at phone
  width (375 px) and desktop width (1280 px).
- **Tests:** `src/m7_tests.blood` adds 4 VM unit tests and
  `src/m7_real_tests.blood` adds 7 native tests. Local Linux x86-64 results:
  `blood check` ok; VM 202 picked, 170 executed, 170 passed, 0 failed, 32
  refused; native 202 picked, 145 executed, 145 passed, 0 failed, 57 refused;
  `-k "m7 unit"` 4/4 and `-k "m7 real"` 7/7.
- **Benchmarks** (`tempo m6-bench` and `tempo tool bench`), Linux x86_64
  (AMD Ryzen 7 3800X, 2 vCPUs, 3.8 GiB RAM, Blood 0.0.26, Clang 22.1.8),
  medians of three interleaved runs before (`4c3760aa`) vs after the security
  fixes (code commit `1bd7b2cb`; the benchmark code is unchanged by later M7
  fixes):

  | Metric | Before | After | Method |
  | --- | ---: | ---: | --- |
  | Gate expression evaluation | 737 ns/gate | 768 ns/gate | 2000 evaluations of `tests("bench_cases").all_pass` over `M6GateCtx` |
  | Model validation | 2472 ns/call | 2482 ns/call | 1000 JSON parse + value conversion runs |
  | `Outcome` construction | 2602 ns/call | 2604 ns/call | 1000 success/error outcome builds |
  | Model wrapper overhead | 5084 ns/call | 5086 ns/call | validation + outcome, excluding provider synthesis |
  | Fake provider synthesis | 1830 ns/call | 1849 ns/call | 1000 `m6_fake_answer_json` calls |
  | Model call total | 6925 ns/call | 6936 ns/call | wrapper + fake provider |
  | Registry lookup | 374 ns/call | 355 ns/call | `tool bench`, 3-run median |
  | Schema validation | 1339 ns/call | 1349 ns/call | `tool bench`, 3-run median |
  | In-process tool call | 4627 ns/call | 4582 ns/call | `tool bench`, 3-run median |
  | Persistent worker call | ~9.7 ms/call | ~7.2 ms/call | `tool bench`, noisy on the shared VM |
  | Fresh worker call | ~11.2 ms/call | ~10.5 ms/call | `tool bench`, noisy on the shared VM |

  No regression gate is inferred from the shared-VM noise; the security fixes
  add no measurable overhead in the gate/model wrapper path (within run-to-run
  noise). Absolute values vary with host load.
- **Not tested / limits:** no physical Windows machine; no physical macOS
  machine (macOS only on the GitHub `macos-15` runner); no real local model
  provider (fake deterministic local provider only); OS confinement, TLS,
  real secrets, output/memory/fd limits, and the other O1–O11 items remain
  open; full examples gallery and wasm/remote runners are M8 items.

## 13.3 Risks and mitigations

| Risk | Likelihood | Impact | Mitigation / trigger |
| --- | --- | --- | --- |
| Blood is pre-alpha and changes without back-compat | High | Compiler code churn | Pin a Blood version; keep Blood-specific code in small PAL/runtime modules; upgrade deliberately with the migration tool; proof uses only documented std APIs |
| Blood Windows support is experimental | Medium–High | Owner cannot build natively | Test on the owner's PC in M1; follow `windows-bootstrap.md`; keep WSL2 fallback; no Windows-only design assumptions |
| Native linking needs Clang 16+ | Medium | Install friction, CI gaps | `tempo doctor`; documented install; VM test engine works without Clang for unit tests |
| Scope creep across 13 components | High | Half-built features | Milestones each end in a runnable slice; features not in the current milestone are specified only, not coded |
| Scheduler/semantics bugs (lost wakeups, leaks, double cancel) | Medium | Reliability | Deterministic VM tests; model-checking with Blood `pkg/verify` for scope state machines; failure matrix tests; keep scheduler small |
| Capability bypass | Medium | Security | One enforcement point per atom; deny by default; adversarial tests per atom; worker RPC capability checks; external review in M7 |
| Worker escape via native code or path tricks | Low–Medium | Security | Native tools only as worker processes; path normalization per OS; no `allow_ffi` into runtime; fail closed when confinement missing |
| TLS/crypto unaudited in Blood | Medium | Data exposure if used | Do not use `pkg/tls` for trusted paths; pluggable transport; audited terminator in front; document clearly |
| Performance regressions / unverified claims | Medium | Credibility | Bench only with named machine/commit/versions; interleaved runs; regression gates from M3 on; never claim without measurement |
| Agent-generated code misuse | Medium | Security/reliability | Untrusted scripts run tier 1 with no authority; budgets; verification; audit; `tempo run --ask` only for owners, never for agents |
| Ownership checker gaps in Blood | Low–Medium | Memory safety of runtime | Follow Blood guidance (no unsafe; simple data structures); tests with `BLOOD_RT_SCRUB=1` where native; untrusted code is isolated anyway |
| Name conflict (other "Tempo" projects) | Low | Branding | Working name; always use the descriptor; rename is mechanical if needed |

## 13.4 What the owner's approval decides at M0

1. Name and identity: "Tempo" (working name), CLI `tempo`, `.tempo` files.
2. Syntax and semantics as specified in `docs/02`–`docs/10` (samples in
   `examples/`).
3. Roadmap order M1 → M7 and the "every milestone runs" rule.
4. Windows-first development setup per `docs/01` §1.7.
5. Any changes wanted before M1 starts (e.g., syntax details, milestone cut).
