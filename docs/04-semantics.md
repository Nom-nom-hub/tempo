# 4. Execution semantics

This document defines what a Tempo program means. Type rules are in
`05-types.md`, the parallel forms in `06-parallel.md`, and the security
boundary in `10-security.md`.

## 4.1 Program structure and evaluation order

- A **module** is one `.tempo` file. `module a.b.c` names it; without it, the
  file's path relative to the package root gives the name (`src/triage.tempo` →
  `triage`).
- **Declarations** (`fn`, `tool`, `workflow`, `agent`, `memory`, `record`,
  `enum`, `const`, `test`, `revise`) are collected before any top-level
  statement runs. Declaration order does not matter, including mutual
  recursion between functions.
- **Top-level statements** run in source order when the module is the entry
  point. Other modules run no top-level statements on import; they expose
  declarations only (a module used as a script is run explicitly by `tempo
  run`).
- Function arguments evaluate left to right, then the call. Binary operands
  evaluate left to right. `and` and `or` short-circuit. `if` evaluates only the
  chosen branch. `when` evaluates the subject once and only the chosen arm.
- `let` creates a binding in the current block. A nested block may shadow an
  outer name. `=` assigns to the nearest existing binding with that name; `+=`
  and `-=` are numeric shortcuts. Parallel arms and agent tasks never write to
  a caller's bindings (see 4.4).
- Every function, tool, workflow, and task returns the value of its last
  expression or an explicit `return`. `return` without an expression returns
  `unit`.
- A program succeeds (exit 0) if entry finishes without an unhandled failure;
  an unhandled `raise` exits 1. Usage errors exit 2, capability denials exit 3,
  budget or timeout termination of the whole run exits 4.

## 4.2 Values and copy rules

- Primitives (`bool`, `int`, `uint`, `float`, `duration`), `text`, `bytes`,
  records, enums, `maybe`, `Outcome`, and lists/maps have **value semantics**:
  assigning or passing them behaves as if the value were copied. Implementations
  use copy-on-write or structural sharing internally, but no program can tell:
  changing a list in one place never changes another list that was assigned
  from it.
- `text` and `bytes` are immutable. `text` is valid UTF-8; building text from
  bytes checks validity and raises `InvalidText` on bad input.
- A `Tool<In, Out>` is a value: it has `name`, `version`, `purpose`,
  `capabilities`, `fingerprint`, `input_type`, and `output_type`, and it can be
  called with `tool(input)`. Copying a tool value copies the reference to its
  immutable registry entry; it never copies or changes the implementation.
- A `Task<T>` is a handle to running work. It is consumed by `await`, `cancel`,
  or the end of its structured scope. `Agent<A>` is a handle to an agent
  instance. `Channel<T>` is a shared queue (the one mutable shared value
  scripts normally use). Memory handles refer to declared memory stores.
- There is no `null`. Absence is `none` of `maybe<T>`; failure is `err(e)` of
  `Outcome<T, E>`.

## 4.3 Failures, `Outcome`, `raises`, and `?`

Tempo has two failure forms that share one error model:

- **Value form: `Outcome<T, E>`** = `ok(T)` | `err(E)`. Used for anything a
  caller is expected to handle or report: tool calls, network and filesystem
  operations, memory, `race`, `timeout`, `sequence`, `verified`. Default error
  type is the built-in `Failure` record:
  `{ kind: FailureKind, message: text, retryable: bool }`.
- **Flow form: `raises E`** on a function/tool/task signature. `raise e` inside
  the body, or `?` applied to an `Outcome` value, leaves the current step with
  `err(e)`. `?` on `none` leaves with `NotFound` (or the function's declared
  error). A function that declares no `raises` cannot let a failure escape: the
  checker requires every fallible call to be handled (`??`, `when`, or an
  explicit `raises` clause).
