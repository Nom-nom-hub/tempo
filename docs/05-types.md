# 5. Type system

## 5.1 Goals

- Catch wrong tool inputs, wrong outputs, misspelled fields, and unhandled
  failures before a workflow runs.
- Make tool interfaces self-describing: a tool's types generate its JSON
  schema for agents and MCP clients.
- Track authority in signatures: `uses` is part of a function's type.
- Keep inference local and errors readable. Public signatures are explicit;
  local `let` bindings infer.
- No `null`, no implicit conversions, no unchecked failure paths.

## 5.2 Value types

| Type | Meaning |
| --- | --- |
| `bool` | `true`, `false` |
| `int` | signed 64-bit integer; checked arithmetic (overflow raises `ArithmeticError`) |
| `uint` | unsigned 64-bit integer; for sizes and counts |
| `float` | IEEE-754 binary64 |
| `duration` | signed 64-bit nanoseconds; literals `250ms`, `10s`, `2m`, `1h`, `7d` |
| `bytes` | immutable byte string |
| `text` | immutable valid UTF-8 string; `"a ${x} b"` interpolates |
| `unit` | the empty value `()` |
| `maybe<T>` | `some(T)` or `none` |
| `list<T>` | ordered, value semantics, insertion order preserved |
| `map<K, V>` | ordered by insertion; `K` must be `text`, `int`, `uint`, or an enum |
| `Outcome<T, E = Failure>` | `ok(T)` or `err(E)` |
| `record` | named product type; optional anonymous record `{ a: A, b: B }` |
| `enum` | named sum type with unit, positional, or named-field cases |
| `fn(A, B) -> C` | first-class function value; may capture by value; its type includes its `uses`/`raises` row |
| `Tool<In, Out>` | first-class tool value: metadata + callable typed operation |
| `Task<T>` | handle to a running task returning `T` |
| `Channel<T>` | typed MPMC queue; bounded or unbounded |
| `Stream<T>` | pull stream of values (files, lines, paginated tool results) |
| `Agent<A>` | handle to an instance of agent type `A` |
| `Memory<K, V>` | handle to a declared memory store |

Arithmetic: `+ - * / %` are checked; `/` truncates toward zero; division by
zero raises `ArithmeticError`. Explicit alternatives: `x.wrapping_add(y)`,
`x.saturating_add(y)`, `x.checked_add(y) -> maybe<int>`. `+` on `text` is
concatenation. No implicit numeric conversions: use `to_int()`, `to_uint()`,
`to_float()`, `to_text()`. Fallible narrowing uses `try_to_int()` →
`maybe<int>`.

## 5.3 Records and enums

```tempo
record Owner {
    team: text
    contact: text
    since: duration = 0s          # default value
}

enum FailureKind {
    Unverified
    Denied
    Timeout
    ToolError
}

enum Reply { Accepted, Rejected(reason: text) }
```

- Records are nominal: `Owner` and `Team` with the same fields are different
  types. Fields are read with `o.team`; construction uses `Owner { team: "x",
  contact: "y" }`; missing fields take their defaults or are compile errors;
  unknown fields are errors.
- Anonymous records `{ team: text, count: int }` exist for local bundles and
  are the type of `parallel`/`all` results. They are structural (same fields,
  same types = same type).
- Enums are nominal; cases may be unit (`Accepted`), positional
  (`Rejected(reason)`), or named-field (`Overdue { days: int }`). Recursive
  enums must recurse through a `list`, `maybe`, or record indirection
  (no infinite-size types).
- `when` must be exhaustive. `_` is allowed as the last arm. `x is pattern`
  tests without binding.

## 5.4 Optional and outcomes

- `maybe<T>`: use `?? fallback`, `when`, `is none`, or `?` in a function that
  returns `maybe<U>` (propagates `none`).
- `Outcome<T, E>`: `?` in a function with `raises E` re-raises the error; in a
  function returning `Outcome<U, E>` it returns `err(e)`. `?? fallback`
  replaces `err`/`none` with `fallback`.
- The checker rejects a `?` that no failure can reach (dead error handling is
  an error, not a warning) and an unhandled fallible call in a function without
  `raises`.
