# Tasks

## 1. Concurrent fetch in run()

- [x] 1.1 In `src/pickem_plug.py`, add `SourceFetchError(ExceptionGroup)` and a helper that submits the four source calls (with the same arguments `run()` passes today) to a `with ThreadPoolExecutor(max_workers=4)` block, waits for all of them, and returns the results in the order pickem, oddshark, draftkings, espn. Verify by reading the code: no source module, `apis.py` or `storage.py` is touched, and `storage.validate()` still runs before the helper.
- [x] 1.2 In the helper, when any future raised: print each failure's traceback, labelled with its source name ('Pickem', 'Odds Shark', 'Draft Kings', 'ESPN Bet'), then raise `SourceFetchError` with the message `N source(s) failed: <Source>: <Type>: <msg>; ...` and the original exceptions as sub-exceptions. Verify by running `pipenv run python src --no-fetch-pickem --no-fetch-draftkings --no-fetch-espnbet --no-fetch-oddshark` with two cache files temporarily renamed (for example `resources/DK_markets_resp.json` and `resources/odds_shark.html`). The run should fail with one error naming both sources and their missing keys, and no new CSV should appear in `out/csv/`. Restore the files afterwards.
- [x] 1.3 Replace the four sequential calls in `run()` with the helper. Remove the `# todo async api calls` comment. Verify that `pipenv run python src --no-fetch-pickem --no-fetch-draftkings --no-fetch-espnbet --no-fetch-oddshark` produces the same table as before the change (compare the new CSV against a CSV produced from the same cache files on `master`, ignoring the filename timestamp).
- [x] 1.4 Run the existing unit tests (`pipenv run python -m unittest discover -s src/tests -t src`, or however the deploy pipeline runs them) and verify they pass. Check `README.md`: none of its content describes the fetch order or the failure behavior, so no README change is expected. Confirm that.

## 2. Live verification

- [x] 2.1 Run a full live fetch locally (`pipenv run python src`, with a valid saved Pickem session). Verify that all four sources' "Writing ... for later use" messages appear, the table prints, the CSV and `out/readout.html` are written, and the wall time is noticeably shorter than a sequential run.
- [x] 2.2 Verify the partial-failure cache behavior: run live with one source forced to fail (for example, temporarily point `odds_shark.spread_url` at an unresolvable host, then revert). Confirm the run fails naming only Odds Shark, and that `resources/DK_markets_resp.json` and `resources/espn_markets_resp.json` have fresh modification times.

## Workflow follow-up

- Deploy with the usual pipeline. Its smoke invoke (every `fetch_*` off) runs through the concurrent path using the saved data.
- Archive the change once it's verified.