- `??` supplies a fallback for `err` or `none`: `owners.get(k) ?? none`.
- `when` matches `ok(v)` / `err(e)` / `some(v)` / `none` exhaustively.

Standard `FailureKind` values: `Usage`, `PreconditionFailed`, `Unverified`,
`Denied`, `NotFound`, `Conflict`, `RateLimited`, `Unavailable`, `Timeout`,
`Cancelled`, `Expired`, `Limit`, `InvalidInput`, `InvalidOutput`, `ToolError`,
`ModelError`, `Storage`, `Platform`, `Internal`. Every failure carries the
step name and operation that produced it in the trace; `message` is for humans
and agents, `kind` is for program logic. Error messages must never include
secret values; secrets are redacted at the boundary.

Rules:
- A `raises` clause names one error type (a record or enum). `raises never`
  means infallible. Tools default to `raises Failure`.
- `requires cond` runs on entry, **before any side effect**. A false condition
  raises `Failure { kind: PreconditionFailed }`.
- `ensures cond` runs on the return value, bound to `result`, **before the
  caller receives it and before success is reported**. A false condition raises
  `Failure { kind: Unverified }`.
- `verify cond` alone fails with `Unverified` if false. `verify cond else raise
  e` raises `e`. `verify cond else { ... }` runs the block (which must not fall
  through; it must `raise` or `return`).
- Failures do not unwind through a tool boundary as host panics. They become
  `err(e)` for the caller or, inside `all`/`sequence`/agent tasks, the defined
  flow in `06-parallel.md`/`08-agents.md`.

## 4.4 Task isolation

Every parallel arm, `all` arm, `race` arm, `timeout` body, `sequence` (as a
recoverable step), agent task, and `spawn` body is a **task**:

- A task reads a snapshot of the values it captures. It cannot mutate the
  caller's bindings, lists, maps, or records. Results come back only through
  the task's return value, the task's `Outcome`, a declared `memory` store, a
  `Channel`, or an agent mailbox.
- Tasks never outlive their structured scope. When `parallel`, `all`, `race`,
  `timeout`, or `sequence` returns, every task it started has either finished
  or has been cancelled and joined. A cancelled task's cancellation is
  acknowledged before the combinator returns.
- Cancellation is cooperative at await points (sleep, channel ops, tool calls,
  agent messages, memory wait, scheduled yields) and is enforced at capability
  boundaries. A tool call that cannot stop cooperatively is performed in an
  isolated worker; when the surrounding scope is cancelled or its deadline
  passes, the runtime terminates that worker process and reports `Timeout` or
  `Cancelled` only after the worker is gone.
- A failure in one task never cancels unrelated tasks. It affects siblings only
  inside `all` (fail-fast) and `race` (the first finisher wins). `parallel`
  keeps every outcome.

## 4.5 Verification and execution reports

- `verified { ... }` evaluates the block and returns an `Outcome` value whose
  `.report` field is an immutable `Report`:

  ```
  Report {
      ok: bool               # true only if the block returned ok and every check passed
      verified: bool         # every verify / requires / ensures in the block passed
      steps: int             # evaluated steps
      duration: duration     # wall time
      trace: list<Span>      # one span per call, tool, task, check, memory op
      checks: list<Check>    # each verify, requires, ensures with result and span
      capabilities_used: list<text>
      failed_step: maybe<text>
  }
  ```

- `Span` records: `id`, `parent`, `kind` (`call`, `tool`, `task`, `parallel`,
  `all`, `race`, `timeout`, `sequence`, `memory`, `check`, `agent`), `name`,
  `started_at`, `duration`, `outcome` (`ok`, `err`, `timeout`, `cancelled`),
  `attempt`, `bytes_in`, `bytes_out`, `version` (for tools).
- Every `tempo run` writes a report when `--report <path>` is given and keeps
  the last report for `tempo trace last`. Reports are JSON, stable across
  releases (schema versioned).
