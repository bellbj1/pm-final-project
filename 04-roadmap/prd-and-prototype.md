# B6 Driver Alert Notifications, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Frontline delivery driver who uses the app repeatedly to execute routes and record completed deliveries.

## 1. The Big Picture
- **Vision:** To eliminate missed compliance checks at the doorstep by giving drivers timely, actionable alerts that open the relevant check directly.
- **Press release:** Today, RouteLogic introduced Driver Alert Notifications for a four-week pilot across three accounts. For drivers like Diego—standing in the rain with a package in one hand—each alert identifies the required compliance check and opens it directly, reducing navigation without replacing the existing checklist or explicit confirmation.

The pilot will test whether actionable alerts help drivers log more required checks in the app instead of falling back to dispatcher texts, while protecting the accuracy and manager trust those records depend on.
- **Success metric:** Log Compliance Checks: Percentage of required compliance checks logged during the pilot, compared with the pre-pilot baseline for the same three accounts.
- **Guardrail:** Managers CSAT: Maintain or improve manager satisfaction with compliance-check records versus the pre-pilot baseline.

## 2. The Details
### User stories
- As a frontline delivery driver, I want an alert identifying the stop and required check so that I know what needs action.
- As a frontline delivery driver, I want to open the relevant check directly from the alert so that I avoid searching through screens at the doorstep.
- As a frontline delivery driver, I want clear confirmation after explicitly submitting my check so that I know it was recorded.
### Screens to build
- 1. Entry point — Active route with a simulated compliance alert showing the stop, required check, and “Open check” action.
- 2. Feature core — Relevant existing checklist with stop details, unselected required confirmations, and a “Submit check” button.
- 3. Success/confirmation — Recorded check summary with stop, completion time, and “Return to route” action.
### Functional requirements
- 1. The system must display an alert when the active driver’s mock stop has a required check marked due.
- 2. Every alert must show the matching stop identifier and required check name.
- 3. Selecting “Open check” must open the matching checklist in one interaction, without an intermediate selection screen.
- 4. Opening or dismissing an alert must not mark the check complete.
- 5. Required confirmations must start unselected; submission must remain disabled until all are explicitly confirmed.
- 6. One valid submission must create exactly one simulated completion record for that check.
- 7. The success screen must display the matching stop, recorded status, and submission time only after valid submission.
### Smart behaviors (Situation → Outcome)
- If the active stop has a due check → show its actionable alert.
- If the driver selects “Open check” → display that stop’s checklist directly.
- If required confirmations are incomplete → keep submission disabled and identify what remains.
- If the driver leaves without submitting → keep the check incomplete.
- If a valid submission succeeds → mark the mock check complete and show confirmation.
- If the driver taps submit repeatedly → retain one completion record, not duplicates.
### Technical constraints
- Frontend-only prototype using React useState and hard-coded fictional route/check data.
- No external APIs, database, authentication, or real customer data.
- Simulate an in-app alert; do not implement OS push notifications, background delivery, or location tracking.
- Represent the existing checklist; do not build one-click prefill, auto-completion, or a step progress indicator.
- No reminders, snooze, AI timing, dashboards, exports, or coordinator workflows in this first-sprint prototype.
- State resets on refresh; simulated records must not be presented as production compliance evidence.

## 3. The Logistics
### Features out
- No one-click prefill, checklist redesign, or step progress indicator.
- No AI timing, predictive ETAs, reminders, snooze, or notification preferences.
- No manager dashboards, audit exports, coordinator workflows, or real push-notification infrastructure.
### Edge cases & safety guard
- Missing or mismatched stop/check → show “Check unavailable”; never open another delivery’s check.
- Check already completed → show completed status; prevent duplicate submission.
- Incomplete confirmations → block submission and identify missing items.
- Dismissed alert or abandoned checklist → leave the check incomplete.
- Failed submission → retain selections; never show success or mark complete.
- Never auto-confirm, invent a compliance record, or present simulated data as production evidence.
### Decision log
- Use a simulated in-app alert and local state to test the core interaction without backend or push-delivery scope.
- Deep-link to the existing checklist; defer redesign and prefill to NEXT while preserving explicit confirmation.
### Evals
- Accuracy: 100% of scripted alert tests open the correct stop and check.
- Time-on-task: At least 90% of test users reach the correct checklist within 5 seconds of seeing the alert, without assistance.
- Safety: Zero false completion records across incomplete, abandoned, failed, stale, and repeated-submission test cases.

## MoSCoW scope
- **Must:** Alert the assigned driver when a required compliance check needs action.; Identify the stop and required check in concise, actionable text.; Open the relevant existing check directly; preserve explicit confirmation.
- **Should:** Suppress alerts for checks already completed.; Send one reminder if the check remains incomplete.; Track alert-to-check completion to evaluate effectiveness.
- **Could:** Brief snooze without marking the check complete.; Distinct compliance-notification sound.; Driver-adjustable reminder preferences.
- **Won't (now):** One-click checklist, prefill, or step progress—reserved for NEXT.; AI timing, predictive ETAs, or automatic check completion.; Manager dashboards, audit exports, or coordinator training.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
