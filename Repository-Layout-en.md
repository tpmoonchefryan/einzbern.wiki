# Repository layout

[简体中文](Repository-Layout) · English · [日本語](Repository-Layout-ja) · [한국어](Repository-Layout-ko) · [Français](Repository-Layout-fr)

| Path | Contents |
| :--- | :--- |
| `packages/core/` | Engine, adapters, knowledge core, profiles, router, exchange (TypeScript, checked by a pinned compiler) |
| `packages/cli/` | The governed CLI, 137 verbs |
| `packages/protocol/` | Protocol layer and canonical limits |
| `packages/mcp/` | MCP read-only surface |
| `schemas/` · `specs/` | Frozen V1 protocol schemas and specification text |
| `tests/` | The sealed proof suite, 133 files |
| `scripts/` | CLI entry point, verification tasks, guard checker, artifact generators, privacy and policy gates |
| `scripts/policy/` | Machine-readable policy declarations: source allowlist, gate containment, doc coverage, guard registry |
| `fixtures/` | Deterministic protocol vectors, hostile corpora, requirement-ledger references |
| `docs/` | Architecture, release trust, versioning policy, release notes |
| `verification-map.yaml` | The criterion ledger. To find out what is actually proven, start here |

## Two boundaries that are easy to cross by accident

> [!CAUTION]
> **Only the engine may write inside a control tree.** Everything under `.tcrn-workflow/` is in the engine's canonical byte form. An editor that reformats on save, a linter, or an Agent reaching for a file-write tool breaks the chain — and then *reading* it stops working too. Inspecting those files is fine; saving them never is. A remote tree is not an exception: `cat >`, `sed -i` or `rsync` over SSH is the same act with the same outcome.

> [!WARNING]
> **Root files are allowlisted in both directions.** `scripts/policy/source-allowlist.json` fails closed on a tracked file that is not listed *and* on a listed file that does not exist. Adding a root document means adding its entry in the same change.

## A repository never reaches into a sibling's tree

Spawning its scripts, reading its files, or naming its copy of something as your own authority is a dependency. The direction from the engine into a product project is forbidden outright.

Integration is the other shape: `workflow` holds the integration state as declarative rules — is it enabled, which address, which endpoint for which action — and the Agent, the only client either system has, is what actually touches anything.

The test is whether this repository behaves differently when the other one is absent. A provenance citation, a command string a classifier reads, and a generic tool pointed at a directory all fail that test and are therefore not dependencies.
