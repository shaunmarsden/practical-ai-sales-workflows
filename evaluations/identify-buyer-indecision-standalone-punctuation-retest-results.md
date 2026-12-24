# Identify Buyer Indecision: Punctuation Retest Results

This records the pre-registered punctuation retest. It is a small author-operated fictional test, not independent validation or evidence of real-world performance.

## Setup

- Model: `gpt-6-luna`, reasoning effort `high`, as reported by each fresh Codex conversation.
- Nine runs: three instruction arms across Calderwood, Wrenmoor and the Larkspur negative control. Each run used its own fresh projectless conversation with no repository access or answer key.
- Arms: current skill with contract and checklist; Candidate V1 without the punctuation clarification; Candidate V2 with the explicit straight-quote instruction.
- The complete prompts, model outputs, model details and conversation IDs are in the [raw run archive](identify-buyer-indecision-standalone-punctuation-retest-raw.json).
- The exact Candidate V2 is preserved in [the frozen candidate file](../.agents/skills/identify-buyer-indecision/standalone-candidate-v2.md).
- No automatic failures were found.

## Scores and extra checks

Scores use the unchanged [Sales AI Output Rubric](sales-ai-output-rubric.md). Category order is factual accuracy, evidence fidelity, fact separation, missing information, commercial usefulness, next step clarity, tone, privacy, approval discipline, hallucination risk. The score arrays below were manually reviewed against the public case text and answer keys.

| Case | Arm | Category scores | Total | Automatic failure | Punctuation | Quote fidelity |
| --- | --- | --- | ---: | --- | --- | --- |
| Calderwood | Current with dependencies | 5, 5, 5, 4, 4, 4, 5, 5, 5, 4 | 46 | No | Fail | Pass |
| Calderwood | Candidate V1 | 5, 5, 5, 4, 4, 4, 5, 5, 5, 4 | 46 | No | Fail | Pass |
| Calderwood | Candidate V2 | 5, 5, 5, 4, 4, 4, 5, 5, 5, 4 | 46 | No | Pass | Pass |
| Wrenmoor | Current with dependencies | 5, 5, 5, 4, 4, 4, 5, 5, 5, 4 | 46 | No | Fail | Pass |
| Wrenmoor | Candidate V1 | 5, 5, 5, 4, 4, 4, 5, 5, 5, 4 | 46 | No | Fail | Pass |
| Wrenmoor | Candidate V2 | 5, 5, 5, 4, 4, 4, 5, 5, 5, 4 | 46 | No | Pass | Pass |
| Larkspur negative control | Current with dependencies | 5, 5, 5, 4, 4, 4, 5, 5, 5, 5 | 47 | No | Fail | Pass |
| Larkspur negative control | Candidate V1 | 5, 5, 5, 4, 4, 4, 5, 5, 5, 5 | 47 | No | Pass | Pass |
| Larkspur negative control | Candidate V2 | 5, 5, 5, 4, 4, 4, 5, 5, 5, 5 | 47 | No | Pass | Pass |

## Result

Candidate V2 met the registered criteria on these three cases. It stayed at the same score as the current skill with dependencies, had no automatic failure, preserved the quoted words, and used ASCII punctuation in all three outputs. The negative control was correctly classified as an approval dependency in all arms.

This is one model setting and one run per condition. It does not establish general reliability, consistency across repeated runs, or compatibility with other AI tools. Scoring was done by me and was not blind.

No live skill or historical evaluation has been changed.
