# Technical Architecture

SleeperWaivers currently combines a browser application with a Python backend/Data Engine.

## Browser application

The main dashboard remains an HTML/JavaScript single-page application. It handles league presentation, recommendations, Player Cards, lineup/trade analysis, browser-side external intelligence, and the current IndexedDB Prediction Evaluation store.

## Python backend

The authenticated server uses FastAPI and serves the application plus protected local data. It provides authentication, Admin APIs, health information, and predictive-model update infrastructure.

## Persistent database

SQLite stores schema metadata, users, sessions, invitations, and model-management/audit state. Passwords are hashed with Argon2id.

## Data Engine

The local Data Engine uses Python/nflreadpy to produce normalized JSON such as Player Usage, schedules, consensus rankings, and multi-season game history.

## Application HTML discovery

The server dynamically discovers the newest matching `*SleeperWaivers*DataEngine*.html` file. Version comparison understands letter-suffix UAT builds.

## External intelligence

ESPN injury/news/transaction intelligence remains browser-side because the attempted Python injury-source path encountered HTTP 403 restrictions.

## Prediction Evaluation

The current evaluator stores frozen snapshots/evaluations in browser IndexedDB. It is Admin-gated in the server/development interface. A future migration to server-side persistence should be documented only after implementation.

## Deployment profiles

The v7.0.0 architecture is planned around one core codebase with two profiles:

**Desktop / Single-User:** local, background/headless lifecycle, no Server Admin capabilities.

**Server / Self-Hosted:** Docker-based, multi-user, Admin-managed, persistent server storage.

See [[Developer Guide]] and the deployment pages.
