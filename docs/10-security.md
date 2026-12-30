# 10. Security and trust model

Tempo assumes scripts may be written or edited by an AI agent. The model has
three tiers and one rule: **authority is granted, never assumed.**

## 10.1 Trust tiers

| Tier | Who | Authority |
| --- | --- | --- |
| 0 — Owner | The human owner of the machine/repo, in their own terminal | Full access via `tempo run --ask`: each grant is shown and approved (interactive) or pre-approved by flags; never granted implicitly |
| 1 — Untrusted script | Any `.tempo` file not approved by the owner; all agent-written or agent-edited scripts by default | **No authority.** Pure computation only, unless the owner grants specific capabilities |
| 2 — Trusted tools | Tools registered in the project or a granted package, enabled explicitly | Exactly their declared `uses`, narrowed by the project grants and launch profile |

- Running a script in a project directory does not make it trusted. Trust is
  granted to **tools** (declared, tested, inspected) and to **capability sets**
  for a run, not to files in general.
- An agent working on Tempo code gets tier 1 by default. It can edit files in
  its own workspace only through whatever authority its own host gives it;
  Tempo adds no authority for agents.
- `tempo run --allow-fs=docs/** --allow-net=api.github.com` is the explicit
  form of a grant. Grants are recorded in the run report.

## 10.2 Capability model

- **Atoms:** `fs.read`, `fs.write`, `fs.delete`; `net.get`, `net.socket`;
  `process`, `process.launch`; `env`; `clock`; `random`; `secret("name")`;
  `memory.read/write/delete/query("ns")`; `model("provider:name")`;
  `agent.call("name")`; `mcp.call("server")`; `ffi` (never granted to
  scripts). Each atom carries a resource filter: paths, hosts/ports, program
  names, env names, secret slots, namespaces, model names, agent names, MCP
  servers.
- **Atomicity of authority:** only `fs.write` permits creating or modifying
  content; `fs.delete` is separate and can only delete under its roots;
  `net.socket` is separate from `net.get`; `process.launch` (spawn a named
  program) is separate from `process` (read-only info).
- **Deny by default:** a context without an atom denies that operation with
  `Failure.Denied`. The call is refused before the operation touches the OS.
- **Attenuation only:** contexts can be narrowed only: intersect atoms,
  intersect filters, remove atoms. No language feature can add authority.
  `with caps.narrow(...)` (§4.11) and `tool uses` are the narrowing forms.
- **Where checks happen:**
  1. **Static:** the checker rejects a function/task/tool body that uses an
     operation not covered by its declared `uses` (and the caller's `uses` row
     propagates through calls).
  2. **Call time (tool boundary):** the invocation pipeline checks the
     caller's context against the tool's `uses` before input validation.
  3. **Operation time (enforcement point):** the single PAL wrapper for each
     atom checks the current task's context immediately before the OS call.
     This is the authoritative check; the static check is a fast fail.
  4. **Result:** denials are `Outcome`-visible and traced (operation, atom,
     filter, task, time) without exposing secret values.
- **Task context:** each task inherits a narrowed copy of its parent's
  context. Capability context is immutable per task; passing a `TaskContext`
  does not carry capabilities beyond the receiver's own context.

## 10.3 Capability table (v0)

| Atom | Filter | Representative operations | Denials |
| --- | --- | --- | --- |
| `fs.read` | path globs, roots | read, list, stat | outside roots, symlink escape, `..` escape, device paths |
| `fs.write` | path globs, roots | write, append, atomic replace, mkdir, rename within roots | outside roots, cross-root rename, symlink target outside roots |
| `fs.delete` | path globs, roots | remove file/empty dir, recursive delete under root | outside roots, project root itself |
| `net.get` | host, port, optional path prefix; redirects re-checked | HTTP GET/HEAD via `net.get(url)` | other hosts, non-80/443 unless granted, redirect to denied host, IP literals not granted |
| `net.socket` | host/port, bind address | TCP connect, listen, DNS (resolver pinned to granted hosts) | DNS rebinding: resolved addresses must stay in the granted set |
| `process` | none (info only) | list processes, own process info | — |
| `process.launch` | program names/roots, args policy | spawn named program, no shell | shells (`sh`, `cmd`, `powershell`), interpretors not granted, args injection |
| `env` | variable names | read named env vars | other names |
| `clock` | none | wall/monotonic time, sleep | — (virtual clock in tests) |
| `random` | none | OS random; seeded in tests | — |
| `secret("slot")` | slot names | use a secret in a granted context (header, env) | other slots, printing/logging secrets |
| `memory.*` | namespace, kind | get, put, scan, delete | namespaces outside grants; policy lists |
| `model("p:n")` | provider:model | ask, token budgets | unlisted models, undeclared remote hosts |
| `agent.call("name")` | agent names | start/call agent tasks | unlisted agents |
| `mcp.call("server")` | server names | call tools on an MCP server | unlisted servers |

Details that matter:

