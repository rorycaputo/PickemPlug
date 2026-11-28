# source-fetch-concurrency Specification

## Purpose

Defines how a run gets its four sources (Pickem, DraftKings, ESPN Bet, Odds Shark) concurrently, waits for all of them, and reports a failure from any source before building outputs.

## Requirements

### Requirement: Sources are fetched concurrently
After the storage configuration has been validated, a run SHALL start getting all four sources at the same time, rather than one after another. This applies to sources fetched live and to sources read from saved data. Within each source, requests SHALL keep the order and session that the source's own fetch defines.

#### Scenario: All sources live
- **WHEN** a run starts with every fetch option true
- **THEN** the four sources are fetched at the same time, and the time spent fetching is about the time of the slowest source, not the sum of all four

#### Scenario: Mixed live and saved data
- **WHEN** a run starts with the Pickem fetch option false and the others true
- **THEN** Pickem's saved data is read alongside the three live fetches, and the resulting table is the same as it would be if the sources were fetched one after another

#### Scenario: Invalid storage configuration
- **WHEN** the storage configuration is invalid
- **THEN** the run stops with the storage error, and no source is started

### Requirement: Run waits for every source
A run SHALL wait until every source has finished, whether it succeeded or failed, before it builds the table or reports an error. It SHALL NOT return or raise while any source is still running.

#### Scenario: One source fails quickly
- **WHEN** DraftKings fails while Pickem is still fetching
- **THEN** the run keeps waiting until Pickem finishes, and only then stops with an error

### Requirement: All source failures are reported together
When one or more sources fail, the run SHALL stop with a single error that names every failed source and its error message, and SHALL NOT build the table or write the CSV or HTML output. The full error details of each failed source SHALL be written to the run's log.

#### Scenario: Two sources fail
- **WHEN** DraftKings and ESPN Bet both fail during a run
- **THEN** the run stops with one error naming DraftKings and ESPN Bet, each with its own error message, and no CSV or HTML is written

#### Scenario: One source fails
- **WHEN** only Odds Shark fails during a run
- **THEN** the run stops with an error naming Odds Shark and its error message, and the log contains that failure's full error details

#### Scenario: Missing saved data
- **WHEN** a source's fetch option is false and its saved data does not exist
- **THEN** the run's error names that source, and its message names the missing key

### Requirement: Successful sources keep their saved data when another source fails
A source that is fetched live and succeeds SHALL save its response to the active storage, as it does today, even when a different source fails in the same run.

#### Scenario: One failure, others refreshed
- **WHEN** ESPN Bet fails and Pickem, DraftKings and Odds Shark succeed in the same live run
- **THEN** the saved data for Pickem, DraftKings and Odds Shark is updated from this run, and the run still stops with an error naming ESPN Bet
