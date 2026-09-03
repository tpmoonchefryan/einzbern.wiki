# FAQ

[简体中文](FAQ) · English · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Français](FAQ-fr)

### How is this different from a task tracker with an audit log?

A tracker records what happened. This records that a capability *still holds*, and fails the build when it stops holding. Each of the 122 criteria carries a measured red leg naming the change that turns it red. A tracker will not refuse a commit because your feature broke.

### Why no database?

The workspace is files: canonical JSON plus a hash chain. Three things follow — you can audit it with `cat` and `sha256sum`, exports are byte-for-byte reproducible, and there is no service to operate. The cost is a scale ceiling, see [Known limits](Known-Limits-en).

### Agents are naturally parallel. Why allow only one writer?

The single-writer constraint governs **one workspace's event chain**, not how many Agents you run. The parallel shape is many workspaces, each an independent single-writer domain sharing one framework checkout and one trust root.

Serialising within a chain is the price of the chain being replayable and tamper-evident. If two writers append concurrently, the hash-linked order stops being a single fact, and what the chain can prove disappears with it.

### What does "zero runtime dependencies" mean?

Both `dependencies` and `optionalDependencies` in `package.json` are empty. That is a property of this framework. Whatever the project you manage with it depends on is not its concern.

### How offline is offline?

Development mode installs a process-level network guard, and telemetry is zero. The privacy gate scans every tracked byte, all reachable git history, and the release archive for personal identifiers and machine paths.

The guard covers the process that runs P1 project commands, not your Agent's own shell.

### Can I use only part of it?

Yes. The CLI is the only transport and all 137 verbs work standalone. Host adapters are inert by default and take no part at all unless activated.

### Why can't a status go straight from `planned` to `active`?

An existing record walks `planned → ready → active → done`, and skipping returns `INVALID_TRANSITION`. To make a new record start in progress, `work-create --status` sets the birth state directly — that is not a bypass, it is the other half of the same rule.

### How long does one full gate run take?

All nine groups in sequence take about 31 minutes. Using the containment to run only the four top-level gates takes about 17 to 20 minutes.

Repeated measurements of the same commit on the same machine ranged from 490 to 653 seconds, a spread of 163 seconds — **a single wall-clock reading is not enough to judge a performance change**. Compare per-stage timings from within one run.

### Why does the documentation disagree with what `commands` outputs?

Take `commands` as authoritative. Documentation can fall behind the code; the catalog is what the engine actually enforces.

### I edited push-gate's source, a test went red, and I changed no behaviour.

Stage-timing evidence is bound to a source digest, so source that moved without the evidence being regenerated is judged stale. Re-run push-gate once to refresh it. A zero-behaviour edit — adding a comment, say — should not turn a criterion red; if it does, that is a defect in the criterion, and it deserves a ticket.

### The same command works in one place and reports a missing verb in another.

First confirm which engine copy you ran. The one in the repository working tree and the installed one are two different things and routinely sit at different versions. "Does this verb exist" is a question about the copy you actually invoked, and `commands` must be asked of *that* one.

### Is releasing automatic?

No. Push, tag, deploy, release and external publication are each an independent stop, never inferred from local tests. See [Trust chain and releases](Trust-and-Releases-en).
