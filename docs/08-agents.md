# 8. Agent coordination

An agent is a declared worker type with a purpose, capabilities, optional
mailbox, optional model, and a set of delegable tasks. Multiple instances of
an agent can run independently, exchange messages, share a task context, and
aggregate results. Ordinary agents run without any AI model.

## 8.1 Declaration

```tempo
agent resolver
    purpose "Find the owner of a component and gather evidence for a triage report."
    uses net.get("api.github.com"), fs.read("docs/**"), memory.read("team.owners")
    model none
    messages HelpRequest
{
    fn lookup(repo: text, component: text) -> Owner uses net.get, fs.read raises Failure {
        ...
    }

    task investigate(ticket: Ticket, budget: Budget) -> Report
        uses net.get("api.github.com"), fs.read("docs/**"), memory.read("team.owners")
        raises Failure
    {
        require_budget(budget)
        ...
    }
}
```

| Clause | Meaning |
| --- | --- |
| `purpose "..."` | Discovery text for coordinators and `tempo agent list` |
| `uses ...` | Maximum authority for the agent's tasks and helpers |
| `model none` | No model is used (default). `model "local:name"` or `model "profile:name"` binds a model capability |
| `messages M` | The instance has a typed FIFO mailbox carrying `M` |
| `raises E` | Failure type of agent tasks (default `Failure`) |

