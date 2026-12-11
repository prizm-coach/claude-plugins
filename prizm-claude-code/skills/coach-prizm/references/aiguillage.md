# Tool routing for common athlete requests

This is the English edition of the routing guide generated from the Prizm catalogue
by `scripts/build_coach_prizm_skill.py --ecrire`. Keep it aligned with the live
catalogue and regenerate the source guide when the catalogue changes.

Find the example closest to the athlete's request and call the relevant tool from
the full catalogue if it is visible. If only search and fetch are visible, use
the indicated record. For tools marked ADD INFORMATION or PROPOSE A CHANGE,
read back the intended action before proceeding.

Each full-catalogue tool is followed by its display label in parentheses. Use this
label to find the tool in the picker. Use only the record IDs listed in
"Search/fetch-only connection" lines when fetching records.

## Ask about your training

### Today's readiness — AVAILABLE — READ
The athlete says “How is my readiness today?” · “Do I feel fresh?” · “Have I recovered from Sunday?” · “Can I do another hard session today?” · “Open my morning check-in.”
Tools in this group: get_athlete_state (`Today's form`), render_readiness (`Visual morning check-in`)
Search/fetch-only connection: fetch `athlete-state`.
Prizm answers without making any changes to the plan.

### My past sleep and recovery — AVAILABLE — READ
The athlete says “How did I sleep in June?” · “Show me my recovery from last week.” · “Why was my sleep irregular this week?”
Tools in this group: get_recovery_sleep_history (`Recovery and sleep history`)
Search/fetch-only connection: fetch `recovery-sleep-history`.
Prizm answers without making any changes to the plan.

### My training targets — AVAILABLE — READ
The athlete says “What are my running paces?” · “What pace should I hold for a sustained effort?” · “What power should I aim for on the bike?” · “What is my reference cycling power?” · “What is my resting heart rate?”
Tools in this group: get_training_zones (`Zones and thresholds`)
Search/fetch-only connection: fetch `training-zones`.
Prizm answers without making any changes to the plan.

### My upcoming plan — AVAILABLE — READ
The athlete says “What's my next session?” · “What's on my plan tomorrow?” · “What does my week look like?” · “How long is my long session?”
Tools in this group: get_training_programme (`Training programme`), get_planned_sessions (`Planned sessions with calendar`), get_planned_sessions_text (`Planned sessions as text`), get_session_preparation_context (`Session preparation context`), get_planned_session_sheet (`Detailed session sheet`), render_weekly_plan_v2 (`Interactive weekly plan`), get_planned_sessions_batch_status (`Track a session batch`)
Search/fetch-only connection: fetch `planned-sessions` · fetch `planned-session-sheet.v1`.
Prizm answers without making any changes to the plan.

