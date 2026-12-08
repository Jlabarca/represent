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

Receipts and complete logs are retained under `D:/ware/represent-recovery/2026-12-08/verification/`. Only documentation changes follow this qualified source.

## Publication and cleanup

Main was advanced by a checked fast-forward and normal push to qualification record `1d0bbdc`. GitHub's main tip was verified, both original input tips are ancestors, and the primary checkout is on main. All **57 dirty/untracked files recorded at backup time** retained identical bytes after the switch; the research inventory had counted 56 before helper-generated bytecode appeared. The final documentation record follows by fast-forward only.

Guarded `doctor git --fix --trunk main --grace-hours 0` removed **nine worktrees and eleven local branch refs**, with zero refusals or partial removals. Eleven includes four temporary names attached to already-finished detached lanes so the existing doctor could process them. Seven original branches were retired: the three `claude/*` branches, Notcards language, polish, signed folders, and `codex/represent-v0`. No remote branch was deleted.

Removed worktrees: both `.claude/worktrees` lanes, `represent-i18n`, `represent-polish`, `represent-notcards-signed-folders`, `represent-notcards-botanic-integration`, `represent-composer-form`, `represent-orkest-optout`, and `represent-webbook-ui`. Four duplicate source files were first proved byte-identical to blobs in published main history and backed up before clearing; generated bridge bytecode was also archived before clearing. The doctor logged each removal first, re-proved merge/copy and cleanliness, and removed both dependency junctions without changing their targets.

Final inventory: **six local branches, 21 worktrees (18 dirty)**. This is 29 initial worktrees minus nine removals plus the new clean consolidation checkout. Retained local branches are main, `codex/git-consolidation`, `codex/botanic-home-bridge`, `codex/notcards-botanic-connector`, `codex/notcards-card-chat`, and `codex/notcards-store`.

- Unmatched unfinished edits remain in their original worktrees and verified archives. `FINAL-AUDIT.json` in the recovery directory enumerates every remaining path, HEAD, dirty file and corresponding archive; all non-generated unfinished file hashes still match the backup.
- Connector `6efa467` is a clean, local-only, unmerged variant; retain it for a focused comparison before accepting or discarding its differences.
- The bridge and consolidation checkouts are clean but retained by the doctor's recent-owner protection. No liveness evidence was fabricated to bypass it.
- Post-cleanup doctor: zero REAP, one PARK (connector), four KEEP; no stale registrations, unpushed protected commits, stashes, lane merges or upstream mismatch. Detached dirty lanes are separately inventoried because this doctor does not list them.
- Full Git object integrity, whitespace checks, both input-tip ancestry checks, published-main equality and remaining unfinished-file hashes passed. Recovery files include `cleanup-doctor.json`, `removed.ndjson`, `duplicate-files-cleared.ndjson`, `publication.json` and `FINAL-AUDIT.json`.

No deployment, paid inference, unrelated harness adoption, native trust change or budget-policy rewrite occurred. The pre-existing live first-send acceptance gap is not closed by these local integration checks.

## Approved remaining-lane retirement plan

The operator approved this plan after the file-by-file review. Commit it before source edits. Use the existing clean consolidation checkout; leave the primary checkout's 57 dirty/untracked files intact.

1. Add regression tests in `tests/notcards-video-import.test.mjs` for exact caption-endpoint validation and persisted synchronous import failure reasons (disabled, queue full and unknown failures). Execute the new tests against unchanged source and capture the expected behavioral failures.
2. Update only `src/notcards/video-import.mjs` (exact `/api/timedtext` path) and `src/notcards/store.mjs` (share actual error-code mapping between synchronous and asynchronous failures). Run focused tests, commit the three exact paths, then run the full suite on committed source. Preserve newer title, rate-limit and transcript parsing behavior.
3. Snapshot the seven transcript-fallback changed files into a parked Git commit/tag, verify a standalone bundle and the file bytes, and record the missing browser service/dependency and opt-in work. Archive the connector tip as content-equivalent historical work, not an ancestry merge.
4. Recheck every retirement candidate against the existing verified per-file archives, including ignored files and research artifacts. Refuse changed/unbacked files, nested repositories, locked or active lanes. Log exact refs/HEADs, archive identities and explicit retirement reasons before removal. Use the existing guarded link routines, validate absolute target boundaries, and let Git remove each exact registered worktree. This is the operator-approved archival retirement of superseded drafts; do not fake merge ancestry or liveness to make automatic REAP succeed.
5. Keep the transcript prototype recoverable by named parked tag/bundle and all research variants in the verified recovery set. Keep the primary Orkest/research dirt in place. Retire the clean consolidation checkout only after publication and receipt export. Do not delete remote development branches without a specific remote-deletion approval.

Documentation paths: this report, `docs/CONTEXT.md`, `docs/README.md`, a parked-work note under `docs/orkest/parked/`, and append-only `docs/orkest/LOGBOOK.md`. Verification adapters, archive scripts, snapshots and removal records stay in the external recovery directory.