Inside an agent body, `fn` members are private helpers; `task` members are
delegable units. Only `task` members are reachable through an agent handle.
Tasks declare their own `uses` (must be a subset of the agent's) and
`raises` (must be a subset of the agent's error type).

## 8.2 Instances and lifecycle

- `let worker = resolver.start(name: "resolver-1", context: {...}, limits:
  { steps: 40, wall: 2m })` creates an independent instance.
- `start` returns `Outcome<Agent<resolver>, Failure>` if limits or context are
  invalid; a plain `Agent<resolver>` is obtained with `?`.
- **States:** `created → running → draining → stopped`, plus `failed`.
  - `running`: accepts task calls and messages.
  - `draining` (after `stop`): no new tasks or messages; running tasks finish
    or are cancelled according to the stop options.
  - `stopped`: all tasks joined, mailbox closed, resources released. A stopped
    instance cannot be restarted; start a new one.
  - `failed`: an internal invariant failed (for example its worker crashed and
    could not be replaced). In-flight tasks receive `Failure.Internal`.
- `worker.stop(grace: 10s, cancel: false)`:
  - default (`cancel: false`): drain — wait up to `grace` for running tasks;
    at the deadline cancel the rest, join them, stop.
  - `cancel: true`: cancel running tasks immediately, join, stop.
- There is **no detached agent**: every instance is owned by its creating
  scope. If the creator scope ends, instances are stopped (drained for the
  grace period, then cancelled and joined). No background work survives a
  Tempo run.

## 8.3 Delegation

- Calling a task method starts work immediately and returns a `Task<T>`:
  `let t = worker.investigate(ticket, budget: Budget { steps: 12, wall: 60s })`.
- `await t` returns `Outcome<T, Failure>`. Inside `parallel`, `all`, or `race`
  arms, task calls are awaited automatically.
- The caller's inputs are snapshotted (task isolation, §4.4). The task runs
  independently: it has its own step/wall budgets and its own capability
  context, narrowed from the agent instance's context.
- Delegation to another agent is ordinary code inside a task: an agent with the
  `agent.call("reviewer")` capability may start or look up another agent and
  await its tasks.
- A failed task never crashes the agent instance. The failure is recorded in
  the task's outcome, the agent's trace, and the shared task context.

### Result aggregation

- `parallel { a: await worker_a.t1(...), b: await worker_b.t2(...) }` keeps
  per-task outcomes.
- `all { ... }` is fail-fast across agents: one failing task cancels the other
  arms.
- `gather(list<Task<T>>) -> list<Outcome<T, Failure>>` awaits a dynamic list
  of tasks in order and never raises. `first_ok(list<Task<T>>) ->
  Outcome<T, Failure>` returns the first successful result and cancels the
  rest (a dynamic `race`, used when the list length is known only at run
  time).
- `sequence` chains steps that depend on earlier results.

## 8.4 Shared task context

Every agent instance and task carries a `TaskContext`:

- **Immutable start context:** `context: {...}` given at `start`; every task
  sees it read-only (`ctx.get("key")`).
- **Notes and logs:** `ctx.note(key, value)` appends a timestamped entry
  visible to the coordinator and to child tasks; `ctx.log(message)` adds a
  trace event. Notes are part of the execution report.
- **Budget sharing:** a child task's budget is carved from the parent's
  remaining budget (`ctx.budget()` returns `{ steps_left, wall_left }`).
  Exhausting a budget cancels the child, then the parent sees `err(Limit)`.
- **Child tasks:** a task may spawn child tasks in its own scope
  (`ctx.spawn { ... }`); they are joined when the task ends.
- **Cancellation:** `ctx.cancel()` cancels the task's scope (children
  included). Cancellation from the parent reaches the child through the
  context; it never flows from child to parent.

Context is not a hidden global: a task that did not receive a context handle
cannot read any other task's context.

## 8.5 Communication

- **Delegation** is request/response: call a task, `await` its `Outcome`.
- **Mailbox messages** are for coordination that is not tied to one task:
  - `worker.send(msg)` — non-blocking into the typed FIFO mailbox (`M` from
    `messages M`). Sending to a stopped instance fails `Unavailable`.
  - `worker.receive(timeout: 5s)` — `maybe<M>`; `none` on timeout;
    `err(Cancelled)` if the scope is cancelled.
  - `worker.ask(msg, timeout: 10s)` — sends a message and waits for one reply
    from the instance (the agent body decides when to reply via
    `reply(msg)`), returning `Outcome<M, Failure>`.
- **Task context notes** are for shared facts (discoveries, decisions, budget
  usage) that the coordinator reads after tasks join.
- **Memory stores** are for durable shared state with declared access policies
  (§9); they are not used for transient inter-task chatter.
- Message types are ordinary records or enums. Messages carry no capabilities:
  a receiver must use its own context to act on a message.

## 8.6 Independent execution and models

- Each instance has independent state: its own mailbox, task table, budgets,
  and capability context. Two instances of the same agent never share mutable
  state except through declared memory, channels passed explicitly, or the
  coordinator.
- **No model is required.** `model none` is the default: tasks are ordinary
  deterministic code that calls tools and other agents. Workflows,
  parallelism, tools, memory, verification, and coordination work with no LLM
  anywhere.
- **Optional model binding:** `model "local:qwen3-8b"` or `model
  "profile:planner"` declares a model capability. The task can then call
  `model.ask(prompt, output: Schema)` or use helpers such as
  `agent.decide(...)`. Model calls are capability-checked, budgeted (tokens,
  time, cost), traced, and always return `Outcome`: invalid model output fails
  validation and never bypasses tool checks.
- Model providers are pluggable behind one interface. Local providers are the
  default recommendation; remote providers are optional and require explicit
  capability grants and secret slots. The runtime never contacts a network
  provider unless the agent declares and is granted that model capability.
- A model-driven task's plan is just tool calls and task calls; every action
  goes through the same authorization, validation, and verification pipeline as
  hand-written code.

## 8.7 Supervision and failure policy

- A coordinator decides what happens when a task returns `err`:
  - `parallel` keeps all outcomes for inspection;
  - `all` cancels siblings and raises;
  - explicit code can retry (`retry(attempts: 3, backoff: "exponential",
    base: 250ms) { ... }`), fall back to another agent, or escalate.
- `retry` requires the wrapped operation to be idempotent or safe to repeat;
  side-effecting tools should declare `idempotent` and accept an
  idempotency key (the runtime passes `ctx.idempotency_key`).
- An agent instance marked `failed` returns `Failure.Internal` to callers;
  the coordinator starts a replacement instance if its policy allows.
- Every lifecycle transition, task start/end, message send/receive, and
  budget event is a span in the execution report.

## 8.8 Example: two workers and a coordinator

```tempo
let resolver_worker = resolver.start(name: "resolver-1", limits: { steps: 40, wall: 2m })

let reports = parallel(limit: 2) {
    billing: resolver_worker.investigate(ticket_billing, budget: Budget { steps: 12, wall: 60s }),
    search:  resolver_worker.investigate(ticket_search,  budget: Budget { steps: 12, wall: 60s }),
}

let ok_reports: list<Report> = []
for entry in [reports.billing, reports.search] {
    when entry {
        ok(report) => ok_reports.push(report),
        err(reason) => raise "investigation failed: ${reason.message}",
    }
}

resolver_worker.stop(grace: 5s)
verify ok_reports.len() == 2 else raise Unverified("expected two reports")
```

## 8.9 M5 implementation notes (Blood)

M5 implements the agent subset below in `src/m5.blood`, `src/m5_eval.blood`,
and `src/m5_disk.blood`; the sections above are the target design where they
differ.

- **Declarations.** `agent Name { task ...; fn ... }` with optional `purpose`,
  `uses`, `raises`, and `model` clauses. `messages <type>` parses and checks
  but mailboxes carry `text` only. A string `model` is recorded; no model
  provider is called. Helpers are checked under `<agent>.<fn>` but are not
  callable unqualified from a task body in M5.
- **Lifecycle.** `Name.start(name: "w1", steps: 200)` creates a `running`
  instance with its own step budget (0 = unlimited), writes `agents.txt` in
  the state directory, and returns a handle. `status()` returns the state
  record; `stop()` sets `stopped`. A stopped (or unknown) instance refuses
  `send` with `Unavailable`. A stopped instance cannot restart; start a new
  one. The pure state machine in `src/m5.blood` defines `created`, `running`,
  `draining`, `stopped`, and `failed` transitions; the runtime exposes
  `running`/`stopped` through `start`/`stop` and sets `stopped` on budget
  exhaustion or task failure. There is no drain, wall budget, cancellation,
  or `ask` API in M5.
- **Tasks and delegation.** `coord.triage(input)` invokes the `triage` task on
  the target instance, evaluates it synchronously (so a coordinator can call
  another agent's task as delegation), charges the instance's step budget
  after the body, and returns a completed `Task` record (`id`, `state`,
  `outcome`). The caller reads `.outcome` or passes tasks to aggregation.
  Exceeding the budget returns `Err(Limit(... budget exhausted ...))` from the
  task and leaves the instance `stopped`.
- **Mailbox.** `inst.send(msg)` appends to the FIFO queue
  `<state_dir>/mailbox-<inst>.txt`; `inst.receive(300ms)` polls up to the
  positional duration and returns `maybe<text>` (`none` on timeout). The
  `timeout:` argument label is not accepted because `timeout` is a reserved
  keyword. `mailbox_post(to, msg)` and `mailbox_take(owner, duration)` are
  builtin forms on the same queues.
- **Shared task context.** `ctx_set(key, value)` writes `<state_dir>/context-
  <run>.txt`; `ctx_get(key)` reads it; notes are shared by all agents in the
  run.
- **Aggregation.** `gather(list_of_tasks)` waits for all entries and returns
  their outcomes in order, propagating an `Err` outcome; `first_ok(...)`
  returns the first `Ok` outcome or the last `Err`.
- **State files.** Under `TEMPO_STATE_DIR` (else `TEMPO_MEMORY_DIR`, else
  `/tmp/tempo-m3-memory`): `agents.txt`, `mailbox-<instance>.txt`,
  `context-<run>.txt`, and `journal-<run>.txt`. They are plain text written
  under `Fs.with_lock` on `.state.lock`; inspect with `tempo agent list`,
  `tempo agent show <name>`, `tempo workflow list`, `tempo workflow show
  <name>`.
- **Model calls (M6).** `model "local:fake"` and `model "remote:..."` are
  accepted on agent declarations; a remote agent without `uses model.use`
  fails `E_MODEL`. Inside a `task` or `fn`, `model.ask(prompt, output:
  <Type> [, provider: "local" | "remote:..."])` returns an `Outcome`: the
  local default is a deterministic fake provider, the answer is validated
  against the declared output type before the program sees it, invalid
  output returns `Err(InvalidOutput)`, and remote providers additionally
  need `uses model.use` plus a non-empty `TEMPO_MODEL_SECRET` (otherwise
  `Err(Denied)`); remote transport is not implemented. An agent task can
  call a checked tool and `model.ask` in the same body (see `examples/m6/`;
  on the native run the tool call goes through the worker path and the model
  answer through schema validation). Only the fake local provider is
  tested; no real local model endpoint was reachable here.

### M6 model adapter notes (2026-12-30)

- `src/m6_check.blood` checks `model.ask` arguments: `output:`/`schema:`
  must name a declared type, `provider:` must be a text literal, and remote
  providers require `model.use` in `ctx.cur_uses`; `m6_check_revises` rejects
  remote agent `model` clauses without `uses model.use`.
- `src/m6_eval.blood` implements the call: the default local provider
  synthesizes a valid answer for the output type (or uses
  `TEMPO_FAKE_MODEL_OUTPUT`), parses it as JSON, and validates it with the
  M4 schema converter before returning `Ok(value)`. Invalid JSON or schema
  mismatch returns `Err(InvalidOutput(...))`; the raw answer is never
  returned to the program. Remote providers check runtime grants and
  `TEMPO_MODEL_SECRET`; with the secret they validate
  `TEMPO_FAKE_MODEL_OUTPUT` or return `Err(Unavailable(... no endpoint
  configured))`.
- `verified` reports inside tasks/functions now name each check and tool
  call (see `docs/04-semantics.md` §4.16); `retry` blocks and
  `retry_delay`/`is_retryable` are usable in task and helper bodies.
