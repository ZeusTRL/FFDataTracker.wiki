# Model Versioning and Updates

SleeperWaivers treats the **application** and the **predictive model** as separate versioned components.

Example:

- Application: `v6.4.9`
- Predictive model: `1.0.0`

Updating the application does not inherently replace the active model.

## Persistent model state

The model state is stored beneath `SLEEPERWAIVERS_DATA_DIR`, alongside the application's persistent server data. Model state and rollback history therefore survive application-folder replacements.

## Server/Admin controls

The v6.4.x server/development profile supports Admin controls to:

- view the active model;
- check for a model update;
- explicitly install an available update;
- roll back to the previous model.

There are **no silent model installations**.

## Release manifest

A model release can declare:

- model version;
- release date;
- compatible SleeperWaivers application versions;
- release notes;
- SHA-256 integrity metadata.

Remote manifests/packages are required to use HTTPS. A package whose checksum does not match the manifest is rejected.

## Rollback and audit history

The previous model is archived before an update. Install and rollback actions are recorded in SQLite.

## Prediction history

New Prediction Evaluation snapshots are stamped with the active model version. Historical snapshots retain the version that produced them so results from different model versions can be distinguished.

## Application updates

A full application updater is a v7.0.0 distribution concern and is intentionally separate from lightweight predictive-model updates.
