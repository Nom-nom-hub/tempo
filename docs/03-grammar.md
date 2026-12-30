# 3. Grammar definition

Status: design specification for Tempo 0.1. M1 implements the full grammar in
this document, except for the items rejected with `E_UNSUPPORTED` and the
notes in section 3.5. The stage 1 proof subset (section 3.4) is kept in
`proof/` for reference.

## 3.1 Source text and lexical rules

- Encoding: UTF-8. Line endings: LF or CRLF (both accepted, treated as LF).
- A file is a sequence of top-level items separated by newlines. Inside `(...)`
  and `[...]`, newlines are whitespace. Inside `{...}`, newlines separate
  statements unless a token cannot end a statement (`,`, `=`, `:`, `->`, `=>`,
  a binary operator, `(`, `[`).
- Comments: `#` to end of line. `##` is a doc comment and attaches to the next
  declaration. There are no block comments (a lexer never has to track nesting).
- No semicolons are required. A `;` is accepted as an explicit statement
  separator for one-line blocks.
- Identifiers: start with a letter or `_`, then letters, digits, `_`.
  Convention: `snake_case` for values, functions, tools, agents, memories,
  modules, fields; `UpperCamelCase` for types, enum cases, and type
  parameters; `SCREAMING_SNAKE_CASE` for constants. `_` alone is the wildcard.
- Literals:
  - integers: `0`, `1_000`, `0x1F`, `0b1010`, `0o755`
  - floats: `1.5`, `1e9`, `2.5e-3`
  - durations (no space before the unit): `250ms`, `10s`, `2m`, `1h`, `7d`,
    `500us`, `100ns`
  - text: `"..."` with escapes `\n \r \t \\ \" \0 \$`; interpolation
    `${ expr }` inserts the text form of any value; `r"..."` is raw (no
    escapes, no interpolation)
  - booleans `true`, `false`; optional empty `none`
- Operators and punctuation:
  `+ - * / % == != < <= > >= && ||` are **not** used for logic; logic is
  `and or not`. Symbols: `+ - * / % == != < <= > >= = : , . -> => ? ?? ( ) [ ] { }`.
  `&&` and `||` are reserved and rejected (one way to write each operation).
- Reserved keywords (cannot be identifiers):
  `agent all and as await break cancel const continue else enum false fn for
  from if import in is let memory module none not or parallel pub race raise
  record requires return revise raises sequence session spawn task test then
  timeout to tool true type uses verified verify when while with workflow`.
- Contextual keywords (keywords only inside their clause or declaration, usable
  as field and argument names elsewhere): `allow bench candidate current
  default delete gate idle keep keyed kind limit max messages migrate model
  namespace persist promote purpose query read rollback scope step version
  write`.

## 3.2 Grammar (EBNF)

`NL` is a newline token; `{ X }` is zero or more; `[ X ]` is optional; `|` is
alternation; `UPPER` names are terminals or lexical classes.

