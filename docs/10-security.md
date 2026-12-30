# 10. Security model

Tempo assumes that scripts, tools, packages, and messages may come from an
agent or another untrusted source. The default for untrusted code is **no
authority**: no files, no network, no processes, no environment, no secrets, no
memory, no model, and hard resource limits.

This document is the target security model. For what is implemented in 0.1.0,
what M7 fixed, and what is still open, read `docs/14-security-review.md`.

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
  In 0.1.0 these records stay in memory for the run; they are not persisted
  (`docs/14-security-review.md` O6).

Blood's own package `caps` are compile-time, per-package, and do not filter
paths or hosts (`01-research-blood.md` §1.4). Tempo therefore implements its
capability contexts in the Tempo runtime and does not treat Blood `caps` as
the security boundary for Tempo scripts.

## 10.3 Grants and launch policy

- In the target model the **host** starts a run with a grant:
  `tempo run app.tempo --grant grants.tempo --profile local`. A grant file
  lists atoms with concrete filters. In 0.1.0 grant files, profiles, and
  `--ask` are not implemented; authority comes from package `grants` in
  `tempo.pkg` and the `TEMPO_CALLER_GRANTS` / `TEMPO_MCP_GRANTS` environment
  overrides (`docs/14-security-review.md` O7, O9):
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
| 1. Tool worker process | all tools that use OS capabilities, secrets, memory, models, or native code; all untrusted or agent-generated code that the host marks `untrusted` | separate OS process, explicit environment vector, capability checks in the parent and worker; candidate suites use sandbox directories. OS-level confinement and rlimits are not applied in 0.1.0 (O2, O3) | terminate process; kill helpers use POSIX `/bin/sh` scripts (`ps -A`, `ps -o stat=` fallback, `kill`), so Windows tree kill is not implemented (O2) |
| 2. WebAssembly sandbox (later) | untrusted pure code, plugin snippets | single-threaded Wasm with no imports except capability functions | instantiate/drop instance |
| 3. Remote runner (optional, later) | distributed workers | network boundary + capability service tokens | remote cancel + lease expiry |

Rules:
- In 0.1.0 the runtime runs tool calls in a worker process (`TEMPO_BIN` and
  explicit environment variables), and tool workers call the binary directly.
  `process.run` passes only `PATH` to its child (fixed in M7).
- Workers and tasks do not get a memory cap, open-file cap, or output-size cap,
  and no OS sandbox (namespaces, seccomp, macOS sandbox, or Windows Job Object)
  is applied. The run does not fail closed when those features are missing;
  see `docs/14-security-review.md` O2 and O3 before running untrusted code on
  a shared host.

## 10.5 Filesystem boundary

- **Rooted paths.** A grant names roots (`./docs/**`). Any path from a script
  is normalized (`.` and `..`, absolute paths, Windows device names, colons,
  UNC forms) and, on the real host, resolved physically with
  `std.sys.Fs.resolve` against the resolved root. A symlink that escapes the
  root is denied (fixed in M7, finding F1).
- **Separate read/write/delete.** Read grant never implies write. Write never
  implies delete (fixed in M7, finding F2). Atomic write (`.tmp` + rename) is
  permitted only inside the granted root and only when `fs.write` allows the
  target.
- **Platform path rules.** The real host chooses rules from the current target
  OS (`path_os_current`). Windows-only checks (UNC, drive letters, device
  names, alternate data streams) are enforced on Windows. Capability glob
  matching is still case-sensitive and macOS normalization is incomplete
  (O8); there is no full per-OS PAL trap test suite yet.
- **Env and cwd** are not implicit capabilities. `cwd` defaults to the run's
  sandbox root; reading `env.read` requires the atom.

## 10.6 Process boundary

- `process.run` starts the executable directly with an argument vector (no
  shell) and an environment of `PATH` only (fixed in M7, finding F6).
