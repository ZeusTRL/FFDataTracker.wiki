# Player Cards

Player Cards provide a common detailed view for rostered players, waiver/free-agent players, News Feed players, and players opened from global search.

## Overview

The Overview includes player identity and status plus league-aware information such as:

- roster/ownership context;
- NFL status;
- next-game projection;
- season projection;
- consensus rank/ECR;
- usage information;
- current intelligence when available.

## Game History

Game History supports multiple seasons and Weeks 1–18. Historical fantasy points are recalculated with the active league's scoring settings. Completed games without a returned player-stat row are represented as DNP/no stats rather than being mislabeled as upcoming.

## Player Usage

Usage is position-aware.

For quarterbacks, the view emphasizes snap participation, attempts/completions, passing production, and rushing involvement. For running backs it emphasizes snaps, carries, targets, touches, rushing/receiving production, and target share. For wide receivers and tight ends it emphasizes snaps, targets, receptions, receiving production, target share, air yards, air-yards share, and WOPR.

## Acquisition preview

For an available player, the acquisition panel can preview legal roster actions and show:

- Player Immediate Value;
- Starting Lineup Impact;
- the selected roster action;
- starting-lineup before/after context;
- roster-protection context;
- projected starter changes.

Manual Player Card previews use the user's **actual Sleeper starters** as the baseline. Unaffected starters remain fixed. A vacancy is created only when the selected action removes or moves a current starter, so replacing one bench player with another can correctly show **0 Starting Lineup Impact**.

This manual-preview behavior is intentionally different from the production waiver recommendation optimizer, which searches for the best hypothetical legal lineup improvement.