The formal Orkest starter returned `Managed release bytes do not match the manifest: orkest-budget.json`; no run/lock was started. Preserve the customized policy, installed harness edits and trust. Use scoped Git preflight/commit and truthful captured verification for this explicitly authorized maintenance; do not claim formal tracker promotion.

## Selective video fixes and parked-source evidence

Maintenance plan `459fde4` preceded source changes. Main had independently advanced through `cffd7b8` (Orkest v0.1-469) and `b851f39` (usage reserve stays disabled). Both commits were preserved intact by merging main into the isolated maintenance branch; their publication is separate from this maintenance approval. A fresh recovery snapshot preserves the remaining 16 primary local files and both commits in `retirement/before-retirement.bundle`.

Fix commit `9bda171eaf33cecaee2a86d35a9f2c0abe1f9579` changes only the two approved production files and their regression test file. Behavioral red: five counted tests, one pass/four failures (including the parent group), with expected URL-validation and disabled/unknown failure-reason assertions. The initial test draft's unrelated retry-time assertion was removed before the qualifying red; both logs are retained. Focused green: **16/16**, zero failures/skips.

Full suite at committed source `9bda171`: **202/202 passed**, zero failures/errors/skips, strict qualifying PASS in 20.3 seconds, gate `20261208T213024Z-represent-video-fixes-full-retry-f79e1da5`. The first full run had 201 passes and one unrelated Windows ENOTEMPTY temporary-directory teardown failure in Visu; its failed receipt remains intact. No source change was made between the full runs.

Pinscan was run before production edits. Its reported missing literals are temporary fixture paths in unrelated Visu tests; no route/file/schema rename or fixture-path change is involved. The existing video regression file owns the affected caption validator and persisted import-error expectations.

The transcript prototype's seven changed files are captured in commit `aea03cc7c1e23e2689b50ff0e7575b8aba454ff3`, tag `parked/notcards-transcript-fallback-2026-12-08`. Every changed snapshot blob was verified; a standalone bundle also verified. [Parked source and resume constraints](../parked/transcript-browser-fallback.md). Connector commit `6efa467` is preserved by `archive/notcards-botanic-connector-2026-12-08` and both recovery bundles. These are explicit preserved/archived states, not claims of ancestry integration.

Retirement execution and final inventories follow after the archive preflight and primary-local-byte checks succeed.

## Completed explicit archival retirement

All 19 old linked worktrees passed fresh per-file and archive-byte verification, gate `20261208T213416Z-represent-retirement-final-check-c1b70ee9` (30.7 seconds). Explicit archival retirement passed gate `20261208T213500Z-represent-archival-retirement-d835043b` (70.1 seconds): 19 exact worktree removals, four old local branch removals, zero partial removals. Unlike automatic reaping, this is the operator-approved retirement of reviewed superseded drafts and a preserved prototype; it does not claim their uncommitted variants or connector commit were ancestry-merged.

The helper re-proved absolute target identity, backup contents, HEAD, locks, nested-checkout boundaries and links immediately before Git removed each archived draft. Its nested reference clone was wholly archived, including Git metadata. Each intent and administrative-index archive preceded removal. The archived branch tips are recoverable from the bundles/tags and original common-Git snapshot. Research screenshots and pilot measurements remain in their original verified archives.

The clean temporary consolidation checkout was subsequently removed by its actual owner, after main contained its exact HEAD and every gate was final/acknowledged. Its verification logs and complete Git administrative directory were exported first; its local branch was deleted with the expected-tip check. Final local topology: **one branch, main; one registered checkout, D:/ware/represent**. This phase removed 20 worktrees and five local branches including its temporary maintenance branch. No remote development branch was deleted.

The prototype's standalone bundle was restored into `retirement/parked-restore.git`, passed full object integrity checking and contains snapshot `aea03cc7`. The original seven source file blobs and all archived working files remain recoverable without a live worktree. The parked note records the unfinished browser-service/dependency and explicit-opt-in requirements; no prototype deployment or test qualification is claimed.

Primary local preservation: the remaining **16** dirty/untracked files match `retirement/primary-before.json` and `primary-local-files.tar.gz` exactly. The other pre-existing harness edits were independently committed before this phase; `cffd7b8` and `b851f39` were preserved without rewriting and the operator explicitly approved their publication with main. The original 57-file snapshot remains available in the first recovery set. No local research, custom reserve setting, native trust or disable was changed by this cleanup.

All application source after tested commit `9bda171` is unchanged; later commits contain documentation only. The first full-suite failed teardown receipt and early archive-preflight refusals are preserved alongside successful verdicts. No failed receipt was overwritten or relabeled. Final source ancestry, append-only logbook, Git object integrity, local-file hashes and remote equality are checked by the final recovery audit.

Recovery execution records: `retirement/PRESERVED.json`, `retirement-preflight.json`, `retirement-intents.ndjson`, `retired.ndjson`, `maintenance-removed.json`, `verification/`, `FINAL.json` and `before-retirement.bundle`. A final bundle also captures the completed main history and parked/archive tags.
