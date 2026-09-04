# Desktop Installation

> **v7.0.0 launch-dependent page.** The Windows installer does not exist in the v6.4.9 stabilization package. Final commands, screenshots, installation paths, upgrade behavior, and uninstall instructions must be verified against the actual v7.0.0 artifact before this page is marked complete.

## Planned Desktop profile

The launch plan is a normal Windows single-user application experience:

- no persistent Command Prompt, PowerShell, or Python console;
- backend/Data Engine/update work runs cleanly in the background;
- an intentional start/status/stop/restart lifecycle;
- local persistent data;
- first-launch local account setup;
- ordinary fantasy-football features only;
- no Server Admin, user-management, invite, model-control, or system-administration interface.

## Expected first run

The Desktop profile is intended to create a normal local user rather than presenting the user as a server Administrator.

## Data location

The final production data path and migration behavior will be documented after the installer is implemented. The current development builds use `%LOCALAPPDATA%\SleeperWaivers\dev-data`; that development path should not be assumed to be the final production contract.

## To finalize during v7.0.0

This page must be updated with verified installer prerequisites, install/upgrade/uninstall steps, application lifecycle behavior, data backup/migration details, Windows security prompts if any, and application-update workflow.
