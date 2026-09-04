# Prediction Evaluation

Prediction Evaluation is the automated self-evaluation framework introduced during the v6.4.x development cycle.

In the stabilized server/development profile, the interface is **Admin-only**.

## Snapshot process

For each active league/week, SleeperWaivers freezes the first prediction snapshot for players who are actually rostered in that league.

A snapshot includes player identity/context, predicted weekly points, starter/bench status, availability, five-factor diagnostics, league scoring settings, model weights, and the active predictive model version.

Snapshots are stored locally in browser IndexedDB in the current stabilization architecture.

## Grading

After the NFL week advances, the prior week's frozen snapshot is graded against returned Sleeper weekly stats using the league's scoring settings.

If no stat row is returned for a player, the evaluator does not silently manufacture a zero.

## Metrics

The current report includes:

- **Mean Absolute Error (MAE)**;
- **Bias**, defined as Actual − Predicted;
- percentage within ±1 point;
- percentage within ±2.5 points;
- percentage within ±5 points;
- accuracy by position;
- Starter vs Bench segmentation;
- weekly history;
- predictive model version.

An ideal individual error is 0.0. Lower MAE is better. Positive bias means actual results tended to exceed projections; negative bias means projections tended to be too high.

## Weighted-factor error association

The report also shows diagnostic association between frozen factor signals and signed projection error.

This is **not causal attribution**. A positive direction means higher factor scores tended to coincide with actual results exceeding projections; a negative direction means they tended to coincide with over-projection.

## No automatic tuning

Evaluation results are evidence for investigation. They do not automatically change model weights.

## First-run behavior

The evaluator cannot reconstruct predictions that were never frozen. The first live run establishes a real snapshot; a completed evaluation appears only after the week advances and actual stats become available.

## Launch follow-up

The current foundation does not yet claim abnormal-outcome-adjusted metrics, counterfactual weight testing, or formal minimum-sample thresholds. Those should be documented only if/when implemented and validated.
