# 2. Identity, name, and design principles

## 2.1 What Tempo is

Tempo is a scripting language for AI agents that do real work. It makes the
things agents do — calling tools, running steps in parallel, delegating to other
agents, remembering results, checking that an action really worked, and safely
improving tools — part of the language itself, not a library bolted onto a
general-purpose language.

Tempo is not Blood with a new name, and it is not a wrapper around Blood. Blood
is the implementation language for Tempo's compiler, runtime, scheduler, tool
registry, memory subsystem, and command-line tools. Tempo has its own syntax,
grammar, type system, runtime semantics, standard library, and developer
experience. Programs written in Tempo are not Blood programs and do not expose
Blood syntax.

Tempo is:
- **Local-first**: one command-line tool, no cloud account, no network needed.
- **Model-neutral**: ordinary execution needs no AI model at all. Tools,
  workflows, functions, memory, verification, and coordination are
  deterministic code. A model (local or remote) is an optional capability used
  only by agent tasks that ask for one.
- **Capability-safe**: code starts with no authority. Every file, process,
  network call, secret, memory namespace, or model use is a declared capability
  that the host grants explicitly and the runtime enforces.
- **Evidence-producing**: results carry outcomes and reports. A claim that an
  action succeeded must be backed by a check the runtime ran.

## 2.2 The name: Tempo

**Working name:** Tempo. **Command:** `tempo`. **Source files:** `*.tempo`.
**Package manifest:** `tempo.pkg`. **Lockfile:** `tempo.lock`.

Why Tempo:
- **One word, four letters of meaning:** tempo is the pace of coordinated work.
  A conductor sets the tempo; players stay in time together. That is what a
  coordinator, workers, tools, and timeouts do.
- **Short and pronounceable** in English and most languages; easy to type as a
  CLI verb (`tempo run`, `tempo test`, `tempo tool`, `tempo agent`).
- **Neutral:** it names no AI vendor, no cloud, and no implementation language.
- **Not taken on the owner's account:** `github.com/Nom-nom-hub/tempo` was free
  on 2026-12-29. Several unrelated projects and packages use the word "Tempo"
  (for example a tracing backend and music/metronome apps), so the project
  always ships with its one-line description: "Tempo: a scripting language for
  AI agents." No trademark claim is made; if a name conflict becomes a problem
  later, the name is a working name and the syntax does not depend on it.

Alternatives considered and dropped: *Cadence* (common in other products),
*Rehearse*, *Relay* (taken by many projects), *Loom*, *AgentScript* (too
literal, vendor-flavoured), *Bloodscript* (confuses Tempo with Blood).

## 2.3 Design principles

1. **Agent-native primitives, not decorators.** Parallel steps, tools, agents,
   memory, verification, and tool evolution are keywords and runtime services
   with their own static rules. A Tempo file reads like a description of work,
   not like glue code around a framework.
2. **Boring by default, parallel on request.** Pure code evaluates in a
   deterministic order. Concurrency happens only through explicit forms
   (`parallel`, `all`, `race`, `sequence`, `spawn`, `await`, `timeout`,
   `agent` tasks) with defined cancellation and error rules.
3. **No ambient authority.** A function, tool, workflow, or agent declares what
   it `uses`. The host grants capabilities when it starts a program. Effective
   authority is the intersection: static needs ∩ package grants ∩ launch
   policy ∩ current capability context (narrowed further at every call).
   Untrusted code starts with nothing.
4. **Success must be shown.** Every fallible step returns an `Outcome`. `verify`
   fails loudly. Tool calls record a trace and a report. There is no silent
   success path: preconditions are checked before side effects, postconditions
   and assertions before returning.
5. **Tools are values with identities.** A tool has a name, version, purpose
   text, typed inputs and outputs, declared capabilities, tests, and a content
   hash. Tools can be passed, stored, registered, discovered, benchmarked, and
   evolved. A trusted version is never replaced silently.
6. **Memory is part of the language, storage is not.** The source declares
   namespaces, value types, TTLs, and who may read or write. The backend
   (in-memory, file, embedded database, remote service) is deployment
   configuration.
7. **Model-optional.** No language feature requires an LLM. Agent tasks marked
   `model none` (the default) execute pure coordination and tool logic. A
   model is an explicit, capability-gated dependency with a local-first default
   and optional remote providers.
8. **Few dependencies, small parts.** The runtime uses Blood's standard library
   and a small set of first-party Blood packages. Every component (lexer,
   parser, checker, scheduler, registry, memory, capability engine) is a
   separate module with its own tests.
9. **Never trade safety for convenience, or reliability for a demo.** Timeouts
   cancel and join. Failed arms are awaited. Capabilities are checked at every
   boundary, not only at load time. Every milestone ends in a language you can
   run.
10. **Own syntax, deliberate borrowing.** Tempo uses keyword-led declarations,
    braces, newline-terminated statements, `#` comments, `uses`/`raises`
    clauses, and named structured-concurrency blocks. Where a form resembles
    Blood, Python, Lua, JavaScript, or Rust, the reason is written down in
    `03-grammar.md`; nothing is copied by habit.

## 2.4 What Tempo deliberately does not have

- No inheritance, no classes, no implicit `this`, no macros, no operator
  overloading, no exceptions that unwind invisibly. Failures are values
  (`Outcome`) or declared `raises` flows with explicit `?`.
- No global mutable state and no ambient environment access.
- No garbage-collected runtime shared with untrusted code: untrusted or
  tool-generated code runs in an isolated worker with budgets.
- No required LLM, no required network, no telemetry, no cloud account.
- No silent tool upgrades, no mutable "latest" that changes behavior under a
  running workflow.

## 2.5 Developer experience

- `tempo new`, `tempo run`, `tempo test`, `tempo check`, `tempo fmt` (later),
  `tempo tool list|show|test|bench|revise|approve|canary`, `tempo agent list|show`,
  `tempo memory list|show`, `tempo workflow list|show`, `tempo trace`,
  `tempo doctor`, `tempo cap`.
- M6 implements `tempo tool revise <name> [--dry-run] [--candidate <label>]
  [path]`, `tempo tool approve <name> <version> <reviewer> [reason]`,
  `tempo tool canary <name> <signal>`, and `tempo m6-bench`; `model.ask`
  is local-first (fake local provider tested) and remote only behind an
  explicit `model.use` grant and secret.
- Machine-readable output everywhere: `--json` on every verb, with diagnostics
  that carry codes, spans, and hints (agent-readable first, human-readable
  second).
- A script is a file; a tool is a declaration; a workflow is a block. Start
  with `tempo run triage.tempo`, then promote the same declarations into a
  package with `tempo.pkg` when the work needs to be shared or versioned.

## 2.6 Relationship to Blood

- Implementation language: Blood (compiler, runtime, scheduler, tool registry,
  memory engine, CLI). Stage 1 proof is Blood code in `proof/`.
- Tempo does not expose Blood syntax or Blood APIs to Tempo users. `tempo`
  embeds its own runtime; it does not shell out to `blood` to run scripts.
- Where Blood lacks something (runtime capability sandboxing, per-task
  budgets, preemptive process isolation, durable workflow state, per-host
  network filtering, in-process compiler API), Tempo builds it in Blood on top
  of documented Blood primitives, or documents the interop request (see
  `01-research-blood.md` §1.8 and `12-platform.md`).
