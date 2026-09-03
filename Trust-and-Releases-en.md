# Trust chain and releases

[简体中文](Trust-and-Releases) · English · [日本語](Trust-and-Releases-ja) · [한국어](Trust-and-Releases-ko) · [Français](Trust-and-Releases-fr)

## One manual check, then automatic refusal

Outside users do not run a downloaded release directly. They go through `tcrn-workflow-helper` first — a single-file, zero-dependency bootstrap.

```sh
shasum -a 256 bootstrap/trusted-bootstrap.mjs
# ee61a092b96b16ca1207d5a259a493b4ab3354d1aba52cc6536dd1a474dd8d1b
```

This digest is published in three places: the helper's README, its `SECURITY.md`, and the GitHub release notes. Once that one file is verified, which release bytes get accepted is decided by cryptography rather than by a person.

> [!IMPORTANT]
> There is no `--force`, because the option does not exist. It is not a switch that defaults to off, nor a dangerous operation behind a confirmation. It is absent from the program.

## What the binding is

The accepted Workflow version is pinned by five things together: repository URL, version, commit, tree object, and annotated tag object, all verified against a real Git checkout. Git object ids are content hashes, so the binding authenticates itself.

The accepted archive and provenance digests are compiled into the bootstrap itself. Any other archive fails closed with `IDENTITY_MISMATCH`. Each bootstrap accepts exactly one archive, so an earlier release fails the comparison too — that is the anti-rollback.

## Release is a separate stop

> [!CAUTION]
> All local tests green does **not** mean it can go out. Push, tag, deploy, release, external publication and real third-party account claims are each an independent stop, never inferred from local tests.

A release is an immutable annotated tag plus a reproducible artifact set (canonical source archive, SBOM, provenance, checksums, release notes), rebuilt and compared byte for byte by `pnpm verify:p8`.

## What the helper protects

| Guarantee | How |
| :--- | :--- |
| **Reproducible artifacts** | CI rebuilds the skill archive, source archive and SBOM from a clean clone and asserts the digests match the committed ones |
| **Hostile-archive defence** | Path traversal, absolute paths, control characters, non-NFC paths, duplicate and case-colliding paths, links, special files, per-entry digest tampering, entry and byte ceilings — all refused before extraction |
| **The live environment is never touched** | Install-class operations run only inside disposable `tcrn-helper-test-*` roots; any path with a `.claude` or `.codex` component is refused with `LIVE_LOCATION_FORBIDDEN` before the filesystem is probed |
| **Transactional lifecycle** | Every change is a staged, journalled transaction whose crash recovery is proven by real `SIGKILL` injection; a failed operation leaves the prior state byte-for-byte identical |

## Currently accepted versions

Workflow `1.0.1`, helper `1.0.1`, with the helper supporting exactly Workflow `v1.0.1`.

The complete version ledger is in the repository's `CHANGELOG.md`.
