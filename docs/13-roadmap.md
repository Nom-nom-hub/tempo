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

### M6 — Tool evolution, verification polish, optional models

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

### M7 — Hardening, cross-platform release 0.1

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
| Compiler | proof lexer/parser/evaluator (`proof/`) | M1 grammar, checker, evaluator (`src/`); rows/types M2, bytecode M3 |
| Parallel engine | proof `parallel`/`all`/`race`/`timeout`/`sequence` | full scheduler M3 |
| Native tool system | spec `docs/07-tools.md`, sample `docs/samples/tool.tempo` | M2 (declared), M4 (registry/workers) |
| Agent primitives | spec `docs/08-agents.md`, sample `docs/samples/agent.tempo` | M5 |
| Memory subsystem | spec `docs/09-memory.md`, sample `docs/samples/memory.tempo` | M3 (memory/file), M5 (table/session/migrations) |
| Security model | `docs/10-security.md` | enforcement M3, hardening M7 |
| Stdlib | spec `docs/11-runtime.md` §11.6 | M1 onward |
| CLI | proof runner (test-based) | M1 `tempo run/check/test` in `src/cli.blood`; native binary per milestone |
| Examples and docs | `examples/` (M1 runnable), `docs/samples/` (approved samples), `docs/`, `proof/examples/` | expanded each milestone |
| Test suite | `proof/tempo_tests.blood` (14 tests), `src/*_tests.blood` (29 M1 tests) | unit/integration/failure tests per milestone |
| Benchmark suite | measurement plan `docs/06-parallel.md` §6.12 | M2 corpus, M3 scheduler, M4 tool/memory |
| Cross-platform build instructions | `docs/12-platform.md`, `docs/01` §1.7 | verified per OS each milestone |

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
