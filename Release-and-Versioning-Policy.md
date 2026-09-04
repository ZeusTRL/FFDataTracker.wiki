# Release and Versioning Policy

SleeperWaivers has two independent version identities.

## Application version

The application version identifies the shipped SleeperWaivers software release, for example `v6.4.9` or `v7.0.0`.

Development/UAT builds may use suffixes such as `v6.4.9a`. The server's HTML discovery logic understands suffix versions.

## Predictive model version

The predictive model has its own version, for example `1.0.0`.

A model update can be installed without replacing the whole application when compatibility rules allow it.

## Why they are separate

Separating versions makes prediction evaluation interpretable. Historical snapshots retain the model version that produced them, while application changes can proceed independently.

## Update policy

Predictive-model checks are advisory and installation requires explicit Admin action in the server profile. Model packages are compatibility checked and SHA-256 verified, with rollback history.

The v7.0.0 application-update mechanism is still a launch deliverable and will be documented after implementation.

## Stabilization baseline

v6.4.8 was accepted as stable. v6.4.9 is the stabilization release candidate and intentionally adds no new fantasy-football functionality; it adds preflight/release-validation hardening.

## Documentation policy

Wiki pages should describe implemented behavior as implemented behavior. Launch-dependent Desktop/Docker procedures remain clearly marked until tested against the actual v7.0.0 release artifacts.