```ebnf
file          = { NL } { top_item } ;
top_item      = declaration | statement ;
declaration   = [ "pub" ] ( module_decl | import_decl | record_decl | enum_decl
              | type_decl | const_decl | fn_decl | tool_decl | workflow_decl
              | agent_decl | memory_decl | session_decl | revise_decl
              | test_decl ) ;

(* ---------- modules ---------- *)
module_decl   = "module" dotted_name NL ;
import_decl   = "import" dotted_name [ "as" IDENT ] NL ;
dotted_name   = IDENT { "." IDENT } ;

(* ---------- functions, tools, workflows ---------- *)
fn_decl       = "fn" IDENT [ type_params ] "(" [ params ] ")" [ "->" type ]
                { clause } block ;
workflow_decl = "workflow" IDENT "(" [ params ] ")" [ "->" type ]
                { clause } block ;
tool_decl     = "tool" IDENT "(" [ params ] ")" [ "->" type ]
                { tool_clause } block ;
params        = param { "," param } [ "," ] ;
param         = [ "move" ] IDENT ":" type [ "=" expr ] ;
type_params   = "<" IDENT { "," IDENT } ">" ;
clause        = uses_clause | raises_clause | requires_clause | ensures_clause ;
tool_clause   = clause
              | "purpose" STRING
              | "version" SEMVER ;
uses_clause   = "uses" cap { "," cap } ;
cap           = dotted_name [ "(" [ args ] ")" ] ;
raises_clause = "raises" ( type | "never" ) ;
requires_clause = "requires" expr ;
ensures_clause  = "ensures" expr ;          (* `result` names the return value *)

(* ---------- agents ---------- *)
agent_decl    = "agent" IDENT { agent_clause } "{" { NL | agent_member } "}" ;
agent_clause  = "purpose" STRING
              | "model" ( "none" | STRING )
              | "messages" type
              | uses_clause | raises_clause ;
agent_member  = fn_member | task_decl ;
fn_member     = "fn" IDENT "(" [ params ] ")" [ "->" type ] { clause } block ;
task_decl     = "task" IDENT "(" [ params ] ")" [ "->" type ] { clause } block ;

(* ---------- memory ---------- *)
memory_decl   = "memory" IDENT { memory_clause } ;
memory_clause = "kind" ( "kv" | "table" ) "of" type "keyed" "by" ( IDENT | "text" )
              | "version" INT
              | "migrate" INT "->" INT "{" { migrate_op } "}"
              | "namespace" STRING
              | "ttl" [ "default" | "max" ] DURATION
              | "allow" mem_op "{" IDENT { "," IDENT } "}" ;
mem_op        = "read" | "write" | "delete" | "query" ;
migrate_op    = ( "add" | "set" ) IDENT "=" literal
              | "remove" IDENT ;
session_decl  = "session" "memory" IDENT { session_clause } ;
session_clause = "scope" ( "run" | "agent" | "workflow" )
               | "ttl" [ "idle" ] DURATION
               | "persist" BOOL
               | "namespace" STRING
               | "allow" mem_op "{" IDENT { "," IDENT } "}" ;

(* ---------- data types ---------- *)
record_decl   = "record" IDENT [ type_params ] "{" { NL | field [ "," ] } "}" ;
field         = IDENT ":" type [ "=" expr ] ;
enum_decl     = "enum" IDENT [ type_params ] "{" { NL | case [ "," ] } "}" ;
case          = IDENT [ "(" type { "," type } ")" | "{" { field } "}" ] ;
type_decl     = "type" IDENT "=" type NL ;
const_decl    = "const" IDENT ":" type "=" expr NL ;

(* ---------- tool evolution ---------- *)
revise_decl   = "revise" IDENT "{" { NL | revise_item } "}" ;
revise_item   = "candidate" IDENT "from" STRING "as" SEMVER NL
              | "gate" expr NL
              | "promote" SEMVER "when" expr NL
              | "else" "keep" "current" NL
              | "rollback" "to" SEMVER "when" expr NL ;

(* ---------- tests ---------- *)
test_decl     = "test" [ IDENT ] STRING block ;

(* ---------- statements ---------- *)
block         = "{" { NL | ";" | statement } "}" ;
statement     = let_stmt | assign_stmt | return_stmt | raise_stmt | verify_stmt
              | for_stmt | while_stmt | break_stmt | continue_stmt | step_stmt
              | expr_stmt ;
step_stmt     = "step" IDENT block ;
let_stmt      = "let" pattern [ ":" type ] "=" expr NL ;
assign_stmt   = place ( "=" | "+=" | "-=" ) expr NL ;
place         = IDENT { "." IDENT | "[" expr "]" } ;
return_stmt   = "return" [ expr ] NL ;
raise_stmt    = "raise" expr NL ;
verify_stmt   = "verify" expr [ "else" ( raise_stmt | block ) ] NL ;
for_stmt      = "for" pattern "in" expr block ;
while_stmt    = "while" expr block ;
break_stmt    = "break" NL ;
continue_stmt = "continue" NL ;
expr_stmt     = expr NL ;

(* ---------- expressions ---------- *)
expr          = await_expr ;
await_expr    = "await" expr | or_expr ;
or_expr       = and_expr { "or" and_expr } ;
and_expr      = not_expr { "and" not_expr } ;
not_expr      = "not" not_expr | compare ;
compare       = add { ( "==" | "!=" | "<" | "<=" | ">" | ">=" ) add
                    | "is" test_pattern } ;
add           = mul { ( "+" | "-" ) mul } ;
mul           = unary { ( "*" | "/" | "%" ) unary } ;
unary         = "-" unary | postfix ;
postfix       = primary { call_suffix | "." IDENT | "[" expr "]" | "?" } ;
call_suffix   = [ type_args ] "(" [ args ] ")" ;
type_args     = "<" type { "," type } ">" ;
args          = arg { "," arg } [ "," ] ;
arg           = [ IDENT ":" ] expr ;
primary       = INT | FLOAT | DURATION | STRING | RAW_STRING | "true" | "false"
              | "none" | IDENT | "(" expr ")"
              | "[" [ expr { "," expr } [ "," ] ] "]"
              | record_literal
              | if_expr | when_expr
              | parallel_expr | all_expr | race_expr | sequence_expr
              | timeout_expr | verified_expr
              | spawn_expr | cancel_expr | with_expr ;
record_literal = [ IDENT ] "{" [ field_init { "," field_init } [ "," ] ] "}" ;
field_init    = IDENT [ ":" expr ] ;
if_expr       = "if" expr block [ "else" ( if_expr | block ) ] ;
when_expr     = "when" expr "{" { NL | arm } "}" ;
arm           = pattern [ "if" expr ] "=>" ( expr | block ) [ "," | NL ] ;
parallel_expr = "parallel" [ "(" "limit" ":" expr ")" ] "{" entries "}" ;
all_expr      = "all" "{" entries "}" ;
race_expr     = "race" "{" { NL | race_entry [ "," ] } "}" ;
sequence_expr = "sequence" block ;
timeout_expr  = "timeout" "(" expr ")" block ;
verified_expr = "verified" block ;
spawn_expr    = "spawn" expr ;
cancel_expr   = "cancel" expr ;
with_expr     = "with" expr block ;          (* scoped test double or narrowed context *)
entries       = [ NL | entry { ( "," | NL ) entry } [ "," | NL ] ] ;
entry         = IDENT ":" expr ;
race_entry    = [ IDENT ":" ] expr ;

(* ---------- patterns ---------- *)
pattern       = "_" | IDENT | literal
              | "some" "(" pattern ")" | "none"
              | "ok" "(" pattern ")" | "err" "(" pattern ")"
              | IDENT "(" pattern { "," pattern } ")"
              | record_pattern ;
record_pattern = [ IDENT ] "{" [ field_pattern { "," field_pattern } [ "," ] ] "}" ;
field_pattern = IDENT [ ":" pattern ] ;
test_pattern  = "_" | literal | "none"
              | "some" "(" test_pattern ")" | "ok" "(" test_pattern ")"
              | "err" "(" test_pattern ")"
              | "(" test_pattern { "|" test_pattern } ")"
              | IDENT [ "(" [ test_pattern { "," test_pattern } ] ")" ] ;
literal       = INT | FLOAT | DURATION | STRING | "-" INT | "true" | "false" ;

(* ---------- types ---------- *)
type          = "bool" | "int" | "uint" | "float" | "text" | "bytes" | "duration"
              | "unit"
              | "maybe" "<" type ">"
              | "list" "<" type ">"
              | "map" "<" type "," type ">"
              | "Outcome" "<" type [ "," type ] ">"
              | "Task" "<" type [ "," type ] ">"
              | "Channel" "<" type ">"
              | "Stream" "<" type ">"
              | "Tool" "<" type "," type ">"
              | "fn" "(" [ type { "," type } ] ")" [ "->" type ]
              | "{" [ field_type { "," field_type } [ "," ] ] "}"
              | dotted_name [ "<" type { "," type } ">" ] ;
field_type    = IDENT ":" type ;
```

