# Tempo

A scripting language engineered for AI agents: native primitives for parallel
work, tools, agent coordination, persistent memory, verified results, and
capability-scoped system access. Implemented in [Blood](https://github.com/anomalyco/blood).

Status: **M7 hardening, security review, and 0.1.0 release** on top of **M6 tool evolution, verification polish, and optional models**, **M5 workflows, agents, and durable memory**, **M4 tool system and on-disk registry**, **M3 runtime engine, scheduler, capabilities, workers (model), memory (model), and reports**, **M2 types, modules, packages, and tools as declarations**, and **M1 grammar/checker/evaluator**. The Blood package in `src/` contains the grammar, checker, evaluator,
modules, packages, tools registry and pipeline, workflow journal, agents,
durable memory (table/session, migrations, optimistic concurrency), MCP
server, gated tool revision (`revise` with tests/bench/verified/permissions/
review/canary gates, audit log, rollback), the `model.ask` adapter, `verified`
check reports, retry helpers, the `tempo doctor` toolchain check, the M7
security fixes, and the `tempo` CLI. M0 research, specs, the proof slice, and
the original syntax samples are still in `docs/` and `proof/`.

## Layout

| Path | What it is |
| --- | --- |
| `src/` | Blood package `tempo`: lexer, parser, checker, evaluator, modules, packages, tools, CLI, `doctor`, tests |
| `examples/` | Five runnable M1 programs (`tool`, `parallel`, `agent`, `memory`, `verify`), `package/` (M2), `toolpkg/` and `tooluser/` (M4), `m5/` (M5 workflow + agents + durable memory), `m6/` (M6 revise + rollback + model.ask) |
| `tests/` | Fixtures for checker accept/reject cases, packages, and tool schema snapshots |
| `docs/` | 14 spec and review documents (grammar, semantics, types, parallel, tools, agents, memory, security, runtime, platform, roadmap, M7 security review) plus `CHANGELOG.md` |
| `docs/samples/` | The five original stage 1 syntax samples, unchanged (target design for M2+) |
| `proof/` | Stage 1 proof slice with its own 14 tests (still green) |
| `site/` | Small static documentation site, deployed to GitHub Pages at https://nom-nom-hub.github.io/tempo/ |
| `.github/workflows/` | CI matrix (Linux, macOS arm64, Windows), docs site publish, and `v*` release archives |
| `LICENSE` | MIT |

## Install 0.1.0

Prebuilt archives contain the native `tempo` binary:

```sh
# Linux x86-64
mkdir -p ~/.local/bin && curl -fsSL https://github.com/Nom-nom-hub/tempo/releases/download/v0.1.0/tempo-0.1.0-linux-x86_64.tar.gz | tar -xz -C ~/.local/bin
# macOS arm64
mkdir -p ~/.local/bin && curl -fsSL https://github.com/Nom-nom-hub/tempo/releases/download/v0.1.0/tempo-0.1.0-macos-arm64.tar.gz | tar -xz -C ~/.local/bin
# Windows x86-64 (PowerShell)
Invoke-WebRequest https://github.com/Nom-nom-hub/tempo/releases/download/v0.1.0/tempo-0.1.0-windows-x86_64.zip -OutFile "$env:TEMP\tempo.zip"; Expand-Archive "$env:TEMP\tempo.zip" -DestinationPath "$env:USERPROFILE\bin" -Force
```
Put `~/.local/bin` or `%USERPROFILE%\bin` on `PATH`. Release notes are in `docs/CHANGELOG.md`; the docs site is https://nom-nom-hub.github.io/tempo/.

## Quickstart

Requires Blood 0.0.26 or newer (`blood --version`).

```sh
cd src
blood check                  # type, ownership, effect, and service checks
blood test --engine vm       # 202 picked, 170 executed, 170 passed, 32 refused
blood test --engine native   # with Clang 16+: 202 picked, 145 executed, 145 passed, 57 refused
```

The VM test run needs no Clang. It covers the lexer, parser errors, checker
accept/reject cases, evaluator semantics, tool contracts, `verified` reports,
`parallel`/`all`/`race`/`timeout`/`sequence` with virtual time, modules and
package linking, manifest and lock integrity, tool JSON Schema snapshots,
the declared-state registry and pipeline, tool tests with stub capabilities,
the test runner, CLI pure functions, packages, M4 tools/MCP builders, M5
workflow/agent/mailbox/memory unit tests, M6 revise-gate/model/retry unit
tests, M7 doctor and security unit tests, and all five M1 examples (checked,
run, and compared with their documented output). The native run adds real
files, locks, workers, workflow kill/resume, durable memory migrations and
concurrency, inspect commands, live MCP streaming, M6 revise/approve/canary/
rollback with audit, candidate memory isolation, the M7 security tests, and
`tempo doctor`.

### Run the CLI

The package entry is `tempo.main` (`src/cli.blood`). Native runs need Clang
16+ on `PATH`:

```sh
cd src
blood run tempo.main -- run ../examples/tool.tempo
blood run tempo.main -- check ../examples/tool.tempo
blood run tempo.main -- test ../examples/verify.tempo
blood run tempo.main -- doctor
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
| `tempo doctor` | Check Blood version, Clang, native build path, registry health, memory store writability, and model provider configuration; exits 1 on a failed required check |
| `tempo test <file|dir>` | Run `test` blocks in a file, a directory of `*.tempo` files, or a package |
| `tempo tool schema <file|dir> <tool>` | Print the JSON Schema for a tool declaration |
| `tempo tool register|list|show|activate|call|test|bench|schema` | M4 registry, pipeline, test, benchmark, and schema commands |
| `tempo tool revise <name> [--dry-run] [--candidate <label>] [path]` | M6: run revise gates (promote/reject/audit/rollback arming) or print what would run with `--dry-run` |
| `tempo tool approve <name> <version> <reviewer> [reason]` | M6: record a review approval bound to name, version, and fingerprint |
| `tempo tool canary <name> <ok|fail|unverified|latency:ms>` | M6: record a canary signal and roll back if the armed condition triggers |
| `tempo serve --mcp` | MCP JSON-RPC 2.0 server on stdin/stdout, answering per line (live streaming since M5) |
| `tempo workflow list` / `tempo workflow show <name>` | Inspect workflow journal runs and committed steps |
| `tempo memory list` / `tempo memory show <namespace>` | Inspect real durable memory namespaces, entries, and versions |
| `tempo agent list` / `tempo agent show <name>` | Inspect agent instances, state, budgets, and mailbox depth |
| `tempo m5-bench` | Run the M5 benchmarks (native build) |
| `tempo m6-bench` | Run the M6 benchmarks: gate evaluation and model wrapper overhead (native build) |
| `tempo pkg add <name> <source> [version]` | Add a dependency to `tempo.pkg` and refresh `tempo.lock` for path dependencies |
| `tempo pkg fetch` | Check package dependencies and verify `tempo.lock` |
| `tempo pkg lock` | Write `tempo.lock` for the package in the current directory |
| `tempo version` | Print `tempo 0.1.0` |
| `tempo help` | Print usage |

`tempo pkg add/fetch/lock` run in the package directory (the one with
`tempo.pkg`). `path:` and `github:owner/repo@tag` dependencies are fetched;
M7 validates repository and tag names and passes them to `git` without a
shell.

Exit codes: 0 success, 1 unhandled failure or failing test, 2 usage, parse, or
check error. Diagnostics are plain text:
`path:line:col: error[CODE]: message`.

The GitHub Actions matrix runs `blood check`, the VM suite, the native
build, and the native suite on Ubuntu (Linux x86-64), macOS 15 (arm64), and
Windows Server 2025 (x86-64). All three legs pass with zero failed tests.
Windows has one skipped native test (task cancellation): task start and cancel
call `/bin/sh` with POSIX `ps` and `kill`, so they need a POSIX shell and task
cancellation does not kill a process group on Windows yet. The detail is in
`docs/12-platform.md`. The Windows build was tested only on a GitHub-hosted
runner, not on a physical Windows machine. To build or test on Windows,
install Blood 0.0.26 and Clang 16+ (LLVM) and set `BLOOD_CC=clang` if Clang
is not on `PATH`.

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
| `examples/m5/` | M5 coordinator workflow: two agent instances in parallel, mailbox message, table + session memory writes, budget stop, stale write, policy denial | `gather`/`first_ok` lines, session memory confirmations, budget `Limit` error, `Conflict(stale write: ...)`, `result: ok(coordinator finished m5)` |
| `examples/m6/` | M6 gated tool evolution: trusted `classify` plus good/bad candidates, revise gates, review approval, canary rollback, agent calling the checked tool and `model.ask`, retry helper, verified report | `agent: trusted/ok/1`, `retry: ok:ok`, `verified: true`, `checks:` with named `verify@...` entries; CLI demo promotes `2.0.0-rc.2` then rolls back to `1.0.0` |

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
  `tools/call` for active registry tools. M4 answered after stdin closed; M5
  makes it answer each request as it arrives (live streaming); only these
  methods are implemented.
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

## What M7 adds

- **Security review.** Claim-by-claim review of `docs/10-security.md` in `docs/14-security-review.md`. Fixed findings: symlink escape from a granted filesystem root (F1), `fs.delete` authorized as `fs.write` (F2), MCP `tools/call` using the tool's own `uses` as caller grants (F3), unbounded MCP request lines (F4, now capped at 1,048,576 bytes with a JSON-RPC error and exit 1), shell injection in `github:` dependency fetch (F5), and `process.run` inheriting the full environment (F6, now `PATH` only). Real host call sites now pick path rules from the current target OS (P1). `pkg/tls` is not imported or used; no TLS transport exists. Open items O1–O11 (no HTTPS/DNS/redirects, no OS confinement, missing resource caps, stub secrets, FNV-1a fingerprints, in-memory audit log, CLI `tool call` default grants, path case handling, no grant files/profiles, fake-only model provider, unlocked registry state) are listed with mitigations in `docs/14-security-review.md` §14.4.
- **`tempo doctor`.** Six one-line checks with pass/fail and a next step when a check fails: Blood version (0.0.26+), Clang, native build path (`src/package.blood`, entry `tempo.main`), registry health, memory store writability, and model provider configuration. It exits 1 on a failed required check. Real output on the Linux test host:

  ```
  [PASS] blood: blood 0.0.26 (#9278c48e, store vintage #33f2e756)
  [PASS] clang: /tmp/zigbin/clang: clang version 22.1.8
  [PASS] native: build path ok: src/package.blood, entry tempo.main
  [PASS] registry: not created yet (/workspace/homes/a8b661c8b75cb683cb72b080/.tempo/registry/registry-v1.txt)
  [PASS] memory: writable (/tmp/tempo-m3-memory)
  [PASS] model: local fake provider ready; remote off
  ```
- **Cross-platform CI.** GitHub Actions run [`52778045756`](https://github.com/Nom-nom-hub/tempo/actions/runs/52778045756) on commit `18278092145f37d6327cc08464b9000f045945f0`: all three legs (Ubuntu, macOS 15, Windows Server 2025) pass `blood check`, the VM suite (202 picked, 170 passed; Windows 201 picked, 170 passed, 1 skipped), the native build (`tempo 0.1.0`), and the native suite with zero failed tests (Linux/macOS 202 picked, 145 passed, 57 refused; Windows 201 picked, 144 passed, 1 skipped, 57 refused). The 31 former Windows native failures were POSIX-only test fixtures; 30 were rewritten and pass, and 1 (task cancellation) is skipped because task start and cancel use POSIX `/bin/sh`, `ps`, and `kill` and task cancellation does not kill a process group on Windows yet (`docs/12-platform.md` §12.4.1). Portable kill scripts (`ps -A`, `ps -o stat=` zombie fallback) and `path_os_current()` fixed the macOS native leg. The M5 mailbox receive releases the shared state lock between polls instead of holding it for the whole wait. The M4 persistent-worker test cleans only its own worker directories, so the native suite does not race on `/tmp/tempo-m4-workers`.
- **Release 0.1.0.** `tempo version` prints `tempo 0.1.0`. `docs/CHANGELOG.md` has the milestone history. Tag `v0.1.0` builds `tempo-0.1.0-linux-x86_64.tar.gz`, `tempo-0.1.0-macos-arm64.tar.gz`, and `tempo-0.1.0-windows-x86_64.zip` (plus `.sha256` files) in `.github/workflows/release.yml` and attaches them to the GitHub release. Docs site: https://nom-nom-hub.github.io/tempo/.
- **Tests.** 4 VM unit tests (`src/m7_tests.blood`) and 7 native tests (`src/m7_real_tests.blood`) cover the fixes and `tempo doctor`. Full runs: VM 202 picked, 170 executed, 170 passed, 0 failed, 32 refused; native 202 picked, 145 executed, 145 passed, 0 failed, 57 refused.
- **Benchmarks.** Medians of three interleaved runs on the Linux x86-64 host (AMD Ryzen 7 3800X, 2 vCPUs, 3.8 GiB RAM, Blood 0.0.26, Clang 22.1.8), before `4c3760aa` vs after the security fixes `1bd7b2cb` (benchmark code unchanged by later M7 fixes):

  | Metric (`tempo m6-bench`) | Before (ns) | After (ns) |
  | --- | ---: | ---: |
  | Gate expression evaluation | 737 | 768 |
  | Model validation | 2472 | 2482 |
  | `Outcome` construction | 2602 | 2604 |
  | Model wrapper overhead | 5084 | 5086 |
  | Fake provider synthesis | 1830 | 1849 |
  | Model call total | 6925 | 6936 |

  `tempo tool bench` medians before → after: registry lookup 374 → 355 ns, schema validation 1339 → 1349 ns, in-process tool call 4627 → 4582 ns; worker timings on the shared VM were noisy (persistent ~9.7 ms → ~7.2 ms, fresh ~11.2 ms → ~10.5 ms). Method and CI details are in `docs/13-roadmap.md` M7 status.
- **Not tested / limits.** No physical Windows machine, no macOS machine outside the GitHub runner, and no real local model provider (fake local provider only). Open security items O1–O11 remain open; see `docs/14-security-review.md`.

## What M6 adds

- **Gated tool evolution (`revise`).** `revise <tool> { candidate ... from "..." as <version>; gate ...; promote ... when ...; else keep current; rollback to ... when canary("...").metric op n }` is parsed, checked (`E_REVISE`), and run by `tempo tool revise <name> [--dry-run] [--candidate <label>] [path]`. Gates for `tests`, `bench`, `verified`, `permissions(...) within permissions(...)`, `review_approved`, and `canary` evaluate on real evidence: `tests`/`verified` run the candidate's named suite in a child `tempo m6-suite` process, `bench` measures the candidate sandboxed worker against the trusted worker pipeline (warmup + 5 wall-time samples), `permissions` compares declared `uses`, `review_approved` reads an approval bound to name, version, and fingerprint written by `tempo tool approve <name> <version> <reviewer> [reason]`, and `canary` reads signals recorded by `tempo tool canary <name> ok|fail|unverified|latency:<ms>`. `--dry-run` prints candidate, gates, promote/rollback lines and writes nothing.
- **Candidate isolation.** Candidate suites run with `TEMPO_MEMORY_DIR`, `TEMPO_STATE_DIR`, and `TEMPO_M4_FS_ROOT` set to `<registry>/candidates/<tool>/<version>/{mem,state,fs}`, `TEMPO_WORKFLOW_RUN=candidate`, and empty grants; candidate bench/execution uses separate worker directories under `/tmp/tempo-m6-cand-workers/`. A candidate cannot read production memory (native test writes a production value and proves the candidate suite sees `isolated`, with the value absent from the candidate sandbox and still in production memory).
- **Promotion, rejection, rollback, audit.** A failed gate writes a `rejected` audit JSON line with the gate results, bench numbers, schema diff, and reason, leaves the trusted active version unchanged, and exits 1. A candidate that passes every gate and the `promote ... when` expression is activated and writes a `promoted` audit line; rollback is armed in `<registry>/revise-state.txt`. A canary signal that makes the rollback condition true switches the active version back to the trusted version, writes `rolled_back` (so the log shows both moves), and clears the armed line.
- **Verification polish.** `verified` reports now fill `checks`: each `verify` appears as `verify@L<line>:C<col>`, each tool call as `tool:<name>`, with `passed` true/false; on failure the first check at the failed line is marked false. `retry(attempts:, backoff:, base:, on:) { ... }` retries failed `Outcome`/thrown failures as an `Outcome`; helpers `retry_delay(attempt, backoff, base) -> duration` and `is_retryable(x) -> bool` are callable from Tempo programs.
- **Model adapter.** `model.ask(prompt, output: TypeName [, provider: "local" | "remote:..."])` uses the local provider by default; the fake local provider (deterministic answer derived from the output type, or `TEMPO_FAKE_MODEL_OUTPUT`) is the only provider tested here (no real local model endpoint was reachable). The answer is parsed and validated against the output record/enum/schema before the program receives it; invalid JSON, missing/unknown fields, or wrong types return `Err(InvalidOutput(...))` and never reach the program. Remote providers need `model.use` in `uses`/package grants (checked as `E_MODEL`) and a non-empty `TEMPO_MODEL_SECRET`; without them the call returns `Err(Denied)`, and remote transport is not implemented (with the secret, a `TEMPO_FAKE_MODEL_OUTPUT` answer is validated, otherwise `Err(Unavailable(... no endpoint configured))`). Agent `model "local:fake"` / `"remote:..."` declarations are checked; remote agents without `uses model.use` fail `E_MODEL`.
- **Example and tests.** `examples/m6/` has a trusted `classify` v1.0.0 tool, good and bad candidates under `candidates/` (excluded from the package source walk), two `revise` blocks, a `retry` helper, a `verified` report, and an agent task that calls the checked tool and `model.ask` (`agent: trusted/ok/1`). `src/m6_tests.blood` has 11 VM/native unit tests and `src/m6_real_tests.blood` has 6 native tests. New diagnostic codes: `E_REVISE`, `E_MODEL`, each with failure tests. Full runs: VM 191 picked, 166 executed, 166 passed, 0 failed, 25 refused; native 191 picked, 134 executed, 134 passed, 0 failed, 57 refused; `-k "m6 unit"` 11/11; `-k "m6 real"` 6/6.
- **Benchmarks** (`tempo m6-bench`, code commit `ed322558c7f64ed0d25f0d415fb500ba9a4eed6f`, Linux x86_64, AMD Ryzen 7 3800X, 2 vCPUs, 3.8 GiB RAM, Blood 0.0.26, Clang 22.1.8, three runs): gate expression evaluation 0.86–1.23 µs/gate; model wrapper overhead (JSON/schema validation + `Outcome` construction, excluding fake provider answer synthesis) 6.47–7.19 µs/call (validate 3.24–3.66 µs + outcome 3.11–3.53 µs); fake provider answer synthesis 2.22–2.44 µs; total 8.72–9.50 µs. Method and table are in `docs/13-roadmap.md` M6 status.
- **Limits.** No Windows/macOS native test here; registry-backed `revise`/`approve`/`canary` run on the native build (VM tests cover pure gate/model/retry logic and the example runs on the VM engine). Only the fake local provider is exercised; no real local model was reachable at `127.0.0.1:11434` and no remote transport exists. Multiple `revise` blocks are supported, and one candidate per run is selected with `--candidate` (default: first); the package source walk skips `candidates/`. Details: `docs/07-tools.md` §7.10, `docs/08-agents.md` §8.9, `docs/11-runtime.md` M6 notes.

## What M5 adds

- **Workflow journal and resume.** `step <name> { ... }` in a `workflow`
  commits to `<state_dir>/journal-<run>.txt`. A killed run resumes on the
  next `tempo run` from the last committed step and does not repeat committed
  steps. `tempo workflow list` and `tempo workflow show <name>` read it.
- **Agents.** `agent` declarations with `task`/`fn` members; instances via
  `start(name:, steps:)`, `status()`, `stop()`; synchronous task calls that
  return `Task` records and can delegate to another agent; FIFO file-backed
  mailboxes (`send`, `receive(duration)`, `mailbox_post`, `mailbox_take`);
  shared context (`ctx_set`, `ctx_get`); step budget that stops the instance
  with `Err(Limit(... budget exhausted ...))`; `gather` and `first_ok`
  aggregation. `tempo agent list` and `tempo agent show <name>` read state.
- **Durable memory.** Table and session memory on the locked file backend;
  `version N` and forward recorded `migrate A -> B { add|set ... = literal |
  remove ... }` (`E_MIGRATE` checks, `.meta`/`.migrations` sidecars);
  `put_if_version(value, version: int) -> Outcome<unit, Failure>` with
  `version_of(key)` refusing stale writes with `Conflict(stale write: key
  '...' expected version N)`; newer stored schema refused with `Conflict`;
  session namespace `session_<run>_<ns>`; `tempo memory list` and `tempo
  memory show <namespace>` read the real state.
- **Live MCP.** `tempo serve --mcp` now answers each newline-terminated
  request immediately instead of buffering until stdin closes.
- **Example and tests.** `examples/m5/` runs the full coordinator scenario
  (two parallel workers, mailbox message, table + session writes, budget stop,
  stale write, policy denial). `src/m5_tests.blood` has 13 unit tests and
  `src/m5_real_tests.blood` has 5 native tests (including forced kill and
  resume, migrations, optimistic concurrency, inspect, live MCP). New
  diagnostic codes `E_AGENT`, `E_WORKFLOW`, `E_MIGRATE`. Full runs: VM 155
  executed, 155 passed, 0 failed, 19 refused; native 117 executed, 117 passed,
  0 failed, 57 refused; `-k "m5 unit"` 13/13; `-k "m5 real"` 5/5.
- **Benchmarks** (`tempo m5-bench`, code commit
  `8fa69b7de656b999e200a371e1640f32be5be4a4`, Linux x86_64, AMD Ryzen 7
  3800X, 2 vCPUs, Blood 0.0.26, three runs): agent start+await cycle
  14.3–20.5 ms/instance; `gather` + `first_ok` over 100 tasks 0.46–0.65 ms;
  mailbox 6.0–9.5 ms/message (105–166 msg/s); file memory put 1.97–10.57 ms,
  get 2.48–5.46 ms; in-memory memory put 16–21 µs, get 17–22 µs. Method and
  table are in `docs/13-roadmap.md` M5 status.
- **Limits.** No Windows/macOS native test here; VM engine keeps a stub host
  (real effects need native); `kv`/`sqlite`/`remote` memory backends, model
  providers, agent drain/cancel/wall budgets, and migration value types beyond
  JSON text literals are not implemented yet. Details: `docs/08-agents.md`
  §8.9, `docs/09-memory.md` §9.7, `docs/11-runtime.md` M5 notes.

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

M1 report `trace` and `capabilities_used` remain empty lists; since M6 `checks` lists named `verify@L<line>:C<col>` and `tool:<name>` entries with `passed`;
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
| `docs/14-security-review.md` | M7 claim-by-claim security review: checked, fixed, open items |
| `docs/CHANGELOG.md` | Milestone history and 0.1.0 release notes |

## Roadmap in brief

- **M0 (done):** research, specs, samples, proof slice.
- **M1 (done):** walking skeleton: grammar, type checker, evaluator, `tempo run/check/test`.
- **M2 (done):** types, generics, rows/grants, modules, packages, declared tools and schema, benchmarks.
- **M3 (done):** native runtime: parallel scheduler, budgets, cancellation, isolation.
- **M4 (done):** tools, registry, tool pipeline, MCP endpoint.
- **M5 (done):** workflows with journal/resume, agents, durable memory (session, table migrations, optimistic concurrency), inspect commands, live MCP.
- **M6 (done):** tool evolution (`revise` with gates, isolation, audit, rollback), verification polish (`verified` checks, retry helpers), optional model adapter.
- **M7 (done):** security hardening, `tempo doctor`, cross-platform CI matrix, docs site, and 0.1.0 release archives.
- **M8 (next):** evolution and benchmarks.

Each milestone ends in a working language you can run; details and exit
criteria are in `docs/13-roadmap.md`.

## License

MIT. See `LICENSE`.
