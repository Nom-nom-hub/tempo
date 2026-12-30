# 9. Persistent memory

Memory is a language-level subsystem: source declares what is stored, its
type, its namespace, how long it lives, and who may touch it. The storage
backend is deployment configuration and never appears in Tempo syntax.

## 9.1 Declaration

```tempo
memory team_owners
    kind table of Owner keyed by team
    namespace "team.owners"
    ttl default 30d max 180d
    allow read { resolver, triage }
    allow write { triage }
    allow delete { admin }

session memory scratch
    scope run
    ttl idle 1h
    persist false
```

| Clause | Values | Meaning |
| --- | --- | --- |
| `kind` | `kv of V keyed by text` or `table of V keyed by field` | KV store or typed table (field-keyed) |
| `namespace` | text | Logical namespace; the backend maps it to a physical location |
| `ttl default` | duration | Applied when `put` gives no TTL |
| `ttl max` | duration | Upper bound; longer TTL requests fail `Usage` |
| `version` | integer | Schema version for migrations |
| `allow read/write/delete/query` | set of agent/tool names | Runtime access policy in addition to capabilities |

Session memory clauses: `scope` (`run` = one program run, `agent` = one agent
instance lifetime, `workflow` = one workflow run, including resumed runs),
`ttl idle`, `persist true|false`, `namespace`, `allow`.

## 9.2 Kinds

- **KV (`kv of V keyed by text`)**: `get(key) -> maybe<V>`,
  `put(key, value, ttl: ...) -> Outcome<unit, Failure>`, `remove(key)`,
  `keys(prefix: ...) -> list<text>`. Good for caches, cursors, session facts.
- **Table (`table of V keyed by field`)**: the key is a field of `V`
  (`Owner.team`). Methods:
  - `get(key) -> maybe<V>`
  - `put(value, ttl: ...) -> Outcome<unit, Failure>` (insert or replace by key)
  - `put_if_absent(value) -> Outcome<bool, Failure>`
  - `put_if_version(value, version: int) -> Outcome<unit, Failure>` (M5:
    stale version is `Err(Conflict(...))`; `version_of(key) -> int` reads it)
  - `remove(key) -> Outcome<bool, Failure>`
  - `find(field: value, limit: int = 20) -> list<V>` (equality on a declared
    field; `limit` is capped by the runtime setting)
  - `list(limit: int = 100, after: maybe<text> = none) -> list<V>`
  - `count() -> uint`
- **Session memory** has the KV shape plus `remember(key, value)` (append to a
  session log) and `forget(key)`. Non-persistent session memory disappears
  when its scope ends; persistent session memory is stored under the session
  id and expires by idle TTL.

All fallible methods return `Outcome` so callers see `Denied`, `Expired`,
`NotFound`, `Conflict`, `Storage`, or `Limit` as values. Reads never raise on
a missing key (`none`); they fail only for authorization or backend errors.

## 9.3 Namespaces and access permissions

- A namespace is a dotted text name (`team.owners`). The runtime maps it to a
  backend location (`<data-dir>/memory/<namespace>/...` for local file
  backends). Namespaces are isolated: a handle can only touch its own
  namespace.
- **Two independent checks** apply to every operation:
  1. **Capability check**: the caller's context must contain
     `memory.read("team.owners")`, `memory.write("...")`, `memory.delete("...")`
     or `memory.query("...")` as appropriate.
  2. **Policy check**: the declared `allow` lists name the calling tool, agent,
     or task identity; a caller not listed is denied even if it holds a
     capability.
- The task identity is the innermost tool/agent/task name in the call stack;
  the coordinator's own top-level script identity is `main`.
- `admin` is not magic: a namespace's `delete` list must name an identity that
  exists in the project; bootstrapping an admin agent requires the host grant.
- Denials are `Failure.Denied` and are always audited (identity, namespace,
  operation, time) in the trace and the backend audit log.

## 9.4 TTL, expiration, and limits

- Entry TTL is set per `put` or from `ttl default`. `ttl max` caps it. TTL is
  measured on the backend clock (the virtual clock in `tempo test`).
- Expired entries read as `none`; the backend removes them lazily on access
  and periodically.
- Quotas per namespace (configurable at launch): max entries, max bytes, max
  value size. Exceeding a quota fails `Limit`; nothing is evicted silently.
- `put` is atomic per key. `put_if_version` gives optimistic concurrency
  (compare-and-set on an internal version counter). `find`/`list` are
  snapshot-consistent per call.

## 9.5 Backends (configuration, not syntax)

The runtime defines a small `MemoryBackend` interface:

```
open(namespace, schema) / get / put / put_if_absent / put_if_version / remove
scan(prefix or field filter, limit, cursor) / count / close
```

Implementations, selected in the runtime profile (`tempo.toml`-style launch
config or `tempo run --memory-backend`):

| Backend | Use | Notes |
| --- | --- | --- |
| `memory` | tests and ephemeral runs | Uses Blood `std.SecureMap` (keyed hashing); virtual-clock TTL |
| `file` | default local persistent store | One file per namespace with an append-only log + compaction; atomic writes via `std.sys.AtomicFile`; process lock via `std.sys.Fs.with_lock`; simplest to inspect and back up |
| `kv` | local embedded store | On Blood's `pkg/kv` embedded key-value store (SST v4 at 0.0.26) |
| `sqlite` | local relational store | On Blood's `pkg/bsqlite` (SQLite 3 file format, pure Blood) |
| remote (optional) | shared team memory | Out of scope for M1–M4; requires explicit grants and TLS handled by an audited terminator |

