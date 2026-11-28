# Design

## Context

`run()` in `src/pickem_plug.py` calls the four source functions one after another:
`pickem.get_pickem_lines(fetch)`, `odds_shark.get_odds_shark_spreads(fetch, now)`, `draft_kings.get_draft_kings_lines(fetch, now)` and `espn_bet.get_espn_bet_lines(fetch, now)`. All network I/O uses blocking `requests`.

Each source:
- opens its own session with `apis.new_session()`;
- writes only its own cache key;
- takes only immutable inputs (`fetch` and the shared `now` datetime).

The sources share no mutable module state. `storage.validate()` builds the storage backend, including any boto3 clients, before anything is fetched. Low-level boto3 clients are thread-safe. The Pickem browser fallback (Selenium, local only) blocks and can take tens of seconds.

## Goals / Non-Goals

**Goals:**
- Overlap the four sources' I/O, changing only `run()` and a small helper beside it.
- Make the failure behavior predictable: always wait for every source, then report every failure together.
- Keep each failure's traceback available for debugging.

**Non-Goals:**
- Changing any source module, `apis.py` or `storage.py`.
- Async I/O libraries, cancelling sources, or timeouts beyond the existing per-request `DEFAULT_TIMEOUT`.
- Labelling or reordering log output.

## Decisions

### Threads via `concurrent.futures.ThreadPoolExecutor`, not `asyncio`
Run each source function as-is in a pool with `max_workers=4`. `requests` releases the GIL while it waits on sockets, so threads get the full I/O overlap. The lxml parsing and the Selenium fallback also run in the worker without blocking anything else.

*Alternative:* native `asyncio` with `httpx` or `aiohttp`. This would mean rewriting `apis.py` and all four fetchers, and still wrapping Selenium, lxml and boto3 in `to_thread`. That's no gain at four tasks. Wrapping in `asyncio.to_thread` plus `gather` was also considered. It adds an event loop and nothing else.

### One uniform path for live and saved-data sources
Submit each source function with its `fetch` flag exactly as `run()` calls it today. A source in saved-data mode just finishes quickly. This keeps `run()` free of branches and leaves the saved-data code untouched.

### Wait for all, then raise one `ExceptionGroup`
Map each future to a display name ('Pickem', 'Odds Shark', 'Draft Kings', 'ESPN Bet'). Collect each future's result or exception after the pool has finished.

If any source failed:
1. Print each failure's traceback with its source name (`traceback.print_exception`), so CloudWatch has the full stack.
2. Raise a `SourceFetchError(ExceptionGroup)`. Its message lists every failure as `<Source>: <ExceptionType>: <message>`, for example `2 sources failed: Draft Kings: HTTPError: 503 ...; ESPN Bet: ValueError: ESPN Bet Startup failed: ...`. Its sub-exceptions are the original exception objects.

The group is raised even when only one source fails, so callers always see one error type.

Why put the details in the message: the Lambda runtime's error response shows the top-level exception's type, message and stack, and doesn't expand the sub-exceptions of an `ExceptionGroup`. Locally, Python's traceback printer does show every sub-exception, so the explicit print duplicates that output. That duplication is acceptable for a reliable Lambda log.

*Alternative:* re-raise the original exception when only one source failed. That's closer to today's behavior, but callers would then see two different error shapes. I rejected it.

### Exiting the pool waits for all workers
The pool is used as a `with ThreadPoolExecutor(...)` block, so no worker is still running when `run()` returns or raises. This matters on Lambda, where a thread left running past the end of the handler is frozen and resumes during the next invocation.

## Risks / Trade-offs

- [A quick failure still waits for the slowest source, such as a Selenium login] → Accepted. Waiting is what makes the multi-failure report complete, and it keeps Lambda safe.
- [Ctrl+C during a local Selenium login doesn't stop the run until the worker finishes] → Accepted for this iteration. The browser fallback is rare and local only.
- [Log lines from different sources interleave] → Accepted. Each source's existing messages already name the source in most places. Prefixing them is a possible follow-up.
- [A failed Lambda invocation now reports `SourceFetchError` instead of the source's own exception type] → Nothing matches on the error type today (the schedulers only invoke). The message still contains the original type and text.
- [Peak memory rises because pages are parsed at the same time] → The pages are a few MB each, well within the 512 MB Lambda setting.

## Migration Plan

No configuration or data changes. Deploy as usual. The deploy's smoke invoke, run with every `fetch_*` off, exercises the concurrent path through the saved-data reads. To roll back, re-point the `live` alias to the previous version.