### What changed in my plan — AVAILABLE — READ
The athlete says “What changed in my plan?” · “What exactly did regenerating my plan do?” · “Which sessions moved this week?” · “One of my sessions disappeared. Which one?”
Tools in this group: summarize_plan_change (`What changed in the plan`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Prizm answers without making any changes to the plan.

### My cycle rules — AVAILABLE — READ
The athlete says “What rules currently apply to my training weeks?” · “Do I still have Thursday off and a long ride on Saturday?” · “Has my 27 km requirement been verified?”
Tools in this group: list_athlete_constraints (`Read my cycle rules`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Prizm answers without making any changes to the plan.

### Where I am this week and in my preparation — AVAILABLE — READ
The athlete says “Give me an update on my week.” · “Where am I in my preparation?” · “How much time do I have until my goal?”
Tools in this group: get_week_context (`Week context`), get_season_context (`Season context`)
Search/fetch-only connection: fetch `week-context` · fetch `season-context`.
Prizm answers without making any changes to the plan.

### My weekly debrief and recent workouts — AVAILABLE — READ
The athlete says “Debrief my week.” · “Did I follow my plan?” · “Show me my latest workouts.” · “Show me my workout from Sunday.” · “Did I fade towards the end on Sunday?”
Tools in this group: get_provider_connection_status (`Connected services status`), get_week_report (`Week debrief`), render_week_comparison (`Planned vs completed week`), list_recent_activities (`Latest sessions`), render_activity_summary (`My outing`), get_activity_details (`Session breakdown`), get_activity_laps (`Session laps and lengths`), get_activity_segments (`Completed session structure`), get_session_context (`Read a session context`)
Search/fetch-only connection: fetch `provider-connections` · fetch `week-report` · fetch `recent-activities` · fetch `activity-detail`.
Prizm answers without making any changes to the plan.

### Link a planned session to what I completed — AVAILABLE — READ
The athlete says “Compare this workout with the planned session.” · “Which blocks did I actually complete?” · “Are the observations from this session reliable enough?”
Tools in this group: get_session_performance_feedback (`Complete session feedback`), get_comparison_details (`Detailed planned vs completed comparison`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Prizm answers without making any changes to the plan.

### My season and how it's progressing — AVAILABLE — READ
The athlete says “How many weeks until my goal?” · “Is my training progressing as planned?”
Tools in this group: get_season_overview (`My season`)
Search/fetch-only connection: fetch `season-overview`.
Prizm answers without making any changes to the plan.

### My races and preparation — AVAILABLE — READ
The athlete says “When's my next race?” · “Race debrief and finish time.” · “Am I ready for the marathon?” · “What effort should I aim for on race day?” · “What time could I run for 10 km?”
Tools in this group: get_race_plan (`My races`), get_race_projection (`Running race projection`), compare_race_scenarios (`Compare race scenarios`), render_race_summary (`My race`)
Search/fetch-only connection: fetch `race-plan`.
Prizm answers without making any changes to the plan.

### My level, bests and progress — AVAILABLE — READ
The athlete says “Am I making progress?” · “What are my recent bests?” · “What's my strongest area on the bike?”
Tools in this group: get_performance_report (`Performance report`), render_training_progress (`Visual training progress`)
Search/fetch-only connection: fetch `performance-report`.
Prizm answers without making any changes to the plan.

### What my coach is proposing — AVAILABLE — READ AND RECORD PRESENTATION
The athlete says “What is my coach proposing?” · “Should I adapt my week?” · “What needs a decision from me?” · “Compare my plan with the proposal before I choose.”
Tools in this group: get_active_proposals (`Coach proposals`), render_proposal_comparison (`Visual proposal comparison`), mark_proposal_presented (`Proposal presented`)
Search/fetch-only connection: fetch `active-proposals`.
Read all proposals and show every session and its validity. Once you have shown them, record only that you presented them. This step requires no separate confirmation. Accepting, declining, or deferring always requires an explicit choice from the athlete. Follow any required confirmations when accepting.

### Find out what I can ask — AVAILABLE — READ
The athlete says “What can you do?” · “What can I ask you about?” · “What can't you do yet?”
Tools in this group: get_prizm_capabilities (`What Prizm can do`)
Search/fetch-only connection: fetch `guide:capacites`.
Prizm answers without making any changes to the plan.

### Assess my cycling durability — AVAILABLE — READ
The athlete says “Where does my cycling durability stand compared with my goal?” · “Is my durability measurement still current?” · “Why is my durability gap unknown?”
Tools in this group: get_bike_durability_gap (`Bike durability gap`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Prizm answers without making any changes to the plan.

### Find the right information — AVAILABLE — READ
The athlete says “What do you know about my training?” · “Find my readiness for today.” · “Explain today's readiness in detail.”
Tools in this group: search (« Search my data »), fetch (« Read daily brief or training record »)
Search/fetch-only connection: Call search and fetch directly on this connection.
Prizm answers without making any changes to the plan.

### Check that everything works — AVAILABLE — READ
The athlete says “Can Prizm respond?” · “Is the connection between my AI platform and Prizm working?”
Tools in this group: ping (`Gateway status`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Prizm answers without making any changes to the plan.

### What's waiting for me — AVAILABLE — READ
The athlete says “What's waiting for me?” · “Do I have anything to deal with?” · “Show me everything that's pending.”
Tools in this group: list_pending_items (`What's waiting for the athlete`), list_pending_items_text (`What's waiting for the athlete as text`), render_pending_items (`What's waiting for the athlete (card)`), get_plan_confirmations (`Read plans awaiting confirmation`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Prizm answers without making any changes to the plan.

### View the cycle in preparation — AVAILABLE — READ
The athlete says “Show me the cycle that was just prepared.” · “What's in my new cycle?” · “What does the draft look like?” · “Make another version of this cycle.”
Tools in this group: get_cycle_draft (`View the cycle in preparation`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Prizm answers without making any changes to the plan.

## Share what your watch cannot measure and try an idea

### Say how I'm feeling — AVAILABLE — ADD INFORMATION
The athlete says “I slept for seven hours, my legs feel heavy, and I'm somewhat motivated.” · “Yesterday's session felt harder than planned.” · “Note that I've felt tired for three days.”
Tools in this group: submit_morning_checkin (`Record the morning check-in`), log_session_feedback (`Record how a session felt`), add_activity_logbook_note (`Add a logbook note`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### Try an idea without changing anything — AVAILABLE — ADD INFORMATION
The athlete says “What would happen if I trained harder this winter?” · “Where would I be in six weeks at this rate?” · “Show me the result when it's ready.”
Tools in this group: simulate_training_load (`Simulate a training load`), get_job_status (`Track a running job`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### Find and assess a race before adding it — AVAILABLE — READ
The athlete says “Find the Paris Marathon for me.” · “What triathlons are there in Spain in spring?” · “Should this trail race become a season goal?” · “I'm doing this race for fun. What difference does that make?”
Tools in this group: search_races (`Search for a race`), classify_objective (`Classify an objective or a challenge`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Prizm answers without making any changes to the plan.

### Give feedback about Prizm — AVAILABLE — ADD INFORMATION
The athlete says “Tell the team my new workouts aren't coming through.” · “I'd like to see my weekly summary on the home screen.” · “Report that my long workout debrief isn't showing up.”
Tools in this group: send_prizm_feedback (`Send feedback to Prizm`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### Report a Prizm problem — AVAILABLE — ADD INFORMATION
The athlete says “Tell the team this result looks inconsistent.” · “Send this issue to the Prizm team with this session.”
Tools in this group: report_prizm_bug (`Report a Prizm problem`), report_prizm_anomaly (`Report a Prizm anomaly`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### My saved sessions — AVAILABLE — ADD INFORMATION
The athlete says “Save this session. I want to do it again.” · “Which sessions have I saved?” · “Make me my usual threshold session again.”
Tools in this group: list_session_templates (`My saved sessions`), save_session_template (`Save a session for later`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### My profile — AVAILABLE — ADD INFORMATION
The athlete says “What information are you missing to coach me?” · “My time zone is Europe/Paris.”
Tools in this group: get_profile_gaps (`Missing profile information`), update_athlete_profile (`Save profile facts`), acknowledge_level_notice (`Acknowledge my training level`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### My nutrition profile — AVAILABLE — ADD INFORMATION
The athlete says “I'm going vegetarian.” · “Add tree nuts to my allergies.” · “I no longer have time to cook in the evening.”
Tools in this group: set_nutrition_preferences (`Set food preferences`), set_food_allergies (`Update food allergies`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### My equipment — AVAILABLE — ADD INFORMATION
The athlete says “What bikes have I registered?” · “Archive my old shoes. I don't run in them anymore.” · “Correct the brand of my road bike.”
Tools in this group: list_equipment (`View my equipment`), update_equipment (`Update an equipment item`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### Log a session completed without a watch — AVAILABLE — ADD INFORMATION
The athlete says “Add my swim from yesterday.” · “I ran for an hour this morning and my watch was out of battery.” · “I did an indoor ride without a sensor. Log it.”
Tools in this group: log_manual_activity (`Log a session done without a watch`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### My planned races — AVAILABLE — ADD INFORMATION
The athlete says “Which races am I preparing for?” · “I ran my half marathon on Sunday in 1 hour 32 minutes. Record the result.” · “I'm racing on September 20. Prepare for it. It now starts at 8 a.m. instead of 9 a.m.” · “Here's my official result. Check it before saving it.” · “Yes, that was my race. Confirm it.” · “I'm racing on September 20. Prepare for it.” · “It now starts at 8 a.m. instead of 9 a.m.” · “No, that wasn't a race. Cancel it.”
Tools in this group: list_race_events (`View my prepared races`), create_race_event (`Save a race to prepare`), update_race_event (`Edit a prepared race`), respond_to_race_recognition (`Confirm or cancel a recognised race`), record_race_result (`Record a completed race`), preview_race_official_result (`Preview my official result`), save_race_official_result (`Save my official result`), decline_race_official_result (`Decline sending my official result`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### My grouped sessions — AVAILABLE — ADD INFORMATION
The athlete says “My brick workout totals are wrong.” · “My workout was split in two. Recalculate it.” · “Which sessions were grouped this week?” · “My pool was 25 m long, not 50 m.”
Tools in this group: list_activity_groups (`View my grouped sessions`), recompute_activity_group (`Recompute a grouped session`), respond_to_pool_length_check (`Answer the pool length question`), respond_to_activity_day_check (`Answer the session day question`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### Clear my alerts — AVAILABLE — ADD INFORMATION
The athlete says “Mark all my alerts as read.” · “I've seen them all. Clear my notifications.”
Tools in this group: set_notification_state (`Mark notifications read and clear badge`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

## Decide on your coach's proposals

### Decide on my coach's proposal — AVAILABLE — PROPOSE A CHANGE
The athlete says “Accept the proposed change for this week.” · “Decline it. Keep my week as it is.” · “Put this decision off until tomorrow.”
Tools in this group: respond_to_proposal (`Respond to a proposal`), respond_to_daily_adaptation (`Respond to today's adaptation`), act_on_coach_event (`Act on a coach event`), respond_to_plan_confirmation (`Answer a plan awaiting confirmation`), resolve_plan_choice (`Choose between two instructions`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.

### Report and track an injury — AVAILABLE — ADD INFORMATION
The athlete says “My Achilles tendon has been hurting since Monday.” · “My knee pain has gone away.”
Tools in this group: declare_injury (`Declare an injury`), update_injury_status (`Update an injury`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### Retrieve new workouts and restart an analysis — AVAILABLE — ADD INFORMATION
The athlete says “Fetch my latest workouts.” · “Restart the analysis of Sunday's workout.”
Tools in this group: trigger_provider_sync (`Sync a connected service`), request_session_analysis (`Analyze a completed session`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### Plan my fueling and log what I take — AVAILABLE — ADD INFORMATION
The athlete says “How should I fuel for this marathon?” · “I took a gel at kilometer 30.” · “I skipped the aid station on the second lap.”
Tools in this group: compute_fuel_plan (`Compute a fuelling plan`), log_nutrition_intake (`Log a food intake`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### Respond to an adaptation proposal — AVAILABLE — PROPOSE A CHANGE
The athlete says “What is Prizm proposing?” · “I'll take the second option.” · “Apply the adaptation starting Monday.”
Tools in this group: get_compliance_proposal (`View the adaptation proposal`), request_compliance_proposal (`Request an adaptation proposal`), select_compliance_option (`Choose an adaptation option`), apply_compliance_option (`Apply the chosen adaptation`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.

### Remove a goal from my season — AVAILABLE — PROPOSE A CHANGE
The athlete says “The marathon is canceled. Remove it from my season.” · “I won't do the September 10 km race.” · “Remove this goal but keep my main goal.”
Tools in this group: cancel_season_objective (`Remove an objective from the season`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.

### My metabolic calibration — AVAILABLE — ADD INFORMATION
The athlete says “Where am I in my calibration?” · “Start the calibration protocol.” · “What do I still need to do to complete the measurements?”
Tools in this group: get_calibration_status (`My calibration status`), start_metabolic_calibration (`Start the metabolic calibration`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### Repair my season plan — AVAILABLE — PROPOSE A CHANGE
The athlete says “My calendar shows the same week twice.” · “Two blocks overlap in my season.” · “Fix my plan. It's inconsistent.”
Tools in this group: fix_season_plan_overlap (`Repair my season`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.

## Keep your plan on track when life gets in the way

### My requests and my first plan — PLANNED — COMING SOON
The athlete says “Keep it to six hours maximum and leave Friday free.” · “Prepare my first plan using my profile.” · “Show me the preview before I confirm.” · “Approve the preview and create my first plan.” · “How far along is the creation of my first plan?”
Tell the athlete this is still unavailable through the assistant. Do not offer a substitute.

### Adapt my own plan — AVAILABLE — PROPOSE A CHANGE
The athlete says “I can no longer train on Tuesdays this month.” · “Move my long workout to Sunday.” · “Make my week easier. I'll be traveling.” · “No fast running on Tuesday.” · “At least 27 km in the week of December 7, then 29 km the following week.”
Tools in this group: move_or_skip_session (`Move or skip a session`), preview_merge_sessions (`Preview a session merge`), apply_merge_sessions (`Confirm a session merge`), preview_athlete_constraints (`Check my cycle constraints`), set_athlete_constraints (`Apply my cycle constraints`), set_cycle_constraints (`Set my constraints on a cycle`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.
If the preview announces the removal of a distance rule or a change to a weekly minimum, relay each statement with the week and quantities before asking for confirmation.

### Create and send my sessions — AVAILABLE — PROPOSE A CHANGE
The athlete says “Approve this batch of sessions.” · “Send this session to my Garmin.” · “Tomorrow's session hasn't arrived on my watch.” · “Prepare a 4x8-minute threshold session for Thursday.”
Tools in this group: search_session_catalog (`Search the session catalogue`), preview_planned_session (`Preview a session`), create_planned_session (`Create and send a session`), preview_planned_sessions_batch (`Preview several sessions`), create_planned_sessions_batch (`Apply a session batch`), generate_race_session (`Build the race-day session`), get_provider_delivery_status (`Check a session's delivery`), manage_provider_delivery (`Manage a session's deferred delivery`), retry_provider_push (`Resend a session to the watch`), reschedule_provider_push (`Reschedule a session on the watch`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.

### Modify a session — AVAILABLE — PROPOSE A CHANGE
The athlete says “Shorten this session.” · “Replace Wednesday's swim with a 55-minute run.”
Tools in this group: preview_session_modification (`Preview a session modification`), modify_planned_session (`Modify a planned session`), preview_session_replacement (`Preview replacing sessions`), apply_session_replacement (`Replace sessions`), get_session_replacement_status (`Check a replacement`), preview_session_move (`Preview moving my session`), move_planned_session (`Move my session`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.

### Delete a session from Prizm and connected services — AVAILABLE — PROPOSE A CHANGE
The athlete says “Delete tomorrow's session from Prizm and Garmin.” · “Remove this session from Wahoo and from my Prizm calendar.” · “Check that the session was deleted everywhere.”
Tools in this group: preview_session_deletion (`Check before deletion`), remove_session_from_plan (`Delete a planned session`), get_session_deletion_status (`Check a session's deletion`), retry_session_deletion (`Resume an already confirmed deletion`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.

### My tests and thresholds — AVAILABLE — PROPOSE A CHANGE
The athlete says “I took another running test. Update my training targets.” · “That wasn't a test. Dismiss it.” · “Update my cycling power after yesterday's test.” · “Keep my rejected test.”
Tools in this group: list_test_proposals (`Tests to validate`), validate_test_proposal (`Validate a test`), dismiss_test_proposal (`Dismiss a proposed test`), force_test_result (`Keep a test anyway`), dismiss_test_refusal (`Set aside a test not retained`), dismiss_planned_test (`Dismiss a test without result`), record_manual_test (`Record a completed test`), confirm_provider_weight (`Confirm the profile weight`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.

### Set my coaching preferences and equipment — AVAILABLE — ADD INFORMATION
The athlete says “Speak to me more directly.” · “Explain the numbers more simply.” · “I prefer hard sessions on Tuesdays.” · “I've changed bikes.”
Tools in this group: set_coaching_preferences (`Set the coaching tone`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

## Add a new goal to your season

### Add a race or goal — AVAILABLE — PROPOSE A CHANGE
The athlete says “Add the Paris Marathon on April 12.”
Tools in this group: request_objective (`Request a new objective`), resolve_objective_request (`Decide on an objective request`), list_objective_requests (`My pending objective requests`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.

## Prepare my next few weeks

### Prepare my next few weeks — AVAILABLE — ADD INFORMATION
The athlete says “Prepare my next few weeks of training.” · “Generate a new cycle for me.”
Tools in this group: generate_training_cycle (`Start generating a cycle`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Read back what you plan to save and wait for the athlete's confirmation.

### Publish the cycle — AVAILABLE — PROPOSE A CHANGE
The athlete says “Publish this cycle.” · “Put this plan on my calendar.” · “That looks good. I approve this cycle.”
Tools in this group: publish_cycle_draft (`Publish the prepared cycle`)
Search/fetch-only connection: Tell the athlete this is unavailable here and direct them to the Prizm app or Claude.
Show what the plan looks like before and after the proposed change. Wait for the athlete's confirmation before applying it.
