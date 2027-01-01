**English** | [简体中文](README.zh-CN.md) | [Español](README.es.md)

<div align="center">
<img src="assets/banner.svg" alt="Sebastián · agent systems, agent infrastructure, evaluation" width="100%">
</div>

I build the systems around language models: the runtime, the memory, the sandbox, and the benchmark that decides whether any of it was worth running. Three programs I wrote alone, from an empty directory to something I trust enough to argue with. The C/C++ and reverse-engineering years left a habit: read below the source level, instrument everything, and never trust a claim that cannot point at the line that makes it true.

## The three I keep building

### [Tacit](https://github.com/SebSilent/Tacit) · the coding agent you can read

One Python program serving plain web pages. No build step, no database, no accounts, no telemetry; requests go only to the provider you configure. The parts most harnesses hide are the parts Tacit makes first-class: each turn runs in its own **killable subprocess**, the standing prompt is **1,266 characters pinned by a test**, MCP tool schemas join the prompt only on first use, and every sandbox verdict, memory write and approval appends to a log you can read. The benchmark table prints its own scope next to its numbers, Windows included, where the OS offers no isolation and the harness says so instead of pretending.

<div align="center"><img src="assets/tacit-turn.svg" alt="One Tacit turn: standing prompt plus schemas, killable worker subprocess, provider cache strategy, compaction and audit log" width="680"></div>

[Documentation](https://sebsilent.github.io/Tacit/) · [scripted demo](https://sebsilent.github.io/Tacit/demo.html) · [source](https://github.com/SebSilent/Tacit)

### [Bonsai Harness](https://github.com/SebSilent/Bonsai-Harness) · context is recompiled, never accumulated

A standalone harness for small-context models built on one invariant: **a transcript is never replayed**. Durable knowledge lives in a versioned SQLite store with content-addressed blobs; every turn, the desk compiler emits one bounded system row from that state plus the current percept, byte-identical for identical inputs, refusing to overflow instead of silently truncating. The model's output is a typed directive grammar parsed strictly and tolerantly at once, which exists because a measured finding showed a stock model answering semantically while breaking the wire format ten turns out of ten. SAVE and PIN land only through an **evidence-resolved commit pipeline**, so memory changes the way a foreign-key change should: with proof.

<div align="center"><img src="assets/desk-cycle.svg" alt="The desk cycle: mind store, deterministic compiler, one system row, evidence-resolved commit pipeline" width="680"></div>

[Source and bench](https://github.com/SebSilent/Bonsai-Harness)

### [Droso](https://github.com/SebSilent/Droso) · an agent whose decisions run on a fly connectome

A firing-rate simulation over a measured subgraph of the real Drosophila connectome (**12,867 neurons, 173,294 synapses**, counted by tests), with language, memory and program synthesis as organs on top, learning through dopaminergic three-factor plasticity rather than gradient descent. This one is research, and it behaves like it: **19 of 24 held-out asks solved organ-only**, eight guard scripts at 1.00 warm and cold, and then the honest part: ten generations of mutation that never beat the control genome, one working repair withdrawn because it broke a guarded invariant, and four refuted fixes kept in the code, inert, with their refutations recorded beside them.

<div align="center"><img src="assets/droso-cycle.svg" alt="Droso's decision and learning cycle over the connectome substrate" width="680"></div>

[Project notes](https://sebsilent.github.io/Droso/) · [source](https://github.com/SebSilent/Droso) · the experiment files live in `docs/evidence/`

## The working rules

- **A number should survive being clicked.** The artifact that produced it ships beside it, or the number does not ship.
- **Guards stay guards.** When a repair breaks an invariant, the invariant wins, and both are published.
- **Nothing moves without a person.** Memory is proposal-only, learning waits for approval, and refusing to answer is sometimes the correct answer.
- **Boring where it counts, deliberate where it shows.** One process per turn because threads cannot be killed; one file format frozen behind a hash because drift should fail loudly.

## Now

Hardening the Bonsai desk protocol for models smaller than the contract, and designing the experiment Droso keeps asking for: a way to represent absence so a refusal has an inventory behind it instead of a ratio. Working independently from Santiago, Chile (UTC-3), fully remote.

[SebSilent.dev](https://sebsilent.github.io/) · ssilent@protonmail.com · [简体中文](https://sebsilent.dev/zh-cn/) · [Español](https://sebsilent.dev/es/)

---

If this work is useful, you can support it on Ko-fi: https://ko-fi.com/sebsilent

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/M8R529O1PE)
