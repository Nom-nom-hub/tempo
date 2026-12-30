# 14. Security review (M7)

Date: 2026-12-30. Scope: the claims in `docs/10-security.md` compared with the
code in `src/`, the M7 fixes, tests, and the remaining gaps for 0.1.0. This is
an implementation review, not an independent audit.

## 14.1 What was checked

| Area (`docs/10` section) | Claim checked | Result |
| --- | --- | --- |
| Capabilities (§10.2) | Deny by default; empty `uses` gives no authority; static `E_CAP` and runtime check | Met. `cap_check`, `cap_do_host`, and the checker reject missing atoms. Unit tests cover grants, narrowing, and unknown atoms. |
| Intersection at every call (§10.2) | Tool, agent, workflow, worker, and MCP calls narrow authority to caller and package grants | Gap fixed: MCP `tools/call` passed the tool's own `uses` as caller grants (F3). Tool pipeline and package grants check `rec.uses` against caller grants. |
| Separate `fs.read`, `fs.write`, `fs.delete` (§10.5) | Write never implies delete | Gap fixed: checker and runtime mapped `fs.delete` to `fs.write` (F2). |
| Filesystem sandbox and symlinks (§10.5) | Resolve the real target, re-check against the granted root; a symlink escape is denied | Gap fixed: the real host checked only lexical paths and followed symlinks (F1). |
| Platform path traps (§10.5) | Windows device names, colons, UNC, trailing dots/spaces; macOS rules | Partial. `path_normalize` rejects these forms and `path_os_current()` now selects the target rules, but capability glob matching is case-sensitive and macOS is not matched case-insensitively. Open (O8). |
| Process boundary (§10.6) | No shell for `process.run`; child environment is an allowlist (`PATH` only); no secrets | Environment gap fixed (F6). `process.run` passes argv directly. Task spawn, task cancel, and worker kill helpers still call `/bin/sh` (O2). Output and memory caps are not enforced (O3). |
| Network boundary (§10.7) | Scheme/method/atom checks; host/port allowlist before and after DNS; redirect checks; TLS validation | Not met. The real network layer speaks plain HTTP over TCP to numeric `ip:port` only, with no DNS, redirects, TLS, or certificate validation (O1). |
| Secrets (§10.8) | Opaque handles, `secret.reveal`, no secret in logs or environment | Not met. `secret.get` returns `***`; there is no secret store, reveal operation, or worker secret transport (O4). |
| Resource limits (§10.9) | Wall time, steps, memory, output bytes, worker slots, quotas | Partial. Wall deadlines exist for `process.run`, tool calls, MCP calls, and task tests; agent step budgets exist. Worker memory, open-file, and output-byte caps are not enforced (O3). |
| Registry and lock fingerprints (§10.1, §10.11) | Fingerprints pin tool versions and dependencies; tampered files are refused | Mechanism works: `tempo.lock` and the registry detect changed content. The hash is 64-bit FNV-1a, not cryptographic; collisions can be constructed, and signatures are not implemented (O5). |
| Candidate isolation (§10.10) | Candidates run in a sandbox namespace and cannot read production memory; gates are authorized | Met for the implemented path: candidate suites use `<registry>/candidates/<tool>/<version>/{mem,state,fs}` with empty grants; `m6 real: candidate runs isolated and cannot read production memory` verifies this. Permissions are compared by declared `uses`. |
| Audit log (§10.2, §10.12) | Every capability use and denial is recorded; security actions persist | Partial. Capability audit entries live only in memory for the run (O6). `revise`/approve/canary/rollback append JSON lines to `audit.log`, using unlocked read-modify-write (O6). |
| MCP endpoint and stream | Explicit caller grants; bounded input; streaming answers | Gaps fixed: caller grants now come from `TEMPO_MCP_GRANTS` (F3); request lines are capped at `M4_MCP_MAX_LINE` = 1,048,576 bytes with a JSON-RPC error and exit 1 (F4). |
| Process kill and worker isolation (§10.4) | Kill the whole process tree; no ambient authority; fail closed when confinement is unavailable | Partial. Workers and tasks run as separate processes; tool workers call the binary directly with explicit grant lists. Kill and task cancel use POSIX `/bin/sh` scripts (`ps -A`, `ps -o stat=` zombie fallback, `kill`), so Windows lacks tree kill (O2). No OS-level sandbox or rlimits are applied (O2). |
| Unknown capability calls | Deny before any side effect | Met. `cap_do_host` rejects unknown `module.method` with `Denied`; `checker_walk` maps `fs.delete` correctly after F2. |

## 14.2 Findings fixed

Each finding has a test that fails before the fix and passes after. VM unit
tests are in `src/m7_tests.blood`; native tests are in
`src/m7_real_tests.blood`.

