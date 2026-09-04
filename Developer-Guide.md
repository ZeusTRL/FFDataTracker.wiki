# Developer Guide

This page documents the stabilization-era development workflow. v7.0.0 packaging will extend it.

## Current development package

The v6.4.9 stabilization package includes the application HTML, authenticated FastAPI server, Data Engine, model manifest/framework, release validator, and regression checklist.

## Development launch

Current development builds use Python dependencies and `start_sleeperwaivers.bat`. This visible-console launcher is **not** the intended v7.0.0 Desktop UX.

## Persistent development data

By default, Windows development data uses:

`%LOCALAPPDATA%\SleeperWaivers\dev-data`

Override with `SLEEPERWAIVERS_DATA_DIR` for isolated test databases.

## Release validation

Run `release_check.bat` / `validate_release.py` before packaging or UAT. The stabilization validator checks package completeness, HTML discovery, persistent-data startup, model/manifest loading, Python syntax, critical feature markers, and inline JavaScript syntax.

## Regression discipline

SleeperWaivers has a long incremental version history. Launch hardening should preserve the accepted v6.4.8/v6.4.9 behavior rather than refactoring stable fantasy logic without a release need.

## Key separations

Keep these concepts distinct:

- weekly projected fantasy points vs Immediate Player Value;
- Roster Grade vs recommendation ranking;
- production recommendation optimizer vs manual Player Card acquisition preview;
- application version vs predictive model version;
- Desktop capabilities vs Server/Admin capabilities.

## v7.0.0 engineering gates

Before launch, implement and validate the Windows headless lifecycle, Docker/Docker Compose deployment, production persistence/migrations, deployment-profile capability separation, application update distribution, and final deployment documentation.
