# Aiguillage — ce que l'athlète dit, ce que Prizm sait faire

Fichier GÉNÉRÉ depuis le catalogue Prizm (`scripts/build_coach_prizm_skill.py --ecrire`).
Ne le modifie pas à la main : la CI le compare au catalogue réel.

Lecture : cherche la phrase la plus proche de ce que dit l'athlète, appelle ce qui est
indiqué en « catalogue complet » si visible ; si seuls search/fetch sont visibles, demande la fiche.
Un outil marqué AJOUTER UNE INFORMATION ou PROPOSER UN CHANGEMENT se relit avant d'agir.

En « catalogue complet », chaque outil est suivi entre parenthèses de son libellé :
le nom sous lequel l'interface le range dans son sélecteur d'outils, et donc sous
lequel tu le trouveras à l'écran. Ce libellé ne se demande jamais comme une fiche —
une fiche est toujours écrite sur la ligne « Connexion search/fetch seule », et nulle part ailleurs.

## Poser une question sur ton entraînement

### Ma forme du jour — DISPONIBLE — CONSULTER
L'athlète dit : « Comment est ma forme aujourd'hui ? » · « Est-ce que je suis frais ? » · « J'ai récupéré de dimanche ? » · « Je peux enchaîner une séance dure aujourd'hui ? » · « Ouvre mon bilan matinal. »
Outils de cette famille : get_athlete_state (`Today's form`), render_readiness (`Visual morning check-in`)
Connexion search/fetch seule : fetch `athlete-state`.
À retenir : Prizm répond, rien ne change dans le plan.

### Mon sommeil et ma récupération passés — DISPONIBLE — CONSULTER
L'athlète dit : « Comment dormais-je en juin ? » · « Montre ma récupération de la semaine dernière. » · « Pourquoi mon sommeil était irrégulier cette semaine ? »
Outils de cette famille : get_recovery_sleep_history (`Recovery and sleep history`)
Connexion search/fetch seule : fetch `recovery-sleep-history`.
À retenir : Prizm répond, rien ne change dans le plan.

### Mes repères d'entraînement — DISPONIBLE — CONSULTER
L'athlète dit : « Quelles sont mes allures en course ? » · « Quelle allure tenir pour un effort soutenu ? » · « Quelle puissance viser à vélo ? » · « Quelle est ma puissance de référence à vélo ? » · « Quelle est ma FC de repos ? »
Outils de cette famille : get_training_zones (`Zones and thresholds`)
Connexion search/fetch seule : fetch `training-zones`.
À retenir : Prizm répond, rien ne change dans le plan.

### Mon plan à venir — DISPONIBLE — CONSULTER
L'athlète dit : « C'est quoi ma prochaine séance ? » · « Que dit mon plan demain ? » · « À quoi ressemble ma semaine ? » · « Combien de temps dure ma sortie longue ? »
Outils de cette famille : get_training_programme (`Training programme`), get_planned_sessions (`Planned sessions with calendar`), get_planned_sessions_text (`Planned sessions as text`), get_session_preparation_context (`Session preparation context`), get_planned_session_sheet (`Detailed session sheet`), render_weekly_plan_v2 (`Interactive weekly plan`), get_planned_sessions_batch_status (`Track a session batch`)
Connexion search/fetch seule : fetch `planned-sessions` · fetch `planned-session-sheet.v1`.
À retenir : Prizm répond, rien ne change dans le plan.

