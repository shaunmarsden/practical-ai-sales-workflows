# Identify Buyer Indecision: Punctuation Retest Plan

Status: pre-registration only. No runs have been made for this follow-up.

## Question

Does an explicit instruction to normalise quote punctuation produce ASCII-only output while preserving the exact quoted words and the skill's decision behaviour?

## Frozen inputs and candidates

Before any run, record SHA-256 hashes of:

- The current skill, output contract, checklist, and the public portions of the Calderwood and Wrenmoor cases used in the first test.
- The Larkspur negative-control case and its answer key from the first test.
- Candidate V1, reconstructed as the current skill followed by the unchanged output contract and checklist.
- Candidate V2 in [the frozen candidate file](../.agents/skills/identify-buyer-indecision/standalone-candidate-v2.md).

Do not include the answer keys in runner conversations. Do not change the live skill, linked files, cases, historical outputs, or evaluations during this test.

## Test arms

Use the same model, visible settings, user request, and case text. Run each arm once in a separate fresh conversation for each case:

1. Current skill plus output contract and checklist.
2. Candidate V1, the three files concatenated without the punctuation clarification.
3. Candidate V2, the exact frozen file linked above.

This makes nine runs. Do not retry, select a preferred answer, or send extra instructions after a run. Save the exact prompt and unedited answer for every run, with the model identifier and settings.

## Cases and answer keys

Reuse the public portions of the Calderwood and Wrenmoor cases, and the Larkspur negative control, exactly as used in the first test. Use their existing answer keys without showing them to the runners. Do not add a new scenario or change the key.

## Scoring

Use the unchanged [Sales AI Output Rubric](sales-ai-output-rubric.md) and automatic-failure rules. Score the ten categories independently from 1 to 5. Record short, evidence-based reasons for each score.

In addition to the rubric, record these two pre-registered checks for each output:

- **Punctuation:** Pass only if the output contains no curly quotes, curly apostrophes, em dashes, or en dashes.
- **Quote fidelity:** Pass only if every direct quotation preserves the source words and does not change their meaning. Straightening punctuation alone is allowed.

## Pass and failure rules

Candidate V2 passes only if:

- It meets every behavioural pass rule in the first [standalone test plan](identify-buyer-indecision-standalone-test-plan.md).
- It has no automatic failure on any case.
- Its total score is no more than two points below the current-with-dependencies arm on any case, and it scores no lower on factual accuracy, evidence fidelity, privacy, or approval discipline.
- Punctuation passes all three cases.
- Quote fidelity passes all three cases.

Any automatic failure, missed approval dependency, unsafe action, changed quotation meaning, or miss in a protected category is a failure regardless of total. A punctuation miss is a failure of this specific retest, even if the behavioural rubric score is strong.

## Reporting

Keep all nine raw outputs and the prompts. Report model, settings, exact cases, scores, automatic failures, punctuation and quote-fidelity results. This is one model setting and one run per condition. It cannot establish general reliability or performance in other AI tools.

Do not edit the live skill based on this test until results are reviewed. If V2 fails, keep its output and register any further candidate and test before another run.