- Error types are records or enums that contain only value fields and
  `text`. `Failure` is the standard record error; custom error enums are
  allowed for libraries and tools.

## 5.5 Functions, generics, and constraints

- Function type: `fn(A, B) -> C uses net.get, fs.read raises Failure`. The
  `uses`/`raises` row is part of the type; a value with a larger authority row
  cannot be used where a smaller row is required.
- Generics: `fn first<T>(xs: list<T>) -> maybe<T>`; `record page<T> { items:
  list<T>, next: maybe<text> }`. Type arguments are inferred from value
  arguments; write them when unconstrained (`empty<int>()`).
- Constraints are built-in capabilities of a type parameter, checked when the
  generic is instantiated (the checker reports the missing operation at the
  call site): `Orderable` (for `sort`, `<`), `Textual` (`to_text`),
  `Equatable` (`==`), `Hashable` (map keys). User-defined type classes are
  not part of 0.1; they are reconsidered after the core is stable.
- No subtyping between records or enums. Row subtyping exists only for
  capability rows (`uses`) and error rows (`raises`): a subset is accepted
  where a superset is expected.
- Capability rows on tools as values: `Tool<In, Out>` is parameterized by
  `In` and `Out`; its authority row is stored in metadata and checked at every
  call (static check where the tool is statically known, runtime check at
  capability boundaries).

## 5.6 Capability effects (`uses`)

`uses` lists capability atoms with optional resource filters:

```
uses fs.read("docs/**"), fs.write("out/**"), net.get("api.github.com"),
     net.post("api.github.com"), process.spawn("git"), memory.read("team.owners"),
     memory.write("team.triage"), secret("github.token"), env.read("CI"),
     clock.now
```

- A function with no `uses` clause is pure: it cannot read files, open
  sockets, start processes, read the environment, read the clock, use
  randomness, use a model, or touch memory/secrets. `print` is allowed in pure
  code only through the run's output stream (it is a parameter, not ambient
  authority).
- `uses` clauses on functions are checked against callers: an effect used by a
  callee must appear in the caller's row. A capability filter narrows: a
  caller with `fs.read("docs/**")` can call a function needing
  `fs.read("docs/a.md")`, not the reverse.
- Tool declarations are the public units: the tool's `uses` row is the
  maximum authority it can ever receive. At call time effective authority is
  `tool.uses ∩ caller context ∩ launch grant ∩ package grant`. Runtime checks
  enforce this intersection on every operation, not just at call entry.
- `secret("name")` yields a `Secret` value usable as an argument to
  `net.http`/`process`/`decode` helpers; `to_text()` on a secret is a compile
  error; logs, errors, and traces show `***`. Revealing a secret requires the
  `secret.reveal` capability and is audited.
- `model` is a capability atom (`model.use("local:qwen3-8b")` or a declared
  model profile) and is never implied by `uses` for ordinary code. `model
  none` agents never get it.

## 5.7 Tool and agent types

- A tool declaration `tool read_issue(repo: text, number: int) -> Issue`
  introduces a constant `read_issue` of type `Tool<Args, Issue>` where `Args`
  is the anonymous record of its parameters, and a callable function with the
  same name. `registry.find("read_issue")` returns `maybe<Tool<...>>`-like
  `ToolInfo` values (name, version, purpose, schemas, capabilities, tests,
  fingerprint).
- Input schema generation: each parameter becomes a required property in the
  generated JSON Schema; defaulted parameters become optional with defaults;
  `maybe<T>` is optional/nullable; `Outcome` is not allowed as a tool input or
  output (tools return `T` or raise `E`; the runtime wraps the result in
  `Outcome`).
- `agent resolver` introduces an agent type `resolver` and a factory handle.
  `resolver.start(options) -> Agent<resolver>`. Task methods are typed:
  `worker.investigate(ticket, budget: Budget) -> Task<Report>`; awaiting yields
  `Outcome<Report, Failure>`.
- Memory declarations have typed method signatures derived from `kind`:
  `owners.get(key: Key) -> maybe<Owner>`, `owners.put(value: Owner, ttl:
  duration = default) -> Outcome<unit, Failure>`, `owners.find(field: value,
  limit: int = 20) -> list<Owner>`.

