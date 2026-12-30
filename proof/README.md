# Tempo proof slice (stage 1)

> M1 supersedes this slice: the full M1 language, checker, evaluator, and CLI
> now live in `src/` (see the root `README.md`). This proof stays unchanged as
> the stage 1 artifact and still passes its 14 tests.

The smallest working vertical slice of Tempo, written in Blood 0.0.26:
lexer, parser, tree-walking evaluator, and runner for the subset in
`docs/03-grammar.md` section 3.4. It proves the approach runs on Blood: a
hello script, and a parallel script with `race`, `parallel`, `all`,
`timeout`, and `sequence`, with real `std.tasks` scheduling.

## Files

| File | Role |
| --- | --- |
| `package.blood` | Blood package `tempo_proof` (entry `tempo.main`) |
| `tempo.blood` | Tokens, lexer, AST, parser, evaluator, `run_script`, `main` |
| `tempo_tests.blood` | 14 tests: examples, units, failures, virtual-time checks |
| `examples/hello.tempo` | Hello script (same text as in the tests) |
| `examples/parallel.tempo` | Parallel script (same text as in the tests) |

## Run it

```sh
cd proof
blood check                  # type, ownership, effect, and service checks
blood test --engine vm       # 14 tests, deterministic scheduler, virtual time
```

Native run (needs Clang 16+ on `PATH`; not available in the stage 1 sandbox):

```sh
blood run tempo.main -- examples/hello.tempo
blood run tempo.main -- examples/parallel.tempo
```

## Verified results

Run on 2026-12-29 in the stage 1 Linux x86-64 environment, Blood 0.0.26:

- `blood check` -> `ok: check`
- `blood test --engine vm` -> `picked=14 executed=14 passed=14 failed=0 refused=0`
- `examples/hello.tempo` -> prints `hello, agent`
- `examples/parallel.tempo` -> prints, in order:
  `docs+logs`, `ok(logs)`, `err(Timeout)`, `fast`.
  Virtual time used: 40 ms (5 ms race + 20 ms parallel + 15 ms timeout).
  Without cancellation and timeout the same script would take 140 ms
  (40 + 20 + 80). This is virtual time on Blood's deterministic VM engine,
  not a wall-clock benchmark.
- `parallel` arm output is buffered per arm and emitted in declaration
  order: `late` (20 ms) prints before `early` (5 ms) in the report.

The native `main` (reads a `.tempo` file, prints output lines, exits 0/1/2)
passes `blood check` only; it was not linked here because Clang 16+ is absent.
`docs/01-research-blood.md` section 1.7 gives the Windows build path.

## What the subset covers

- `fn` and `tool` declarations (typed parameters; clauses `uses`, `raises`,
  `requires`, `ensures`, `purpose`, `version` are parsed and recorded).
- Top-level `let` and expression statements, `let`, `if`/`else` (as an
  expression), `verify ... else raise ...`, `raise`, `return` at function top
  level, calls, recursion, builtins `print`, `sleep`, `len`, `str`.
- Numbers (64-bit, wrapping `+ - *`; `/ %` by zero is an error), booleans,
  text with escapes and `${...}` interpolation, lists, records, field access,
  indexing, `+ - * / %`, comparisons, `and`/`or`/`not`, `?` on Outcome values.
- `parallel { name: expr, ... }` and `parallel(limit: N) { ... }` through
  `std.tasks.for_n_bounded`; each field is an Outcome value.
- `all { name: expr, ... }`: all arms must succeed; the first failure raises.
- `race { a, b }`: exactly two arms through Blood's `race`; the loser is
  cancelled and joined.
- `timeout(ms) { ... }` through `with_timeout`; returns `ok(value)`,
  `err(Timeout)` as `Value.Late`, or `err(message)`.
- `sequence { ... }`: ordered steps; `?` inside stops the sequence and returns
  `err(message)`, without running later steps.

Anything else (`record`, `enum`, `when`, loops, agents, memory, `revise`,
`test`, `verified`, `with`, `spawn`/`await`/`cancel`, `is` patterns) is
rejected with `declaration '...' is not in the stage 1 proof subset` or a
parse error. Those are specified in `docs/` and scheduled in
`docs/13-roadmap.md`.

## Limits of this slice (on purpose)

- **No static type checker.** Values are dynamic; type errors surface as
  runtime errors in the report. The full type system is `docs/05-types.md`.
- **`?` needs an Outcome value.** A plain value under `?` is the runtime error
  `'?' needs an Outcome value`. `timeout` and `sequence` wrap their results;
  plain function calls do not.
- **`all` waits for every arm.** The proof's `all` raises the first failure
  (in declaration order) after the bounded pool finishes; it does not cancel
  the other arms early. The runtime spec requires fail-fast cancellation; that
  arrives with the scheduler in M3.
- **`parallel` limit is the worker count of `for_n_bounded`** (max 64 per
  Blood's guide). `limit` must be at least 1.
- **Errors leave partial output behind in one case.** Output printed before a
  failing top-level statement, `verify`, or `raise` is dropped from the
  report (`RunReport.output` is empty on failure). Output printed before a
  failed `sequence` step is also dropped.
- **`return` only works at the top level of a function body.** Inside a nested
  block it is the runtime error `'return' is only supported at the top level
  of a function body in this slice`.
- **Durations are milliseconds.** `us` and `ns` literals round down.
- **`len` of text counts bytes**, not characters.
- **Cancellation is cooperative.** `sleep` stops a cancelled arm, but code
  before the next cancel point still runs. Process isolation for tools and
  untrusted code is specified in `docs/10-security.md`, not built here.
- **`print` writes to the report buffer**, not to process stdout; only the
  native `main` writes lines to stdout.

## One Blood-level finding

Blood 0.0.26's VM linker rejects a function that calls itself inside its own
`fork`, `race`, `all`, or `for_n_bounded` closure:
`[solve] unsupported link: bad_callback`. The workaround here is the one-line
wrapper `eval_arm`: the `for_n_bounded` and `race` arms call `eval_arm`, and
`eval_arm` calls `eval_expr` directly. `eval_timeout_body` is the same pattern
for `with_timeout`. Blood's own `bench/scheduler-eval/README.md` records the
same limit. See `docs/01-research-blood.md` for the full finding.