`SEMVER = INT "." INT "." INT [ "-" IDENT { "." IDENT } ]` and
`BOOL = "true" | "false"`.

## 3.3 Parsing notes (the reasons for the awkward parts)

1. **`parallel`/`all`/`race` arms are named entries** (`name: expr`). A named
   entry gives the result a statically known record field and a stable trace
   name. `race` arm names are optional because only the winner's value is
   returned.
2. **Brace ambiguity is resolved by position.** After `if`, `for`, `while`,
   `fn`, `tool`, `sequence`, `verified`, `timeout(...)`, `else`, and arm arrows,
   `{` starts a block. After `=`, `(`, `[`, `,`, `return`, `raise`, `=>`, and
   binary operators, `{` starts a record literal. A record literal cannot be a
   bare statement.
3. **Type arguments versus less-than.** In `call_suffix`, `<` begins type
   arguments only when the identifier names a generic function or when the
   tokens parse as types and end with `>(`. The formatter always prints
   `f<Type>(x)` without a space; `a < b` with spaces is always comparison.
4. **Durations are literals, not suffixes on expressions.** `timeout(2s)` takes
   a `duration` value; `2s + 500ms` is a duration addition.
5. **`when` is the only pattern-matching form.** There is no `match` keyword,
   no `case ... break`, and no `switch` fallthrough. `x is pattern` is a
   non-binding test; `when` binds.
