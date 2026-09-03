# Known limits

[简体中文](Known-Limits) · English · [日本語](Known-Limits-ja) · [한국어](Known-Limits-ko) · [Français](Known-Limits-fr)

These are design decisions and measured boundaries, not a backlog.

## Workspace topology and scale

| Limit | Detail |
| :--- | :--- |
| **One writer per workspace** | Every change serialises on a lease inside the workspace control tree; a contender fails closed and retries. Parallelism lives above the storage layer: many workspaces, not many writers. |
| **Partition by project or Initiative** | A workspace slows in the low thousands of events, and a single command crosses one second at roughly 6,600 (extrapolated on Apple M3; raw samples in `docs/verification/2026-07-20-event-chain-ceiling-samples.json`). Reads pay the same cost as writes, and the chain has no compaction. One workspace shared across an organisation is exactly the shape this design penalises. |
| **`export` is all-or-nothing** | It refuses anything whose canonical form exceeds 1 MiB (`INPUT_OVERSIZED`). Read a large chain with the paging verbs. |
| **Several parallel workspaces is a supported shape** | Nothing registers or discovers them. Each is an independent single-writer domain, and they can share one framework checkout and one trust root. |

## Backup and portability

| Limit | Detail |
| :--- | :--- |
| **Recovery only to the original path** | Five root identities are pinned at init and re-checked on every resolve (`WORKSPACE_SCHEMA_INVALID`). Back up anywhere; restore in place. |
| **The control tree recovers as a whole** | The knowledge and artifact stores bind to the event chain's high-water digest, so restoring one of them alone leaves it unusable (`KNOWLEDGE_HIGH_WATER_MISMATCH`). |
| **git is an integrity witness, not a recovery tool** | git cannot rebuild the empty directories the stores require. Real recovery goes through the snapshot manifest. |
| **Never copy store files between workspaces** | Each store binds to its own workspace's history. Moving between workspaces currently has only a planning surface: `exchange-plan`, `exchange-dry-run` and `exchange-validate` exist; the executing verb does not. |

## Relocation

The relocation family (`relocation-plan` / `inspect` / `vacate` / `adopt` / `abort`) is the **only** legitimate way a governed workspace changes machines. The engine binds five absolute roots, so a byte-identical copy at any other path is refused by all three read verbs — moving the bytes without moving the binding produces an unreadable tree rather than a second live authority.

Three properties are repeatedly overstated and must be taken exactly as written:

> [!WARNING]
> - It is **authorization, not authentication**. Nothing proves who ran the command.
> - The ledger is **deletable**, and no single-sided test can go red on that. Detecting a fork is the counterparty's capability, not the engine's.
> - `relocation-abort` **after** the destination has adopted is not a rollback — it is a fork, produced with legal verbs and no damaged bytes.

The ledger has a 16-entry cap, consumed per attempt, with no compaction verb. An adopt entry is written only into the destination copy and never sent back. So the two sides' ledger lengths are *expected* to differ — never write a closing predicate that compares ledger lengths. "Moving it back" costs a fresh hop rather than an undo.

The full discussion is in the repository's `docs/adr/0003-workspace-relocation.md`. Read its "four ceilings" section rather than a summary of it.

## What it does not govern

- **Your product's source tree.** The single-writer lease governs the workspace event chain. Two Agents editing `src/foo.ts` at once are not protected by anything here.
- **Your product's supply chain.** The network guard covers the process that runs P1 project commands. Your Agent's own shell and your product's build are outside it. Zero runtime dependencies is a property of **this framework**, not of what you build with it.
- **Whether your code is correct.** The criterion ledger guarantees that a **declared** capability keeps an executable proof, and that overclaiming fails the build. It cannot tell you whether the set of declarations was well chosen. What to claim is irreducibly a human judgement.
- **Identity and time.** Actor attestation records the **declared** actor id, not an authenticated one. The chain proves order, not wall-clock truth. It is tamper-evident against edits inside itself, but it is not anchored outside the filesystem it lives on.