## 5.8 Validation at boundaries

- **Static checking** covers all Tempo source before the first step runs:
  names, types, exhaustiveness, `uses`/`raises`, memory policies, agent and
  tool references, `revise` gates, and `parallel` dependency cycles.
- **Runtime validation** covers values entering from outside: tool inputs and
  outputs, decoded JSON (`decode<T>`), memory reads after schema migration, and
  agent messages. Failures are `InvalidInput`/`InvalidOutput` with a path that
  names the exact field (`input.number: expected int, got text`).
- Tool schema versioning: adding an optional field with a default is
  backward-compatible; removing or retyping a field requires a new major
  version and a migration in the `revise` block.

## 5.9 What is deliberately simple in 0.1

- No inheritance, ad-hoc overloading, operator overloading, implicit truthiness,
  implicit conversions, macros, or dependent types.
- No user-defined type classes yet (built-in constraints only).
- Refinement types such as `text where len > 0` and `int where self > 0` are
  planned for M6 as library-level checked types, not as a core requirement.
- The stage 1 proof slice in `proof/` evaluates without the static checker;
  its values are dynamically tagged. The M1 checker in `src/` enforces the
  core rules above; see section 5.10 for its exact scope.

## 5.10 M1 checker status

The M1 checker (`src/checker*.blood`) enforces: declared types and local
inference; nominal records with defaults and anonymous structural records;
enums with exhaustive `when`; `Outcome`/`maybe` with `?`/`??`; `when` and `is`
patterns; loop, `break`/`continue`, and `return` rules; tool calls typed as
`Outcome<T, Fail>`; `.report` fields on any `Outcome`; and `verify ... else`
blocks that must end in `raise` or `return`.

Simplifications and gaps in M1 (also listed in `docs/03-grammar.md` §3.5):

- Generics are rejected with `E_UNSUPPORTED`; `fn` and `Tool<...>` types are
  not accepted yet. `uint` and `bytes` are carried as `int` and `text`.
- `uses` and `raises` rows are parsed and recorded, not statically checked;
  row subtyping and capability checking arrive with M2/M3. Any error kind is
  accepted where `Failure` is expected, and `Outcome<T, E>` allows only
  `E = Failure` in M1.
- `Task<T>`, `Channel<T>`, `Stream<T>`, `Agent<A>`, `Memory<K, V>`, and
  `any` are rejected with `E_UNSUPPORTED`.
- Built-in type names (`Report`, `Task`, `Failure`, error kinds, `Outcome`,
  `maybe`, `list`, `map`, and the value types) cannot name a record, enum, or
  alias (`E_NAME`).
- An `if` without `else` must have type `unit`, or its branch must always
  exit (`return`, `raise`, `break`, `continue`).
- Constants are checked in declaration order: a constant sees only earlier
  constants; record defaults may use any constant.
- `??` on a non-`Outcome`, non-`maybe` left side needs a fallback of the same
  type and catches failures raised by the left side.
- Tests are checked in a fresh scope: constants are visible, top-level `let`
  bindings are not. A test target identifier must name a declared function,
  tool, or workflow.

## 5.11 M2 checker status

The M2 checker (`src/checker*.blood`) adds:

- **Generics.** Generic functions, tools, workflows, records, enums, and
  aliases accept type parameters. Call sites infer type arguments from value
  arguments; explicit type arguments (`empty<int>()`) work. Generic record
  literals infer type arguments from field values (`page { ... }`). Field
  access, constructors, patterns, and `when` substitute type parameters.
- **Built-in constraints.** Inside a generic body, operations on a type
  parameter record the constraint they need: `<`, `>`, `<=`, `>=` need
  `Orderable`; `==`, `!=` need `Equatable`; text interpolation, `to_text`,
  and `str` need `Textual`; map keys need `Hashable`. Instantiation checks
  the concrete type and reports the missing constraint with `E_CONSTRAINT` at
  the call site. Satisfaction is simple: `text` satisfies all four; `int`,
  `uint`, `float`, and `duration` are Orderable and Equatable; `bool` is
  Equatable; unit enums are Orderable, Equatable, and Hashable; records are
  Equatable when all fields are.
