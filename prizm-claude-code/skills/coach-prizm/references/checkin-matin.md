# Morning check-in

Use for “Here’s how I feel this morning”, “Six hours’ sleep, heavy legs, good mood”, “Fatigue 6, mood 8” or “Check-in”.

1. Ask for the athlete’s two required scores out of 10. On the fatigue scale, 10 means fresh and 1 means exhausted. On the mood scale, 10 means excellent. If they give words only, explain the scale and ask for both numbers. Include soreness, motivation, hours slept and free-text feedback only as actually provided.
2. Read back the values and the direction of the scale (“fatigue 6 out of 10, where 10 means fresh”). Wait for their yes before calling the tool, even if a record may already exist. A server refusal cannot substitute for this check.
3. Call `submit_morning_checkin`. If today already has a check-in and Prizm returns a `confirmation_token`, ask whether to replace this morning’s answers. Call again with the token only if the athlete agrees.
4. Read `get_athlete_state` for current readiness and workout guidance. Never infer either from the check-in itself.

Never save without reading back the values. “I slept badly” does not give a sleep duration or fatigue score. Ask for missing scores. Heavy legs do not imply a 4.

If only `search` and `fetch` are visible, explain that this connection cannot save a check-in and direct the athlete to the Prizm app or Claude.