- A tool result is never marked `ok` unless input validation, preconditions,
  output validation, and postconditions all passed. If a tool performs a side
  effect and then output validation fails, the outcome is `err(InvalidOutput)`
  with `retryable: false` by default (the side effect may have happened); the
  report marks the step `side_effect_committed: true`.

## 4.6 Determinism

- Pure evaluation is deterministic. Map iteration follows insertion order.
- `parallel` returns a record whose fields are fixed by declaration order;
  output text printed by arms is buffered per arm and emitted in declaration
  order after all arms join (so output is deterministic even though arms run
  concurrently).
- `race` returns the first arm to finish. If two arms finish in the same
  virtual instant under the test clock, the earlier declared arm wins.
- `timeout(d)` with `d <= 0` returns `err(Timeout)` immediately without running
  the body.
- `tempo test` runs on a virtual clock (Blood's deterministic fiber engine):
  `sleep` advances virtual time, timeouts fire exactly at their deadline, and
  seeded randomness is reproducible. `--seed N` replays a run.
- Real-time behavior (wall clock, network, process scheduling) is inherently
  nondeterministic; `tempo test` uses capability stubs for those by default.

## 4.7 Tool call semantics

For `tool name(input)` (or `registry.call("name", input, version: ...)`):

1. **Resolve** the tool by name and version (default: the trusted active
   version; never a candidate).
2. **Authorize**: the caller's capability context must cover every capability
   the tool declares, narrowed by the tool's resource filters. Missing
   authority fails `Denied` before any input is read by the tool.
3. **Validate input** against the generated input schema. Failure is
   `InvalidInput` with a JSON path to the bad field.
4. **Check `requires`** clauses. Failure is `PreconditionFailed` with no side
   effects.
5. **Run** the body as an isolated task with the tool's limits (wall time,
   steps, memory, output size) and its capability context (narrowed again by
   the tool's own `uses`).
6. **Validate output** against the output schema and check `ensures`.
7. **Record** a span and return `ok(output)`. The report is attached to trace
   and available from `verified` or `--report`.

Tool tests (`test tool_name "..."`) run the same pipeline with a test
capability context (stubs for network, filesystem, clock, random) and a failure
in any test blocks promotion in `revise`.

## 4.8 Memory semantics

- Each memory operation is atomic per key. Within a task, reads after a
  successful write see that write (read-your-writes).
- `ttl` is evaluated from the backend clock; an expired entry reads as `none`
  and is removed lazily. `ttl default` applies when `put` gives no TTL; `ttl max`
  is an upper bound (longer requests fail `Usage`).
- Access policy (`allow read/write/delete/query { agent-or-tool names }`) is
  checked at runtime against the calling tool/task identity *in addition to*
  the capability context. A tool with `memory.write("team.owners")` still
  cannot write if it is not listed in the memory's write policy.
- Session memory lives for its `scope` (`run`, `agent`, `workflow`); with
  `persist true` it is stored under a session id and expires by idle TTL.
- Backend choice changes durability and latency, never syntax or value
  semantics. Supported guarantees: single-key atomicity, conditional put
  (`put_if_absent`, `put_if_version`), and namespace scans (`find`, `list`).

## 4.9 Agent semantics

- `agent Name { ... }` declares an agent type. `Name.start(options)` creates an
  independent instance (its own mailbox, budget, and capability context
  narrowed from the creator). Ordinary execution uses no model unless the
  declaration sets `model "..."` (or the task overrides it).
- Calling `instance.task(args)` validates arguments, creates a task with a copy
  of the inputs, starts it independently, and returns `Task<T>`. `await task`
  returns `Outcome<T, Failure>`; it never throws into the caller.
- The coordinator and the agent share **task context**: an immutable record
  passed at start plus an explicit `TaskContext` handle (`get`, `note`, `log`,
  `spawn_child`, `budget`). Writes to context are recorded in the trace.
- Messages: when an agent declares `messages M`, its instances have a typed
  FIFO mailbox. `instance.send(m)` is non-blocking; `instance.receive(timeout:
  d)` returns `maybe<M>` (none on timeout). Agents can request help from the
  coordinator or other agents by sending messages; no shared mutable memory is
  used for communication.
- Cancellation flows parent → child. Stopping an agent (`stop(grace: d,
  drain: bool)`) stops accepting tasks, cancels or drains running tasks, closes
  the mailbox, and joins all workers before returning.
- Lifecycle: `created → running → draining → stopped`, with `failed` when a
  completion handler or supervision policy marks it failed. A stopped instance
  cannot be restarted; start a new one.

## 4.10 Tool evolution semantics

- A version is immutable once promoted. Its identity is
  `(name, version, fingerprint)`, where `fingerprint` is a content hash of
  normalized source, compiled artifact, declared capabilities, and schema.
- A `revise` block's candidate is built and tested under **candidate
  capabilities** (the intersection of its declared `uses` and the permissions
  of the tool being revised), in an isolated worker, and never serves
  production calls.
- All `gate` expressions must be true before `promote` can run. Promotion
  also requires the review policy in force (`review_approved` from a human or
  an authorized reviewer agent) and records who approved it, the gate results,
  and benchmark numbers.
- `else keep current` is mandatory in every `revise` block (a safety rule
  enforced by the checker): a failed gate changes nothing.
- `rollback to X when cond` is armed after promotion; when `cond` becomes true
  on the canary or health signal, traffic returns to the named previous
  version and the rollback is recorded. Rollback never needs a rebuild.
- No other operation changes the active version. There is no `latest` tag that
  moves on its own.

## 4.11 Scoped layers (`with`)

`with expr { ... }` evaluates `expr` to a layer value and runs the block with
that layer installed for the block's dynamic extent. Two layers exist:

- **test doubles** (allowed only in `test` blocks and test-capability runs):
  `with net.stub("api.github.com", reply: 200, body: r#"..."#) { ... }`
  replaces the named capability's live layer for that block; calls still go
  through the same validation, contracts, and trace spans.
- **narrowed capability contexts** (allowed anywhere):
  `with caps.narrow(fs: [read: ["docs/**"]]) { ... }` runs the block with a
  smaller context. Narrowing can never add an atom or widen a filter.

A layer ends when the block ends, including when it exits by a raised failure.
Layers in production code cannot replace live host capabilities; that is a
static error.

## 4.12 Standard output and exit codes

`print(value)` writes the text form of `value` plus a newline to the run's
output stream. Arms of `parallel`/`all` buffer output and flush in declaration
order after join; `race` flushes only the winner; `timeout` flushes the body's
output only on success. `tempo run` exits 0 on success, 1 on an unhandled
failure, 2 on usage or parse errors, 3 when the entry capability set does not
cover what the program requires (`Denied`), and 4 on a whole-run budget or
deadline exit.

## 4.13 M1 implementation notes

- **`??` catches raised failures.** `half(3) ?? -1` returns `-1` when the
  call fails (for example its `requires` is false), in addition to replacing
  `err` and `none` values. `?` unwraps `ok`/`some`; in a function whose return
  type is `Outcome` it returns `err(e)`, in a function returning `maybe` it
  returns `none`, elsewhere it raises, and `sequence` turns it into `err`.
- **`x is err(Kind)` tests without propagating.** When the left side is a
  call that raises, the failure is matched against the pattern instead of
  escaping (`may_fail(false) is err(Timeout)` is `true` only for a `Timeout`).
- **`all` M1 semantics.** All arms run to completion (no fail-fast
  cancellation yet); after join, the first failing arm in declaration order is
  raised. `parallel` limits workers with `limit:` (`limit < 1` is a `Usage`
  failure) and flushes arm output in declaration order. `race` takes any
  number of named or unnamed arms, returns the first result, and cancels and
  joins the rest. `timeout` returns `err(Timeout)` at the deadline; body
  output is flushed only on success.
- **Tool pipeline (inline in M1).** Tools run in the caller's evaluator, not
  in a worker. `requires` failure gives `err(PreconditionFailed)` with
  `report.verified == false` and `failed_step == some("requires")`; a body
  failure gives `err(kind(message))` with `report.verified == true`; an
  `ensures` failure gives `err(Unverified)` with `failed_step ==
  some("ensures")`. A raised failure kind without a message prints as
  `Kind`, with a message as `Kind(message)`.
- **Reports.** `verified` and tools fill `ok`, `verified`, `steps`,
  `duration`, and `failed_step` (`none` or `some(name)`); `trace`, `checks`,
  and `capabilities_used` are empty lists in M1. A failed result is
  `verified == false` when its kind is `Unverified` or `PreconditionFailed`,
  and `verified == true` for other kinds (for example `ToolError`).
- **Unhandled failures.** Output printed before the failure is kept
  (`RunReport.output`), and the error is reported as `Kind: message` at the
  raise site. Values raised that are not failures become `Internal`.
- **Exit codes in M1.** 0 success, 1 unhandled failure or failing tests, 2
  usage, parse, or check error. Codes 3 and 4 from section 4.12 are not used
  yet.
- **Display.** Text prints unquoted; durations print as the largest unit that
  is exact (`2500ms` for `2s + 500ms`, `30d` for 30 days); floats print with
  a decimal part (`3.0`); empty maps print `map { }` and empty anonymous
  records print `{ }`.

## 4.14 M2 implementation notes

- **`uses` rows.** A callee's capability atoms must be covered by the
  caller's row. A filter narrows: `fs.read("docs/**")` covers
  `fs.read("docs/a.md")`, not the reverse; a bare atom covers every filter.
  Missing coverage fails with `E_CAP` naming the caller, the callee, and the
  missing capability. M1 built-ins (`print`, `sleep`, `len`, methods) need no
  row, so M1 programs and examples keep working.
- **`raises` rows.** At a call to a declared function, tool, or workflow with
  a `raises` clause, the caller's row must cover the callee's error. `raises
  Failure` covers built-in error kinds; a declared error enum or record
  matches by name; `raises never` covers nothing. Missing coverage fails with
  `E_RAISE`. Calls handled by `??` or by `is err(...)`/`when` need no row; a
  `?` needs the enclosing `raises` row or an `Outcome<U, E>` return type that
  covers the error. `raise` statements are not checked against rows in M2,
  and top-level statements and tests do not need `raises` rows for direct
  fallible calls.
- **Package grants.** `tempo.pkg` grants are the entry authority. When the
  CLI checks a package (`tempo check`, `run`, `test`, `tool schema`), every
  declared function, tool, or workflow with a non-empty `uses` row must be
  covered by a grant, or checking fails with `E_CAP` before any code runs.
  Top-level statements get the package grants as their row. A standalone
  single file has no manifest, so `tempo check file.tempo` does row checks
  only.
- **Parallel/all arm dataflow.** The evaluator implements the dependency
  graph the checker validates. If an arm mentions a sibling arm name, the
  arms run sequentially in deterministic topological order; a dependent arm
  receives the dependency's success value (`Outcome` unwrapped), and a failed
  dependency skips the dependent arm and gives it the same failure. Without
  arm dependencies the M1 concurrent path and its timing behavior are
  unchanged. Cycles fail the check with `E_DAG`.
- **Tool tests with stub capabilities.** A `test tool "..."` block gets the
  target tool's `uses` row as stub authority (plus package grants) and runs
  through the normal tool pipeline. `tempo test` prints `[stubs: ...]` on
  tool-test lines. `with` layers remain unsupported in M2.
- **Custom error values.** Declared error enums and records work as `Outcome`
  error values through `?`, `??`, `when`, `is err(...)`, `.report`, and
  printing.
- **Exit codes.** M2 keeps 0 success, 1 unhandled failure or failing test, 2
  usage, parse, check, lock, or package error. Codes 3 and 4 from section
  4.12 remain M3.
- **New diagnostics.** `E_CAP`, `E_RAISE`, `E_CONSTRAINT`, `E_OUTCOME`,
  `E_REF`, `E_DAG` (checker); `E_MODULE` (module linking); `E_PKG`, `E_LOCK`
  (manifest and lock); `E_TOOL` (schemas and registry).

## 4.15 M5 implementation notes

- **Workflow steps and journal.** On the native host every `step <name> { ... }`
  in a `workflow` is recorded in `<state_dir>/journal-<run>.txt`
  (`TEMPO_STATE_DIR`, else `TEMPO_MEMORY_DIR`, else `/tmp/tempo-m3-memory`;
  run from `TEMPO_WORKFLOW_RUN`, default `default`) as `start`, `step <name>
  committed`, and `done`. On a new run, a step already marked committed is
  skipped and its body is not evaluated again; a step interrupted before the
  commit marker runs again. `tempo workflow list` and `tempo workflow show
  <name>` print the journal state. On the VM engine the tree-walk evaluator
  uses a stub host, so journaling has no persistent effect there (`--vm` runs
  pure logic only).
- **Agents.** `Agent.start` creates state `running` with a step budget
  (`steps` defaults to 0 = unlimited), records the instance, and returns a
  handle. Calling a task runs its body synchronously, returns a completed
  `Task` record, charges the instance budget by the steps used, and stops the
  instance with outcome `Err(Limit(... budget exhausted ...))` when the budget
  is exceeded. `stop()` marks the instance `stopped`; `status()` returns the
  state record. Instances, messages, task context, and workflow journals are
  stored under `<state_dir>` as `agents.txt`, `mailbox-<inst>.txt`,
  `context-<run>.txt`, and `journal-<run>.txt`. Task context notes are shared
  across instances via `ctx_set`/`ctx_get`. `gather` waits for all tasks and
  returns a list of outcomes in order, propagating an `Err` arm; `first_ok`
  returns the first `Ok` outcome (or the last `Err`). There is no drain,
  wall-clock budget, model call, or cancellation API for agent tasks in M5;
  stopping an instance does not drain running tasks, and a stopped instance
  cannot be restarted (start a new one).
- **Mailbox.** `send` appends to a FIFO file queue (`mailbox-<inst>.txt`);
  sending to a stopped or unknown instance fails `Unavailable`. `receive(d)`
  polls for up to duration `d` and returns `none` on timeout. The builtins
  `mailbox_post` and `mailbox_take` operate on the same queues.
- **Durable memory.** Table and kv memory use the file backend (locked with
  `Fs.with_lock` on `.memory.lock`); `put_if_version(value, version: int) ->
  Outcome<unit, Failure>` succeeds only when the stored version equals
  `version` and increments it, otherwise returns `Err(Conflict(stale write:
  key '<key>' expected version N))` without changing data. `version_of(key) ->
  int` returns the stored version (0 when absent). Schema `version N` is kept
  in `<path>.meta`; `migrate A -> B` records applied versions in
  `<path>.migrations` and rewrites stored values forward only. A stored
  version newer than the declared version fails with `Err(Conflict(memory
  '<ns>': stored schema version N is newer than declared M))`. Migrations are
  validated at check time with `E_MIGRATE`. Session memory is namespaced per
  run (`session_<run>_<ns>`) and is otherwise stored in the same backend.
  Access policies are enforced on every memory operation against the caller
  identity (`main` for top-level/workflow code).
- **Static diagnostics.** `E_AGENT` covers unknown agents, invalid agent
  calls, and task/member errors; `E_WORKFLOW` covers invalid step and
  workflow constructs; `E_MIGRATE` covers migration chain errors.
