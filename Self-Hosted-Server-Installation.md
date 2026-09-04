# Self-Hosted Server Installation

## Planned Server profile

The Self-Hosted profile is intended to provide:

- Docker/Docker Compose deployment;
- detached/headless operation;
- persistent storage volume;
- multi-user authentication;
- first-run Administrator creation;
- Admin-managed users and invitations;
- Admin-only model/evaluation/system capabilities;
- intentional access to logs and health information.

## Security expectations

Production deployment should use HTTPS at the public edge. Secure-cookie behavior is supported by the server configuration and should be enabled behind HTTPS.

## Persistence

SQLite, authentication state, model state, and other persistent application data must live outside disposable container layers.

## To finalize during v7.0.0

This page must be replaced/expanded with the real Compose file, environment variables, volume paths, port/reverse-proxy guidance, first-run setup, backup/restore, update/rollback procedure, health checks, and log access.
