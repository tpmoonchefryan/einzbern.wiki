# Architecture

[简体中文](Architecture) · English · [日本語](Architecture-ja) · [한국어](Architecture-ko) · [Français](Architecture-fr)

Five layers, bottom to top. The lower ones are frozen; the upper ones are inert by default.

```mermaid
flowchart LR
    subgraph P2["P2 · frozen V1 protocol"]
        WM[work-model-v1]
        KM[knowledge-model-v1]
        EX[exchange-v1]
        XT[extensions: dependency · conference<br/>assignment · decision gate]
    end
    subgraph P3["P3 · file-native engine"]
        EV[hash-linked event log]
        LS[single-writer lease + recovery declaration]
        VW[deterministic views]
    end
    subgraph P47["P4-P7 · capability layers"]
        KC[knowledge core]
        PF[profile and persona]
        CR[context router]
        CM[compatibility modes]
    end
    subgraph P6["P6/P6B · host adapters"]
        CX[Codex adapter]
        CL[Claude Code adapter]
    end
    REL[P8 · reproducible release set]
    P2 --> P3 --> P47 --> P6
    P3 --> REL
    P47 --> REL
```

## What each layer governs

| Layer | What it governs | Key property |
| :--- | :--- | :--- |
| **P2 protocol** | Work model, knowledge model, exchange format | Additive only. `work-model-v1` is frozen; each extension registers itself and does not touch an accepted schema. |
| **P3 engine** | Event chain, lease, views | All files. One writer per workspace; a contender fails closed and retries. |
| **P4-P7 capabilities** | Knowledge core, profile, context router, compatibility modes | Built on the engine, never writing files around it. |
| **P6/P6B hosts** | Claude Code and Codex adapters | Inert by default; an explicitly approved activation step is required, and it is revocable. |
| **P8 release** | Reproducible artifact set | Rebuilt and compared byte for byte by `pnpm verify:p8`. |

## The event chain

Every change to a workspace is an event carrying `priorHash`, `payloadHash` and `eventHash`. Alter any entry in history and every hash after it stops matching; replay refuses.

The chain is append-only and there is no compaction. One consequence follows directly: **the chain has a scale ceiling**, see [Known limits](Known-Limits-en).

Writes use CAS: each declares the version it is based on (`--expected-version`), and a mismatch is refused.

## Storage shape

Events are stored as NDJSON in byte-rolled segments with sidecar indexes (segment index, label index, time index, manifest). Reads take a snapshot plus tail replay rather than replaying everything each time.

Segment ceilings and snapshot intervals are configurable, not hard-coded constants.

## Inert by default

> [!IMPORTANT]
> A host adapter does nothing at all after installation, until someone explicitly approves activation. Codex additionally requires each precise hook definition to be approved individually. Installing is never activating.

That layer is covered by 13 inertness-proof criteria, see [Criteria and gates](Criteria-and-Gates-en).

## There is one transport

The CLI is the only transport. The MCP facade added in `v0.6.0` was retired in `v0.11.18`, and `scripts/tcrn-workflow-mcp.mjs` is no longer in the tree. Any guidance naming that file is describing a file that does not exist.
