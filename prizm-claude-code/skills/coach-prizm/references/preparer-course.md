# Prepare for a race

Use for “Get me ready for Vieux-Boucau”, “My race is in three weeks”, “What pace should I aim for on Sunday?” or “Am I ready for my goal?”

1. Read `get_race_plan` for the race, its date and preparation status.
2. Use `get_season_overview` to place the race in the season.
3. Use `get_training_zones` to contextualize the effort and quote the supplied benchmarks exactly. Only `get_race_plan` can supply race pace or power, if available.
4. Use `get_athlete_state` for current freshness.

Never invent a missing race pace or calculate it from a zone. If no race plan exists, say so and suggest creating the race in Prizm. If only `search` and `fetch` are visible, fetch `race-plan`, `season-overview`, `training-zones` and `athlete-state`.
