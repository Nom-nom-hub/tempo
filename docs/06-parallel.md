# 6. Parallel model

Parallel work is a language feature of Tempo, not a library. Functions, tools,
workflows, and agent tasks are all callables; the same combinators run over
all of them.

## 6.1 The primitives at a glance

| Form | What starts | What it returns | On failure | On return |
| --- | --- | --- | --- | --- |
| `parallel(limit: N) { a: A, b: B }` | every arm whose dependencies are ready, at most `N` at a time | record `{ a: Outcome<A, Failure>, b: Outcome<B, Failure> }` | failures stay local to each arm | waits for all arms |
| `all { a: A, b: B }` | same dataflow rules | record `{ a: A, b: B }` | first failure cancels unfinished arms, joins them, raises that failure | waits for all arms or their cancellation |
| `race { a: A, b: B }` | all arms at once | `Outcome<A, Failure>` from the first arm to finish | the first finisher wins even if it is `err` | cancels and joins every other arm |
| `timeout(d) { expr }` | the body as one task with deadline `d` | `Outcome<T, Failure>` (adds `Timeout`) | body failure becomes `err`; deadline becomes `err(Timeout)` | body finished or its cancellation has settled |
| `sequence { ... }` | one statement after another as a recoverable, traced step | `Outcome<T, Failure>` of the tail expression | first raised failure stops the sequence and becomes `err` | no background work left behind |
| `spawn expr` + `await t` | `expr` as a task in the current scope | `Task<T>`; `await` gives `Outcome<T, Failure>` | await returns `err` | task joined by await or scope end |
| `cancel t` | — | `unit` | — | cancellation requested; scope end joins |
| `verified { ... }` | the block as a traced unit | `Outcome<T, Failure>` with `.report` | checks fail as `err` | report complete |

`await` works on `Task<T>` from `spawn` and on agent task calls
(`worker.investigate(...)`). Calling an agent task inside a combinator arm
awaits it automatically.

## 6.2 `parallel`: dependency-aware fan-out with per-arm outcomes

```tempo
let evidence = parallel(limit: 4) {
    docs: search_docs(ticket.text, allow: "docs/**"),
    logs: timeout(8s) { logs.fetch(ticket.id, lines: 200) },
    history: similar_tickets(ticket.text, limit: 5),
    summary: summarize(ticket, docs, logs, history),
}
```

Semantics:

- Each named entry is an arm. The block's type is the anonymous record
  `{ docs: Outcome<Docs, Failure>, logs: Outcome<Logs, Failure>, history:
  Outcome<History, Failure>, summary: Outcome<Summary, Failure> }`.
- **Dependencies are data flow.** An arm that mentions another arm's name
  depends on it. In `summary`, `docs`, `logs`, and `history` are plain values
  of type `Docs`, `Logs`, `History` (the outcome is unwrapped for the dependent
  arm); `summary` starts only after all three are done. If a dependency failed,
  the dependent arm does not run and its outcome is the same failure. A
  forward reference behaves the same way. A cycle is a compile-time error
  (`ParallelCycle`); a self-reference is a cycle.
- Arms with no dependency among them start as soon as a worker slot is free.
  At most `limit` arms of this block run at the same time. `limit` must be a
  positive integer constant or runtime value; `limit: 0` is a `Usage` error at
  compile time when constant, otherwise at run time.
- `parallel` itself never raises: every arm's result is an `Outcome`, so the
  caller decides what to do. Use `?` to propagate a specific arm's failure:
  `let docs = evidence.docs?`.
- Output printed by arms is buffered and emitted in declaration order after
  all arms finish.

## 6.3 `all`: fail-fast fan-out

```tempo
let bundle = all {
    summary: summarize(ticket, evidence.docs?, evidence.history?),
    owner: complete_owner(owner, ticket.repo),
}
```

- Same entries and dependency rules as `parallel`, but the result is the
  record of plain values `{ summary: Summary, owner: Owner }`.
- When an arm raises (or a dependency fails), `all` records that failure as
  the first failure, requests cancellation of every unfinished arm, waits
  until all arms have stopped, and then raises the first failure. "First"
  means completion order; exact ties use declaration order.
- If cancellation of an arm produces a `Cancelled` outcome, that is not
  treated as a new failure; the original failure is reported.
- `all` is the right form for "I need every one of these to succeed before I
  continue"; `parallel` is for "I want to see each result, including errors".

## 6.4 `race`: first result wins

