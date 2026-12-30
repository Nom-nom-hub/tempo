# Tests and fixtures

The Blood tests live in `src/*_tests.blood` and `src/m2_*_tests.blood`. Run
them from `src/`:

```sh
blood check
blood test --engine vm
```

Fixtures on disk mirror the cases exercised by those VM tests. They are also
inputs for the native `tempo` CLI when a Clang 16+ build is available.

## Checker fixtures (`tests/fixtures/checker/`)

Each file is a Tempo program. `accept_*.tempo` must pass `tempo check`;
`reject_*.tempo` must fail with the named code:

| File | Expected result |
| --- | --- |
| `accept_generics.tempo` | ok |
| `accept_rows.tempo` | ok (caller covers callee rows, filter narrowing) |
| `accept_parallel_dag.tempo` | ok (forward and chained arm dependencies) |
| `reject_cap.tempo` | `E_CAP` |
| `reject_raise.tempo` | `E_RAISE` |
| `reject_constraint.tempo` | `E_CONSTRAINT` |
| `reject_outcome.tempo` | `E_OUTCOME` |
| `reject_ref.tempo` | `E_REF` |
| `reject_dag.tempo` | `E_DAG` |

The same cases are embedded as strings in `src/m2_checker_tests.blood`, because
the Blood VM test engine runs pure tests without host file access.

## Package fixture (`tests/fixtures/pkg/`)

The `checkout` package: `tempo.pkg`, `tempo.lock`, `src/main.tempo`, and a
path dependency `deps/shared/` (`tempo.pkg`, `calc.tempo`). Its lock
fingerprint (`2eab920d`) covers the sorted files `calc.tempo` and `tempo.pkg`
of the dependency. Run on a native build:

```sh
cd src
blood run tempo.main -- check ../tests/fixtures/pkg
blood run tempo.main -- run ../tests/fixtures/pkg
blood run tempo.main -- test ../tests/fixtures/pkg
blood run tempo.main -- tool schema ../tests/fixtures/pkg format_total
```

Tamper with a dependency file to see `E_LOCK`; remove `grants` in `tempo.pkg`
to see `E_CAP`. The same cases run on the VM engine in
`src/m2_cli_tests.blood`.

## Tool schema snapshots (`tests/fixtures/tool_schema/`)

Golden JSON documents for two sample tools (`read_issue`, `label_issue`):
`*.input.json`, `*.output.json`, and `*.schema.json`. The VM tests in
`src/m2_tool_tests.blood` compare against the same strings.

## Benchmarks

`src/bench_lib.blood` generates the corpus and `src/m2_bench_tests.blood`
runs the measured loops:

```sh
cd src
BLOOD_NO_VERDICT_CACHE=1 blood test --engine vm -k "m2 bench" --slowest 5
```

Recorded numbers and method are in `docs/13-roadmap.md` under M2.
