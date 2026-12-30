# 10. Security model

Tempo assumes that scripts, tools, packages, and messages may come from an
agent or another untrusted source. The default for untrusted code is **no
authority**: no files, no network, no processes, no environment, no secrets, no
memory, no model, and hard resource limits.

## 10.1 Threat model

| Adversary / input | Example | Primary defenses |
| --- | --- | --- |
| Untrusted script (agent-generated) | code written by a model, pasted by a user | zero ambient authority; explicit grants; sandboxed worker; budgets; audit |
| Untrusted package or tool | a dependency from Git or a registry | capabilities start empty; explicit enable + grants; fingerprint pinning; candidate testing; no build scripts |
| Untrusted tool output / network data | a web page, API response, file | schema validation at every boundary; no `eval`; output is data, never authority |
| Malicious or buggy tool | infinite loop, memory bomb, crash | isolated worker process; wall/step/memory/output limits; kill and replace; trap isolation |
| Prompt-injected agent | instructions hidden in tool output | tool output is plain data; only declared calls and granted capabilities have effect; every action validated and traced |
| Local attacker on the same machine | reading memory stores or secrets | OS file permissions on data dir; secrets kept out of source and traces; opt-in key store |
| Supply chain | tampered package or registry entry | content fingerprints in `tempo.lock`; registry refuses mismatched fingerprints; signatures optional |

Out of scope for the core: a compromised OS or kernel, a malicious host that
grants itself capabilities, hardware side channels, and denial of service
against the host outside Tempo's own resource limits.

## 10.2 Capability model

A **capability** is an unforgeable handle to authority, named by an atom and
narrowed by filters:

| Atom | Filters (examples) | Grants |
| --- | --- | --- |
| `fs.read` | path glob, relative to a granted root | read files and list directories under the roots |
| `fs.write` | path glob + mode (create/truncate/append) | write files; atomic rename inside the same root |
| `fs.delete` | path glob | remove files/directories |
| `net.get`, `net.post`, `net.http`, `net.listen`, `net.socket` | host, port, scheme | make requests or open listeners to named endpoints |
| `process.spawn` | executable allowlist, optional argv prefix | start named programs with no shell |
| `env.read` | variable names | read named environment variables |
| `clock.now` | — | read wall/monotonic time and sleep (virtual clock in tests) |
| `random` | — | OS or seeded randomness |
| `secret` | secret slot names | obtain a redacted handle to a secret value |
| `memory.read/write/delete/query` | namespace names | operate on declared memory stores |
| `agent.call` | agent type names | start or address instances of named agent types |
| `model.use` | model profile names | call a model adapter |
| `channel` | — | create/use typed channels (always local) |
| `code.load` | module/package names | load additional code at run time (usually empty) |

Rules:
- **No ambient authority.** A function with no `uses` has no capabilities.
  Reading a file, opening a socket, reading an env var, using a secret, or
  calling a model always requires a declared atom.
- **Intersection at every call.** Effective authority =
  `callee.uses ∩ caller context ∩ launch grant ∩ package grant`. Every
  boundary (tool call, agent task, workflow step, worker RPC) recomputes the
  intersection; a child can never have more authority than its parent.
- **Attenuation only narrows.** Passing a context with smaller filters or a
  subset of atoms is always allowed; widening is impossible.
- **Unforgeable handles.** Capability contexts are created by the runtime at
  launch; scripts receive handles, never raw tokens. A capability value cannot
  be serialized, copied out of the process, or reconstructed from text.
- **Runtime enforcement.** Checks happen when an operation is attempted, not
  only when code loads. A denied operation fails `Failure.Denied` (exit 3 if
  unhandled) before any side effect.
- **Audit.** Every capability use and every denial produces an audit record:
  caller identity, atom, filter, target, outcome, task id, trace id, time.

Blood's own package `caps` are compile-time, per-package, and do not filter
paths or hosts (`01-research-blood.md` §1.4). Tempo therefore implements its
capability contexts in the Tempo runtime and does not treat Blood `caps` as
the security boundary for Tempo scripts.

## 10.3 Grants and launch policy

