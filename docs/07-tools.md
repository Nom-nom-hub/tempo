# 7. Native tool system

Tools are first-class values in Tempo. A tool is a named, typed, versioned,
capability-declared operation with tests, a purpose text for agents, a
fingerprint, and an execution policy.

## 7.1 Definition

```tempo
## Read one issue from GitHub and verify the answer matches the request.
tool read_issue(repo: text, number: int) -> Issue
    version 1.0.0
    purpose "Read one issue from GitHub and verify its number."
    uses net.get("api.github.com"), secret("github.token")
    raises ToolError
    ensures result.number == number
{
    ...
}
```

A `tool` declaration provides:

| Part | Source | Used for |
| --- | --- | --- |
| name | declaration | registry key, trace names, prompts |
| purpose | `purpose` or the `##` doc comment | discovery by agents and humans |
| version | `version X.Y.Z` | immutable identity, `revise`, pinning |
| input type | parameters (defaults included) | runtime validation + JSON Schema |
| output type | return type | runtime validation + JSON Schema |
| failures | `raises E` | structured errors |
| authority | `uses` | call-time capability check |
| contracts | `requires` / `ensures` | pre/post checks around side effects |
| implementation | body | runs in an isolated task/worker |
| tests | `test tool_name "..."` blocks | gate for registration and evolution |

The tool name is also a callable function and a value of type
`Tool<InputRecord, Output>`. Passing a tool as a value lets a coordinator
choose a tool at run time: `let t = registry.pick("read_issue", version:
best)` then `t.call(input)`.

## 7.2 Registry

The runtime keeps a **tool registry** with these operations (CLI and library):

- `registry.register(decl)` — at package load, tools are registered as
  **declared** entries, not active. A tool becomes callable when its package is
  trusted (local project entry or an installed package granted by the owner)
  and its tests pass (or tests are explicitly skipped by policy for
  non-mutating tools).
- `registry.find(query) -> list<ToolInfo>` — search by name, purpose text,
  capabilities, tags, package, and version status. Discovery never returns a
  candidate as callable.
- `registry.inspect(name, version?) -> ToolCard` — full metadata: schemas,
  capabilities (with filters), tests and last results, benchmarks, versions,
  fingerprints, owner package, promotion/rollback history.
- `registry.call(name, input, version: ..., timeout: ..., context: ...) ->
  Outcome<Output, Failure>` — invokes through the full pipeline in §4.7.
- `registry.versions(name) -> list<VersionInfo>` — active (trusted), previous
  versions available for pinning/rollback, and candidates (never callable).
- Registry entries are **content-addressed**. `fingerprint = hash(normalized
  source + compiled artifact + declared caps + input/output schema)`. Two tools
  with the same name and version but different fingerprints are a conflict and
  are refused at load time.

**Storage.** The registry persists under the user's Tempo data directory
(`~/.tempo/registry/<name>/<version>.json` plus artifact blobs) and in each
project's `tempo.lock` for pinned versions. It is a small Blood module backed
by `std.sys.Fs` atomic writes; the source of truth for a tool's body is the
owning package, and the registry caches metadata, artifacts, tests, and
benchmarks.

**Traces and reports.** Every registry call creates a span with tool name,
version, fingerprint, attempt, bytes in/out, outcome, and duration. The report
is attached to `verified` and written by `--report`.

## 7.3 Invocation pipeline (normative)

1. Resolve name + version (default: the active trusted version; candidates are
   never resolved by default).
2. Authorize: effective capability context must cover every `uses` atom and
   filter. Deny → `Failure.Denied` (exit 3 if unhandled).
3. Validate input against the schema. Error → `InvalidInput` with a JSON path.
4. Check `requires`. Error → `PreconditionFailed` with no side effect.
5. Run the body as an isolated task with limits (wall time, steps, memory,
   output size) in an in-process task (pure or `@inline` tools) or a tool
   worker process (default for any tool that uses OS capabilities).
6. Validate output against the schema; check `ensures`.
7. Record span, append to trace, return `ok(output)`.

A crash or trap in step 5 is reported as `Failure.Internal` (retryable unless
the tool declares `retry: never`). If step 6 fails after a side effect, the
outcome is `InvalidOutput` with `retryable: false` and
`side_effect_committed: true` in the span.

