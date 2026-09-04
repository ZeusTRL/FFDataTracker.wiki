# Data Sources

SleeperWaivers combines league-authoritative data with locally normalized football data and advisory external intelligence.

## Sleeper

Sleeper supplies league/player context including leagues, rosters, roster slots, league scoring rules, NFL players, projections/stats, transactions, player status/injury fields, IR/Taxi settings, and trending-add activity.

For league-specific decisions, Sleeper is authoritative for league membership, roster state, scoring settings, and transaction eligibility.

## SleeperWaivers Data Engine

The local Python Data Engine generates normalized JSON consumed by the browser application. Current data products include:

- Player Usage;
- Schedule & Matchups;
- Consensus Rankings;
- multi-season Player Game History.

## nflverse / nflreadpy

The Data Engine uses nflverse/nflreadpy-derived information for player usage, schedules, identity mapping, and historical weekly statistics.

## Consensus rankings

Consensus ranking data is normalized by the Data Engine for use as market-consensus/ECR context.

## ESPN browser-side intelligence

Roster injury context, roster news, and team transactions are retrieved browser-side when available. A previous attempt to migrate the injury feed into the Python Data Engine encountered source-access restrictions, so this intelligence intentionally remains browser-side.

## Degraded-source behavior

External intelligence is advisory. Missing external data should not redefine Sleeper league membership, roster state, or transaction eligibility. The model also redistributes unavailable five-factor weights rather than assigning a made-up neutral value.
