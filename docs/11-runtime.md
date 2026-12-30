# 11. Runtime and compiler architecture

One language, one runtime binary (`tempo`), built in Blood. Scripts compile to
an internal plan and run on a Tempo bytecode VM with a deterministic test
mode and a native worker pool.

## 11.1 Building blocks (Blood)

| Component | Blood pieces (0.0.26) | Notes |
| --- | --- | --- |
| Compiler binary | `blood build`, `@export`, C ABI | `tempo` CLI; compiler and runtime live in one binary for M1–M4 |
| Tasks and scheduling | `std.tasks` (`Tasks`, `PoolTasks`, `Deterministic`, `sleep`, `group`, `on_cancel`) | Work-stealing pool for real runs; deterministic fibers for tests |
| Synchronization | `std.sync` (`Channel`, `Mutex`, `Atomic`, `WaitFlag`, `select`) | Channels for mailboxes and worker RPC queues |
| Processes | `std.sys.Process`, `std.sys.Command`, `spawn_io`, `IoChild`, Job Objects / process groups | Tool worker pool, kill tree, scrubbed env |
| Files | `std.sys.Fs` with `Live`/`MemFs` layers, `AtomicFile`, `with_lock`, `read_text`, `write_atomic` | Capability-rooted FS layer, memory `file` backend |
| Sockets/DNS | `std.sys.Net`, `std.sys.Dns`, `Poll`/`Uring` | `net.*` capability layer |
| Time/random | `std.sys.Clock`, `std.rand`, `std.tasks.SimClock`, `std.sys.Random.Fixed` | Virtual clock in tests |
| Hashing | `std.SecureMap`, `pkg/hash` (BLAKE3) | Keyed maps for untrusted keys; fingerprints (integrity use only) |
| Serialization | `std.json`, `bind.Pack` | Reports, schemas, memory files, worker RPC |
| Storage | `pkg/kv` (SST v4), `pkg/bsqlite` (SQLite file format) | Optional memory backends |
| Protocols | `pkg/mcp`, `pkg/jsonrpc` | `tempo serve --mcp`, JSON-RPC worker protocol |
| Testing | `blood test` VM engine, `std.test`, `pkg/verify` model selection | Deterministic scheduler tests without Clang |

## 11.2 Compilation pipeline

1. **Load:** parse `tempo.pkg`, build the module graph, load all modules.
2. **Parse:** every module to an AST with byte spans; errors are collected and
   reported as JSON diagnostics with source snippets.
3. **Resolve:** names, imports, modules, `agent`/`memory`/`tool` references,
   registry lookups, generic instantiation.
4. **Check:** types (`05-types.md`), capability rows (`uses`, `raises`),
   parallel dependency graphs (cycle detection, bounded limits), `revise`
   structure, `with` layer rules, `validate` exhaustiveness.
5. **Lower:** records, enums, `when`, `for`, string interpolation, `?`/`??`,
   `parallel` arms, defaults, destructuring become a small core IR (core
   language: functions, closures by reference, blocks, `if`, `return`,
   calls, field/index access, records/enums, lists/maps, primitive ops). The
   core is the M4 subset defined in `03-grammar.md`.
6. **Plan:** each function/tool/workflow becomes a **Plan** (vertex/level list)
   executed by the Plan VM; source line table kept for diagnostics.
7. **Execute:** `tempo run` executes the entry plan; `tempo test` executes
   test plans on the deterministic engine through the same Plan VM.

Diagnostics are stable JSON: `{ code, severity, message, file, span, notes }`,
where `code` is a stable identifier such as `TEMPO_TYPE_MISMATCH`,
`TEMPO_PARALLEL_CYCLE`, `TEMPO_USES_VIOLATION`, `TEMPO_LAYER_FORBIDDEN`.

## 11.3 Plan VM (core execution)

- A Plan is an immutable array of vertices (the same shape Blood's compiler
  uses): literals, local/upvalue access, calls, primitives, branches, loops,
  record/enum construction, field access, closures, resource-management
  vertices, fences.
- The VM is a loop over vertices with a frame stack, value slots, and an
  explicit unwind table for failure edges. Records/enums are heap-allocated
  in the runtime heap (with generated drop functions), so `record`/`enum`
  ownership rules are uniform.