6. **`verified { ... }` is an expression** that evaluates to an `Outcome` with
   an attached report (`outcome.report`). It is not a statement, so reports can
   be stored, returned, compared, or passed to a tool.
7. **Clauses are ordered-free before the body.** `uses`, `raises`, `requires`,
   `ensures`, `purpose`, `version` can appear in any order before `{`; the
   formatter prints them in the canonical order above.
8. **Agent members are `fn` (private helper) and `task` (delegable).** A task
   is the unit another agent or coordinator calls; helpers are not reachable
   through the agent handle.
9. **Memory declarations have no body.** They declare schema, namespace, TTL,
   and access policy. Operations (`get`, `put`, `find`, ...) are methods on the
   declared name, checked against the declaration.
10. **`revise` is declarative.** Gates are ordinary expressions over built-in
    gate values (`tests(...)`, `bench(...)`, `permissions(...)`,
    `verified(...)`, `review_approved`). The runtime evaluates gates, never the
    candidate, during the permission and test phases.
11. **`with expr block` installs a scoped layer for the block.** It is used for
    test doubles (`with net.stub(...) { ... }`) and for narrowing a capability
    context. The layer ends when the block ends; it can only replace or narrow
    authority in tests or by host policy, never widen a production grant.

## 3.4 Proof subset (implemented in Blood in stage 1)

The vertical slice in `proof/` implements this subset with the same syntax:

- comments, integers, durations (`ms`, `s`, `m`), text with `${}` interpolation,
  raw strings, `true`/`false`
- `fn` and `tool` declarations with typed parameters, return type, and skipped
  clauses (`uses`, `raises`, `requires`, `ensures`, `purpose`, `version`)
- top-level `let` and expression statements (scripts), `let`, `verify ... else
  raise ...`, `raise`, `return` (top level of a function body), `if`/`else`
- expressions: calls (built-ins and user functions/tools), arithmetic and
  comparison, `and`/`or`/`not`, text concatenation with `+`, lists, field
  access, `?` unwrapping, record literals, `if` expressions
- concurrency: `parallel { ... }`, `all { ... }`, `race { ... }` (two arms),
  `timeout(d) { ... }`, `sequence { ... }`
- built-ins: `print`, `sleep`, `len`, `str`

Not in the proof subset: modules/imports, the static type checker, records and
enums as declarations, `when`, loops, `with`, agents, memory, `revise`, `test`
declarations, `spawn`/`await`/`cancel`, `verified` blocks, `is` patterns.
Those are specified here and scheduled in `13-roadmap.md`.

## 3.5 M1 implementation notes and doc gaps

These are gaps found while implementing M1 in `src/`. None adds a feature;
each is a small clarification or a documented M1 simplification.

1. **`??` is missing from the EBNF.** The token list (3.1) and the semantics
   (docs/04) include `??`, but section 3.2 never shows it in `expr`. M1
   parses `a ?? b` as a low-precedence binary operator, below `or`, and
   parenthesizes as `(a) ?? (b)` through statements. It supplies a fallback
   for `err`, `none`, or a raised failure from the left operand.
2. **Unit literal `()`.** `primary` in the EBNF has no empty unit literal;
   M1 accepts `()` as a value of type `unit`.
3. **Raw strings.** Section 3.1 documents `r"..."`. M1 lexes `r#"..."#`
   instead (the text ends at the first `"#`), because Tempo text often
   contains double quotes. `r"..."` without hashes is not implemented.
4. **No map literal.** `primary` has no map literal form. M1 builds maps with
   the `map()` builtin and `put`/`get`/`delete` methods.
5. **Enum case labels.** docs/05 writes `Rejected(reason: text)`, while the
   EBNF `case` uses types only. M1 accepts optional `name:` labels inside
   `(...)` and binds those fields by position; `{ ... }` remains the
   named-field form.
