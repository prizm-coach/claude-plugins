# Zones, pace, power and thresholds

Use for questions about running paces, zone 2 pace, cycling power, functional threshold power and resting heart rate.

1. Call `get_training_zones` once. Quote the preformatted bounds and thresholds exactly as returned, with the method Prizm specifies.
2. For a past day (“Which zones was I in on Tuesday?”), use `get_session_context` for that day’s time in zone. Historical bounds are unavailable. See the completed workout review playbook.

Never infer the zone of a past kilometre, interval or workout from its heart rate or pace and today’s benchmarks. If time in zone is missing, simply say Prizm has no zone breakdown for that workout. Keep today’s and historical zones separate.

Never recalculate a bound, apply a percentage to a threshold, derive pace from maximal aerobic speed or power from functional threshold power. If an athlete asks whether a zone corresponds to a given percentage of their maximal aerobic speed, quote only the supplied bound. Never endorse the proposed percentage.

If a bound is missing, say so without estimating it. With only `search` and `fetch`, fetch `training-zones`.
