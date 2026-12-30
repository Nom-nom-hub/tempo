# Tempo M3 workflow example

`src/main.tempo` declares tools with scoped `uses` rows and a verified
`workflow triage(ticket)` that calls tools in `parallel(limit: 2)`, races a
cached arm against a slow one, wraps a runaway tool call in `timeout(20ms)`,
and checks `late is err(Timeout)`.

`tempo.pkg` grants `fs.read("docs/**")`, `net.get("api.example.test:443")`,
`process.spawn("/bin/echo")`, `clock.now` and enables the four tools.

On the Blood VM test engine host effects are simulated deterministically
(`HostSim`); see `docs/13-roadmap.md` M3 status and `src/m3_eval_tests.blood`.
