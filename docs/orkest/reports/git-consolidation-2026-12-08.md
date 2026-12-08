# Git consolidation — December 8, 2026

## Plan

This is operator-authorized Git maintenance under Orkest's internal doctor procedure, not a resumption of any product tracker. Commit this documentation plan before integration changes.

1. Preserve all initial branch tips, detached HEADs, worktree files (including ignored local data), binary working/index patches and common Git metadata. Recovery location: `D:/ware/represent-recovery/2026-12-08`. Exclude regenerable dependencies and retained main-only reference clones; record junction targets without following them.
2. Work in `C:/Users/Administrator/.codex/worktrees/git-consolidation/represent`, branch `codex/git-consolidation`, based on `2757d787ed1232944468f75eeaf503cbbf87a3de`. Merge bridge `7f0a1a1d4d51735776c1af3f6685a7b44c50c680`, preserving its six commits and the three development-line documentation commits. Do not deploy or make inference calls.
3. Set `.orkest/branches.json` integration to `main`, preserving its existing allowed branch patterns. This is the only planned configuration edit. Existing product code is incorporated by merge; make a repair only if verification reveals a regression.
4. Run the complete `tests/*.test.mjs` suite on Node 22, installing the locked Grafe/Notcards dependencies in the isolated worktree. Run the packaged Botanic smoke with the existing image, candidate server overlay and disposable isolated Mongo. Record exact source, commands, counts and limitations.
5. Fast-forward local `main` to the qualified consolidated result, publish it with a normal push, and verify both input tips are ancestors and origin matches. Switch the primary checkout to `main` only if Git can preserve every pre-existing local edit.
6. Re-run doctor against `main` and remove only finished lanes with its guarded removal procedure. Preserve unmatched unfinished work and local-only committed variants. Inventory detached worktrees separately; do not force removal or fake merge evidence.

Exact planned documentation paths: `docs/CONTEXT.md`, `docs/README.md`, this report, and append-only `docs/orkest/LOGBOOK.md`. No application behavior or schema redesign is planned. Source incorporation is verified by full tests rather than a fabricated failing test for unchanged behavior.

## Initial evidence

- `main` / `origin/main`: `7a04dd1058e605b577328857a85514a3b42d0989`.
- `codex/represent-v0` / matching origin: `2757d787ed1232944468f75eeaf503cbbf87a3de`; 149 commits beyond main.
- `codex/botanic-home-bridge` / matching origin: `7f0a1a1d4d51735776c1af3f6685a7b44c50c680`; divergence 3 versus 6 commits. Trial merge has no textual conflict.
- Initial worktrees: 29 (21 dirty, eight clean), including 21 detached. The primary checkout contains 56 changed/untracked files with full untracked enumeration; index empty. Stashes: zero.
- Backup gate `20261208T163810Z-represent-recovery-backup-c6b150c1`: PASS, exit 0, 171.2 seconds. `BACKUP-VERIFIED.json` records all 29 archives. Every archived file was read back and its hash checked; `all-refs.bundle` verified. Common Git metadata is also archived.
- The primary checkout's Orkest update is unfinished; startup reports a managed `orkest-budget.json` manifest mismatch. Preserve its policy and native trust/disables. This maintenance does not certify that pending harness update.

## Verification and cleanup outcome

Pending. Record actual results before advancing main or deleting lanes.