- Each Plan carries: source line table, local count, parameter count, closure
  shape, effect row (capabilities, failures), and a parallel plan for scopes
  that contain combinators.
- **Reference counting** for deterministic destruction of task, channel, and
  agent handles; cycles are not expected in language values (no mutable
  records/lists), but runtime handles use weak references where a cycle could
  form (agent ↔ task context).

## 11.4 Scheduler and structured concurrency engine

- **Scopes** form a tree matching the lexical structured scopes. Each scope
  owns: child scope list, task list, cancel token, deadline, budgets, and its
  output buffer.
- **Tasks** are resumable execution units (closure + captured snapshot +
  context). A task runs on the in-process pool (`PoolTasks`) or is parked on
  an await (channel, mailbox, timer, worker RPC).
- **Combinators** compile to scope plans: `parallel` creates a scope, arms as
  tasks with dependency gates, a bounded ready queue (`limit`), result slots
  that are `Outcome` cells; `all` is the same with fail-fast cancellation;
  `race` starts all arms and records the first completion into a shared
  result cell, cancelling the rest; `timeout` starts the body in a child scope
  with a if a deadline task fires first, it cancels the child, joins it, and
  reports `Timeout`.
- **Cancellation:** each scope has a cancel token; cancellation walks the
  subtree, marks tasks cancelled, wakes parked tasks, and runs `on_cancel`
  cleanup in child scopes first. Joining is explicit: a scope returns only
  once all descendants have completed or acknowledged cancellation.
- **Output buffering:** each scope has an output buffer; `parallel`/`all` flush
  in declaration order on join, `race` flushes the winner, `timeout` on
  success, top level immediately.
