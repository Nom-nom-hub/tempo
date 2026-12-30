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


## 7.8 M4 implementation notes (2026-12-30)

- **Registry file and model.** `src/m4.blood` is the pure model; `src/m4_disk.blood`
  reads/writes `$TEMPO_REGISTRY_DIR/registry-v1.txt` (default
  `$HOME/.tempo/registry/registry-v1.txt`). Each `tool` line stores escaped
  name, version, purpose, `|`-joined uses, raises, input schema, output schema,
  fingerprint, `|`-joined test names, state, source path, and function name;
  an `active` line stores the active version per tool. Two tools with the same
  name and version but different fingerprints are refused with `E_TOOL`
  ("conflicting fingerprints"); the same fingerprint re-registers idempotently.
  New versions of an existing name start `candidate`; the first version is
  `active`; `tempo tool activate <name> <version>` changes the active pointer.
- **Tool records and cards.** `ToolRec` (name, version, purpose, uses, raises,
  input_schema, output_schema, fingerprint, tests, state, source_path,
  func_name) is the card source. `m4_card_json` prints name, version,
  description, state, fingerprint, capabilities, tests, source, input_schema,
  output_schema; `tempo tool list` prints one tab-separated summary line per
  version; `tempo tool show <name> [version]` prints the card. `tempo tool
  schema <name>` prints `{name, version, input, output}` from the registry;
  `tempo tool schema <path> <tool>` keeps the M2 manifest-level form.
  `tempo tool test [path]` runs the declared `test <tool>` blocks through
  `run_tests` and prints `N passed, M failed, T total tool tests` (default path
  is the current directory); `tempo tool bench` measures the benchmark numbers
  in `docs/13-roadmap.md`.
- **Invocation pipeline.** `m4_pipeline_call(program, rec, input_json,
  caller_grants, timeout_ns)` runs in this order:
  1. parse input JSON and validate it against the tool's parameter schema
     (`InvalidInput` -> `E_INPUT`), including defaults, unknown fields, missing
     required fields, records, lists, maybe, maps, enums;
  2. check caller grants cover `rec.uses` (`Denied` -> `E_CAP`);
  3. ensure/reuse the persistent worker for the tool version and send the
     call: worker validates input again, runs `eval_tool` (requires -> body ->
     ensures), replies JSON `{ok,value}` or `{ok:false,kind,message}`; missing
     reply with dead/zombie worker -> `Crash` (`E_CRASH`), deadline ->
     `Timeout` (`E_TIMEOUT`), `PreconditionFailed` -> `E_PRE`, `Unverified` ->
     `PostconditionFailed` -> `E_POST`;
  4. validate worker output JSON against the tool's return type
     (`InvalidOutput` -> `E_OUTPUT`).
  `tempo tool call` prints the JSON value and exits 0; pipeline failures print
  `error[E_*]` on stderr and exit 3; usage/check errors exit 2. Caller grants
  default to the tool's own `uses`; set `TEMPO_CALLER_GRANTS` (`;;`-separated)
  to override (an empty value grants nothing). `TEMPO_TOOL_TIMEOUT_MS` sets
  the deadline (default 10000 ms) and `TEMPO_BIN` selects the executable used
  to spawn workers.
- **Persistent workers.** `src/m4_disk.blood` spawns `tempo m4-worker <source>
  <dir> <func>` detached per tool version, keyed by source+func+version+
  fingerprint under `/tmp/tempo-m4-workers/<hash>/`. The parent writes `req`
  (`<id>\n<json>`), polls for `resp.<id>` every 1 ms, and the worker loop polls
  for `req` every 1 ms. The worker writes `pid`, `ready`; cleanup kills the pid
  tree and removes `req`, `resp`, `pid`, `ready`, `stop`. A worker that exits is
  detected via `kill(pid, 0)` and `/proc/<pid>/stat` Z state; cleanup runs and
  the next call starts a replacement. Timeout sends the kill tree and returns
  E_TIMEOUT.
- **Cross-project reuse and grants.** Package manifests carry `enabled_tools`
  and `grants`. `pcmd_load_program` checks that each enabled tool resolves to a
  declaration in the package/dependencies (`E_TOOL`) and that the package
  `grants` row covers every `uses` entry of that tool (`E_CAP`) before the
  program runs; tool declarations are also checked against grants. A caller
  can call only enabled tools; the tool's own `uses` still gate its body at
  runtime. `github:owner/repo@tag` dependencies are fetched into
  `.tempo/pkg-cache/<dep>/<tag>` and listed in `tempo.lock` with their files
  excluding `.tempo`. M7 validates `owner/repo` and tag characters and starts
  `git clone -q --depth 1 --branch <tag>` with an argument vector (no shell);
  removal uses `Fs.remove_tree` instead of a shell command.
- **MCP.** `tempo serve --mcp` reads stdin incrementally (M5, see
  `docs/11-runtime.md`), answers each JSON-RPC 2.0 line as soon as its newline
  arrives, and writes one JSON line per request: `initialize` returns
  protocolVersion `2025-06-18` plus `tools` capability; `notifications/
  initialized` has no reply; `ping` returns `{}`; `tools/list` returns active
  registry tools with `name`, `description`, `x-version`, `x-fingerprint`, and
  `inputSchema`; `tools/call` runs `m4_pipeline_call` with caller grants from
  `TEMPO_MCP_GRANTS` (`;;`-separated, empty by default; the tool's own `uses`
  are never used as caller grants) and returns MCP
  `content: [{type:"text",text:...}]` and `isError` on failure. Request lines
  are capped at `M4_MCP_MAX_LINE` = 1,048,576 bytes; a longer line returns a
  JSON-RPC `-32600` error response and exits 1. Unknown methods return
  JSON-RPC error `-32601`. Live streaming was added in M5: a request is
  answered before stdin closes; only these methods are implemented/tested.
