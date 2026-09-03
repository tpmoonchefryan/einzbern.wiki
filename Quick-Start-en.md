# Quick start

[简体中文](Quick-Start) · English · [日本語](Quick-Start-ja) · [한국어](Quick-Start-ko) · [Français](Quick-Start-fr)

## Toolchain

Pinned versions: **Node 24.16.0**, **pnpm 11.3.0**. Dependency lifecycle scripts stay off throughout, so installation executes no third-party code.

```sh
pnpm install --offline --frozen-lockfile --ignore-scripts
```

## Let the framework prove itself

```sh
pnpm verify:p1
```

One command runs 24 gates, fully offline, and anything unexpected stops it. The first run takes about 3 minutes.

To see what it proved, read `verification-map.yaml` — 122 criteria, each bound to an observable reason code.

## Build, then list the commands

```sh
pnpm build
node scripts/tcrn-workflow.mjs commands
```

> [!IMPORTANT]
> `commands` emits the byte-stable command catalog: every verb, every flag, each flag's value kind, whether the verb mutates, and its availability. That output is the only authority on what exists. Documentation is not.

## Your first workspace

```sh
# create and validate
node scripts/tcrn-workflow.mjs validate --workspace <path>

# read the current version; the next write needs it
node scripts/tcrn-workflow.mjs status --workspace <path>

# create a work record
node scripts/tcrn-workflow.mjs work-create \
  --workspace <path> --expected-version <the version you just read> \
  --at <instant> --project-id <project> --external-key <key> \
  --kind Story --status planned --scope "<scope>"
```

`--expected-version` is not a courtesy, it is the concurrency control. If someone wrote first, your write is refused rather than silently overwriting. So the order is always **read the version, then write immediately**, with nothing in between.

## Searching

```sh
node scripts/tcrn-workflow.mjs work-list --workspace <path> --search "<term>" --scope-bytes 65536
```

> [!WARNING]
> Do not use `export` on a large chain. It is all-or-nothing and refuses anything whose canonical form exceeds 1 MiB (`INPUT_OVERSIZED`). Page through with `work-list`, `event-list`, `conference-position-list` and `conference-minutes-list`.

## The first mistakes people make

| Symptom | Cause | What to do |
| :--- | :--- | :--- |
| `INVALID_TRANSITION` | The state graph is `planned → ready → active → done` and does not skip | To create something already in progress, set its birth state with `work-create --status active` |
| A write is refused | `--expected-version` carried a stale value | Re-read `status`, then write immediately |
| Reads report a corrupt chain | You may not be running the engine copy you think you are | The working tree's copy and the installed copy are two things and often sit at different versions; confirm which one you invoked |
| Knowledge reads are refused | Any chain write makes knowledge reads read as trailing | In an active workspace, passing `--allow-trailing` is the normal case, not a fault to fix |
