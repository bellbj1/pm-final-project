# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | B6 Driver Alert Notifications |
| Goal | Conversion |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Conversion, Drivers already use RouteLogic to execute deliveries. The problem is completing required checks at the doorstep, not discovering the app. Driver Alert Notifications should turn a timely prompt into a valid logged check by opening the relevant checklist directly. Success is an increase from the 48% baseline toward 53%, while protecting Managers CSAT, not more notification views or taps.
- **Target audience:** Primary: Frontline delivery drivers in the three pilot accounts who repeatedly use RouteLogic to execute routes and record deliveries, and whose assigned stops require compliance checks. Prioritize the doorstep scenario exemplified by Diego: holding a package, navigating multiple screens, and falling back to dispatcher texts.

Secondary: Dispatchers and account managers who can reinforce the workflow and flag inaccurate or missing records. They support rollout and guardrail monitoring; they are not the primary audience for the driver alert.

## Launch Tier
- **M, Targeted**, Reach is limited to eligible frontline drivers and supporting dispatchers/managers across three pilot accounts. Revenue impact is unproven; the immediate priority is validating increased compliance-check logging while protecting Managers CSAT. Silence risks drivers overlooking or misunderstanding the new alerts, limiting adoption and useful feedback. Use focused account-level communication led by the CS lead, with a brief driver explanation and dispatcher/manager briefing. Broad campaigns, press, and events would exceed the pilot’s reach, evidence, and team capacity.

## Channels
1. **Owned: In-app communication: a concise explanation alongside the first B6 alert for treatment drivers, showing how to open the required check and explicitly confirm completion. Reach drivers where they already execute deliveries.**
2. **Owned: CS-led account briefing: brief pilot managers and dispatchers on eligibility, rollout timing, expected behavior, and issue escalation. Use existing account relationships to coordinate the pilot without broad promotion.**
3. **Owned: Targeted pilot email: send participating account contacts a short launch note with the workflow, pilot scope, support contact, and feedback instructions. Provide one consistent reference they can revisit.**

## Enablement & Assets
Build a first-alert explanation, annotated three-screen quick guide, account launch email, and short support FAQ. Brief CS and Support on incomplete checks, failed submissions, stale alerts, duplicate prevention, and record-integrity escalation. Give Sales a factual pilot summary, no claims of proven compliance lift or faster completion before results are available.

## Ownership, Budget & Timeline
- **Ownership & budget:** Me (PM): Own launch readiness, experiment definitions, go/no-go decisions, and post-pilot analysis.
[Engineer 1 name]: Own alert triggering, direct checklist access, and feature-flag rollout.
[Engineer 2 name]: Own instrumentation, randomization, duplicate prevention, safety testing, and rollback.
[Designer name]: Own alert copy, first-use explanation, and annotated driver quick guide.
[CS lead name]: Own three-account coordination, launch email, manager/dispatcher briefings, feedback, and support escalation.

No paid media or external creative spend planned. Use existing tools and team capacity; confirm engineering and CS effort before committing. Asset gaps: launch email, quick guide, support FAQ, and record-integrity escalation runbook.
- **Timeline:** Phase 1 — Pre-pilot beta/readiness: Validate the core flow and safety cases with fictional data. Confirm production instrumentation, account participation, driver eligibility, baseline, sample feasibility, and rollback. Complete assets and brief CS/Support. Do not start the experiment clock until launch gates pass.

Phase 2 — Pilot launch, Day 1: Enable the production feature for assigned treatment drivers across the three accounts; retain the unchanged control experience. Deliver approved targeted communications and verify exposure, event capture, and support readiness.

Phase 3 — Post-launch, Days 1–28: Monitor delivery failures and record integrity daily; pause for confirmed safety incidents. Review operational feedback weekly without changing treatment, coaching intensity, or success criteria mid-test. At Day 28, evaluate outcomes and guardrails against the agreed decision rule; recommend staged rollout, iteration, or hold. An underpowered result remains inconclusive.

## Success Metrics
- **Metrics:** 1. Compliance-check completion: Increase the percentage of eligible required checks validly logged within the defined completion window by at least +5 percentage points versus control over 28 days. The 48% baseline makes 53% the planning target, not a substitute for the control comparison.

2. Doorstep workflow time: Reduce median time from the same workflow-start event to valid check submission versus control. Report incomplete attempts separately so abandonment does not appear as faster completion.

3. Managers CSAT guardrail: Rule out a decline greater than 5 percentage points versus control using the agreed survey method and attributable measurement.
- **Bad signal to watch for:** Alert opens increase, but valid check completion does not—or drivers take longer and abandon more checks. Any confirmed unauthorized, duplicate, or wrong-stop completion record triggers an immediate pause.
- **Likely post-launch decision:** Iterate before expanding unless the evidence supports staged rollout. Expand only after reaching the clustering-adjusted sample target, achieving at least +5-point lift with a 95% confidence interval excluding zero, passing the CSAT guardrail, and recording no confirmed integrity incidents. If sample or guardrail evidence is insufficient at Day 28, hold expansion and report the result as inconclusive.
