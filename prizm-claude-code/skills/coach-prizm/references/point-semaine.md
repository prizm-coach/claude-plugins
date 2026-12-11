# Weekly check or review

“How’s my week going?” or “What does my week look like?” asks for a weekly check. “Review my week” or “Did I follow my plan?” asks for a retrospective.

Apply the interface preference in `SKILL.md` to both. Call the available App that covers the relevant facts and time range directly, even without an explicit request for a view. It returns its own facts. A text read alone does not complete this workflow. Add a brief interpretation without copying the view. Explain if the view is unavailable. Honor an explicit request for text or a custom creation.

1. For a weekly check, call `get_week_context` once. It returns planned versus completed training and open coaching proposals. For a workout-by-workout retrospective, call `get_week_report`.
2. For upcoming training, use `get_training_programme` according to the account preference. Use the text version if requested (see `SKILL.md`).
3. Use `get_athlete_state` for readiness today and what it means for upcoming workouts.

Get validation before proposing or applying a plan change. Quote load and adherence as returned. If there are no recorded workouts, say exactly that. Never infer a rest week. With only `search` and `fetch`, fetch `week-context` for the weekly check, `week-report` for the retrospective, `planned-sessions` for upcoming sessions and `athlete-state` for readiness.
