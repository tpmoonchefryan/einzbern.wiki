# Command reference

[简体中文](Command-Reference) · English · [日本語](Command-Reference-ja) · [한국어](Command-Reference-ko) · [Français](Command-Reference-fr)

> [!IMPORTANT]
> The authoritative list is not on this page. It is whatever `commands` outputs.

```sh
node scripts/tcrn-workflow.mjs commands
```

It emits the byte-stable command catalog: every verb, every flag, each flag's value kind, whether the verb mutates, and its availability. Documentation can fall behind the code; this catalog cannot. Reading a verb's name in a document and assuming its flags is the standard way to write a command that has never been valid.

For one verb:

```sh
node scripts/tcrn-workflow.mjs <verb> --help
```

## Scale

137 verbs, of which **65 mutate** and 72 are read-only. The catalog marks each verb's `mutates` flag.

> [!WARNING]
> Probe with reads, never with writes. Firing a mutating verb at a live chain "to see what it does" is not discovery — terminal transitions do not come back. When a mutating verb genuinely has to be exercised, exercise it in a scratch workspace and discard it.

## By purpose

| Purpose | Verb family | Count |
| :--- | :--- | ---: |
| Work records | `work-*` (create / list / show / annotate / transition / batch / draft / delete) | 8 |
| Knowledge | `knowledge-*` (create / list / body / promote / retire / rebase / freshness …) | 16 |
| Conference and decision gates | `conference-*`, `gate-*` | 11 |
| Claude Code adapter | `claude-adapter-*` | 15 |
| Host-neutral adapter | `adapter-*` | 12 |
| Persona and profile | `persona-*`, `profile-*` | 12 |
| Workspace migration and relocation | `migration-*`, `relocation-*` | 9 |
| Artifacts and snapshots | `artifact-*`, `snapshot-*` | 9 |
| Settings | `settings-*`, `machine-settings-*`, `storage-*` | 8 |
| Projects | `project-*` | 4 |
| Model plans | `model-plan-*` | 5 |
| Compatibility and exchange | `compatibility-*`, `exchange-*` | 7 |
| Leases | `lease-*` | 3 |
| Other | `commands`, `init`, `export`, `event-list`, `status`, `validate` … | the rest |

## Three disciplines

**Read the version, then write immediately.** Every mutating verb takes `--expected-version`. Do not insert anything between reading the version and issuing the write, or you are writing against a stale value and the write is refused.

**The state graph does not skip.** An existing record walks `planned → ready → active → done`. To make a new record start in progress, use `work-create --status active` rather than trying to jump from `planned` to `active` — the engine returns `INVALID_TRANSITION`.

**Do not `export` a large chain.** It is all-or-nothing and refuses anything whose canonical form exceeds 1 MiB (`INPUT_OVERSIZED`). Page through instead: `work-list`, `event-list`, `conference-position-list`, `conference-minutes-list`. `event-list` returns all three hashes of each event verbatim, so a consumer can re-derive the whole chain page by page.

## What the catalog does not carry

The catalog lists flags and their value kinds, but not their **legal values**. Those come from the source. Work-status transitions are one case: `planned → ready → active → done` is the path for a record that already exists, while `work-create --status` sets the birth state directly — so an item that is already being worked starts at `ready` or `active` rather than being walked there.
