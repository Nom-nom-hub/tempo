# Tempo

A scripting language engineered for AI agents: native primitives for parallel
work, tools, agent coordination, persistent memory, verified results, and
capability-scoped system access. Implemented in [Blood](https://github.com/anomalyco/blood).

Status: **M1 walking skeleton** (first usable Tempo). The Blood package in
`src/` contains the M1 grammar, type checker, evaluator, and the `tempo` CLI
(`run`, `check`, `test`, `version`, `help`). M0 research, specs, the proof
slice, and the original syntax samples are still in `docs/` and `proof/`.

## Layout

| Path | What it is |
| --- | --- |
| `src/` | Blood package `tempo`: lexer, parser, checker, evaluator, CLI, tests |
| `examples/` | Five runnable M1 programs: `tool`, `parallel`, `agent`, `memory`, `verify` |
| `docs/` | 13 spec documents (grammar, semantics, types, parallel, tools, agents, memory, security, runtime, platform, roadmap) |
| `docs/samples/` | The five original stage 1 syntax samples, unchanged (target design for M2+) |
| `proof/` | Stage 1 proof slice with its own 14 tests (still green) |
| `LICENSE` | MIT |

## Quickstart

Requires Blood 0.0.26 or newer (`blood --version`).

```sh
cd src
blood check                  # type, ownership, effect, and service checks
blood test --engine vm       # 29 tests, deterministic scheduler, virtual time
```

The VM test run needs no Clang. It covers the lexer, parser errors, checker
accept/reject cases, evaluator semantics, tool contracts, `verified` reports,
`parallel`/`all`/`race`/`timeout`/`sequence` with virtual time, the test
runner, the CLI pure functions, and all five examples (checked, run, and
compared with their documented output).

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
| `tempo run <file>` | Parse, check, and run a program; prints program output |
| `tempo check <file>` | Parse and type-check a file |
| `tempo test <path>` | Run `test` blocks in a file, or in every `*.tempo` file under a directory |
| `tempo version` | Print `tempo 0.1.0` |
| `tempo help` | Print usage |

Exit codes: 0 success, 1 unhandled failure or failing test, 2 usage, parse, or
check error. Diagnostics are plain text:
`path:line:col: error[CODE]: message`.

> Native build/run was not checked in this sandbox: Clang 16+ is not
> installed. `blood check` and `blood test --engine vm` pass; the native
> `tempo.main` entry compiles under `blood check` only.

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
- **Tests:** `src/lang_tests.blood` and `src/cli_tests.blood` (29 tests).

## Not in M1

Deferred to later milestones (rejected with `E_UNSUPPORTED` where parsed):
modules and imports; packages; generics; `spawn`/`await`/`cancel`/`with`;
`agent`, `memory`, `session`, `revise`, `task` declarations; static
`uses`/`raises` rows and capability enforcement; tool registry and worker
isolation; real `std.sys`-backed CLI runs (compiled, not linked here);
`tempo new`, `--json`, `--report`, `--seed`, `tempo doctor`.

M1 report fields `trace`, `checks`, and `capabilities_used` are empty lists;
`all` waits for every arm before raising the first declared failure (no
fail-fast cancellation); tools run inline; `text.len()` counts bytes. The full
list of doc gaps found while implementing is in `docs/03-grammar.md` §3.5 and
`docs/04-semantics.md` §4.13.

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
| `docs/03-grammar.md` | Full EBNF, lexical rules, proof subset, M1 notes and doc gaps (§3.5) |
| `docs/04-semantics.md` | Evaluation, errors, `Outcome`/`maybe`, `verify`/`verified`, `sequence`, M1 notes (§4.13) |
| `docs/05-types.md` | Static types, inference, contracts, effect clauses, M1 checker status (§5.10) |
| `docs/06-parallel.md` | `parallel`, `sequence`, `race`, `await`, `all`, `timeout`, cancellation, budgets |
| `docs/07-tools.md` | Tools as values: registry, validation, versions, tests, permissions |
| `docs/08-agents.md` | Agents, tasks, delegation, messages, lifecycle, result aggregation |
| `docs/09-memory.md` | Memory kinds, namespaces, TTL, access policy, storage backends |
| `docs/10-security.md` | Capability model, untrusted code, isolation, audit |
| `docs/11-runtime.md` | Architecture, PAL, diagnostics, stdlib, packages, performance method |
| `docs/12-platform.md` | Windows, Linux, macOS abstractions and distribution |
| `docs/13-roadmap.md` | Milestones M0-M8, risks, deliverables map |

## Roadmap in brief

- **M0 (done):** research, specs, samples, proof slice.
- **M1 (done):** walking skeleton: grammar, type checker, evaluator, `tempo run/check/test`.
- **M2:** types, contracts, modules, packages, stdlib v0.
- **M3:** native runtime: parallel scheduler, budgets, cancellation, isolation.
- **M4:** tools and registry. **M5:** agents. **M6:** memory. **M7:** security hardening. **M8:** evolution and benchmarks.

Each milestone ends in a working language you can run; details and exit
criteria are in `docs/13-roadmap.md`.

## License

MIT. See `LICENSE`.