| ID | Finding (before) | Change (after) | Test |
| --- | --- | --- | --- |
| F1 | **Symlink escape.** The real filesystem host joined `fs_root` and the target and opened it directly. A symlink inside the root pointing outside read the outside file. | `real_checked_path` resolves the sandbox root and target with `std.sys.Fs.resolve`, compares physical containment (case-folded on Windows), and returns `Denied` when the target escapes the root. Used for `fs.read`, `fs.write`, `fs.delete`, `fs.list`, `fs.exists`. | `m7 real: fs symlink escape is denied` |
| F2 | **`fs.delete` authorized as `fs.write`.** Checker atom mapping and runtime mapped delete to `fs.write`, so a write-only grant could delete files. | `check_cap_atom_of("fs", "delete")` returns `fs.delete`; runtime atom mapping and simulated delete require `fs.delete`; the real host implements `fs.delete`. | `m7 real: fs.delete needs the fs.delete grant, not fs.write`; `m7 unit: fs.delete requires fs.delete, not fs.write` |
| F3 | **MCP ambient authority.** `tools/call` passed `rec.uses` as caller grants, so any MCP client got the tool's full authority. | `m4_mcp_caller_grants` reads `TEMPO_MCP_GRANTS` (`;;`-separated). The default is empty. MCP `tools/call` checks caller grants through `m4_pipeline_call`. CLI `tool call` keeps its documented local default (`TEMPO_CALLER_GRANTS`). | `m7 real: MCP tools/call needs host grants, not the tool's own uses`; `m7 unit: MCP grant defaults to empty, not the tool uses` |
| F4 | **Unbounded MCP request line.** The streaming server accumulated input until a newline with no size bound. | `M4_MCP_MAX_LINE = 1048576`. A line above the cap returns a JSON-RPC `-32600` error response (`request line exceeds 1048576 bytes`) and exits 1. | `m7 real: MCP stream rejects a request line above 1 MiB`; `m7 unit: doctor command parse and MCP line limit` |
| F5 | **Shell injection in `github:` dependency fetch.** `cli.blood` ran `git clone` through `/bin/sh -c` with an untrusted tag and destination; a tag containing `$(...)` executed commands. | Repository names must match `owner/repo` with safe characters; tags allow only safe characters; `git` is started with an argument vector (no shell); `Fs.remove_tree` replaces shell `rm -rf`. | `m7 real: github dependency tag cannot inject a shell command` |
| F6 | **Child inherits full environment.** `process.run` started children with the parent environment, so API tokens and `TEMPO_*` variables leaked to any granted program. | `real_process` sets `cmd.env` to `PATH` only. | `m7 real: process.run child sees only allowlisted PATH, not host secrets` |
| P1 | **Linux path rules on every host.** Real host call sites passed `PathOs.Linux` instead of the target OS rules. | Added `path_os_current()` using `std.os.target()` and used it in `runtime_host.blood`, `eval_m3.blood`, `m4_disk.blood`, `m5_disk.blood`, and `m6_disk.blood`. | Covered by the build matrix (`blood check` and native builds on Linux, macOS arm64, Windows) rather than a single unit test. |

`pkg/tls` and the MCP stream were checked specifically:

- **`pkg/tls`:** not imported or called anywhere in `src/`. No HTTPS/TLS
  transport is implemented, so there is no TLS provider to review. The real
  network layer is plain TCP HTTP to numeric addresses (O1).
- **MCP stream:** two issues were found and fixed: unbounded line buffering
  (F4) and caller grants taken from the tool's `uses` (F3). Live streaming
  behavior (answer before stdin closes) is unchanged and still tested by
  `m5 real: MCP answers each request on a live stream before stdin closes`.

## 14.3 Tests and results

Local Linux x86-64 (AMD Ryzen 7 3800X, 2 vCPUs, 3.8 GiB RAM, Blood 0.0.26,
Clang 22.1.8), release commit
`2d4ccde4a3650813e1415959f2f9e707b3cdc94c`:

- `blood check`: `ok: check`
- `blood test --engine vm -k "m7 unit"`: 4 picked, 4 executed, 4 passed
- `blood test --engine native -k "m7 real"`: 7 picked, 7 executed, 7 passed
- Full VM: 202 picked, 170 executed, 170 passed, 0 failed, 32 refused
- Full native: 202 picked, 145 executed, 145 passed, 0 failed, 57 refused

The Blood test runner exits 2 when tests are refused (native-only tests on the
VM engine, VM-fiber tests on native), so CI treats a run as passed when
`failed=0` and `executed=passed`.

Cross-platform CI run
[`52763216321`](https://github.com/Nom-nom-hub/tempo/actions/runs/52763216321)
on commit `2d4ccde4` (full table and the exact Windows failure list in
`docs/12-platform.md` §12.4):

- `ubuntu-latest`: `blood check` pass; VM 202 picked, 170 executed, 170
  passed, 32 refused; native build `tempo 0.1.0`; native 202 picked, 145
  executed, 145 passed, 57 refused.
- `macos-15` arm64: `blood check` pass; VM 202 picked, 170 executed, 170
  passed, 32 refused; native build `tempo 0.1.0`; native 202 picked, 145
  executed, 145 passed, 57 refused.
- `windows-latest`: `blood check` pass; VM 202 picked, 170 executed, 170
  passed, 32 refused; native build `tempo 0.1.0`; native 202 picked, 145
  executed, 114 passed, 31 failed, 57 refused. The 31 failures are POSIX
  fixtures (`/bin/sh`, `/tmp`, `ps`/`kill`/signals, symlinks/permissions),
  named in `docs/12-platform.md` §12.4.1 and reported as known failures in
  the job summary; check, VM, and build pass and are required.

Later in M7, the 31 Windows native POSIX-fixture failures were ported and the
Windows known-failure override was removed; see `docs/12-platform.md` §12.4.1
for the current per-test outcome. One test (task cancellation) is skipped on
Windows because task start and cancel use POSIX `/bin/sh`, `ps`, and `kill`.

While validating the matrix, the M5 mailbox receive path was also fixed in
`src/m5_disk.blood`: it now releases the shared state lock between polls
instead of holding the exclusive lock for the whole wait, so a sender is not
blocked by a receiver's timeout. Portable kill helpers (`ps -A`, `ps -o
stat= -p` zombie fallback) and `path_os_current()` test updates made the
macOS native leg pass. These are correctness/platform fixes, not new security
findings.

## 14.4 Still open

| ID | Open item | Why it matters | Current mitigation / next step |
| --- | --- | --- | --- |
| O1 | No HTTPS/TLS; no DNS lookup or redirect policy; numeric `ip:port` only | Traffic is plaintext and a grant must name an IP address; host-name allowlists and redirect re-checks in §10.7 are not implemented | Treat network grants as lab-only; terminate TLS outside Tempo or add an audited provider. `tempo doctor` reports remote model transport as off. |
| O2 | OS confinement is not applied; kill helpers use POSIX `/bin/sh` (`ps -A`, `ps -o stat=`, `kill`) | Workers share the OS account without rlimits/seccomp/Job Objects; Windows tree kill and task cancel fail. Confinement is not fail-closed | Run only trusted tools on Windows; do not run untrusted native tools on a shared host. Port kill to Blood process APIs and add per-OS confinement before untrusted production use. Linux and macOS native suites pass; Windows passes its native suite with one skipped task-cancellation test (`docs/12-platform.md`). |
| O3 | Output-byte, worker memory, and file-descriptor limits are not enforced; server output can grow in memory | A buggy worker can exhaust host memory or disk through large output | Wall-step budgets and process timeouts limit some cases; add capped streaming read and OS limits. |
| O4 | Secrets are a stub (`secret.get` returns `***`); no key store, `secret.reveal`, or worker secret delivery | Secret-dependent features cannot work yet | Do not pass secrets to Tempo programs; keep tokens out of the environment given to tools. |
| O5 | 64-bit FNV-1a fingerprints; no signatures | Collisions or malicious registry edits are not cryptographically prevented; lock files detect accidental changes | Pin commits and review dependency changes; move to a vetted hash and optional signatures in a later milestone. |
| O6 | Capability audit is in memory only; M6 audit log uses unlocked read-modify-write | No durable per-run capability record; concurrent writers can lose audit lines | Use one writer per registry at a time; persist capability audit under the run directory and lock the audit append. |
| O7 | CLI `tempo tool call` defaults caller grants to the tool's `uses` | A local CLI call gets tool authority without explicit `TEMPO_CALLER_GRANTS`; documented in `docs/07-tools.md` | Use `TEMPO_CALLER_GRANTS` explicitly for untrusted callers; keep the MCP server strict. |
| O8 | Capability path matching is case-sensitive; macOS normalization and Windows case-insensitive comparisons are incomplete | A case variant or Unicode normalization difference could disagree with the OS view of a path | Lexical rules and physical containment cover symlink escapes; add platform-specific root comparison tests. |
| O9 | Host grant files, named profiles, and `tempo run --ask` are not implemented | Authority comes from package `grants` and environment overrides instead of §10.3 grant files | Documented as a gap; use package manifests in 0.1.0. |
| O10 | Model providers: fake local provider only; remote transport absent; remote gate reads `TEMPO_MODEL_SECRET` only as a gate | Model output validation exists, but no real model back end is tested | Keep using the fake provider in tests; add a real provider behind the existing grants and validation later. |
| O11 | Candidate/approval/canary state shares the registry directory; audit file has no lock | Same as O6; a candidate or approval file tampered on disk is trusted | Restrict registry directory permissions to the owner. |
