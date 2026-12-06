# Changelog

## 0.2.0

- `HawkEye.start/2` reports that a job started a run. HawkEye times each run and alerts when one starts but
  doesn't finish within the monitor's maximum run time.
- `HawkEye.track/3` takes `start: true` to report the start before running the function.
- `HawkEye.Oban` takes `report_start: true` to report each attempt's start. Off by default: a retried job
  starts again on each attempt, so set the monitor's maximum run time to cover the retries' backoff.
- A job's result is always sent after its start, even when the start has to be retried.

## 0.1.1

Documentation only; no code changes.

- Says up front that the package needs a free HawkEye account, with a link to create one.
- Step 1 of the setup links straight to the form for a new heartbeat monitor.
- Links to the HawkEye page for Elixir and the heartbeat monitoring guide.
- Says where a failure's error message is shown: the monitor's ping log, not the alert.

## 0.1.0

First release.

- `HawkEye.Oban` reports configured Oban workers to HawkEye heartbeat monitors through
  telemetry: success, failure on the last attempt, discards, and optionally every failed
  attempt and cancellations.
- `HawkEye.ping/2`, `HawkEye.fail/2`, `HawkEye.exit_status/3` and `HawkEye.track/3` for
  other schedulers.
- Accepts a bare ping token or a whole ping URL.
- Pings are sent in the background with two retries, never raise, and never log a full token.
