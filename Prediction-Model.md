# Prediction Model

SleeperWaivers uses several analytical values. This page focuses on the five-factor **Immediate Player Value** model used by the waiver/recommendation engine.

> **Important:** Immediate Player Value is not the same as the weekly projected fantasy-point total used by lineup optimization.

## Five-factor Base Player Value

Each available factor is normalized to a 0–100 positional score.

| Factor | Base weight | Purpose |
|---|---:|---|
| Fantasy Expectation | 40% | 60% next-week projection percentile + 20% season projection percentile + 20% recent-production percentile |
| Opportunity / Role | 25% | Usage such as offensive snap %, target share, carries, targets, and depth-chart position |
| Market Consensus | 20% | Consensus ranking/ECR percentile at the same position |
| Situation / Matchup | 12% | Upcoming opponent/defensive matchup, constrained to a modest influence range |
| Momentum | 3% | Sleeper trending-add activity when available |

Base Player Value is the weighted combination of these factors.

## Missing data

A missing factor is not assigned an artificial neutral score. Its weight is redistributed proportionally across the factors that are available.

## Availability gate

Immediate Player Value applies an availability multiplier to Base Player Value.

| Status | Multiplier |
|---|---:|
| Available / no designation | 1.00 |
| Questionable / day-to-day | 0.90 |
| Doubtful | 0.50 |
| Out | 0.00 |
| IR / PUP / physically unable | 0.00 |

This preserves underlying Base Player Value for roster-protection logic while preventing unavailable players from contributing immediate lineup value.

## Candidate pool

The production recommendation engine evaluates relevant signed, unrostered Sleeper players who are on an NFL team, are not retired, and can legally occupy a supported starting slot. Sleeper trending status is only a supplemental Momentum input.

## Transaction objective

The primary recommendation metric is:

**Immediate Lineup Gain = Post-Transaction Optimal Lineup Value − Current Optimal Lineup Value**

The current positive-recommendation threshold is **+1.00**.

## Equivalent drop outcomes

When drop choices are within **0.25 points** of the best Immediate Lineup Gain, roster-construction safeguards can choose the safer casualty.

Safeguards include starter protection, same-position replacement preference, hard required-starter depth protection, QB/TE/RB/WR stash protection, and combined FLEX-pool depth protection.

## Special roster-space actions

When equivalent, the base action-cost preference is:

| Action | Base cost |
|---|---:|
| Open active slot | 0 |
| Move eligible player to IR | 3 |
| Move eligible player to Taxi | 5 |
| Drop a player | 10 |

## No automatic weight changes

Prediction Evaluation is diagnostic. SleeperWaivers does not automatically rewrite these model weights based on evaluation results.