- **Paths:** filters are resolved against the capability root first; `..`,
  symlinks, junctions, and Windows device names are checked on the real
  target path. Capsule root comparisons are case-insensitive on Windows and
  macOS, normalized (Unicode) on macOS. A path is allowed only if its resolved
  target is inside a granted root and matches the filter.
- **Network:** hostnames are matched case-insensitively after IDNA/Punycode
  normalization (trailing dot removed); IP literals only match explicit IP
  grants; redirects re-run the check for the new host; HTTPS certificate
  verification is on by default and cannot be disabled by a script.
- **Processes:** environment is built from an empty base plus allowlisted
  variables (`env` atoms) and secret slots; working directory is a granted
  root; no shell; path to the program resolves inside granted program roots.
- **Secrets:** stored in the host OS secret store (Windows Credential
  Manager / DPAPI, macOS Keychain, Linux secret service or owner-only file
  as documented fallback). Secret values are never printed, logged, traced,
  put in error messages, or embedded in reports; they appear only inside the
  granted API call (header value, env var) and are redacted in all outputs.
- **Memory:** capability check and declared access policy both apply (§9.3).

## 10.4 Sandbox levels for workers

| Level | Where | Confinement | When |
| --- | --- | --- | --- |
| S0 — in-process (VM engine) | Pure computation and tests, no OS calls | Capability stubs; virtual clock; no real I/O | Default for `tempo test` and pure tools |
| S1 — worker process | Any tool with OS capabilities | New process, scrubbed env, cwd inside granted root, pipes for stdio, process group / Job Object kill, time and memory limits | Default for tools that use OS capabilities (M3) |
| S2 — OS confinement | Untrusted or third-party native code | S1 + OS confinement: Linux namespaces/seccomp via a sandbox helper, Windows AppContainer or Job Object with restricted token where available, macOS best-effort (not a security promise) | Where required and available; **fail closed** if the run policy requires confinement and it is unavailable |

Rules: capability checks always apply, including in S1/S2. Confinement is
defence in depth for the case where a capability check is bypassed by native
code or a runtime bug; it is not a replacement for the capability layer.
Untrusted native tools run only at S1/S2, never in the runtime process.

## 10.5 Verification obligations

- `verify` failures are `Unverified` and never let a step report success.
- Tool output validation, `requires`, `ensures` surround side effects as
  defined in §4.3/§4.7.
- `verified { ... }` checks all `verify`, `requires`, and `ensures` in the
  block and includes failures in the report.
- Checks are evaluated against actual values; a report is not proof against a
  malicious runtime, only an honest record of what the runtime checked.

## 10.6 Threats and mitigations

| Threat | Mitigation |
| --- | --- |
| Prompt-injected agent writes a script that deletes or exfiltrates files | Tier 1 defaults to no authority; grants are explicit, narrow, and reported; `fs.delete` separate; no shell; no network without `net.*` |
| Symlink/junction/`..`/Windows device path escape | Real-path resolution before the root check; deny by default; per-OS tests |
| DNS rebinding / redirect to internal host | Resolved addresses checked against grants; redirects re-authorized; IP literals need explicit grants |
| Secret leakage into logs, traces, errors, reports | Secret values never leave the granted call; redaction at the boundary; tests assert secret values never appear in outputs |
| Tool supply chain (malicious package, changed tool) | Tools are declarations with declared `uses`; packages do not activate tools; fingerprints pin content; `revise` gates changes; enable is explicit |
| Runaway tool (loop, hang, memory) | Limits (wall, steps, memory, output); worker kill on deadline; budgets propagated to children |
| Native tool crashes or escapes | Worker process + S1/S2; crash becomes `Failure.Internal`; worker replaced; never loaded in-process |
| Model output drives unsafe actions | Model output is untrusted input: schema-validated, every action goes through capability checks and verification |
| Data at rest in memory backends | Local data dir with owner-only permissions; secrets never stored in memory; remote backend needs audited TLS terminator |
| TLS/crypto weaknesses | Plaintext HTTP only where granted with `net.get("host", insecure: true)` (recorded); otherwise use TLS via a trusted terminator; Blood `pkg/tls` is not treated as production-safe |
| Malicious `tempo.pkg`/lock | Lock pins source, version, fingerprint; fetch from pinned Git tags/commits; mismatches fail closed |
| Denial of service by huge inputs | Size limits at worker boundaries (stdio messages, memory values, output text); `Limit` failures |
| Self-modifying trusted tools | Only `revise` with gates and review can promote; editing source changes the fingerprint and is refused |

## 10.7 Non-goals and honest limits

- Tempo does not sandbox the Python/Blood compiler itself, and does not
  protect against a malicious *runtime* binary. It protects the owner from
  scripts and tools the runtime runs.
- Full OS-level confinement (S2) is platform work scheduled for M3/M7; until
  it exists on a platform, the documented guarantee is S0/S1 plus capability
  checks. No stronger claim is made.
- This document is a design specification, not an independent security audit.
  An external review is a roadmap item (M7).
