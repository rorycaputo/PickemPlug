# Proposal

## Why

`run()` fetches Pickem, Odds Shark, DraftKings and ESPN Bet one after another, so a run takes as long as all four fetches added together, even though they share nothing. Also, the first source that fails stops the run, so you can't see whether any other source would have failed too. (The code already has a `# todo async api calls` for the first of these.)

## What Changes

- The four source fetchers run at the same time, each in its own worker thread, and the run waits for all of them before building the table. Each fetcher's code stays as it is: its own `requests` session, its own requests in the same order as today, and its own cache write.
- Sources whose fetch option is false (they read saved data) go through the same concurrent path. Their saved-data code is unchanged.
- When one or more sources fail, the run still waits for every source to finish and then stops with one error that names **every** failed source and its error. Today the run stops at the first failure. No CSV or HTML is written for a failed run, the same as today.
- Each failed source's full traceback is printed before the combined error is raised, so it shows up in local output and in CloudWatch.
- A source that succeeds still writes its cache entry even when another source fails. Today, sources after the failing one never run, so their caches aren't refreshed.

Not in scope: rewriting the fetchers or `apis.py` for `asyncio`/`httpx`, cancelling the other sources once one has failed, retries, labelling or rewriting the fetchers' log lines (they can now interleave), and making a run go ahead with some sources missing.

## Capabilities

### New Capabilities
- `source-fetch-concurrency`: how a run fetches its sources together, waits for all of them, and reports failures from more than one source.

### Modified Capabilities
<!-- None: per-source fetch options, saved-data fallback and per-source fetch behavior are unchanged. -->

## Impact

- Code: `src/pickem_plug.py` (`run()` and a small helper for running the fetches concurrently). Uses only the standard library (`concurrent.futures`, plus `ExceptionGroup` and `traceback`). No new dependencies.
- No changes to `pickem.py`, `draft_kings.py`, `espn_bet.py`, `odds_shark.py`, `apis.py` or `storage.py`.
- Lambda: no configuration change. A run's wall time drops to roughly that of the slowest source. A failed invocation's error type becomes the combined fetch error, not the source's own exception type.
- Local: the Selenium login, when it's needed, runs in a worker thread. Ctrl+C during the login may not stop the run until the login finishes.