- The same Tempo source runs on any backend. Changing the backend never
  changes value semantics, TTL rules, or access checks.
- Storage data is keyed by namespace and schema version. `memory inspect`
  (`tempo memory list|show` in M5) reads any local backend.
- Schema migrations: each memory has a `version`. On open, if the stored
  version is lower, the runtime runs declared migrations (M5) in a single
  transaction-like pass (copy-on-write snapshot, then swap). Additive
  fields with defaults need no migration; removed or retyped fields require
  one. Opening with an older runtime against a newer version fails `Conflict`.

## 9.6 What memory is not

- It is not a message queue: inter-task communication uses task results,
  channels, or agent mailboxes.
- It is not a secret store: secrets live in the host secret store and are
  reached only through `secret("name")`.
- It is not shared between unrelated programs unless they are granted the same
  namespace by the host; local backends live under the user's Tempo data
  directory, and a program's default grant is its own project namespace.

## 9.7 Implementation notes (Blood)

- The memory engine, TTL sweep, policy checks, and backend adapters are Blood
  modules in the Tempo runtime package.
- `file` backend: `std.sys.Fs` atomic write (`write_atomic`/`AtomicFile`),
  advisory locking (`Fs.with_lock`), JSON or `bind.Pack` encoding.
- Tests run against the `memory` backend with `std.sys.MemFs`-style fakes
  and a virtual clock (`std.tasks.SimClock` / `std.sys.Clock.Test`).
- Untrusted keys use keyed hashing (`std.SecureMap`), never Blood's unseeded
  `Map` (see `01-research-blood.md` §1.4).


## 9.7 M4 implementation notes (2026-12-30)

- **Table field queries are implemented** in `src/memory_lang.blood`. For a
  declaration `kind table of V keyed by field`, the key is the record field
  named after `keyed by`; values are stored as JSON and decoded back to the
  declared record `V`. Implemented methods: `get(key) -> maybe<V>`, `put(value,
  ttl: ...) -> Outcome<unit, Failure>` (insert/replace by key), `put_if_absent(value)
  -> Outcome<bool, Failure>`, `remove(key) -> Outcome<bool, Failure>`,
  `find(field: value, limit: ...) -> list<V>` (named field equality; positional
  `(field_name, value, limit)` also accepted), `list(limit: ..., after: ...) ->
  list<V>`, `count() -> int`, and `keys(prefix: ...) -> list<text>`. Field
  queries use `memory.read("namespace")`; mutations use `memory.write(...)`,
  deletes use `memory.delete(...)`. `put_if_version` / optimistic concurrency,
  session memory runtime methods, and migrations were added in M5 (below).
- **Backend path and namespace configuration.** On native runs the real file
  backend (`real_mem_op`) reads `TEMPO_MEMORY_DIR` for the directory (default
  `/tmp/tempo-m3-memory/`) and `TEMPO_MEMORY_NS_PREFIX` for an optional
  namespace prefix; with prefix `demo` and namespace `team.owners`, the file
  is `<dir>/demo_team_owners.mem`. Environment values are read from the host
  env (CLI process env). `docs/samples/memory.tempo` checks and runs with the
  new table methods;   `examples/toolpkg` uses a capability-granted tool and
  `examples/tooluser` shows explicit enable+grants.

## 9.7 M5 implementation notes (2026-12-30)

- **Optimistic concurrency.** `put_if_version(value, version: int) ->
  Outcome<unit, Failure>` writes only if the stored version equals `version`
  and then stores `version + 1`. A stale version returns `Err(Conflict(stale
  write: key '<key>' expected version N))` and leaves the stored value and
  version unchanged. `version_of(key) -> int` returns the stored version (0
  when the key is absent). `put` still replaces unconditionally and resets the
  version to the declared schema version; use `put_if_version` when newer
  data must not be overwritten.
- **Forward migrations.** A memory declaration may carry `version N` and
  `migrate A -> B { add field = <literal> | set field = <literal> | remove
  field }` clauses before any other clause. At run time the declared version
  is compared with the stored schema version in `<path>.meta` (`version\tN`).
  Older data is migrated forward one step at a time, each applied version is
  appended to `<path>.migrations`, and the new schema version is saved.
  Migration values are JSON strings for table fields (use `"text"`, `"42"`,
  etc.); `remove` deletes a field. Non-forward, duplicate, or gapped chains
  fail check with `E_MIGRATE`. If the stored version is newer than the
  declared version, opening the memory fails with `Err(Conflict(memory
  '<ns>': stored schema version N is newer than declared M))` instead of
  downgrading.
- **Session memory.** `session memory S { ... }` declarations run on the same
  file backend under the run-scoped namespace `session_<run>_<ns>` when
  `TEMPO_WORKFLOW_RUN` is set (default run `default`). `remember` / `forget`
  are accepted as aliases for `put` / `remove` on kv and session memory.
- **Backends and locking.** Implemented backends are the in-memory engine
  (`std.sys.MemFs`-style, used on the VM and in the memory bench) and the
  real file backend (`real_mem_op`, path `<dir>/<ns>.mem` with `TEMPO_MEMORY_DIR`
  and optional `TEMPO_MEMORY_NS_PREFIX`). Every file-backend mutation runs
  under `Fs.with_lock` on `<dir>/.memory.lock`, so concurrent agents and
  processes do not lose updates. The `kv`, `sqlite`, and `remote` backends
  from the target design are not implemented yet; policy checks run with
  caller identity `main` for top-level, workflow, and agent task code.