- The **host** starts a run with a grant: `tempo run app.tempo --grant
  grants.tempo --profile local`. A grant file lists atoms with concrete
  filters:
  ```tempo
  grant {
      fs.read: ["./docs/**"],
      fs.write: ["./out/**"],
      net.get: ["api.github.com:443"],
      secret: ["github.token"],
      memory.write: ["team.triage"],
      process.spawn: [],
      model.use: [],
  }
  ```
  With no grant file, `tempo run` uses the **no-authority profile**: only pure
  computation, printing, and task/memory handles explicitly passed by the host.
  Interactive `tempo run --ask` may ask the owner once per run group; CI and
  agent-invoked runs never prompt and use the profile file.
- **Package grants** (`tempo.pkg`): a dependency is enabled with a grant that
  cannot exceed the launch grant. Importing a package grants nothing.
  Transitive dependencies need an explicit grant chain in the manifest, like
  Blood's `Grant { via }` idea, implemented by Tempo.
- **`allow_ffi`-equivalent:** Tempo tools do not load native libraries into the
  runtime process. Native tools (compiled by Blood) run as separate worker
  processes under `process.spawn`-style restrictions, so native code never
  inherits the runtime's memory or capabilities beyond its declared atoms.
- **Profile files** (`tempo.profile` in the project or user data dir) define
  named grants and limits; a profile can narrow the CLI grant but never widen
  beyond the host grant.

## 10.4 Isolation tiers

| Tier | Used for | Isolation | Cancellation / kill |
| --- | --- | --- | --- |
| 0. In-process | Tempo runtime, pure functions, `@inline` tools with no OS capabilities | shared address space, no authority beyond context; budgets checked by runtime | cooperative only; must be pure/short |
| 1. Tool worker process | all tools that use OS capabilities, secrets, memory, models, or native code; all untrusted or agent-generated code that the host marks `untrusted` | separate OS process, scrubbed environment, dedicated cwd, OS resource limits, capability RPC with intersection checks | terminate process (POSIX process group; Windows Job Object), then replace |
| 2. WebAssembly sandbox (later) | untrusted pure code, plugin snippets | single-threaded Wasm with no imports except capability functions | instantiate/drop instance |
| 3. Remote runner (optional, later) | distributed workers | network boundary + capability service tokens | remote cancel + lease expiry |

Rules:
- The runtime process never evaluates untrusted code in tier 0. Loading a
  script from a file the owner did not author (for example a downloaded
  workflow) runs it as tier 1 unless the owner explicitly marks it trusted.
- A tier 1 worker starts with an empty environment except an explicit allowlist
  (and never inherits secrets except through RPC after a capability check).
  Its working directory is a fresh directory under the run's sandbox root.
  It has a wall deadline, memory cap, open-file cap, output-size cap, and no
  network unless the granted atoms include it (enforced by the worker host and,
  where available, the OS sandbox).
- If the platform cannot provide a required isolation feature for an untrusted
  run, the run fails `Unavailable` with an explanation. Tempo does not fall
  back to unsandboxed execution for untrusted code.

## 10.5 Filesystem boundary

- **Rooted paths.** A grant names roots (`./docs/**`). Any path from a script
  is resolved with the platform's real-path rules against those roots:
  normalize `.` and `..`, resolve symlinks and junctions, re-check the final
  target against the allowlist. A symlink that escapes the root is denied.
- **Separate read/write/delete.** Read grant never implies write. Write never
  implies delete. Atomic write (`.tmp` + rename) is permitted only inside the
  granted root and only when `fs.write` allows the target.
- **Platform traps handled centrally** by the PAL: Windows device names,
  trailing dots/spaces, alternate data streams (`:`), UNC paths, long paths;
  macOS case-insensitivity and Unicode normalization; Linux `/proc`, `/sys`,
  and `..` races. Tests for each live in the PAL test suite.
- **Env and cwd** are not implicit capabilities. `cwd` defaults to the run's
  sandbox root; reading `env.read` requires the atom.

## 10.6 Process boundary

- `process.spawn` grants name executables explicitly (absolute path or an
  allowed name resolved on a controlled `PATH`). No shell is used: argument
  vectors are passed directly. Shell strings are never constructed from
  interpolated input unless the program itself is an explicitly granted shell.
- Child environment is an allowlist (`PATH` trimmed, no secrets). Working
  directory is inside the sandbox root. Timeouts kill the whole process tree
  (process group on POSIX, Job Object on Windows — both exist in Blood's
  `std.sys.Process`).
- Output capture is bounded (bytes per stream and total); exceeding it kills
  the child and fails `Limit`.