### Ce qui a changé dans mon plan — DISPONIBLE — CONSULTER
L'athlète dit : « Qu'est-ce qui a changé dans mon plan ? » · « Ma régénération a fait quoi exactement ? » · « Quelles séances ont bougé cette semaine ? » · « J'ai perdu une séance, laquelle ? »
Outils de cette famille : summarize_plan_change (`What changed in the plan`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm répond, rien ne change dans le plan.

### Mes règles de cycle — DISPONIBLE — CONSULTER
L'athlète dit : « Quelles sont mes règles de semaine en vigueur ? » · « Ai-je encore repos le jeudi et vélo long le samedi ? » · « Mes 27 km sont-ils vérifiés ? »
Outils de cette famille : list_athlete_constraints (`Read my cycle rules`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm répond, rien ne change dans le plan.

### Où j'en suis, cette semaine et dans ma préparation — DISPONIBLE — CONSULTER
L'athlète dit : « Fais-moi le point sur ma semaine. » · « Où j'en suis dans ma préparation ? » · « Il me reste combien de temps avant mon objectif ? »
Outils de cette famille : get_week_context (`Week context`), get_season_context (`Season context`)
Connexion search/fetch seule : fetch `week-context` · fetch `season-context`.
À retenir : Prizm répond, rien ne change dans le plan.

### Mon bilan de semaine et mes sorties — DISPONIBLE — CONSULTER
L'athlète dit : « Débriefe ma semaine. » · « Est-ce que j'ai bien suivi mon plan ? » · « Montre-moi mes dernières sorties. » · « Montre-moi ma sortie de dimanche. » · « Est-ce que j'ai décroché sur la fin dimanche ? »
Outils de cette famille : get_provider_connection_status (`Connected services status`), get_week_report (`Week debrief`), render_week_comparison (`Planned vs completed week`), list_recent_activities (`Latest sessions`), render_activity_summary (`My outing`), get_activity_details (`Session breakdown`), get_activity_laps (`Session laps and lengths`), get_activity_segments (`Completed session structure`), get_session_context (`Read a session context`)
Connexion search/fetch seule : fetch `provider-connections` · fetch `week-report` · fetch `recent-activities` · fetch `activity-detail`.
À retenir : Prizm répond, rien ne change dans le plan.

### Relier une séance prévue à ce qui a été réalisé — DISPONIBLE — CONSULTER
L'athlète dit : « Compare cette sortie à la séance qui était prévue. » · « Quels blocs ai-je réellement exécutés ? » · « Les observations de cette séance sont-elles assez fiables ? »
Outils de cette famille : get_session_performance_feedback (`Complete session feedback`), get_comparison_details (`Detailed planned vs completed comparison`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm répond, rien ne change dans le plan.

### Ma saison et mon évolution — DISPONIBLE — CONSULTER
L'athlète dit : « Combien de semaines avant mon objectif ? » · « Est-ce que mon entraînement progresse comme prévu ? »
Outils de cette famille : get_season_overview (`My season`)
Connexion search/fetch seule : fetch `season-overview`.
À retenir : Prizm répond, rien ne change dans le plan.

### Mes courses et ma préparation — DISPONIBLE — CONSULTER
L'athlète dit : « C'est quand ma prochaine course ? » · « Débrief de course, temps de course » · « Suis-je prêt pour le marathon ? » · « Quel effort le jour J ? » · « Combien je ferais sur 10 km ? »
Outils de cette famille : get_race_plan (`My races`), get_race_projection (`Running race projection`), compare_race_scenarios (`Compare race scenarios`), render_race_summary (`My race`)
Connexion search/fetch seule : fetch `race-plan`.
À retenir : Prizm répond, rien ne change dans le plan.

### Mon niveau, mes records et mes progrès — DISPONIBLE — CONSULTER
L'athlète dit : « Est-ce que je progresse ? » · « Quels sont mes records récents ? » · « Quel est mon point fort en vélo ? »
Outils de cette famille : get_performance_report (`Performance report`), render_training_progress (`Visual training progress`)
Connexion search/fetch seule : fetch `performance-report`.
À retenir : Prizm répond, rien ne change dans le plan.

### Ce que le coach me propose — DISPONIBLE — CONSULTER ET SUIVRE LA PRÉSENTATION
L'athlète dit : « Le coach me propose quoi ? » · « Est-ce que je dois adapter ma semaine ? » · « Qu'est-ce qui attend ma décision ? » · « Compare mon plan à la proposition avant que je choisisse. »
Outils de cette famille : get_active_proposals (`Coach proposals`), render_proposal_comparison (`Visual proposal comparison`), mark_proposal_presented (`Proposal presented`)
Connexion search/fetch seule : fetch `active-proposals`.
À retenir : Consulte toutes les propositions et présente chaque séance et sa validité. Après les avoir réellement montrées, enregistre uniquement cette présentation, sans demander un accord supplémentaire. Accepter, refuser ou reporter exige toujours le choix explicite de l'athlète ; accepter conserve les confirmations requises.

### Savoir ce que je peux demander — DISPONIBLE — CONSULTER
L'athlète dit : « Qu'est-ce que tu sais faire ? » · « Sur quoi je peux te poser des questions ? » · « Qu'est-ce que tu ne sais pas encore faire ? »
Outils de cette famille : get_prizm_capabilities (`What Prizm can do`)
Connexion search/fetch seule : fetch `guide:capacites`.
À retenir : Prizm répond, rien ne change dans le plan.

### Situer ma durabilité à vélo — DISPONIBLE — CONSULTER
L'athlète dit : « Où en est ma durabilité à vélo par rapport à mon objectif ? » · « Ma mesure de durabilité est-elle encore fraîche ? » · « Pourquoi mon écart de durabilité est-il inconnu ? »
Outils de cette famille : get_bike_durability_gap (`Bike durability gap`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm répond, rien ne change dans le plan.

### Retrouver la bonne information — DISPONIBLE — CONSULTER
L'athlète dit : « Qu'est-ce que tu sais de mon entraînement ? » · « Retrouve ma forme du jour. » · « Explique-moi ma forme du jour en détail. »
Outils de cette famille : search (« Search my data »), fetch (« Read daily brief or training record »)
Connexion search/fetch seule : ce sont les deux outils de cette surface, appelle-les directement.
À retenir : Prizm répond, rien ne change dans le plan.

### Vérifier que tout fonctionne — DISPONIBLE — CONSULTER
L'athlète dit : « Est-ce que Prizm peut répondre ? » · « Est-ce que tout fonctionne entre ma plateforme LLM et Prizm ? »
Outils de cette famille : ping (`Gateway status`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm répond, rien ne change dans le plan.

### Ce qui m'attend — DISPONIBLE — CONSULTER
L'athlète dit : « Qu'est-ce qui m'attend ? » · « J'ai des choses à traiter ? » · « Montre-moi tout ce qui est en attente. »
Outils de cette famille : list_pending_items (`What's waiting for the athlete`), list_pending_items_text (`What's waiting for the athlete as text`), render_pending_items (`What's waiting for the athlete (card)`), get_plan_confirmations (`Read plans awaiting confirmation`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm répond, rien ne change dans le plan.

### Voir le cycle en préparation — DISPONIBLE — CONSULTER
L'athlète dit : « Montre-moi le cycle qui vient d'être préparé. » · « Qu'est-ce qu'il y a dans mon nouveau cycle ? » · « Il ressemble à quoi, ce brouillon ? » · « Refais une version de ce cycle. »
Outils de cette famille : get_cycle_draft (`View the cycle in preparation`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm répond, rien ne change dans le plan.

## Dire ce que ta montre ne mesure pas, et essayer une idée

### Dire comment je vais — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « J'ai dormi sept heures, jambes lourdes, motivation moyenne. » · « Ma séance d'hier était plus dure que prévu. » · « Note que je me sens fatigué depuis trois jours. »
Outils de cette famille : submit_morning_checkin (`Record the morning check-in`), log_session_feedback (`Record how a session felt`), add_activity_logbook_note (`Add a logbook note`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Tester une idée sans rien changer — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Qu'est-ce que ça donnerait si je m'entraînais plus dur cet hiver ? » · « Où j'en serais dans six semaines à ce rythme ? » · « Montre-moi le résultat quand il est prêt. »
Outils de cette famille : simulate_training_load (`Simulate a training load`), get_job_status (`Track a running job`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Trouver une course et la situer avant de l'inscrire — DISPONIBLE — CONSULTER
L'athlète dit : « Trouve-moi le marathon de Paris. » · « Quels triathlons il y a en Espagne au printemps ? » · « Est-ce que ce trail doit devenir un objectif de saison ? » · « Je fais cette course pour le plaisir, ça change quoi ? »
Outils de cette famille : search_races (`Search for a race`), classify_objective (`Classify an objective or a challenge`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm répond, rien ne change dans le plan.

### Donner mon avis sur Prizm — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Dis à l'équipe que mes nouvelles sorties n'arrivent pas. » · « J'aimerais voir le résumé de ma semaine dès l'écran d'accueil. » · « Signale que le débrief de ma sortie longue ne s'affiche pas. »
Outils de cette famille : send_prizm_feedback (`Send feedback to Prizm`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Signaler un problème Prizm — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Signale à l’équipe que ce résultat semble incohérent. » · « Transmets ce problème à l’équipe Prizm avec cette séance. »
Outils de cette famille : report_prizm_bug (`Report a Prizm problem`), report_prizm_anomaly (`Report a Prizm anomaly`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Mes séances mises de côté — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Garde cette séance, je veux la refaire. » · « Quelles séances j'ai mises de côté ? » · « Refais-moi ma séance de seuil habituelle. »
Outils de cette famille : list_session_templates (`My saved sessions`), save_session_template (`Save a session for later`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Mon profil — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Quelles informations te manquent pour me suivre ? » · « Mon fuseau horaire est Europe/Paris. »
Outils de cette famille : get_profile_gaps (`Missing profile information`), update_athlete_profile (`Save profile facts`), acknowledge_level_notice (`Acknowledge my training level`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Mon profil alimentaire — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Je passe végétarien. » · « Ajoute les fruits à coque à mes allergies. » · « Je n'ai plus le temps de cuisiner le soir. »
Outils de cette famille : set_nutrition_preferences (`Set food preferences`), set_food_allergies (`Update food allergies`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Mon matériel — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Quels vélos j'ai enregistrés ? » · « Range mon ancienne paire de chaussures, je ne cours plus avec. » · « Corrige la marque de mon vélo de route. »
Outils de cette famille : list_equipment (`View my equipment`), update_equipment (`Update an equipment item`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Déclarer une séance faite sans montre — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Ajoute ma séance de natation d'hier. » · « J'ai couru une heure ce matin, ma montre était déchargée. » · « J'ai fait du home-trainer sans capteur, note-le. »
Outils de cette famille : log_manual_activity (`Log a session done without a watch`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Mes courses préparées — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Quelles courses j'ai en préparation ? » · « J'ai couru mon semi dimanche en 1 h 32, enregistre le résultat. » · « J'ai une course le 20 septembre, prépare-la. Le départ est finalement à 8h, pas 9h. » · « Voici mon résultat officiel, vérifie-le avant de l'enregistrer. » · « Oui, c'était bien ma course, confirme. » · « J'ai une course le 20 septembre, prépare-la. » · « Le départ est finalement à 8h, pas 9h. » · « Non, ce n'était pas une course, annule. »
Outils de cette famille : list_race_events (`View my prepared races`), create_race_event (`Save a race to prepare`), update_race_event (`Edit a prepared race`), respond_to_race_recognition (`Confirm or cancel a recognised race`), record_race_result (`Record a completed race`), preview_race_official_result (`Preview my official result`), save_race_official_result (`Save my official result`), decline_race_official_result (`Decline sending my official result`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Mes séances regroupées — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Les totaux de mon brick sont faux. » · « Ma sortie a été coupée en deux, recalcule. » · « Quelles séances ont été regroupées cette semaine ? » · « Mon bassin faisait 25 m, pas 50. »
Outils de cette famille : list_activity_groups (`View my grouped sessions`), recompute_activity_group (`Recompute a grouped session`), respond_to_pool_length_check (`Answer the pool length question`), respond_to_activity_day_check (`Answer the session day question`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Ranger mes alertes — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Marque toutes mes alertes comme lues. » · « J'ai tout vu, vide mes notifications. »
Outils de cette famille : set_notification_state (`Mark notifications read and clear badge`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

## Trancher ce que le coach propose

### Trancher ce que le coach propose — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « Accepte le changement proposé pour la semaine. » · « Refuse, je garde ma semaine telle quelle. » · « Reporte cette décision à demain. »
Outils de cette famille : respond_to_proposal (`Respond to a proposal`), respond_to_daily_adaptation (`Respond to today's adaptation`), act_on_coach_event (`Act on a coach event`), respond_to_plan_confirmation (`Answer a plan awaiting confirmation`), resolve_plan_choice (`Choose between two instructions`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.

### Signaler une blessure et la suivre — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « J'ai mal au tendon d'Achille depuis lundi. » · « Ma douleur au genou a disparu. »
Outils de cette famille : declare_injury (`Declare an injury`), update_injury_status (`Update an injury`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Récupérer mes nouvelles sorties et relancer une analyse — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Récupère mes dernières sorties. » · « Relance l'analyse de ma sortie de dimanche. »
Outils de cette famille : trigger_provider_sync (`Sync a connected service`), request_session_analysis (`Analyze a completed session`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Préparer mon ravitaillement et noter mes prises — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Comment je me ravitaille sur ce marathon ? » · « J'ai pris un gel au trentième kilomètre. » · « J'ai sauté le ravitaillement du deuxième tour. »
Outils de cette famille : compute_fuel_plan (`Compute a fuelling plan`), log_nutrition_intake (`Log a food intake`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Répondre à une proposition d'adaptation — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « Qu'est-ce que Prizm me propose ? » · « Je prends la deuxième option. » · « Applique l'adaptation à partir de lundi. »
Outils de cette famille : get_compliance_proposal (`View the adaptation proposal`), request_compliance_proposal (`Request an adaptation proposal`), select_compliance_option (`Choose an adaptation option`), apply_compliance_option (`Apply the chosen adaptation`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.

### Retirer un objectif de ma saison — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « Le marathon est annulé, retire-le de ma saison. » · « Je ne ferai pas le 10 km de septembre. » · « Enlève cet objectif mais garde mon objectif principal. »
Outils de cette famille : cancel_season_objective (`Remove an objective from the season`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.

### Ma calibration métabolique — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Où j'en suis dans ma calibration ? » · « Lance le protocole de calibration. » · « Il me reste quoi à faire pour finir les mesures ? »
Outils de cette famille : get_calibration_status (`My calibration status`), start_metabolic_calibration (`Start the metabolic calibration`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Réparer mon plan de saison — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « Mon calendrier affiche deux fois la même semaine. » · « Il y a deux blocs qui se chevauchent dans ma saison. » · « Répare mon plan, il est incohérent. »
Outils de cette famille : fix_season_plan_overlap (`Repair my season`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.

## Tenir ton plan quand la vie s'en mêle

### Mes demandes et mon premier plan — PLANIFIÉ — À VENIR
L'athlète dit : « Garde six heures maximum et mon vendredi libre. » · « Prépare mon premier plan à partir de mon profil. » · « Montre-moi l'aperçu avant de confirmer. » · « Valide l'aperçu et crée mon premier plan. » · « Où en est la création de mon premier plan ? »
À retenir : Pas encore disponible depuis l'assistant : dis-le, ne propose aucun substitut.

### Adapter mon plan moi-même — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « Je ne peux plus m'entraîner le mardi ce mois-ci. » · « Déplace ma sortie longue au dimanche. » · « Allège ma semaine, je pars en déplacement. » · « Pas de course rapide le mardi. » · « Au moins 27 km la semaine du 7 décembre, puis 29 km la suivante. »
Outils de cette famille : move_or_skip_session (`Move or skip a session`), preview_merge_sessions (`Preview a session merge`), apply_merge_sessions (`Confirm a session merge`), preview_athlete_constraints (`Check my cycle constraints`), set_athlete_constraints (`Apply my cycle constraints`), set_cycle_constraints (`Set my constraints on a cycle`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.
Si l'aperçu annonce le retrait d'une règle de kilomètres ou le changement du minimum d'une semaine, relaie chaque phrase avec la semaine et les chiffres avant de demander confirmation.

### Créer et envoyer mes séances — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « Valide ce lot de séances. » · « Envoie cette séance sur ma Garmin. » · « Ma séance de demain n'est pas arrivée sur ma montre. » · « Prépare-moi un 4x8 minutes au seuil pour jeudi. »
Outils de cette famille : search_session_catalog (`Search the session catalogue`), preview_planned_session (`Preview a session`), create_planned_session (`Create and send a session`), preview_planned_sessions_batch (`Preview several sessions`), create_planned_sessions_batch (`Apply a session batch`), generate_race_session (`Build the race-day session`), get_provider_delivery_status (`Check a session's delivery`), manage_provider_delivery (`Manage a session's deferred delivery`), retry_provider_push (`Resend a session to the watch`), reschedule_provider_push (`Reschedule a session on the watch`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.

### Modifier une séance — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « Raccourcis cette séance. » · « Mercredi remplace la natation par une course de 55 minutes. »
Outils de cette famille : preview_session_modification (`Preview a session modification`), modify_planned_session (`Modify a planned session`), preview_session_replacement (`Preview replacing sessions`), apply_session_replacement (`Replace sessions`), get_session_replacement_status (`Check a replacement`), preview_session_move (`Preview moving my session`), move_planned_session (`Move my session`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.

### Supprimer une séance de Prizm et des services — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « Supprime ma séance de demain de Prizm et de Garmin. » · « Retire cette séance de Wahoo et de mon calendrier Prizm. » · « Vérifie que la séance a bien été supprimée partout. »
Outils de cette famille : preview_session_deletion (`Check before deletion`), remove_session_from_plan (`Delete a planned session`), get_session_deletion_status (`Check a session's deletion`), retry_session_deletion (`Resume an already confirmed deletion`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.

### Mes tests et mes seuils — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « J'ai refait un test de course, mets à jour mes repères. » · « Ce n'était pas un test, écarte-le. » · « Mets à jour ma puissance à vélo après mon test d'hier. » · « Garde mon test refusé. »
Outils de cette famille : list_test_proposals (`Tests to validate`), validate_test_proposal (`Validate a test`), dismiss_test_proposal (`Dismiss a proposed test`), force_test_result (`Keep a test anyway`), dismiss_test_refusal (`Set aside a test not retained`), dismiss_planned_test (`Dismiss a test without result`), record_manual_test (`Record a completed test`), confirm_provider_weight (`Confirm the profile weight`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.

### Régler ma façon d'être coaché et mon matériel — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Parle-moi de façon plus directe. » · « Explique-moi les chiffres plus simplement. » · « Je préfère mes séances dures le mardi. » · « J'ai changé de vélo. »
Outils de cette famille : set_coaching_preferences (`Set the coaching tone`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

## Donner un nouvel objectif à ta saison

### Ajouter une course ou un objectif — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « Ajoute le marathon de Paris du douze avril. »
Outils de cette famille : request_objective (`Request a new objective`), resolve_objective_request (`Decide on an objective request`), list_objective_requests (`My pending objective requests`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.

## Préparer mes prochaines semaines

### Préparer mes prochaines semaines — DISPONIBLE — AJOUTER UNE INFORMATION
L'athlète dit : « Prépare mes prochaines semaines d'entraînement. » · « Génère-moi un nouveau cycle. »
Outils de cette famille : generate_training_cycle (`Start generating a cycle`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : L'athlète ajoute une information : relis-lui ce que tu vas enregistrer et attends son oui.

### Publier le cycle — DISPONIBLE — PROPOSER UN CHANGEMENT
L'athlète dit : « Publie ce cycle. » · « Mets ce plan dans mon calendrier. » · « C'est bon, je valide ce cycle. »
Outils de cette famille : publish_cycle_draft (`Publish the prepared cycle`)
Connexion search/fetch seule : non atteignable, dis-le et renvoie vers l'application Prizm ou vers Claude.
À retenir : Prizm propose un changement : montre l'avant et l'après, et n'applique rien sans son oui.