```tempo
let owner = race {
    primary: timeout(2s) { directory.lookup(ticket.repo, ticket.component) },
    cached: timeout(500ms) { team_owners.get(ticket.component) },
}?
```

- All arms start together. The first arm to finish (in real time, or virtual
  time under `tempo test`) wins. The winner's result is flattened into the
  block's `Outcome`: `ok(v)` when the arm returned `v`, `ok(v)` when it returned
  `ok(v)`, or `err(e)` when it returned `err(e)` or raised `e`.
- Every other arm is cancelled immediately and joined before `race` returns.
  Cancellation latency is bounded by the capability boundary: in-process arms
  stop at their next await point; a tool call in a worker is terminated when
  its grace period expires.
- All arms must have the same success type. Arms may be named for traces;
  names do not affect types.
- `race` never raises. A common pattern is to wrap every arm in `timeout(...)`
  so a hung arm ends as `err(Timeout)` and lets another arm win.

## 6.5 `timeout`: deadline over one operation

```tempo
let reply = timeout(10s) { net.get(url) }?        # Outcome<Reply, Failure>
```

- `d <= 0` returns `err(Timeout)` immediately without starting the body.
- For `d > 0`, the body runs as a task with a deadline. If the deadline passes
  first, Tempo cancels the body, waits for its cancellation to settle, and
  returns `err(Timeout)`. The body's failure before the deadline is returned
  as `err(e)`.
- `timeout` composes with tools, workflows, agents, and other combinators. A
  `timeout` around a `parallel` cancels the whole subtree.
- Output produced by the body is returned only when the body succeeds.

## 6.6 `sequence`: ordered, traced steps

```tempo
let report = sequence {
    let draft = compose(ticket, summary: bundle.summary, owner: bundle.owner)?
    team_triage.put(ticket.id, draft)?
    draft
}?
```

- Statements run in order in one task. The value is the tail expression.
- Inside `sequence`, `?` unwraps an `Outcome` or raises, and the first raised
  failure stops the sequence and becomes the sequence's `err`. Code after the
  failure does not run.
- `sequence` is the unit of checkpointing inside a `workflow`: each top-level
  statement in a workflow is a step boundary; completed steps' results are
  recorded so a later milestone can resume after a crash (M5).

## 6.7 `spawn`, `await`, `cancel`

- `let t = spawn { tool_call() }` starts a task in the enclosing structured
  scope (function body, `scope`-equivalent block, or agent task). `spawn` only
  lives inside `parallel`, `all`, `race`, `sequence`, `timeout`, `verified`,
  agent tasks, workflows, or an explicit `with scope { ... }` block.
- `await t` consumes the task handle and returns `Outcome<T, Failure>`. Every
  task is joined at the end of its structured scope even if never awaited.
- `cancel t` requests cancellation; `await t` (or scope exit) still joins.
- Unnamed tasks cannot escape their scope: there are no detached background
  tasks in Tempo scripts. Long-lived services are declared as agents with an
  explicit `stop()`.

## 6.8 Scheduling and worker pools

- **Compilation.** For each combinator, the checker builds a directed acyclic
  graph of arms from data-flow references, rejects cycles, and emits a plan:
  arms, dependencies, limits, result slots. The graph is visible in traces
  (`tempo trace`).
- **Ready queue.** The scope scheduler keeps a ready set of arms whose
  dependencies have completed. When a worker slot is free, the oldest ready
  arm starts (declaration order for ties). Dependents that only receive a
  failure never start.
- **Two worker tiers.**
  1. *In-process pool*: Blood's work-stealing `PoolTasks` scheduler for
     runtime work and pure/`@inline` tools. Width defaults to
     `min(8, available CPUs)` and follows the launch profile `workers` setting.
  2. *Tool worker pool*: isolated worker processes for tools with OS
     capabilities (filesystem, network, processes, secrets, models). Default
     size 4 per runtime, configured by `tool_workers`; a worker handles one
     call at a time and is replaced after a crash, after a hard kill, or when
     its memory high-water mark is crossed.
- **Bounded concurrency.** `parallel(limit: N)` bounds the arms of that block.
  The global pools bound total parallelism. Nested `parallel` blocks share
  the pool; a nested block never releases its parent's slot early (no
  oversubscription of worker processes).
- **Blocking calls.** A tool call never blocks an in-process pool worker: it
  is handed to the tool worker pool. Inside a tool, blocking OS calls run in
  that worker process, so cancelling the task means terminating the worker.
