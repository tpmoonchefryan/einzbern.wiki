# Criteria and gates

[简体中文](Criteria-and-Gates) · English · [日本語](Criteria-and-Gates-ja) · [한국어](Criteria-and-Gates-ko) · [Français](Criteria-and-Gates-fr)

Three levels, governing different things.

| Level | What it is | Count |
| :--- | :--- | ---: |
| Criteria | Entries in `verification-map.yaml`, each bound to an observable reason code | 122 |
| P1 gates | The checks `pnpm verify:p1` runs in sequence | 24 |
| Acceptance groups | The gates a piece of work must clear to reach `done` | 9 |

## The 122 criteria

| Category | Count | What it governs |
| :--- | ---: | :--- |
| `framework-hygiene` | 20 | The repository's own order: allowlist, format, history, dependencies |
| `inertness-proof` | 13 | That a host adapter really does nothing before it is approved |
| `runtime-capability` | 89 | What the engine actually does |

Each criterion carries `command`, `expectedReasonCode`, `fixturePaths`, `fixtureDigest`, and a **red leg**.

The red leg states what change makes this criterion go red, and that failure has actually been observed. **All 122 carry one.** A criterion that cannot go red proves nothing — it is the same as not having the criterion.

A criterion's `fixtureDigest` is the aggregate digest of the files it depends on. Change one of those files and the digest stops matching, turning `VERIFICATION_MAP_DIGEST_MISMATCH` red. That is the machine implementation of "change what it covers and you must re-prove it".

## The 24 P1 gates

`pnpm verify:p1` runs, in order:

```
format-check  lint  typecheck  build  test  portal  test-trust
archive  sbom  licenses  vulnerabilities  source
no-sibling-dependency  lifecycle  offline  governance
workspace  privacy  roots  ci  verification-map  history  budget  links
```

Anything unexpected stops the run; it does not continue.

## The nine acceptance groups

For a piece of work to reach `done`, these nine are the criterion:

| Group | Command | Repository |
| :--- | :--- | :--- |
| `engine-suite` | `pnpm test` | workflow |
| `engine-p1` | `pnpm verify:p1` | workflow |
| `engine-guards` | `pnpm guard-check` | workflow |
| `engine-release` | `node scripts/push-gate.mjs` | workflow |
| `helper-suite` | `pnpm test` | helper |
| `helper-release` | `pnpm push-gate` | helper |
| `platform-layout` | `platform-doctor` | platform container |
| `chain-validate` | `validate` per partition | chain container |
| `product-gates` | `pnpm verify` | product repository |

The first four contain each other: `engine-release` runs `engine-p1`, `engine-guards` and `verify:p8` internally, and `engine-p1` runs `engine-suite`. Running all of them in sequence duplicates work. The containment is written in `scripts/policy/gate-containment.json` as a machine-readable declaration, not a comment.

> [!NOTE]
> "The gates passed" means these nine named groups, never whichever tests the author happened to care about. A cross-repo change once left one repository's own `verify` red for a full day, precisely because only the gate its author was watching got run.

## Guards

```sh
pnpm guard-check
```

It removes or breaks each of the 61 registered guards in the source, one at a time, and requires the test covering that guard to go red. All 61 must go red for the run to pass.

> [!CAUTION]
> `guard-check` really does mutate the working tree. Treat it as an exclusive operation: do not run it concurrently with other gates, and do not edit files or run `git checkout` while it is running, or the result you get is false.

## Where every figure comes from

Figures on these pages are never carried forward; they are measured. The commands that produce them:

| Figure | Source of truth |
| :--- | :--- |
| P1 gate count | `P1_TASKS.length` in `scripts/p1-sequence.mjs` |
| Criterion count and split | `claims` in `verification-map.yaml`, grouped by `category` |
| Guard count | `scripts/policy/guard-registry.json` |
| Test file count | `git ls-files 'tests/*.test.mjs'` |
| CLI verb count | `node scripts/tcrn-workflow.mjs commands` |
| Runtime dependency count | `dependencies` and `optionalDependencies` in `package.json` |

## How long the gates take

Running all nine groups in sequence takes about 31 minutes. Using the containment to run only the four top-level gates takes about 17 to 20 minutes.

Repeated measurements of the same commit on the same machine ranged from 490 to 653 seconds, a spread of 163 seconds. **A single wall-clock reading is not enough to judge a performance change**; compare per-stage timings from within one run.
