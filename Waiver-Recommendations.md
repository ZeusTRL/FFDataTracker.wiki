# Waiver Recommendations

SleeperWaivers recommendations are built around one primary objective:

> **Find the best immediate improvement to the user's legal starting lineup.**

The recommendation engine evaluates the full relevant signed/unrostered Sleeper player pool rather than limiting candidates to Sleeper trending adds.

## How a recommendation is selected

For each candidate, SleeperWaivers:

1. Calculates an **Immediate Player Value**.
2. Determines legal ways to create roster space.
3. Simulates the transaction.
4. Rebuilds the highest-valued legal starting lineup before and after the move.
5. Measures **Immediate Lineup Gain**.
6. Applies roster-construction safeguards when equivalent drop choices exist.

A transaction currently needs at least **+1.00 Immediate Lineup Gain** to qualify as a positive recommendation.

## Supported roster-space actions

The engine can consider:

- an already-open active roster slot;
- moving an eligible player to IR;
- moving an eligible player to Taxi;
- dropping an active-roster player.

Existing IR/Taxi players are protected from automatic drops and do not score in the active lineup.

## Recommendation families

When multiple pickups depend on the same single roster-space action, they are grouped as alternatives instead of being presented as independent moves. This applies to shared IR/Taxi/open-slot opportunities and pickups that all require dropping the same player.

## High Priority

The current High Priority indicator is reserved for MOVE actions such as **Move to IR** or **Move to Taxi**.

## Roster Grade Impact is different

Recommendation ranking is driven by immediate lineup improvement. The Roster Grade Impact shown on a recommendation card comes from the separate roster-grade model and is contextual information, not the primary ranking objective.

See [[Prediction Model]] and [[How SleeperWaivers Works]] for the formulas and safeguards.
