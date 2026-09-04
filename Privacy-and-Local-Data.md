# Privacy and Local Data

SleeperWaivers is designed around local/self-hosted processing rather than an implied centralized SleeperWaivers cloud service.

## Local state

Current development/server builds persist authentication and predictive-model state under the configured `SLEEPERWAIVERS_DATA_DIR`. Prediction Evaluation snapshots currently use browser IndexedDB.

Browser preferences such as dashboard layout and league order are also stored locally.

## External requests

The application retrieves football/league information from external data sources described in [[Data Sources]]. Those requests are necessary to provide live Sleeper and football intelligence.

## No implied telemetry

The Desktop plan is local-data oriented. The documentation and product should not imply that SleeperWaivers collects centralized telemetry unless such a feature is deliberately added and documented later.

## Credentials

SleeperWaivers account passwords are stored as Argon2id hashes, not reversible plaintext. Sleeper league discovery uses a Sleeper username; the current application does not require the user's Sleeper password.

## Self-hosting responsibility

A Self-Hosted operator controls their deployment environment, HTTPS/reverse proxy, backups, server access, and persistent data.