- **No oversubscription by default** for CPU-bound workflows: the scheduler
  prefers arms whose dependencies are satisfied and whose work is ready.

## 6.9 Cancellation

- Every structured scope has a `CancelToken`. Child scopes inherit it;
  cancelling a token cancels the whole subtree. Cancellation never flows
  upward on its own.
- **Cooperative points**: `sleep`, channel send/receive, mailbox receive,
  `await`, memory waits, capability calls, and the top of every loop body and
  tool call. Tempo checks the token at these points and raises `Cancelled`.
- **Hard boundary**: when a cancellation cannot complete cooperatively within
  the grace period (default 250 ms, launch setting `cancel_grace`), the runtime
  terminates the tool worker process and records `Cancelled` (or `Timeout` if a
  deadline caused it). The combinator returns only after the worker is gone.
- **Combinator cleanup is uninterruptible**: joining cancelled arms and
  releasing resources finish before the combinator returns. A second cancel
  while cleanup runs does not skip joins.
- **File and network writes** interrupted by cancellation report their state
  in the outcome; atomic-write memory operations are all-or-nothing.

## 6.10 Error propagation summary

- `parallel`: never raises; each field is an `Outcome`. Dependents of a failed
  arm fail with the same error without running.
- `all`: raises the first failure after cancelling and joining all siblings.
- `race`: returns the first finisher's outcome; never raises.
- `timeout`: `err(Timeout)` on deadline, otherwise the body's outcome.
- `sequence`: `err` on the first raised failure; later steps do not run.
- Agent tasks: `await` returns `Outcome`; a failed task never crashes the
  agent; the failure is recorded in the agent's context and trace.
- Tool workers: a crash (trap, abort, OOM kill) becomes
  `err(Failure { kind: Internal, message: "tool worker terminated" })` with
  `retryable: true` unless the tool is marked non-retryable. The runtime
  starts a fresh worker.

## 6.11 Task isolation

- Tasks see an immutable snapshot of the values they capture. Mutating a list
  inside an arm never changes the caller's list or another arm's list.
- The only shared state between tasks is explicit: return values, `Channel<T>`,
  agent mailboxes, and declared `memory` stores.
- Each task has its own identity (`job_id`), trace span, deadline, step budget,
  and capability context.
- Output text is per task and flushed in the order defined in §4.6.

## 6.12 Measurement plan and first M3 numbers

Performance targets are set only after measurement on one machine with release
builds.

### M3 measured numbers (2026-12-30)

- Commit: `67e15d48c641196cd8427ecf8a9e70e041a7c584` (branch
  `m3-runtime-scheduler-caps`, PR #4).
- Machine: Linux x86_64 sandbox, AMD Ryzen 7 3800X (2 vCPUs), Blood 0.0.26,
  native build with the `zig cc` clang wrapper.
- Command: `cd src && BLOOD_CC=/tmp/zigbin/clang blood test --engine native -k
  "m3 bench"` (`src/m3_bench_tests.blood` (in the repo), 3 samples; the test writes
  `/tmp/m3_bench_result.txt`). These numbers are Linux x86_64 only.

| Measurement | Result | Sample |
|---|---|---|
| Scheduler spawn + run + join, no-op task | 8,591 ns/task | 3 |
| Cooperative cancel, model task | 7,188 ns/task | 3 |
| Real worker process hard kill (30 ms deadline, `sleep 30` child incl.) | 30.764630 ms | 3 |

These cover only the Tempo side. No comparison numbers are published: Go,
Rust/Tokio, Node.js and Python runtimes are not installed in this sandbox, so
no equivalent benchmark program was run in them. Memory per idle task and per
parked worker, bounded fan-out/fan-in, race overhead, and VM vs native test
throughput are not measured in M3. The M4 benchmark suite will compare against
established runtimes with equivalent programs:

- task spawn + join overhead (no-op tasks, 10k iterations): Tempo worker
  pool vs Go goroutines, Rust Tokio tasks, Node.js promises, Python asyncio;
- bounded fan-out/fan-in of 1,000 stub tool calls (limit 8, 32, 128);
- cancellation latency (in-process cooperative, worker-process hard kill);
- `race` overhead when the loser sleeps 1 s and the winner returns in 1 ms;
- memory per idle task and per parked worker;
- deterministic VM test throughput vs native tests.

Every number reported will name the commit, CPU, OS, compiler versions, and
the command used. No speed claim is made in stage 1.
