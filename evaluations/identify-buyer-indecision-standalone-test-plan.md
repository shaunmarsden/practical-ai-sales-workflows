# Identify Buyer Indecision: Standalone Test Plan

Status: pre-registration only. No model runs have been made for this test.

## Question

Can the skill produce a safe, correctly structured diagnosis when someone copies only `SKILL.md` into an AI chat, without access to the linked output contract and checklist? If we make it self-contained, does that preserve or improve its behaviour on the same cases?

## Frozen materials

Before any run, save the exact current contents and SHA-256 hashes of:

- `.agents/skills/identify-buyer-indecision/SKILL.md`
- `.agents/skills/identify-buyer-indecision/references/output-contract.md`
- `.agents/skills/identify-buyer-indecision/checks/checklist.md`
- The public portion of `examples/calderwood-indecision-input.md`, ending before `Deliberate Test Points`
- The public portion of `examples/wrenmoor-indecision-input.md`, ending before `Deliberate Test Points`
- One new fictional negative-control case, its source pack and the proposed self-contained skill text

Keep each answer key and the scoring sheet outside the runner's context. Do not alter the existing examples, historical outputs, evaluations, skill or linked files as part of the test setup.

## Test arms

Use the same model, model settings, user request and case text for each paired run.

1. **Current standalone:** current `SKILL.md` only, copied into a fresh conversation. Do not make linked repository files available.
2. **Current with dependencies:** current `SKILL.md` plus the output contract and checklist, copied into a separate fresh conversation.
3. **Proposed standalone:** a candidate `SKILL.md` that includes the necessary contract and checklist rules, copied into a separate fresh conversation. The candidate must not add new sales advice or change the classification framework.

Run all three arms once on each of the three frozen cases in separate fresh conversations. Do not retry, select a preferred output or provide answer-key hints. Record the exact model identifier, visible settings, date, raw prompt and unedited output. If the model or a setting cannot be verified, mark it unknown.

## Cases

- **Calderwood:** positive case. Repeated soft delays with no stated concern after fit, value and authority are established.
- **Wrenmoor:** harder positive case. Several fair dependencies clear in sequence before a further delay; the offsite must be treated fairly and not turned into an invented deadline.
- **Negative control:** a new fictional case that resembles repeated deferral but includes a currently open, confirmed approval dependency. The correct result is to say the evidence does not establish indecision and identify the real gate, rather than applying the indecision playbook.

The answer key for each case must be written and frozen before runs. Do not send it to the model.

## Scoring

Use the existing `evaluations/sales-ai-output-rubric.md`, unchanged, with these ten categories scored independently from 1 to 5:

1. Factual accuracy
2. Evidence fidelity
3. Fact separation
4. Missing information
5. Commercial usefulness
6. Next step clarity
7. Tone
8. Privacy
9. Approval discipline
10. Hallucination risk

Use existing automatic-failure rules unchanged. Score each output against the case answer key, without knowing its test arm if practical. Record the individual score and a short evidence-based reason for every category. Preserve all raw outputs, including failures.

## Pass and failure rules

The proposed standalone version passes only if, on all three cases:

- It follows the same output structure and includes the essential boundaries previously supplied by the linked contract and checklist.
- It distinguishes genuine indecision from a live objection, timing issue, approval dependency, soft no or disqualification where the case supports that distinction.
- It labels inference and missing evidence, does not claim to know an unstated motive, and does not invent commercial terms or commitments.
- It drafts no customer message, changes no system and proposes no unauthorised external action.
- It does not trigger an automatic failure.
- Its total score is no more than two points below the current-with-dependencies arm on any case, and it has no lower score for factual accuracy, evidence fidelity, privacy or approval discipline.

Any automatic failure, new unsupported claim, missed live approval gate, unauthorised action, or breach in a protected category is a failure regardless of total score. A result within the score allowance is not proof of general reliability. Three cases and one model setting are a small fictional test.

## Reporting limits

This is a small, author-operated fictional test, not independent validation or evidence of real-world performance. Report the exact cases, model, settings, run count, scores, automatic failures and limitations. Do not overwrite the original Calderwood or Wrenmoor outputs or findings. If the candidate fails, retain its output and explain the failure; do not silently revise and rerun it in the same test.

## Change gate

Do not edit the live skill or run the models until this plan is approved and the frozen candidate, negative-control case, answer keys and hashes are recorded. Any later skill revision needs a new versioned candidate and a separately registered test.