- Tool workers use the same mechanism with no shell and no ambient env.

## 10.7 Network boundary

- Grants name scheme + host + port (`net.get("api.github.com:443")`). The
  runtime's HTTP layer checks:
  - the request scheme and method against the atom (`net.get` allows GET/HEAD;
    `net.post` allows POST/PUT/PATCH; `net.http` allows general HTTP methods);
  - the resolved host and port against the allowlist **before DNS** and
    **after DNS** (the connection goes to an address the host resolved to an
    allowed name; redirects are re-checked on every hop; cross-host redirects
    fail unless the new host is granted);
  - response size, request body size, header count, and time against limits.
- Raw sockets (`net.socket`, `net.listen`) are separate atoms and are refused
  for untrusted runs by default.
- TLS: the trusted default is to let an audited terminator or platform TLS
  handle encryption. Tempo does not present Blood's unaudited `pkg/tls` as
  production-safe; builds that need TLS label the provider. Certificate
  validation and hostname verification are required on every HTTPS call;
  disabling them is not a supported option in the runtime.
- Local-only mode (`--offline`) grants no network atoms and fails any attempt
  with `Denied`.

## 10.8 Secrets

- Secrets live in the host secret store (environment slot mapping, OS keychain
  adapter later, or a file backend with owner-only permissions). Source code
  names a slot: `secret("github.token")`.
- `Secret` values are opaque handles. They can be passed to network/process
  APIs that accept secrets, or revealed only with `secret.reveal` (separate
  atom, always audited). Formatting, logging, error messages, traces, and
  reports show `***`.
- Tool workers receive secret values only inside the worker for the duration of
  a granted call, never in the environment or command line, and never in
  trace/RPC payloads.

## 10.9 Resource limits and denial of service

Limits are carried in the capability context and enforced by the runtime:

| Limit | Applies to | On exceed |
| --- | --- | --- |
| wall time (`timeout`, task budget) | task, tool call, agent task, whole run | cancel and join; worker terminated; `Timeout` |
| steps (evaluation steps) | task, tool call | `Limit` (step budget) |
| memory | worker process | kill worker; `Limit` |
| output bytes | tool call, run | truncate-and-fail `Limit` (never silently truncate) |
| parallel arms / worker slots | combinator `limit`, pool size | queue (no over-admission) |
| fan-out count | task tree | `Limit` when a task creates more than its configured maximum |
| mailbox / channel depth | agent mailbox, bounded `Channel` | send fails `Limit` / blocks per channel kind |
| memory quotas | namespace | `Limit` |
| retries | `retry` policy | stop with the last error |

Every loop and call checks step/wall budgets at defined points so a runaway
script ends as a structured `Limit` or `Timeout`, not a hung process.

## 10.10 Untrusted tool evolution

- Candidates run in a sandbox namespace with candidate capabilities (never
  the active version's live resources) and cannot write production memory
  namespaces.
- Gate evaluation is itself authorized: `bench`/`tests`/`canary` require host
  grants; a `revise` block cannot grant itself capabilities.
- Promotion requires `else keep current`, all gates true, and
  `review_approved`; the audit record includes gate outputs, benchmark
  numbers, fingerprint diff, schema diff, capabilities diff, approver, and
  time. Permission widening is always a gate failure unless a human review
  explicitly accepts the new permission list (which is shown in the diff).
- Rollback is atomic and audited. A failed gate or missing review leaves the
  active version untouched.

## 10.11 Cryptography stance

- Use vetted primitives from Blood's `std` where they exist, but treat
  `std.crypto`, BLAKE3, and TLS packages as **unaudited** (Blood's own
  warning). Hashing for fingerprints and change detection is not a security
  proof; signatures and encryption at rest are opt-in features that must name
  the provider and its audit status in `tempo doctor`.
- No custom cryptography in Tempo. Randomness for tokens/ids uses
  `random.secure()` when granted; tests use seeded randomness.

## 10.12 Failure defaults

- Deny by default, fail closed, and report why (`Denied`, `Unavailable`,
  `Limit`, `Timeout`) with a trace span.
- No "temporary" bypass flags in the CLI or runtime. Profiles can only narrow.
- Security-relevant behavior (grants, denials, worker start/kill, promotion,
  rollback, secret reveal) is always recorded in the audit log, even when
  tracing is otherwise off.
