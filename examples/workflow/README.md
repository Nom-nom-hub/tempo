# Tempo M3 workflow example

`src/main.tempo` declares tools with scoped `uses` rows and a verified
`workflow triage(ticket)` that:

- reads real repository files `docs/03-grammar.md` and `docs/05-types.md`
  through `fs.read` under the grant `fs.read("docs/**")`, in
  `parallel(limit: 2)`;
- runs the allowed real program `/bin/echo` with `process.run` and verifies
  that its real output equals the ticket;
- races a cached arm against a slow one, wraps a runaway tool call in
  `timeout(20ms)`, and checks `late is err(Timeout)`;
- fails verification (`Unverified`) if either file is missing or the echo
  output does not match.

`tempo.pkg` grants `fs.read("docs/**")`, `net.get("api.example.test:443")`,
`process.spawn("/bin/echo")` and `clock.now`. The net call uses a synthetic
host name: in a real run on this machine it fails and the workflow prints
`status: offline`. Only local loopback traffic has been tested (see
`docs/13-roadmap.md`).

Run from the repository root:

    tempo run examples/workflow --report

`--report` prints real spans and the JSON report. The VM test
`src/m3_eval_tests.blood` still exercises the same workflow against the
deterministic simulator (`HostSim`) for scheduler tests.
