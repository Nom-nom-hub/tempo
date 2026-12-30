# M2 package example: checkout

A typed, multi-file Tempo package with a declared tool, its own tests, a lock
file, and a granted capability.

Package layout:

- `tempo.pkg` - manifest: name, version, entry, dependencies, enabled tools,
  grants (`fs.read("docs/**")`).
- `tempo.lock` - pinned dependency source and fingerprint.
- `src/main.tempo` - imports `shared.calc`, declares `tool format_total`, runs
  it, and has two tool tests.
- `deps/shared/` - path dependency package `shared` with `calc.double`.

Native commands (need Clang 16+ for the `tempo` binary):

```sh
cd src
blood run tempo.main -- check ../examples/package
blood run tempo.main -- run ../examples/package
# 42 USD
# true
blood run tempo.main -- test ../examples/package
# ok   src/main.tempo: format_total: formats a total with the default currency [stubs: fs.read("docs/**")]
# ok   src/main.tempo: format_total: rejects a negative amount [stubs: fs.read("docs/**")]
# 2 passed, 0 failed, 2 total
blood run tempo.main -- tool schema ../examples/package format_total
```

Package commands run in the package directory with a built `tempo` binary:

```sh
cd examples/package
tempo pkg fetch
tempo pkg lock
tempo pkg add other path:../other 0.1.0
```

Capability check: remove the `grants` entry from `tempo.pkg`; then
`tempo check` fails before running with `error[E_CAP]` for `fs.read("docs/**")`.

Lock integrity: change any file under `deps/shared/` without running
`tempo pkg lock`; then `tempo check` fails with `error[E_LOCK]` and names the
dependency.

The same package is also in `tests/fixtures/pkg/` and is exercised by the VM
tests in `src/m2_cli_tests.blood` (check, run, test with stubs, schema export,
capability rejection, and lock tampering).