- **MCP and tool tests.** `src/m4_tests.blood` covers JSON parse/dump, schema
  input/output validation, registry versions/fingerprints/conflicts/activation,
  encode/decode, cards, grants, MCP builders, and diagnostic mapping;
  `src/m4_real_tests.blood` covers real worker reuse/crash replacement and all
  pipeline failures (including a side-effect file proving precondition failure
  happens before the body), MCP over stdio, cross-project package enable/deny,
  table memory config, and `tool bench`.

## 7.10 M6 implementation notes

The M6 implementation covers the single-name, selected-candidate subset of
§7.7; where this section and §7.7 differ, this section is what the code does.

- **Commands.** `tempo tool revise <name> [--dry-run] [--candidate <label>]
  [path]` loads the package/program at `path` (default `.`), finds the `revise`
  block(s) for `<name>` (all blocks whose tool matches; with `--candidate
  <label>` the block containing that candidate, otherwise the first block and
  its first candidate), resolves the candidate source path relative to the
  package/source location, registers the candidate as a new version with
  state `candidate`, and evaluates its gates. `--dry-run` prints the trusted
  active version and fingerprint, the candidate label/source/version, each
  gate expression text, the promote/else/rollback lines, and `dry-run: no
  changes made`; it does not write the registry, approvals, canary file,
  audit log, or candidate sandbox.
- **Gate evidence.** `tests`/`verified` run `tempo m6-suite` on the candidate
  source in a sandboxed child (see `docs/04-semantics.md` §4.16);
  `bench` measures the candidate sandboxed worker against the trusted worker
  pipeline with 1 warmup + 5 samples and reports nearest-rank p50/p95/p99 in
  nanoseconds; `permissions` compares declared `uses` with `m4_tool_grants`;
  `review_approved` checks `<registry>/approvals.txt` entries written by
  `tempo tool approve <name> <version> <reviewer> [reason]` (bound to
  name+version+fingerprint); `canary("name")` computes `error_rate`,
  `latency_p95` (ms), and `verified_rate` from `<registry>/canary-<tool>.txt`
  written by `tempo tool canary <name> <ok|fail|unverified|latency:ms>`.
  Candidate bench inputs are derived from the parameter types (`text` ->
  `"x"`, `int` -> `1`, `bool` -> `true`, records recursively); the benchmark
  gate itself is still a normal expression such as
  `bench("b").p95 <= current.bench("b").p95 * 100.0`.
- **Promotion and audit.** All gates plus the `promote ... when` expression
  must be true. Promotion activates the candidate, appends a `promoted` line
  to `<registry>/audit.log` (JSON: `time_ns`, `actor`, `tool`, `action`,
  `from_version`, `to_version`, `from_fingerprint`, `to_fingerprint`, `gates`,
  `bench`, `schema_diff`, `reason`), and arms `<registry>/revise-state.txt`.
  Rejection leaves the trusted version active, appends a `rejected` line with
  the gate results and first failing reason, and exits 1. `tempo tool canary
  <name> <signal>` records the signal; if an armed rollback condition on the
  tool becomes true it activates the trusted version, appends a `rolled_back`
  line, and clears the armed line. The audit log therefore shows both the
  promotion and the rollback.
- **`tempo tool approve`** refuses an unknown name/version and requires a
  reviewer; the optional reason is recorded in the approvals file.
- **Example.** `examples/m6/` demonstrates the full loop: register `classify`
  v1.0.0, `tool revise classify --dry-run`, a rejected candidate
  (`classify_bad` fails tests/verified/bench), approve then promote
  `classify_good` to `2.0.0-rc.2`, then `tool canary classify fail` rolls
  back to `1.0.0`. The example notes show the exact command order (a candidate
  must have been registered by a first `revise` run before `tool approve` can
  bind its fingerprint).
- **Limits.** Registry-backed revise/approve/canary/rollback are native-build
  commands (VM tests cover the pure gate evaluator, rollback specs, stats,
  audit JSON, model validation, retry helpers, and diagnostic codes; the
  example itself runs on both engines). One candidate is evaluated and
  promoted per `revise` invocation (select with `--candidate`); competing
  candidates are not ranked. Candidate suites must be named and callable from
  a `test` block (use `test <tool> "<suite>"` when the tool has `uses` rows).
  Remote model transport is not implemented.

## 7.11 M7 implementation notes

- `tempo doctor` (`src/m7.blood`, `Command.Doctor` in `src/cli.blood`) checks
  Blood version, Clang, native build path, registry health, memory store
  writability, and model provider configuration. `tempo help` and the CLI
  table in `README.md` list it. See `docs/13-roadmap.md` M7 status for real
  output.
- Security fixes F1–F6 and P1 are recorded in `docs/14-security-review.md`:
  physical path containment for the real filesystem host; separate
  `fs.delete` authorization; MCP caller grants from `TEMPO_MCP_GRANTS`; 1 MiB
  MCP line cap; validated `github:` repository/tag names passed to `git`
  without a shell; `process.run` child environment is `PATH` only; and
  `path_os_current()` for real host path rules.
- `tempo tool call` still defaults caller grants to the tool's `uses`
  (`TEMPO_CALLER_GRANTS` overrides); the MCP server now defaults to empty
  grants (O7 in the review).