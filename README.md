# Tempo

A scripting language engineered for AI agents: native primitives for parallel
work, tools, agent coordination, persistent memory, verified results, and
capability-scoped system access. Implemented in [Blood](https://github.com/anomalyco/blood).

Status: **stage 1, research and architecture only.** No major implementation
starts until the owner approves the name, syntax, and roadmap. This repo holds
the specs, five syntax samples, and a small working proof slice written in
Blood.

## Layout

| Path | What it is |
| --- | --- |
| `docs/` | 13 spec documents: Blood research, identity, grammar, semantics, types, parallel model, tools, agents, memory, security, runtime, platform, roadmap |
| `examples/` | Five syntax samples: `tool`, `parallel`, `agent`, `memory`, `verify` |
| `proof/` | Blood package: lexer, parser, evaluator, 14 tests, two runnable scripts |
| `LICENSE` | MIT |

## A first look

```tempo
tool read_issue(repo: text, number: int) -> Issue
    version 1.0.0
    purpose "Read one issue and verify its number."
    uses net.get("api.github.com")
    raises ToolError
    ensures result.number == number
{
    let reply = timeout(10s) { net.get("https://api.github.com/repos/${repo}/issues/${number}") }?
    verify reply.status == 200 else raise ToolError("github answered ${reply.status}")
    let issue: Issue = decode<Issue>(reply.body)?
    verify issue.number == number else raise ToolError("expected #${number}, got #${issue.number}")
    issue
}
```

```tempo
let evidence = parallel(limit: 4) {
    docs: search_docs(ticket.text, allow: "docs/**"),
    logs: timeout(8s) { logs.fetch(ticket.id, lines: 200) },
    history: similar_tickets(ticket.text, limit: 5),
}

let owner = race {
    primary: timeout(2s) { directory.lookup(ticket.repo, ticket.component) },
    cached: timeout(500ms) { team_owners.get(ticket.component) },
}?

let bundle = all {
    summary: summarize(ticket, docs: evidence.docs?, logs: evidence.logs?),
    owner: complete_owner(owner, ticket.repo),
}

sequence {
    let draft = compose(ticket, summary: bundle.summary, owner: bundle.owner)?
    team_triage.put(ticket.id, draft)?
    draft
}?
```

More in `examples/`: tool definition, parallel run with timeout and race,
agent task, memory use, and a verified result with safe tool evolution.

## Try the proof

Requires Blood 0.0.26 or newer (`blood --version`).

```sh
cd proof
blood check
blood test --engine vm
```

Verified on 2026-12-29 (Linux x86-64, Blood 0.0.26): `blood check` passes and
`blood test --engine vm` reports 14 of 14 tests passed. The two proof scripts
run through the evaluator: `hello.tempo` prints `hello, agent`;
`parallel.tempo` prints `docs+logs`, `ok(logs)`, `err(Timeout)`, `fast` and
uses 40 ms of virtual time (5 + 20 + 15) instead of 140 ms. Native binaries
need Clang 16+, which the stage 1 sandbox did not have; the Windows path and
build steps are in `docs/01-research-blood.md` section 1.7. See
`proof/README.md` for exactly what the subset covers and does not cover.

## Docs

| File | Topic |
| --- | --- |
| `docs/01-research-blood.md` | What Blood can and cannot do, verified; toolchain here; Windows path |
| `docs/02-identity.md` | Name, principles, developer experience, relationship to Blood |
| `docs/03-grammar.md` | Full EBNF, lexical rules, keywords, proof subset |
| `docs/04-semantics.md` | Evaluation, errors, `Outcome`/`maybe`, `verify`/`verified`, `sequence`, `with` |
| `docs/05-types.md` | Static types, inference, contracts, effect clauses |
| `docs/06-parallel.md` | `parallel`, `sequence`, `race`, `await`, `all`, `timeout`, cancellation, budgets |
| `docs/07-tools.md` | Tools as values: registry, validation, versions, tests, permissions |
| `docs/08-agents.md` | Agents, tasks, delegation, messages, lifecycle, result aggregation |
| `docs/09-memory.md` | Memory kinds, namespaces, TTL, access policy, storage backends |
| `docs/10-security.md` | Capability model, untrusted code, isolation, audit |
| `docs/11-runtime.md` | Architecture, PAL, diagnostics, stdlib, packages, performance method |
| `docs/12-platform.md` | Windows, Linux, macOS abstractions and distribution |
| `docs/13-roadmap.md` | Milestones M0-M8, risks, deliverables map |

## Roadmap in brief

- **M0 (now):** research, specs, samples, proof slice.
- **M1:** walking skeleton: full grammar, type checker, evaluator, `tempo run/check/test`.
- **M2:** types, contracts, modules, packages, stdlib v0.
- **M3:** native runtime: parallel scheduler, budgets, cancellation, isolation.
- **M4:** tools and registry. **M5:** agents. **M6:** memory. **M7:** security hardening. **M8:** evolution and benchmarks.

Each milestone ends in a working language you can run; details and exit
criteria are in `docs/13-roadmap.md`.

## License

MIT. See `LICENSE`.