## 7.4 Permissions

- A tool's `uses` list is its maximum authority. It can never call a capability
  it did not declare, even if its caller has that capability.
- A caller can pass a narrower context: `tool_ctx` with fewer filters (for
  example `fs.read("docs/public/**")` instead of `fs.read("docs/**")`).
- Tools cannot see caller secrets they were not granted. `secret("name")`
  names a secret slot; values are injected by the host secret store, never
  embedded in source, traces, or errors.
- `registry.inspect` shows a tool's capabilities, filters, and package origin
  before use. `tempo cap` lists granted capabilities and the tools that can
  use them.

## 7.5 Validation and testing

- Input/output types generate JSON Schema (`tempo tool schema read_issue`).
  Schema generation is deterministic so agents and MCP clients can cache it.
- `test tool_name "name" { ... }` blocks run the tool through the same
  pipeline with a **test capability context**: network, filesystem, clock,
  random, and secret slots are replaced by stubs declared in the test
  (`net.stub`, `fs.stub`, `clock.fixed`, `secret.test`). A tool with untested
  failure paths still passes, but `tempo tool test --coverage` reports
  uncovered failures.
- Tool tests are gates: a new version cannot be promoted if any of its tests
  fail; a regression in a trusted tool's own test suite blocks further calls
  after the active version is pinned to the last passing fingerprint (the
  registry never switches versions silently; it reports the conflict).
- `test "..." { ... }` (without a tool name) runs ordinary unit tests of
  functions and workflows.

## 7.6 Versioning and reuse across projects

- Semantic versioning: breaking signature, capability, or behavior changes
  require a major version; new optional inputs or new tools are minor; fixes
  are patch.
- Tools are reused across projects by **packages**: a package declares tools
  in modules; `tempo.pkg` depends on it by path or by `github:owner/repo@tag`
  (or a future registry). `tempo pkg add` (planned CLI) vendors nothing; it
  writes the dependency and lock entry. `tempo.lock` pins name, version,
  source, and fingerprint.
- Importing a package does not activate its tools. Activation requires an
  explicit `enable` decision in the project manifest (or a grant by the owner
  at install time), because tools can carry capabilities. Enabled tools keep
  their capability declarations; the manifest's `grants` and the launch
  profile further narrow them.
- A workflow can pin a tool version per call: `read_issue@1.0.0(input)`.
  Unpinned calls use the project's pinned active version, never "latest from
  the network".
- **MCP interop:** every enabled tool can be served as an MCP tool
  (`tempo serve --mcp`) or called through an MCP client; the MCP schema is the
  generated JSON Schema. This uses Blood's `pkg/mcp` (server/client core,
  2026-07-28 protocol era) as the protocol implementation.

## 7.7 Tool evolution (`revise`)

Trusted tools are never replaced silently. Evolution is a declared, gated
process:

```tempo
revise merge_pull_request {
    candidate merge_v2 from "tools/merge_v2.tempo" as 2.0.0-rc.1
    gate tests("merge_cases").all_pass
    gate bench("merge_bench").p95 <= current.bench("merge_bench").p95 * 0.9
    gate permissions(merge_v2) within permissions(merge_pull_request)
    gate verified("merge_cases").all_pass
    gate review_approved
    promote 2.0.0-rc.1 when all_gates_pass and review_approved
    else keep current
    rollback to 1.2.0 when canary("merge_prod").error_rate > 0.01
}
```

Steps and rules:

1. **Candidate build.** The source is compiled and validated in isolation
   under the intersection of its own `uses` and the current tool's
   capabilities. It cannot serve calls and cannot write memory namespaces
   outside a sandbox namespace.
2. **Gates.** Each `gate` is a boolean expression evaluated in order; all must
   be true. Built-in gate values:
   - `tests("suite")` → `{ all_pass, passed, failed, coverage }`
   - `bench("suite")` → `{ p50, p95, p99, n, samples }` (statistically measured,
     same machine, interleaved with the current version)
   - `verified("suite")` → results of `verified` contract checks
   - `permissions(tool)` → capability set; `within` checks subset
   - `review_approved` → a named human or authorized reviewer agent approved
   - `canary("name")` → health signals (`error_rate`, `latency_p95`,
     `verified_rate`) from canary calls routed to the trusted version
