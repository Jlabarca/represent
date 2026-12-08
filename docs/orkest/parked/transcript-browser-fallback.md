# Parked Notcards transcript browser prototype

Parked by operator decision on December 8, 2026. This is a preserved prototype, not an active implementation run or deployed capability.

Source tag: `parked/notcards-transcript-fallback-2026-12-08`.
Snapshot commit: `aea03cc7c1e23e2689b50ff0e7575b8aba454ff3`.
Independent verified bundle: `D:/ware/represent-recovery/2026-12-08/retirement/parked-transcript.bundle`.
The original complete checkout is also preserved as `worktree-25.tar.gz` in the recovery set, with its per-file manifest, local data and binary patch.

## Preserved source

- `src/notcards/video-ui-import.mjs`: internal transcript-browser client and visible-segment normalization.
- `src/notcards/video-ui-browser.mjs`: bounded Playwright browser extraction.
- `src/notcards/video-ui-browser-server.mjs`: internal HTTP service.
- Original changes to `src/notcards/video-import.mjs`, `src/notcards/server.mjs`, `tests/notcards-video-import.test.mjs` and `deploy/notcards/compose.yml`.

All seven changed files were verified against the snapshot's blobs. The original worktree index was not staged or committed; a separate temporary Git index created the snapshot. No test qualification or deployment is claimed for this prototype.

## Work required before resuming

Start a new feature branch from current main and selectively port the prototype; the snapshot is based on an older main ancestor and must not replace current files wholesale. Preserve main's newer segment-view-model parsing, HTTP429 Retry-After behavior, caption-endpoint restriction, failure-reason mapping, account isolation and saved transcript handling.

The prototype expects `http://transcript-browser:8090`, but its Compose file does not define that service and the hosted lockfile does not include Playwright. Package and pin a dedicated service/browser runtime, keep it internal, and make the feature explicitly opt-in; the captured server wiring defaults it on for hosted use unless disabled. Verify shutdown, concurrency, timeouts, resource limits, permitted destinations, unavailable browser behavior and account-data boundaries. Never use it to bypass access challenges, sign-in gates or rate limits.

Required qualification includes deterministic parser/client/browser fixtures, the full application suite, an isolated disposable service smoke and an operator-authorized public-caption trial if needed. No paid inference is required by this prototype. Keep real saved transcript data and research artifacts intact.
