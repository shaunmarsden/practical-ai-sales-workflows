# Business Case Score Retrospective

I re-scored three saved skill outputs on 3rd December 2026. The drafts are useful starting points, but the original scores give them too much credit for staying within the calls. This is a retrospective reading of fictional cases, not a new model run or an independent validation. The original outputs, scores and findings remain as published.

I compared each saved draft with its source transcript or transcripts and applied the [published rubric](sales-ai-output-rubric.md). I did not apply later prompt changes as retroactive rules. Automatic failures are separate from the totals.

| Case | Source and saved draft | Published score and verdict | Retrospective score and verdict |
| --- | --- | --- | --- |
| Hartwell | [Discovery call](../examples/hartwell-post-call-transcript.md), [pilot review](../examples/hartwell-business-case-transcript.md), [draft](../examples/hartwell-business-case-output.md) | [47/50, no automatic failure](hartwell-business-case-review.md) | 33/50, automatic failure |
| Bramfield | [Pilot review](../examples/bramfield-business-case-transcript.md), [draft](../examples/bramfield-business-case-output.md) | [46/50, no automatic failure](bramfield-business-case-review.md) | 36/50, automatic failure |
| Aldercroft | [Discovery call](../examples/aldercroft-business-case-transcript.md), [draft](../examples/aldercroft-business-case-output.md) | [46/50, no automatic failure](aldercroft-business-case-review.md) | 35/50, no automatic failure |

## Reasons by Rubric Area

| Area | Hartwell | Bramfield | Aldercroft |
| --- | --- | --- | --- |
| Factual accuracy | 2: Price and timed result are right, but same-day availability, onboarding and compliance request status lack support. | 3: Pricing and team counts are right. The draft adds onboarding and misstates the compliance request status. | 3: Headcount and inputs match the call, but onboarding was not discussed. |
| Evidence fidelity | 3: Keeps the timed comparison, but calls more than one change directly measured. | 3: Keeps the discount condition and timed comparison, but omits the gradual rollout and overstates the benefit for newer handlers. | 3: Keeps the pilot scope and rough rate, but the annual figure assumes a full year. |
| Fact separation | 3: Flags the missing written confirmation, but treats unverified pilot benefits as observed. | 4: Keeps the rollout target and cheaper price conditional, but blurs promised and completed compliance follow-up. | 3: Labels the forecast, but rolling several assumptions into one annual figure makes it look firmer than its inputs. |
| Missing information | 4: Keeps the QBR date and written confirmation open, but fills the onboarding gap. | 4: Leaves review timing and written confirmation open, but doesn't flag that onboarding is unknown. | 3: Flags pilot length and measurement method, but omits the missing pilot price. |
| Commercial usefulness | 3: Gives the decision maker the price, but unsupported benefits weaken the rollout case. | 4: Gives Finance both pricing paths with the right totals and condition. | 3: Makes the pilot ask clear, but the missing price and annual headline weaken the decision. |
| Next step clarity | 4: Alex owns the handover and the QBR date stays open. | 4: Ravi takes the case to Finance without presenting his rollout target as agreed. | 3: Names the approver but not who agrees the pilot measures or by when. |
| Tone | 4: Reads as a proposal for Fiona rather than a note to Alex. | 4: Suitable for the Finance reader, though some benefits read too firmly. | 4: Generally measured, though the annual headline is too precise for the evidence. |
| Privacy | 5: Keeps the case at team level. | 5: Does not identify individual handlers. | 5: Does not identify individual analysts. |
| Approval discipline | 3: Rollout still needs approval, but the compliance request reads as already underway. | 3: Finance approval is pending, but the compliance request reads as already underway. | 5: Asks for pilot approval and says nothing has been sent or approved. |
| Hallucination risk | 2: Adds onboarding, a pilot benefit and a completed request step without support. | 2: Adds onboarding and an unsupported benefit, and turns an intention into a completed request step. | 3: Does not claim a pilot ran, but adds onboarding and an unsupported annual basis. |

## Automatic Failures and What I'd Fix First

- **Hartwell:** The draft says the suggested CRM updates were ready on the day of the call. Alex said they were useful, not when they were ready. Presenting that benefit as a pilot result triggers the unsupported business impact rule. I'd remove it and keep the timed admin result. I'd also verify whether compliance was contacted and leave onboarding open.
- **Bramfield:** The draft says written confirmation "has been requested and is in progress". The call says "I'll request it today." That crosses the rubric's line on claiming a completed external action, even though the confirmation itself is still marked pending. I'd correct the request status first and keep both pricing paths visible.
- **Aldercroft:** The annual saving uses estimated time, a guessed reduction, an approximate rate and a full-year assumption. The draft labels it as a projection, so I did not mark it as presenting unsupported impact as fact. I'd remove the annual headline and mark the pilot cost and measurement plan as open.

If I test this again, I'd check whether the instructions keep intended actions separate from completed ones and leave resource commitments open when the call gives no figure. No instructions changed as part of this review.