6. **Keyword field names after `.`.** `outcome.report.verified` ends in a
   reserved keyword. M1 accepts any identifier word after `.` so report
   fields such as `.verified` are reachable.
7. **`text.len()` counts bytes.** M1 has no `chars()` or grapheme API; text
   methods are `len`, `is_empty`, `trim`, `contains`, `starts_with`,
   `ends_with`, `split`, `to_int`, `to_float`, `to_text`.
8. **Statement-`if` typing.** An `if` without `else` must have type `unit`,
   or its branch must always exit (`return`, `raise`, `break`, `continue`).
9. **Clause placement.** Clauses (`uses`, `raises`, `requires`, `ensures`,
   `purpose`, `version`) may appear in any order before the body `{`, as
   section 3.3 note 7 says. A `requires` line after `{` is a body statement
   and therefore a parse error.
10. **Diagnostics and CLI scope.** M1 prints plain-text diagnostics
    `path:line:col: error[CODE]: message` with codes `E_LEX`, `E_PARSE`,
    `E_UNSUPPORTED`, `E_TYPE`, `E_NAME`, `E_ARITY`; runtime failures print
    `Kind: message` with exit code 1. `--json` spans, `tempo new`,
    `--report`, `--seed`, and `tempo doctor` from docs/11 are deferred.
11. **Rejected in M1 with `E_UNSUPPORTED`.** The parser rejects `module`,
    `import`, `agent`, `memory`, `session`, `revise`, and `task`. The checker
    rejects `spawn`, `cancel`, `await`, `with`, generic declarations and
    calls, `fn` and `Tool<...>` types, `Task`/`Channel`/`Stream`/`Agent`/
    `Memory`/`any` types, and `Outcome<T, CustomError>` (M1 uses `Failure`).

## 3.6 M2 implementation notes

M2 adds to the grammar in `src/parser*.blood`:

1. **Modules and imports.** `module <dotted>` sets the module name of a file;
   a duplicate module declaration fails with `E_MODULE`. `import <dotted>
   [as IDENT]` records an import; the default alias is the last dotted
   segment; duplicate aliases fail with `E_MODULE`. Imports resolve from the
   package root (`a.b` is `a/b.tempo`); dependency packages are imported as
   `<depname>.<module>`.
2. **`uses` filters.** The parser keeps filter arguments in `uses` entries,
   for example `fs.read("docs/**")` and `clock.now`. The checker parses the
   atom before `(` and the quoted filters inside `(...)`.
3. **Still rejected with `E_UNSUPPORTED`.** The parser still rejects `agent`,
   `memory`, `session`, `revise`, and `task` declarations. The checker still
   rejects `spawn`, `cancel`, `await`, `with`, `fn` and `Tool<...>` types,
   `Task`, `Channel`, `Stream`, and `any`. References to memory or agents fail
   with `E_REF` instead of `E_UNSUPPORTED` (see docs/05-types.md §5.11).
4. **Extra diagnostic codes.** M2 adds `E_CAP`, `E_RAISE`, `E_CONSTRAINT`,
   `E_OUTCOME`, `E_REF`, `E_DAG`, `E_MODULE`, `E_PKG`, `E_LOCK`, and `E_TOOL`
   beside the M1 codes `E_LEX`, `E_PARSE`, `E_UNSUPPORTED`, `E_TYPE`,
   `E_NAME`, and `E_ARITY`.

## 3.7 M5 implementation notes

M5 adds the following syntax in `src/parser*.blood`, `src/m5.blood`, and
`src/memory_lang.blood`:

1. **Workflow steps.** `step <name> { ... }` is a statement allowed in any
   block; inside a workflow the engine wraps the run in `<state_dir>/journal-<run>.txt`
   (run id from `TEMPO_WORKFLOW_RUN`, default `default`). `step` and `migrate`
   are contextual: they act as keywords only in statement/clause position and
   remain valid field or argument names.
2. **Agent declarations.** An `agent Name { ... }` body holds `task`
   declarations and `fn` helpers; clauses accepted before `{` are `purpose`,
   `uses`, `raises`, and `model none` (M5; a string model is recorded and, since
   M6, `model.ask` uses the local fake provider by default). `messages <type>`
   and `model <string>` parse and check; the mailbox carries `text` only.
   `Name.start(name: "x", steps: 0)` returns an agent handle and registers it
   in `<state_dir>/agents.txt`. Task calls `inst.<task>(args)` execute the
   task synchronously and return a completed `Task` record (fields `id`,
   `state`, `outcome`, `handle`); the caller reads `.outcome` or passes it to
   `gather`/`first_ok`. Helpers are parsed and checked under the mangled name
   `<agent>.<fn>` but cannot be called unqualified from a task body in M5.
