# Troubleshooting

This page covers the stabilized v6.4.9 development/server package. v7.0.0 Desktop and Docker troubleshooting will be added after those packages exist.

## The app does not start

Run the stabilization release check and inspect the startup output. The v6.4.9 preflight verifies:

- selected application HTML;
- persistent data-directory write access;
- SQLite migration/integrity;
- active predictive-model loading.

## Local Data Engine data is unavailable

The browser application must be served through the SleeperWaivers server; opening the HTML directly with `file://` can prevent local JSON fetches.

Regenerate Data Engine files and restart the application.

## My existing account disappeared

Check whether `SLEEPERWAIVERS_DATA_DIR` changed. Development accounts are persisted outside the version-specific application folder so normal build replacements can reuse them.

## Prediction Evaluation is empty

This can be normal. The evaluator must first freeze a prediction snapshot for a league/week. It can grade that snapshot only after the week advances and actual stats are available.

## A player has no evaluation record

The evaluator currently skips a player when no weekly stat row is returned rather than silently assigning zero.

## External news/injury data is missing

External intelligence is advisory and can be partially unavailable. Core Sleeper league/roster behavior should remain usable.

## A new HTML suffix build is ignored

v6.4.8+ uses suffix-aware HTML discovery. The server selects the newest matching SleeperWaivers DataEngine HTML and understands versions such as `v6.4.9a` and `v6.4.9b`. Check startup output to see the exact file being served.

## Database concerns

The `/health` endpoint reports SQLite integrity status in v6.4.9. The startup preflight also checks database integrity.

## Before reporting a regression

Use the stabilization checklist and verify authentication, league loading, roster rendering, recommendations, Player Cards, News Feed, Trade Calculator, Optimize My Lineup, Admin gating, Prediction Evaluation, model controls, refresh, and historical-season behavior.
