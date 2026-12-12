# Atlas (papapitufo/atlas) — tested on Represent

> Date: 2026-12-12 · Source: [papapitufo/atlas](https://github.com/papapitufo/atlas) at `67528a0` (v0.6.0, MIT, first release 2026-12-07)
> Not the same thing as the 2026-10-20 "Interactive Atlas" PDF in `research/sources/`. Companion to [graphify-tested.md](graphify-tested.md).

## TL;DR

Atlas is a Claude Code plugin (also a Pi package). `/atlas` maps a repo as nested boxes you open in place:
system → containers → groups → files. Arrows come from real imports, and a commit/agent-turn timeline shows what changed.
It is the closest public product to Represent's "visual context layer", and its core move is the one graphify lacked:

- **Meaning is written by the LLM, once, as a small `model.json`.** It holds box names, summaries of 10 words or fewer,
  globs saying which files each group owns, outside-service detect rules, and links that code can't show.
- **Facts come from a deterministic builder** (`build.mjs`, 888 lines, Node built-ins only, zero dependencies). It
  places files, resolves imports per language, reads DB tables, takes the last 100 commits with per-commit arrow
  add/remove, and builds a masked source bundle for Q&A.
- **One self-contained HTML page** (ELK.js from a CDN, data inlined), with side files `diffs.json` and `source.json`
  loaded lazily.

Verdict: **learn from it and borrow the patterns; don't adopt it as Represent's engine.** It validates Represent's
semantic-first, deterministic-facts direction. Its agent-turn recorder and clone-safe opt-in are worth copying as-is.
It stops at a boxes-and-arrows view, which is where Represent's views (Visu illustrations, Trazo explanations) begin.

## How it works

| Piece | What it does |
|---|---|
| `skills/atlas/SKILL.md` | Instructions for the agent: survey quickly, write `.atlas/model.json` grouped **by meaning, not folder** (3–8 groups per container), build until 0 unplaced, read the `connections` list to check it "tells the story", then publish. |
| `build.mjs` | Walks files and assigns them to groups (first glob match in tree order wins). Import resolvers: JS/TS (nearest tsconfig, workspaces, `.js`→`.ts`), JVM, Python, Go (`go.mod`, name-level), Rust (`use` trees per crate), C/C++ (compiler include order), Apex/LWC. Tables come from Drizzle, JPA, SQL `CREATE TABLE` and Prisma. Outside services are matched by `packages` / `hosts` / `text` regexes. File summaries are taken from header comments, skipping licence banners and lint directives. |
| History | First-parent `git log`. Each commit is mapped onto boxes with +/− counts and arrows added or removed; diffs go to `diffs.json`, with secrets masked. |
| Ask | `source.json` holds the code, with secret-looking values masked and big files reduced to outlines. Inside a Claude artifact, the page calls `window.claude.use("sample")` and sends about 60 KB of code under the chosen box. Elsewhere it falls back to "Copy for Claude Code". |
| Turn hook | `UserPromptSubmit` / `Stop` → `turn-hook.mjs`. It snapshots the working tree with `git add -A` + `write-tree` through a **private `GIT_INDEX_FILE`**, so the real index, branch and stash are untouched. Snapshots are stored as `refs/atlas/turns/<id>/{a,b}` and logged to `.git/atlas/turns.jsonl`, then the page is rebuilt in the background. Recording only happens where `.git/atlas/enabled` exists; git never clones that file, so a hostile repo that ships its own model can't turn it on. |
| Viewer | `viewer.html` (888 lines, no framework). Boxes open in place; arrows leaving an open box merge at a gateway dot labelled with the protocol. Hand-placed positions are kept in `localStorage`. It has themes and a two-lane timeline (agent turns above commits). |
| Repo ops | GitHub CI runs on Ubuntu with Node 22 and 24. A "foreman" pipeline drives issue → plan → implement → review with Claude models, limited to allow-listed authors. |

## Test results (lab1, Windows 11, Node 22.23.1)

- **Unit tests: 44/46 pass.** Both failures are Windows-only test bugs, not product bugs, and CI is Ubuntu-only so it
  can't catch them:
  - `pi-extension.test.mjs` imports a raw `C:\…` path (`ERR_UNSUPPORTED_ESM_URL_SCHEME`).
  - `hook-opt-in.test.mjs` hits `EBUSY` deleting its temp dir while the detached rebuild still holds it.
- **`test/smoke.sh` fails under Git Bash.** The `/c/…` path it embeds in JSON resolves to `C:\c\…`. The same build
  with a `C:/` path works.
- **Shelf demo:** 42 files, 0 unplaced, 87 edges, 13 commits, 7 tables.
- **Represent itself:** I wrote a hand model with 3 containers and 14 groups, and built it with `ATLAS_HOOK=1` so
  Represent's `.git` was not touched.
  - Build time 3.2 s. 101 code files (78 JS, 23 Python), 0 unplaced, 97 arrows, 100 commits.
  - `diffs.json` is 1.4 MB and `source.json` 1.2 MB; 5 secret-looking values were masked.
  - The rolled-up connections matched the known architecture:
    - Trazo → Visu, Grafe, Alegor and the artifact record ("reuses the three tools as libraries").
    - Notcards server → Clay Notes core.
    - Visu, Trazo, Clay and Notcards → Ghost gateway.
    - Notcards → Google and YouTube.
- **Browser check:** drill-down, gateways, picking the `e70f2d4` commit (box lights up `+453 −9`), "Open changes",
  and the per-file diff card all worked. Ask showed "isn't available here" outside an artifact, as designed.
- **Hook simulation on the demo:** a start/edit/stop turn produced the two tree refs and one `turns.jsonl` line. The
  working index was untouched, and the rebuild reported `1 agent turns`.

### Gaps found on Represent

1. **Sibling-script Python imports are unresolved.** `bin/orkest.py` uses `from orkest_core import …`, and the 23
   Orkest Python files got **0 arrows**. Atlas indexes modules from package roots, not the script's own folder.
2. **Only code files are scanned.** Dockerfile, compose, JSON and Markdown never land in groups, so `deploy` and
   `Repo config` stayed empty but were still drawn as boxes. History still lists them.
3. **65 of 101 files had no summary**, because Represent files rarely open with a header comment. For any repo over
   about 150 files the LLM must write `notes`, which is where the token cost moves.
4. **Grouping quality is entirely the model's.** A wrong glob silently mislabels a file. Atlas has no evidence field
   saying *why* a file is in a group.
5. The page needs a CDN (ELK, Google Fonts) and inlines everything; diffs don't load from `file://`.

## What Represent can use

**Adopt (patterns, small code):**
- **The meaning/facts split with a "connections" self-check.** The LLM writes a compact, reviewable `model.json`. A
  deterministic builder checks it: 0 unplaced, empty-group warnings, and the top-40 group→group edges as a story check.
  This is cheap per refresh (no LLM call unless structure changes) and fixes graphify's per-build cost problem. It also
  fits Trazo's zero-AI-first stance and `represent.artifact/v0`'s `provenance.inference`.
- **The turn recorder.** Private-index `write-tree` snapshots, `refs/<tool>/turns/<id>/{a,b}`, a JSONL log inside
  `.git`, and an opt-in marker inside `.git`. This is exactly "what did the agent change this turn", including
  uncommitted and shell edits. It fits Orkest's session-fingerprint / tri-link evidence spine directly, and Represent
  could show agent turns on a timeline per tracker step. About 70 lines, MIT.
- **Arrow diff per commit** (`edges.add/del`). Architectural change as a first-class signal, not just a file diff.
- **Safety hygiene:** secret masking in source and diffs, outlines over 100 KB, a 3 MB cap, a `--share` build that
  drops local paths, and an editor URL that can be blanked out.

**Learn from (product/UX):**
- **In-place drill-down with gateway dots** reads much better than graphify's force graph. It is a strong baseline
  "map" view that Visu or Trazo could link into.
- **Ask scoped to a box**, with a byte budget and "most connected files in full, outlines for the rest". It is a
  good context-packing heuristic for any Represent explain call through Ghost.
- **Distribution shape:** a plugin plus marketplace, a Pi package, a demo-repo generator for README media, and fast
  community language PRs (Go, Rust, C++ and Python were all contributed). This is the same lesson as graphify.

**Don't take:**
- The renderer as Represent's view layer. It is boxes only, with no illustration, scenes or explanation levels.
- Dependence on `window.claude.use("sample")`. Represent's AI path stays the Ghost gateway with its own key, lane
  and budget.

## Possible next steps (not started)

- Add a turn-recorder spike to Orkest/Represent that reuses Atlas's git-tree technique, and decide where turns appear.
- Let Trazo emit an Atlas-compatible `model.json`, or import one, so a user's existing atlas seeds Trazo's grouping.
  This needs a decision on the scene contract first.
- Optional upstream PRs: Windows test fixes (`pathToFileURL`, cleanup retry) and sibling-script Python resolution.
