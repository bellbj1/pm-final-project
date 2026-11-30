# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B6 Driver Alert Notifications |
| Persona | Frontline delivery driver who uses the app repeatedly to execute routes and record completed deliveries. |
| Expected outcome | Complete each stop and record its outcome quickly, without unnecessary interaction at the doorstep. |
| Primary success metric | Log Compliance Checks |
| Baseline rate | 48% at compliance checks |
| Guardrail metric | Managers CSAT |
| Guardrail boundary | Managers CSAT must not decline by more than 5 percentage points versus control, using the same survey and scoring method. |
| Second guardrail | Zero checks recorded without explicit driver confirmation; any confirmed occurrence pauses the experiment. |
| Minimum Detectable Effect | +5 points (48% -> 53%) |
| Sample size per arm | 1,569 |
| Traffic split | 50 / 50 |
| Test duration | 28 days, covering four weekly cycles. |
| Significance threshold | p < 0.05 (95%) |

## Control vs. Variant
- **Control (A):** Keep the existing delivery workflow unchanged, without the B6 actionable compliance alert. Diego navigates three screens to mark the stop delivered; at the doorstep, he has started texting his dispatcher instead. Measure required compliance checks logged using the same definition and completion window as Variant B.
- **Variant (B):** Add B6 Driver Alert Notifications: an actionable alert that identifies the stop and required check and opens the matching existing checklist directly.

PRD screen descriptions:

Entry point — Active route with a simulated compliance alert showing the stop, required check, and “Open check” action.

Feature core — Relevant existing checklist with stop details, unselected required confirmations, and a “Submit check” button.

Success/confirmation — Recorded check summary with stop, completion time, and “Return to route” action.

Opening or dismissing the alert must not mark the check complete. Submission remains disabled until all required confirmations are explicitly selected. One valid submission creates exactly one completion record.
- **Held constant (isolation check):** Same existing checklist content, required confirmations, submission rules, and completion criteria.
Same route assignment, stop data, driver eligibility, and rules determining when a check is due.
Same app build, except the B6 feature flag; same existing notifications and dispatcher access.
Same onboarding, training, CS support, and manager-facing experience.
Same metric definitions, completion window, event tracking, and Managers CSAT survey in both arms.
No prefill, auto-completion, checklist redesign, reminders, snooze, or step progress indicator.

## Hypothesis
> I believe that B6 Driver Alert Notifications for Frontline delivery driver who uses the app repeatedly to execute routes and record completed deliveries. will result in Complete each stop and record its outcome quickly, without unnecessary interaction at the doorstep., as measured by a +5 points (48% -> 53%) change in Log Compliance Checks within 28 days, covering four weekly cycles.. We will protect Managers CSAT throughout the test.

## Shipping criteria
> We will **ship** if Log Compliance Checks improves by ≥ +5 points (48% -> 53%) at p < 0.05 (95%) and Managers CSAT does not reach Managers CSAT must not decline by more than 5 percentage points versus control, using the same survey and scoring method. after 28 days, covering four weekly cycles..
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 28 days, covering four weekly cycles., no results reviewed before this date.
