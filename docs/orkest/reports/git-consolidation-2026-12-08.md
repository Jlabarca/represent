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

Qualified source: `d3e87d99a01d584071f4cb814530fb65eba86516` (plan `736ada3`, merge `c0d246d`, explicit-main configuration `d3e87d9`). Both original published tips are ancestors. The isolated worktree is clean and `git diff --check` / full object integrity checks pass.

- Full Node 22 suite: **197 passed, zero failed/errors/skipped**, strict qualifying PASS, 36.2 seconds; gate `20261208T164554Z-represent-consolidated-suite-counted-bfe34fba`.
- Native packaged Botanic integration: **one scenario passed, zero failed/errors/skipped**, strict qualifying PASS, 25.1 seconds; gate `20261208T164554Z-represent-consolidated-native-counted-34902ce4`. Existing image `notcards-botanic:rep12-card-spec`, candidate native server overlay and isolated disposable `mongo:8.0.20`; verifies native models, Google subject, first turn, saved messages and confirmed deletion. No deployed service or model call is involved.
- The installed harness does not parse TAP. Earlier successful executions were truthfully recorded as NOT QUALIFYING (`no-passing-tests`); external adapters now translate actual runner summaries into recognized counts. No application/harness source or original verdict was altered to obtain qualification.
- Recovery drill: cloned `all-refs.bundle` into `restore-check.git`, ran full `git fsck`, and confirmed both detached integration commit `3e86be8` and local-only connector `6efa467` are recoverable.

Receipts and complete logs are retained under `D:/ware/represent-recovery/2026-12-08/verification/`. Only documentation changes follow this qualified source. Publication and guarded cleanup outcomes will be appended after execution.