- Timeouts on `process.run` abort the child; task cancel and worker kill use
  POSIX `/bin/sh` scripts with `ps -A -o pid=,ppid=` (and `ps -o stat=` for
  zombies where `/proc` is absent) and `kill -9`, not a Windows Job Object
  (O2). Repository fetch for `github:` dependencies passes tags to `git` as
  arguments after name validation (F5).
- Output capture is not bounded: `process.run` reads all stdout/stderr into
  memory (O3).
- Tool workers call the Tempo binary directly with an explicit environment
  vector; candidate suites run in candidate sandbox directories with empty
  grants. Task spawn still uses `/bin/sh` (O2).

## 10.7 Network boundary

**Implementation status in 0.1.0:** the real host supports `net.get` (GET) and
`net.post` (POST) over plain TCP HTTP/1.1. The target is parsed as a numeric
`ip:port` `SocketAddr`; host names are not resolved. Request grants are checked
against the target string by the capability engine. The layer has no DNS
lookup, no redirect handling, no response-size or body-size limit beyond a
fixed 256-chunk receive loop, and no TLS. `net.listen`, `net.socket`, and
`net.http` are not implemented. `pkg/tls` is not imported or used. There is no
`--offline` flag; omit network grants instead (`docs/14-security-review.md`
O1).

The target design — scheme/method checks, host/port allowlists before and
after DNS, redirect re-checks, bounded responses, and certificate validation —
needs an audited transport and is not part of 0.1.0.

## 10.8 Secrets

**Not implemented in 0.1.0.** `secret.get` requires the `secret` atom and
returns the literal redacted text `***`. There is no secret store, no
`secret.reveal` operation, no keychain adapter, and no secret delivery to
workers (`docs/14-security-review.md` O4). The model remote gate checks only
whether `TEMPO_MODEL_SECRET` is non-empty; it does not send the value anywhere
because remote transport is not implemented. Keep tokens out of the
environment given to tools.

## 10.9 Resource limits and denial of service

**Implementation status in 0.1.0:**

| Limit | Status in 0.1.0 |
| --- | --- |
| wall time (`timeout`, task budget, process deadline, MCP call) | Implemented for `process.run`, tool calls, MCP calls, and `timeout`; agent instances have a step budget. `process.run` timeout aborts the child and returns `Timeout`. |
| steps (evaluation steps) | Agent instance budgets stop the instance with `Limit`; general per-call step limits are not enforced. |
| memory, output bytes, open files | Not enforced. Output is read fully into memory; there are no OS rlimits or Job Object limits (O3). |
| parallel arms / worker limit | Limited in the scheduler model and `parallel(limit:)`. |
| fan-out, mailbox depth, channel depth, memory quotas | Not enforced as hard limits. |
| retries | `retry` stops after the configured attempts. |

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
- Rollback updates the active-version state and appends a `rolled_back` audit
  record. A failed gate or missing review leaves the active version untouched.
  The audit append uses unlocked read-modify-write, so concurrent writers can
  lose lines (O6, O11).

## 10.11 Cryptography stance

- **Implementation status in 0.1.0:** tool and dependency fingerprints use
  64-bit FNV-1a (`m4_fingerprint`). This is not a cryptographic hash; it detects
  accidental changes but cannot stop a crafted collision. There are no
  signatures and no encryption at rest. `tempo doctor` does not name a crypto
  provider because none is used (O5).
- No custom cryptography in Tempo. `random.next` is implemented with
  `std.sys.Random.bytes`; tests use seeded randomness in the VM host.

## 10.12 Failure defaults

- Deny by default, fail closed, and report why (`Denied`, `Unavailable`,
  `Limit`, `Timeout`) with a trace span.
- No "temporary" bypass flags in the CLI or runtime. Profiles can only narrow.
- Security-relevant behavior (grants, denials, worker start/kill, promotion,
  rollback, secret reveal) is recorded in the in-memory capability audit log
  or the M6 audit file where implemented; the capability audit is not persisted
  across runs, and secret reveal is not implemented (O4, O6).
