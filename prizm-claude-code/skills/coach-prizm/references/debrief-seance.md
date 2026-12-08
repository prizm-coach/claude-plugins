# Review a completed workout

Use for questions about a specific past workout, including how Tuesday’s ride went, yesterday’s session, Sunday’s time in zone or readiness before Saturday’s ride.

1. Call `get_session_context` with either the workout ID or **both** local date and sport. If the athlete gave both, pass them. If the sport is missing, first use `list_recent_activities` and pass the matching ID. Ask which workout they mean if two occurred that day. If Prizm requires a time zone, ask the athlete and retry with their answer.
2. The response includes the workout, time spent in each zone according to that day’s benchmarks, and readiness before the workout. Historical zone bounds (pace and power limits) are unavailable. Say so if asked. Never substitute today’s values or use `get_training_zones` or `get_athlete_state` for this purpose.
3. If the response includes `candidates`, ask which one they mean. Never pick one based on the time unless the athlete specified it. State any qualification, such as unreliable zones, unreliable readiness or partial load, before commenting.
4. Use `get_activity_details` for execution details such as splits, intervals or a drop-off.

Never deduce the zone of a past kilometre, interval or workout from heart rate or pace and today’s benchmarks. Report time in zone, never a reconstructed zone bound. If time in zone is missing, simply say Prizm has no zone breakdown for that workout.

If no workout is found on that day, say so without substituting the latest one. Historical bounds are unavailable on either connection. If only `search` and `fetch` are visible, fetch `recent-activities` to identify the workout, then fetch `activity-detail` (without a suffix for the most recent, with its ID for a specific workout). Session context has no resource on this connection. Neither historical bounds nor time in zone is available here, including in the activity detail. Explain that limitation if asked about past zones.