3. **Instance methods and builtins.** `inst.status()`, `inst.stop()`,
   `inst.send(msg)`, `inst.receive(duration)` (positional duration; the
   name `timeout:` is a reserved keyword), `ctx_set(key, value)`,
   `ctx_get(key)`, `mailbox_post(to, msg)`, `mailbox_take(owner, duration)`,
   `gather(list_of_tasks)` and `first_ok(list_of_tasks)`.
4. **Memory migrations.** `version N` and one or more
   `migrate A -> B { add|set field = <literal> | remove field }` clauses
   parse on `memory` declarations. Values are JSON strings for table fields;
   `add`/`set` write the literal text, `remove` deletes the field. The
   checker rejects non-forward chains and gaps with `E_MIGRATE`.

## 3.8 M6 implementation notes

M6 adds no new declaration kinds; it wires the existing `revise` grammar,
adds the `model.ask` call form, and adds the `retry` policy block.

1. **`revise` blocks** (`p_revise_decl` in `src/parser_expr.blood`): one or
   more `candidate <label> from "<path>" as <version>` lines, one or more
   `gate <expr>` lines, `promote <version> when <expr>`, `else keep current`
   (required), and `rollback to <version> when <expr>`. Versions are read until
   the next keyword (`when`, `else`, `gate`, ...), so prerelease labels such
   as `2.0.0-rc.2` parse. `permissions(a) within permissions(b)` is parsed as
   a `Binary` expression with operator `within`. `verified("suite")` in gate
   position is parsed as an identifier call (not a `verified` block) when `(`
   follows `verified`. The checker (`m6_check_revises`) rejects unknown tools,
   missing candidates/gates, duplicate labels, unsupported gate expressions,
   unknown promote names (only `all_gates_pass`, `review_approved`, `and`,
   `or`, `not` are allowed), missing `else keep current`, missing rollback, and
   unknown rollback metrics with `E_REVISE`; rollback conditions must be
   `canary("<name>").<error_rate|latency_p95|verified_rate> <op> <number>`.
2. **Gate expression grammar:** comparisons and arithmetic over
   `tests("<suite>")` (`all_pass`, `passed`, `failed`, `total`, `coverage`),
   `verified("<suite>")` (`all_pass`, `passed`, `failed`, `total`),
   `bench("<suite>")` (`ok`, `p50`, `p95`, `p99`, `n`),
   `current.bench("<suite>")` (same fields for the trusted version),
   `canary("<name>")` (`n`, `error_rate`, `latency_p95`, `verified_rate`),
   `permissions(<tool-label-or-current>)`, `review_approved`,
   `all_gates_pass`, and `within` for permission subsets.
3. **`retry` policy block:** `retry(attempts: <int>, backoff: "none" |
   "fixed" | "exponential", base: <duration>, on: "retryable" | "all") { ... }`
   parses to a `Call` to `retry` with a trailing block argument; `on` defaults
   to `retryable`, `backoff` to `exponential`, `base` to 0, `attempts` to 1.
   `retry_delay(attempt, backoff, base) -> duration` and
   `is_retryable(value) -> bool` are ordinary built-in calls.
4. **`model.ask(prompt, output: TypeName [, provider: "local" | "remote:..."])`:**
   `output:` (or `schema:`) must name a declared type identifier and
   `provider:` must be a text literal. `local` is the default; `remote...`
   requires `uses model.use` in the enclosing function/task row, and an agent
   declaration `model "remote:..."` requires `uses model.use` on the agent.
   Violations fail with `E_MODEL`.
5. **`test <tool> "<suite>"`:** naming a tool as the test target gives the
   test body that tool's `uses` as capabilities (used by candidate suites);
   an untargeted `test "<suite>"` has only package grants/stubs.
6. **Verified check names:** `verified` blocks statically collect `verify`
   statements as `verify@L<line>:C<col>` and tool calls as `tool:<name>`;
   report `checks` carries `{ name, passed, span }` for each.