3. **Alternatives.** Several `revise` blocks (or several candidates in one
   block) may compete; each candidate is measured against the current version
   and against the others. Only one can be promoted per name; losers remain
   recorded as candidates with their gate results.
4. **Promotion.** Runs only if every gate passed, `review_approved` is true,
   and the block contains `else keep current`. Promotion writes an audit record
   (who, when, gates, benchmark numbers, old/new fingerprints, schema diff)
   and switches the active pointer atomically per project.
5. **Rollback.** `rollback to X when cond` is armed after promotion. When the
   condition is observed true by the canary monitor, traffic returns to version
   X atomically; an audit record is written. Rollback never rebuilds anything.
6. **No path around the gates.** `tempo tool promote`, registry APIs, or
   package installs cannot change the active version without a `revise` record
   and its gates. Editing source in place changes the fingerprint, which is a
   conflict and is refused until declared as a new candidate.

## 7.8 Tool documentation for agents

Every tool's `ToolCard` (JSON) contains: name, version, purpose, when-to-use
guidance (from the doc comment), input schema, output schema, failure kinds
with retryability, capability summary (human-readable filters), examples from
tests, benchmark summary of the active version, and deprecation notes. This is
what `registry.find` returns to an agent and what `tempo tool show --json`
prints. It is generated from the declaration; it cannot drift from the code.

## 7.9 Implementation notes (Blood)

- Registry, schema generation, validation, and gate evaluation are Blood
  modules in the Tempo runtime package (M2–M3).
- Tool bodies run as Tempo tasks in the Tempo runtime. Native tools (written in
  Blood and compiled with `blood build --emit cdylib` or as an executable) run
  behind the same pipeline in a tool worker process and communicate through a
  typed JSON/MessagePack protocol on stdin/stdout (Blood's `std.sys.spawn_io`,
  `std.json`, `bind.Pack`).
- Content hashing uses a keyed hash suitable for untrusted input
  (`std.SecureMap` for in-memory lookups; BLAKE3 is available in Blood but
  flagged unaudited for cryptographic use — registry integrity uses it only
  for change detection, and signatures are a separate opt-in).

## 7.7 M2 implementation notes

- **JSON Schema generation.** `src/tool_schema.blood` turns a `tool`
  declaration into deterministic JSON Schema. `tempo tool schema <path>
  <tool>` prints one document with `name`, `version`, `purpose`, `input`,
  `output`, `uses`, and `raises` (default `Failure`, or `never`). Mapping:
  `int` to integer, `float` to number, `bool` to boolean, `text` to string,
  `duration` to string/duration, `uint` to integer with minimum 0, `bytes` to
  string/byte, `unit` to null, `list<T>` to array, `map<K, V>` to object with
  `additionalProperties`, `maybe<T>` to `oneOf [T, null]` (and the parameter
  is optional), records to object with `properties`/`required`, unit-only
  enums to a string `enum`, and payload enums to `oneOf` of case objects.
  Input properties follow parameter order; defaulted parameters are optional
  and literal defaults carry a JSON `default`. `Outcome`, `fn`, `Tool`,
  `Task`, `Channel`, `Stream`, `Agent`, `Memory`, `any`, unknown types, and
  generic or recursive records/enums fail with `E_TOOL`.
- **Declared-state registry.** `src/registry.blood` registers every `tool`
  declaration as `Declared` (never active) with its schemas, uses, raises,
  test names, and a 64-bit FNV-1a fingerprint over name, version, purpose,
  raises, uses, rendered `requires`/`ensures`, and schemas (not body source).
  Two tools with the same name and version and different fingerprints fail
  with `E_TOOL` ("conflicting fingerprints"). Same name with different
  versions is allowed. The persistent user-directory registry, active and
  candidate states, version promotion, and worker execution remain M4.
- **Tool tests.** `test tool "..."` blocks run through the normal tool
  pipeline with stub capabilities: the target tool's `uses` row is the test
  authority row (plus package grants), and `tempo test` prints `[stubs: ...]`
  on tool-test lines. `with net.stub(...)` layers are still rejected with
  `E_UNSUPPORTED`.
