# Stage 1 syntax samples

These are the five original syntax samples approved at M0, kept unchanged as
the target design for later milestones. They are not runnable in M1 because
they use features scheduled after it:

| File | Uses | Arrives in |
| --- | --- | --- |
| `tool.tempo` | `net.get`, `secret`, `decode<T>`, `timeout`, `with net.stub`, tool tests | M2 (types/decoding), M3 (capabilities), M4 (tool registry, stubs) |
| `parallel.tempo` | `uses` rows, memory handles, external functions | M2 (rows), M3 (capabilities, memory), M5 |
| `agent.tempo` | `agent` declarations, `task`, `worker.start/send/receive/stop`, `load_tickets` | M5 |
| `memory.tempo` | `memory` and `session memory` declarations, memory methods | M3 (backends), M5 (table/session) |
| `verify.tempo` | `net.post`, `secret`, `revise` block | M3 (capabilities), M6 (`revise`) |

The runnable M1 versions of these five programs are in `examples/`. Each M1
example states its form in its header and prints documented output.
