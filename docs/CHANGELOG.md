# Changelog

All notable changes to Tempo. The current release is 0.1.0.

## 0.1.0 — M7 hardening and first release

- Security review of the claims in `docs/10-security.md`, recorded in
  `docs/14-security-review.md`. Fixed findings:
  - symlink escape from a granted filesystem root on the real host;
  - `fs.delete` authorization now uses the `fs.delete` atom, not `fs.write`;
  - MCP `tools/call` now needs host grants from `TEMPO_MCP_GRANTS` (empty by
    default), not the tool's own `uses`;
  - MCP request lines are capped at 1 MiB with a JSON-RPC error and exit 1;
  - `github:` dependency fetch validates repository and tag names and starts
    `git` without a shell;
  - `process.run` passes only `PATH` to the child process;
  - real host call sites choose path rules from the current target OS.
- Added `tempo doctor`: six one-line checks for Blood version, Clang, native
  build path, registry health, memory store writability, and model provider
  configuration. It exits 1 when a required check fails.
- Added a GitHub Actions matrix for Ubuntu, macOS 15 arm64, and Windows
  Server 2025 x86-64 that runs `blood check`, the VM test suite, the native
  build, and the native test suite. Run
  [`52763216321`](https://github.com/Nom-nom-hub/tempo/actions/runs/52763216321)
  on commit `2d4ccde4`: Ubuntu and macOS pass everything (202 picked, 170 VM
  passed, 145 native passed); Windows passes check, VM (170/170), and the
  native build, and has 31 known native failures from POSIX test fixtures
  (exact list in `docs/12-platform.md`). Windows was tested on the hosted
  runner only, not on a physical Windows machine; the owner needs Blood
  0.0.26 and Clang 16+ to run it locally.
- Portable kill helpers (`ps -A`, `ps -o stat=` zombie fallback), target-OS
  path selection, LF line endings, and a mailbox receive fix (releasing the
  shared state lock between polls) make Linux and macOS CI pass. The M4
  persistent-worker native test now cleans only its own worker directories,
  so it does not race with other parallel native tests.
- Added release archives for Linux x86-64, macOS arm64, and Windows x86-64,
  built by the release workflow from tag `v0.1.0`, with `.sha256` files.
- Added a small static documentation site under `site/`, published to the
  `gh-pages` branch and served at https://nom-nom-hub.github.io/tempo/.
- Added 4 VM unit tests and 7 native tests for the fixes and for
  `tempo doctor`. Full runs: VM 202 picked, 170 executed, 170 passed, 32
  refused; native 202 picked, 145 executed, 145 passed, 57 refused.
- Recorded before/after benchmark numbers for the security changes in
  `docs/13-roadmap.md` (M7 status).

## 0.1.0 — Milestone history

### M6 — Tool evolution, verification polish, optional models

- Gated `revise` blocks for tools: tests, benchmarks, verified checks,
  permission comparison, human review approval, and canary signals.
- Candidate tools run in an isolated sandbox and cannot read production
  memory. Promotion, rejection, and rollback write an audit log.
- `verified` reports list named checks. `retry` helpers retry failed outcomes.
- `model.ask` validates answers against a declared type. The default local
  provider is deterministic and is the only provider tested; remote transport
  is not implemented.

### M5 — Workflows, agents, and durable memory

- Workflows commit each step to a journal, so a killed run resumes from the
  last committed step.
- Agents start as instances with tasks, step budgets, FIFO mailboxes, and
  shared task context.
- Table and session memory, schema migrations, optimistic concurrency with
  `put_if_version`, and policy checks.
- `tempo serve --mcp` answers each newline-delimited request immediately.
- Inspect commands: `tempo workflow`, `tempo memory`, and `tempo agent`.

### M4 — Tool system and registry

- Typed tool declarations, JSON Schema generation, an on-disk registry with
  fingerprints, and persistent worker processes.
- Tool call pipeline with input, capability, precondition, worker, timeout,
  and output checks.
- MCP server for active registry tools.
- Cross-project tool enablement with explicit grants, `github:` dependency
  fetch, and configurable memory path and namespace.

### M3 — Runtime, scheduler, and capabilities

- Bytecode compiler and stack VM with fallback to the tree-walk evaluator.
- Scheduler for `parallel`, `all`, `race`, `timeout`, and `sequence`; task
  spawn, await, and cancel on native builds.
- Capability engine: deny by default, static `E_CAP`, runtime checks, audit
  records, path normalization, and stdlib calls for files, network, process,
  environment, time, random, and secret.
- Real filesystem, process, network, task, and worker hosts on native builds.

### M2 — Types, modules, packages, and declared tools

- Generics, rows and grants, structural records, modules and imports.
- `tempo.pkg` manifests, `tempo.lock` fingerprints, `path:` dependencies, and
  the `tempo pkg` commands.
- Declared tools with schemas and `test tool` blocks.
- Parse and check benchmarks.

### M1 — Walking skeleton

- Lexer, parser, type checker, evaluator, and the `tempo run`, `tempo check`,
  and `tempo test` commands.
- Functions, records, enums, `Outcome`, `maybe`, `verified`, `parallel`,
  `all`, `race`, `timeout`, `sequence`, and structured failures.
- The original syntax samples and proof slice.

### M0 — Research, specs, and proof slice

- Research notes on Blood, identity, grammar, semantics, types, parallel
  work, tools, agents, memory, security, runtime, platform, and roadmap.
- A stage 1 proof slice with tests and five syntax samples.

## Versioning

Tempo uses `0.x` versions while the language and runtime change. The CLI
reports its version with `tempo version` (`tempo 0.1.0`).