- **Deterministic engine:** the same scheduler over `std.tasks.Deterministic`
  fibers with `SimClock`. Ordering is deterministic: one runnable task steps
  at a time in a defined ready order; ties in `race` go to declaration order.
  Used by `tempo test` (and by Tempo's own runtime tests) so scheduling bugs
  reproduce exactly.
- **Native engine:** the same scheduler over `std.tasks.PoolTasks`. Wall clock,
  real I/O.

## 11.5 Capability engine and tool workers

- **Contexts:** an immutable value `{ atoms: map<atom, filter-set> }`. Created
  only by the CLI host from grants; narrowed by `with caps.narrow` and by
  tool `uses`. Checked statically (M2) and at every operation (PAL wrapper).
- **PAL:** one Blood service interface with `Live` and test layers
  (`01-research-blood.md` §12.2-style layout, defined in `12-platform.md`).
  Every OS call goes through it; tests use stub layers.
- **Tool workers:** pool of `spawn_io` child processes running the same
  `tempo` binary in `--tool-worker` mode. Parent and worker speak JSON-RPC
  over stdin/stdout (content-length framed, max message size enforced).
  Worker receives: tool fingerprint, validated input bytes, narrowed context
  summary, limits, deadline, secret references (not values where avoidable);
  parent receives: outcome, output bytes, trace spans, usage counters. Kill:
  process group (POSIX) or Job Object (Windows); replacement on next call.
- **Secrets:** host secret store in the parent process only. Values are
  resolved at the boundary and injected into the specific worker call
  (header/env), never written to worker command lines or logs.
- **Memory engine:** in-process per backend; file backend uses atomic writes
  and a lock file; TTL and policy checks in the engine (§9).

## 11.6 Standard library (v0 target)

Namespaces:

- `std` — `print`, `len`, `str`, `int`, `float`, `json.encode`, `json.decode`,
  `list.map/filter/fold/find/sort`, `map.get/keys/values/has`, `text.split`,
  `text.trim`, `text.replace`, `text.contains`, `math.min/max/abs`,
  `error.failure`, `sleep`.
- `caps` — `narrow(...)`, `current()`, `describe(ctx)`.
- `registry` — §7.2 registry operations (M2/M4).
- `fs` — `read_text`, `read_bytes`, `write_text`, `write_atomic`, `append`,
  `list`, `stat`, `remove`, `exists` (all capability-checked, rooted paths).
- `net` — `get(url, headers, insecure: false)`, `stub(...)` (tests only);
  `net.http` with method/body and streaming in M3+.
- `process` — `run(program, args, cwd, env)` (requires `process.launch`),
  `info()`.
- `env` — `get(name)` (requires `env` atom for that name).
- `secret` — `test(slot, value)` (tests only); real slots exist only as
  capability atoms, never as readable strings.
- `clock` — `now()`, `monotonic()`.
- `random` — `bytes(n)`, `int(lo, hi)`.
- `model` — `ask(prompt, output, limits)` (requires `model(...)`).
- `channel` — `new(capacity)`, `send`, `receive`, `try_send`, `close`.
- `result` — constructors/helpers for `Outcome` (`ok`, `err`, `unwrap`,
  `map`, `and_then`).

## 11.7 CLI (target surface, built milestone by milestone)

| Command | Milestone | Purpose |
| --- | --- | --- |
| `tempo run <file> [-- args]` | M1 | Run a script; flags: `--report <path>`, `--allow-*`, `--profile`, `--ask`, `--seed` |
| `tempo check [path]` | M1/M2 | Parse + check, JSON diagnostics |
| `tempo test [path]` | M1 | Run `test` blocks on the deterministic engine |
| `tempo new <name>` | M1 | Create a project (`tempo.pkg`, `src/main.tempo`, sample test) |
| `tempo trace last` | M3 | Print the last execution report |
| `tempo memory list|get|export` | M3/M5 | Inspect local memory backends |
| `tempo tool list|show|test|bench|schema` | M2/M4 | Registry operations |
| `tempo tool revise <name>` | M6 | Run a `revise` block in dry-run or execute gates |
| `tempo agent list|inspect` | M5 | Inspect declared agents and running instances |
| `tempo serve --mcp` | M4 | Serve enabled tools as MCP tools |
| `tempo pkg add|fetch|lock` | M2 | Package management |
| `tempo doctor` | M7 | Check toolchain, platform, and grants |

## 11.8 Repository layout (M1+)

```
repo/
  docs/            this specification
  examples/        syntax samples
  proof/           stage 1 Blood proof package
  src/             Tempo runtime and compiler in Blood (M1+)
    cli/           CLI entry, host grants, profiles
    compiler/      lexer, parser, resolver, checker, IR, plan builder
    vm/            Plan VM, values, heap, unwind
    scheduler/     scopes, tasks, combinators, cancellation
    caps/          capability contexts, PAL wrappers, checks
    registry/      tool registry, schemas, validation, gates
    memory/        memory engine and backends
    agents/        agent runtime, mailboxes, task context
    pal/           platform abstraction layer (Live layers per OS)
    std/           standard library
  tests/           unit, integration, failure-matrix tests
  bench/           benchmark suites
  tools/           scripts (install check, release packaging)
```

## 11.9 Testing strategy

- **VM tests** (`blood test --engine vm`): pure runtime logic, parser/checker
  fixtures, scheduler state machines on the deterministic engine, capability
  check logic with stub PAL layers. No Clang needed; runs in CI on Linux and
  Windows.
- **Native tests** (`blood test`): scheduler on `PoolTasks`, worker
  processes, filesystem and network PAL tests, CLI integration.
- **Failure matrix:** generated tests for every combinator × {ok, err,
  timeout, cancel} and every capability atom × {allowed, denied}.
- **Model checking:** Blood `pkg/verify` explores scheduler scope state
  machines (cancel/join/cleanup ordering) for all interleavings.
- **Determinism replay:** every integration test can run with `--seed N` on
  the deterministic engine and must produce byte-identical reports except
  timestamps/spans marked nondeterministic.
- **Proof package** (`proof/`): 14 tests covering the stage 1 lexer/parser/
  evaluator and combinators.

## 11.10 Roadmap tie-in

Milestones map to modules: M1 = `compiler/` (lexer, parser, evaluator-style
Plan VM), `cli/`, `std/` core; M2 = `compiler/checker`, `registry/` schemas,
package manager; M3 = `scheduler/`, `caps/`, `memory/` file+memory,
`pal/` Live layers, reports; M4 = `registry/`, tool workers, MCP; M5 =
`agents/`, workflows, memory table/session/migrations; M6 = `revise`, model
adapters; M7 = hardening, installers, docs.
