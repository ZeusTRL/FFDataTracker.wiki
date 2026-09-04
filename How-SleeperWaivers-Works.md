# How SleeperWaivers Works

SleeperWaivers combines several related but deliberately separate analytical layers.

## 1. League-aware scoring

Sleeper league settings define the scoring context used for fantasy-point calculations and historical player scoring.

## 2. Weekly fantasy-point projection

Weekly projected fantasy points are a direct fantasy-point estimate calculated with the league scoring settings. These projections power **Optimize My Lineup** and are also an input to broader player evaluation.

They should not be confused with the five-factor Immediate Player Value.

## 3. Roster Grade

Roster Grade measures overall roster quality relative to other teams in the same league. See [[Team Grades and Power Rankings]].

## 4. Immediate Player Value

The recommendation engine evaluates player quality with a five-factor model, applies availability, and then uses that value inside legal transaction simulations. See [[Prediction Model]].

## 5. Legal lineup optimization

Before and after a simulated transaction, the engine finds the highest-valued legal starting lineup using the league's actual roster-position rules. FLEX/SUPERFLEX eligibility is respected; IR/Reserve and Taxi players are excluded from active-lineup scoring.

## 6. Roster construction

If several drop paths produce essentially the same lineup gain, SleeperWaivers protects useful starters and positional depth rather than blindly dropping the lowest raw number.

## 7. Manual acquisition previews

Player Card previews are intentionally different. They begin from the user's **actual Sleeper starters** and preserve unaffected starters. This makes the preview answer “what would this selected transaction do to the lineup I am actually starting?”

## 8. Self-evaluation

The Admin Prediction Evaluation framework freezes rostered-player predictions by league/week and later compares them with actual results. It measures error; it does **not** automatically change model weights.

## 9. Advisory behavior

SleeperWaivers provides analysis and previews. It does not automatically perform Sleeper roster moves, lineup changes, waiver claims, or trades.
