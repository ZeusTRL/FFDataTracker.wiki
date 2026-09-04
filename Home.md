# SleeperWaivers Wiki

Welcome to the SleeperWaivers documentation.

SleeperWaivers is a fantasy-football dashboard for Sleeper leagues. It combines league and roster context with waiver/free-agent recommendations, lineup optimization, trade analysis, player intelligence, team grades, and league activity.

> **Documentation baseline:** v6.4.9 stabilization candidate  
> **Launch target:** v7.0.0  
> **Predictive model baseline:** 1.0.0

## Start here

- [[Getting Started]]
- [[Dashboard Guide]]
- [[Waiver Recommendations]]
- [[Player Cards]]
- [[Optimize My Lineup]]
- [[Trade Calculator]]
- [[Troubleshooting]]

## Understand the analysis

- [[How SleeperWaivers Works]]
- [[Prediction Model]]
- [[Prediction Evaluation]]
- [[Data Sources]]
- [[Team Grades and Power Rankings]]

## Installation and administration

The final v7.0.0 release is planned to support two deployment profiles:

- **Desktop / Single-User** — a normal Windows application experience with local data and no server-administration controls.
- **Server / Self-Hosted** — a multi-user deployment with authentication, Admin capabilities, persistent storage, and Docker/Docker Compose packaging.

See [[Desktop Installation]] and [[Self-Hosted Server Installation]]. Those pages are intentionally marked as launch-dependent until the v7.0.0 packages exist.

## Versioning

SleeperWaivers separates the **application version** from the **predictive model version**. Updating one does not inherently update the other. See [[Release and Versioning Policy]] and [[Model Versioning and Updates]].

## Important note

SleeperWaivers is an advisory fantasy-football analysis tool. It does not automatically submit roster or lineup changes to Sleeper.