- **`Outcome` rules.** `Outcome<T, E>` accepts `E` = `Failure`, a built-in
  error kind, or a declared error enum or record that contains only value
  fields (bool, int, uint, float, duration, bytes, text, and enums, records,
  maybe, or lists made only of those). Other error types fail with
  `E_OUTCOME`. `Outcome` anywhere in a tool parameter or return type fails
  with `E_OUTCOME`. `?` on a value that is not an `Outcome` or `maybe` is
  dead error handling and fails with `E_OUTCOME`. In a function returning
  `Outcome<U, E>`, `?` on `Outcome<T, E2>` is accepted when `E2` is `Failure`
  or compatible with `E`.
- **Rows and grants.** `uses`/`raises` row checking, package grant
  enforcement, and tool-test stub rows, as described in docs/04-semantics.md
  §4.14.
- **Parallel dependency graph.** Sibling arm names are data-flow
  dependencies. Cycles (including self-references) fail with `E_DAG`;
  dependency arm names are bound in the dependent arm to the dependency's
  success type (`Outcome<T, E>` unwrapped to `T`).
- **Memory and agent reference checks.** Memory and agent declarations
  arrive with their runtimes (M3/M5), so M2 rejects every such reference:
  `memory.*` in a `uses` row or call, `Memory<...>`, `Agent<...>`, and
  `<agent>.start(...)` fail with `E_REF` naming the unknown memory or agent.

Still open in M2 (also see docs/03-grammar.md §3.6): `fn(...)` and
`Tool<In, Out>` types, `Task<T>`, `Channel<T>`, `Stream<T>`, `any`, `spawn`,
`cancel`, `await`, `with`, row checking of `raise` statements, refinement
types, and user-defined constraints are not implemented. `uint` and `bytes`
are still carried as `int` and `text`. Named records and enums are nominal;
anonymous records are structural.

## 5.12 M5 implementation notes

- `Agent.start(...)` and task-call results are typed as `any` by the checker
  in M5 (the runtime returns a record handle / `Task` record); `Agent<...>`
  type syntax remains rejected with `E_REF`/`E_UNSUPPORTED`. Agent task
  arguments and returns are still checked against the task declaration.
- `gather` and `first_ok` accept a `list` of `Task` records or `Outcome`
  values and are typed `any`; the runtime returns `list<Outcome<...>>` and
  `Outcome<...>` respectively.
- Memory methods gained `put_if_version(value, version: int) -> Outcome<unit,
  Failure>`, `version_of(key) -> int`, and session aliases `remember` /
  `forget`; `put_if_version` returns an `Outcome`, not a `bool`. Access
  policies are checked on every call with caller identity `main`.
- `E_AGENT`, `E_WORKFLOW`, and `E_MIGRATE` are the new diagnostic codes.

## 5.13 M6 implementation notes

- `model.ask(...)` type-checks to `any`; static checks (`E_MODEL`) require
  `output: <TypeName>` (or `schema:`) naming a declared record, enum, alias,
  or primitive, a text-literal `provider:` when given, and `uses model.use`
  for any `remote...` provider (also required on `agent ... model
  "remote:..."` declarations). The runtime validates the answer against the
  declared output type before returning it; a mismatched answer is
  `Err(InvalidOutput)` at runtime, not a type error at check time.
- `retry(attempts:, backoff:, base:, on:) { ... }` is typed `any` because the
  block's value type is not tracked through the policy; callers usually
  unwrap it with `when ok/err` or `??`. `retry_delay(attempt: int, backoff:
  text, base: duration) -> duration` and `is_retryable(x) -> bool` are
  statically typed built-ins.
- `E_REVISE` covers static errors in `revise` blocks (unknown tool, no
  candidate, duplicate labels, no gates, unsupported gate expression,
  unsupported promote condition, missing `else keep current`, missing or
  malformed rollback). `E_MODEL` covers invalid `model.ask` calls and remote
  model declarations without `model.use`. `verified` check entries are
  runtime values typed through the existing `Report.checks` list.
