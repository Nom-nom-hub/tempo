# Tempo

A scripting language engineered for AI agents: native primitives for parallel
work, tools, agent coordination, persistent memory, verified results, and
capability-scoped system access. Implemented in [Blood](https://github.com/anomalyco/blood).

Status: **M4 tool system and on-disk registry** on top of **M3 runtime engine, scheduler, capabilities, workers (model), memory (model), and reports**, **M2 types, modules, packages, and tools as declarations**, and **M1 grammar/checker/evaluator**. The Blood
package in `src/` contains the M1 grammar/checker/evaluator plus the M2
static checker, module linker, package manifest/lock, tool JSON Schema,
declared-state registry, and the `tempo` CLI (`run`, `check`, `test`, `tool
schema`, `pkg add/fetch/lock`, `version`, `help`). M0 research, specs, the
proof slice, and the original syntax samples are still in `docs/` and
`proof/`.

## Layout

| Path | What it is |
| --- | --- |
| `src/` | Blood package `tempo`: lexer, parser, checker, evaluator, modules, packages, tools, CLI, tests |
| `examples/` | Five runnable M1 programs (`tool`, `parallel`, `agent`, `memory`, `verify`) and `package/` (M2 package) |
| `tests/` | Fixtures for checker accept/reject cases, packages, and tool schema snapshots |
| `docs/` | 13 spec documents (grammar, semantics, types, parallel, tools, agents, memory, security, runtime, platform, roadmap) |
| `docs/samples/` | The five original stage 1 syntax samples, unchanged (target design for M2+) |
| `proof/` | Stage 1 proof slice with its own 14 tests (still green) |
| `LICENSE` | MIT |

## Quickstart

Requires Blood 0.0.26 or newer (`blood --version`).

```sh
cd src
blood check                  # type, ownership, effect, and service checks
blood test --engine vm       # 93 tests, deterministic scheduler, virtual time
```

The VM test run needs no Clang. It covers the lexer, parser errors, checker
accept/reject cases (including M2 generics, constraints, rows, grants,
parallel DAGs, and reference checks), evaluator semantics, tool contracts,
`verified` reports, `parallel`/`all`/`race`/`timeout`/`sequence` with virtual
time, modules and package linking, manifest and lock integrity, tool JSON
Schema snapshots, the declared-state registry, tool tests with stub
capabilities, the test runner, the CLI pure functions, the M2 package
commands, and all five M1 examples (checked, run, and compared with their
documented output).

### Run the CLI

The package entry is `tempo.main` (`src/cli.blood`). Native runs need Clang
16+ on `PATH`:

```sh
cd src
blood run tempo.main -- run ../examples/tool.tempo
blood run tempo.main -- check ../examples/tool.tempo
blood run tempo.main -- test ../examples/verify.tempo
blood run tempo.main -- help
```

On Windows the same commands work from PowerShell after installing Blood
0.0.26 and LLVM/Clang 16+; the exact setup, fallback paths, and
`$env:BLOOD_CC` hint are in `docs/01-research-blood.md` section 1.7.

CLI verbs:

| Command | Meaning |
| --- | --- |
| `tempo run <file|dir>` | Parse, check, and run a program or package; prints program output |
| `tempo check <file|dir>` | Parse and type-check a file or package |
| `tempo test <file|dir>` | Run `test` blocks in a file, a directory of `*.tempo` files, or a package |
| `tempo tool schema <file|dir> <tool>` | Print the JSON Schema for a tool declaration |
| `tempo pkg add <name> <source> [version]` | Add a dependency to `tempo.pkg` and refresh `tempo.lock` for path dependencies |
| `tempo pkg fetch` | Check package dependencies and verify `tempo.lock` |
| `tempo pkg lock` | Write `tempo.lock` for the package in the current directory |
| `tempo version` | Print `tempo 0.1.0` |
| `tempo help` | Print usage |

`tempo pkg add/fetch/lock` run in the package directory (the one with
`tempo.pkg`). `path:` dependencies are supported in M2; `github:` sources
parse and lock but fetching them fails with a clear `E_PKG` message.

Exit codes: 0 success, 1 unhandled failure or failing test, 2 usage, parse, or
check error. Diagnostics are plain text:
`path:line:col: error[CODE]: message`.

> Native build/run was not checked in this sandbox: Clang 16+ is not
> installed. `blood check` and `blood test --engine vm` pass; the native
> `tempo.main` entry compiles under `blood check` only.

### M2 package quickstart

`examples/package/` (same files as `tests/fixtures/pkg/`) is a typed,
multi-file package: `tempo.pkg` with a `path:` dependency and one grant
(`fs.read("docs/**")`), `tempo.lock`, `src/main.tempo` importing
`shared.calc` and declaring `tool format_total`, and `deps/shared/`. With a
native build:

```sh
cd src
blood run tempo.main -- check ../examples/package
blood run tempo.main -- run ../examples/package       # 42 USD, true
blood run tempo.main -- test ../examples/package      # 2 passed, [stubs: fs.read("docs/**")]
blood run tempo.main -- tool schema ../examples/package format_total
```

Remove the `grants` entry from `tempo.pkg` to see the capability check fail
before running with `error[E_CAP]`; change a file under `deps/shared/` to see
`error[E_LOCK]`. Both cases, plus package check/run/test/schema, lock
tampering, `pkg add/fetch/lock`, and the tool registry, are exercised on the
VM engine in `src/m2_cli_tests.blood` and the other `src/m2_*_tests.blood`
files. Fixtures and commands are described in `tests/README.md`.

## Examples

Each file states its exact output in its header; `blood test --engine vm` in
`src/` asserts that output byte for byte.

| File | Shows | Output |
| --- | --- | --- |
| `examples/tool.tempo` | `tool` with `requires`/`ensures`, default parameter, `test` blocks | `issue 42: Add retries (closed)`, `issue 7: Fix typo (open)`, `err(PreconditionFailed)` |
| `examples/parallel.tempo` | `race`, `timeout`, `parallel(limit:)`, `all`, `sequence` | owner from the faster race arm (`cache`), outcomes per parallel arm, `err(Timeout)` |
| `examples/agent.tempo` | M1 form of the coordinator: two investigations with `parallel`, `when ok/err` | `reports: 2` and one line per report |
| `examples/memory.tempo` | M1 form of the owner directory: `map`, durations, TTL expiry | stored keys, live owner, expired entry `none`, keys after `delete` |
| `examples/verify.tempo` | `verified` block, `.report.verified`/`.failed_step`, refused tool call | `merged: true`, `verified: true`, `refused: err(PreconditionFailed)`, `refused verified: false` |
| `examples/package/` | M2 package: multi-file modules, path dependency, lock, declared tool with JSON Schema, grants, tool tests with stub capabilities | `42 USD`, `true`, `2 passed, 0 failed, 2 total` |

`examples/agent.tempo`, `examples/memory.tempo`, and `examples/verify.tempo`
are written in M1 form: agent declarations, memory declarations, and `revise`
blocks are not in M1. The approved originals are in `docs/samples/`.

## A first look

```tempo
record Point { x: int, y: int, label: text = "p" }

enum Shape {
    Dot
    Circle(radius: int)
    Rect { w: int, h: int }
}

fn area(s: Shape) -> int {
    when s {
        Dot => 0,
        Circle(r) => 3 * r * r,
        Rect { w, h } => w * h,
    }
}

let xs = [3, 1, 2]
xs.push(9)
print(area(Rect { w: 4, h: 2 }))     # 8
print(xs)                            # [3, 1, 2, 9]

let evidence = parallel(limit: 2) {
    docs: fetch_docs(),
    logs: fetch_logs(),
}
print(evidence.logs)                 # ok(logs) or err(...)

let winner = race {
    slow: lookup_primary(),
    fast: lookup_cached(),
} ?? fallback_owner
```

## What M2 adds

- **Static checker:** generic functions, tools, workflows, records, enums,
  and aliases with type-argument inference and explicit arguments; built-in
  constraints `Orderable`, `Textual`, `Equatable`, `Hashable` checked at
  instantiation; custom error enums and records in `Outcome`; `uses` rows
  with filter narrowing and `raises` row checking; package grant enforcement
  (`E_CAP` before a program runs); tool-test stub rows; parallel/`all`
  dependency graph validation and deterministic dataflow evaluation;
  memory/agent reference checks (`E_REF`).
- **Modules and imports:** `module a.b`, `import a.b as c`; pure linker in
  `src/modules.blood` merges files (and dependency modules) into one checked
  program. Missing modules, cycles, and unknown members fail with `E_MODULE`.
- **Packages:** `tempo.pkg` manifest (name, version, entry, dependencies,
  enabled tools, grants), `tempo.lock` with dependency fingerprints
  (`E_LOCK` on mismatch or missing lock), `tempo pkg add`, `tempo pkg fetch`,
  and `tempo pkg lock` with `path:` dependencies.
- **Tools:** JSON Schema generation from `tool` declarations
  (`tempo tool schema`, `E_TOOL` for invalid schemas), the declared-state
  registry with fingerprints and conflicting-version refusal, and
  `test tool "..."` tests that run with stub capabilities.
- **Benchmarks:** `src/bench_lib.blood` generates a corpus and
  `src/m2_bench_tests.blood` measures parse and check throughput. Measured
  numbers and method are in `docs/13-roadmap.md` under M2.
- **Diagnostics:** new codes `E_CAP`, `E_RAISE`, `E_CONSTRAINT`, `E_OUTCOME`,
  `E_REF`, `E_DAG`, `E_MODULE`, `E_PKG`, `E_LOCK`, `E_TOOL`, each with a
  failure test.

## What M3 adds

- Bytecode compiler and stack VM for pure constructs; other constructs fall
  back to the tree-walk evaluator, and `RunReport` says which engine ran.
- Deterministic scheduler (`src/runtime_sched.blood`) and evaluator support for
  `parallel(limit:)`, `all`, `race`, `timeout`, `sequence`, `tools`,
  `verified`, `spawn`/`await`/`cancel`/`with`, `Task<T>`, `any`, `fn` values.
- Capability engine (`src/runtime_caps.blood`): deny by default, single
  `cap_check`, attenuation, per-OS path normalization, static `E_CAP` and
  runtime re-check, audit log, and stdlib cap calls `fs.*`, `net.*`,
  `process.*`, `env.read`, `clock.now`, `random.next`, `secret.get`.
- Tool worker pool model (`src/runtime_workers.blood`), report/audit module
  (`src/runtime_report.blood`), memory engine (`src/runtime_memory.blood`).
- `examples/workflow/`: `race` + `parallel` + `timeout` + `verified` under
  scoped grants, run with `tempo run --report`.
- Tests: 136 on the Blood VM engine (43 M3 tests).

Now real on native builds (`tempo run`): `fs.*`, `process.run` (args, output,
deadline kill), `net.get/post` over TCP sockets, `spawn`/`await`/`cancel`
(child process + result file), and `examples/workflow` reads real `docs/**` and
runs `/bin/echo`. `src/runtime_workers_real.blood` runs real worker processes
with piped RPC, state gate, crash detect/replace, and timeout process-tree
kill (4 native tests in `src/m3_real_tests.blood`).

In M3 now also real: `memory` and `session memory` declarations parse, check and
run (`put`, `get`, `delete`/`remove`, `keys`/`query`), with TTL and policy checks
through the memory engine and capability engine; on native runs tool calls go to
a real worker process (in-process only when `TEMPO_INPROC_TOOLS=1`), with the
state gate and crash replacement; `spawn` cancel kills the task child's process
group and its children. `src/m3_bench_tests.blood` is in the repo. Table-kind field queries and memory backend path/namespace configuration were
completed in M4 (see above); still open: comparisons with other runtimes and
non-Linux native runs. Benchmark numbers are Linux x86_64 only.
See `docs/13-roadmap.md` M3 status and
`docs/06-parallel.md` §6.12.

## What M4 adds

- **On-disk registry.** `tempo tool register <path>` stores tool versions in
  `$TEMPO_REGISTRY_DIR/registry-v1.txt` (default `$HOME/.tempo/registry/`),
  with name, version, purpose, schemas, capabilities, tests, source, and a
  64-bit FNV-1a fingerprint. `tempo tool list [query]`, `tempo tool show
  <name> [version]`, `tempo tool schema <name>`, `tempo tool test [path]`,
  `tempo tool activate <name> <version>`, and `tempo tool call <name> <json>`
  work from the command line. Re-registering the same name+version with a
  different fingerprint fails with `E_TOOL`.
- **Invocation pipeline.** Input JSON is validated against the tool schema
  (`E_INPUT`), caller grants are checked (`E_CAP`), the tool runs in a
  worker (`E_PRE`/`E_POST`/`E_CRASH`/`E_TIMEOUT`), and the output is validated
  (`E_OUTPUT`). Invalid input and missing grants fail before a worker starts;
  precondition failure happens before the body runs.
- **Tool cards and workers.** Cards carry name, version, description, state,
  fingerprint, capabilities, declared tests, source, input schema, and output
  schema. Each tool version has a persistent worker process (file queue under
  `/tmp/tempo-m4-workers/<key>/`) reused across calls; a crashed or timed-out
  worker is killed and replaced on the next call.
- **Cross-project reuse.** A package can enable a tool from a dependency with
  `enabled_tools` and `grants`; missing grants fail with `E_CAP` before the
  program runs. Dependencies can use `github:owner/repo@tag`, cloned into
  `.tempo/pkg-cache/`. See `examples/toolpkg/` and `examples/tooluser/`.
- **MCP.** `tempo serve --mcp` reads JSON-RPC 2.0 lines on stdin and answers
  `initialize`, `notifications/initialized`, `ping`, `tools/list`, and
  `tools/call` for active registry tools. It answers after stdin closes (it is
  not yet streaming/interactive); only these methods are implemented.
- **Memory gaps fixed.** `kind table` supports `get`, `put`, `remove`,
  `put_if_absent`, `find(field: value, limit:)`, `list(limit:, after:)`,
  `count`, and `keys` using the typed record key. The file backend path and
  namespace prefix are configurable with `TEMPO_MEMORY_DIR` and
  `TEMPO_MEMORY_NS_PREFIX`.
- **Tests.** `src/m4_tests.blood` (6 VM/native unit tests: JSON, schema,
  registry versions/fingerprints/conflicts/activation, cards/grants, MCP
  builders, diagnostic codes) and `src/m4_real_tests.blood` (5 native tests:
  worker reuse/crash replacement and pipeline failures, MCP over stdio,
  cross-project tool package and denial, table memory config, tool bench).
  Full runs: 142 VM executed + 14 native-only refused (142 passed, 0 failed);
  99 native executed, 99 passed, 57 VM-fiber tests refused; `-k "m4 real"`
  5/5 passed; `-k "m4 unit"` 6/6 passed both engines.

Benchmarks (`tempo tool bench`, Linux x86_64, AMD Ryzen 7 3800X, 2 vCPUs,
Blood 0.0.26, commit `b050f7a7061e4dc5ab03a9135ead6a2f5b366a6e`) on the `add1` tool, ns/call:
registry lookup 511, schema validation 1971, in-process tool call 4474,
persistent worker call 8,122,681 (~8.1 ms), fresh worker call 14,937,164
(~14.9 ms), persistent/fresh ratio 1.83x faster. Numbers vary with host load.
See `docs/13-roadmap.md` M4 status. Not tested: Windows/macOS native builds,
interactive MCP, non-GitHub dependency hosts.

## What M1 covers

- **Grammar:** functions, tools, workflows, records (defaults), enums (unit,
  positional, named fields), `type` aliases, constants, `test` declarations,
  `let`/assignment/`if`/`else`/`when`/loops/`return`/`raise`/`verify`, text
  interpolation and raw strings, lists, records, field/index access, `?`, `??`,
  `is` patterns, `parallel`/`all`/`race`/`timeout`/`sequence`/`verified`.
- **Types:** static checker with local inference, nominal records, structural
  anonymous records, exhaustive `when`, tool calls typed as
  `Outcome<T, Fail>`, `.report` fields, error codes `E_LEX`, `E_PARSE`,
  `E_UNSUPPORTED`, `E_TYPE`, `E_NAME`, `E_ARITY`.
- **Evaluation:** checked 64-bit integer arithmetic (`ArithmeticError` on
  overflow and division by zero), text/list/map methods, `requires`/`ensures`,
  tool pipeline (`requires` -> body -> `ensures`), `verified` reports with
  duration and `failed_step`, structured failures (`Kind(message)`),
  `parallel`/`all`/`race`/`timeout`/`sequence` via `std.tasks` with a
  deterministic VM path.
- **Tests:** `src/lang_tests.blood` and `src/cli_tests.blood` (M1) plus
  `src/m2_*_tests.blood` (M2); 93 tests in total on the VM engine.

## Not in M2

Deferred from M2: `github:` dependency fetch (delivered in M4); `fn(...)` and
`Tool<In, Out>` types, `Task`, `Channel`, `Stream`, `any`; `spawn`, `cancel`,
`await`, `with`; `agent`, `memory`, `session`, `revise`, `task`
declarations (memory/agent references fail with `E_REF`); row checking of
`raise` statements; persistent registry, active tool versions, and worker
isolation (M4); bytecode VM and scheduler (M3); native binary build here (no
Clang); `tempo new`, `--json`, `--report`, `--seed`, `tempo doctor`.

M1 report fields `trace`, `checks`, and `capabilities_used` are empty lists;
`all` waits for every arm before raising the first declared failure (no
fail-fast cancellation); tools run inline; `text.len()` counts bytes.
`uint` and `bytes` are still carried as `int` and `text`. The full list of
doc gaps and M2 simplifications is in `docs/03-grammar.md` §3.5-3.6,
`docs/04-semantics.md` §4.13-4.14, `docs/05-types.md` §5.10-5.11, and
`docs/07-tools.md` §7.7.

## Try the proof

Requires Blood 0.0.26 or newer.

```sh
cd proof
blood check
blood test --engine vm
```

The stage 1 proof slice is unchanged and still passes its 14 tests on the VM
engine. See `proof/README.md` for what it covers.

## Docs

| File | Topic |
| --- | --- |
| `docs/01-research-blood.md` | What Blood can and cannot do, verified; toolchain here; Windows path |
| `docs/02-identity.md` | Name, principles, developer experience, relationship to Blood |
| `docs/03-grammar.md` | Full EBNF, lexical rules, proof subset, M1/M2 notes and doc gaps (§3.5, §3.6) |
| `docs/04-semantics.md` | Evaluation, errors, `Outcome`/`maybe`, `verify`/`verified`, `sequence`, M1/M2 notes (§4.13, §4.14) |
| `docs/05-types.md` | Static types, inference, contracts, effect clauses, M1/M2 checker status (§5.10, §5.11) |
| `docs/06-parallel.md` | `parallel`, `sequence`, `race`, `await`, `all`, `timeout`, cancellation, budgets |
| `docs/07-tools.md` | Tools as values: registry, validation, versions, tests, permissions, M2 notes (§7.7) |
| `docs/08-agents.md` | Agents, tasks, delegation, messages, lifecycle, result aggregation |
| `docs/09-memory.md` | Memory kinds, namespaces, TTL, access policy, storage backends |
| `docs/10-security.md` | Capability model, untrusted code, isolation, audit |
| `docs/11-runtime.md` | Architecture, PAL, diagnostics, stdlib, packages, performance method |
| `docs/12-platform.md` | Windows, Linux, macOS abstractions and distribution |
| `docs/13-roadmap.md` | Milestones M0-M8, risks, deliverables map |

## Roadmap in brief

- **M0 (done):** research, specs, samples, proof slice.
- **M1 (done):** walking skeleton: grammar, type checker, evaluator, `tempo run/check/test`.
- **M2 (done):** types, generics, rows/grants, modules, packages, declared tools and schema, benchmarks.
- **M3:** native runtime: parallel scheduler, budgets, cancellation, isolation.
- **M4:** tools and registry. **M5:** agents. **M6:** memory. **M7:** security hardening. **M8:** evolution and benchmarks.

Each milestone ends in a working language you can run; details and exit
criteria are in `docs/13-roadmap.md`.

## License

MIT. See `LICENSE`.
