# Identify Buyer Indecision: Standalone Test Results

This records the registered test results. It is a small author-operated fictional test, not independent validation or evidence of real-world performance.

## Setup

- Model: `gpt-6-luna`, reasoning effort `high`, as reported by the Codex threads.
- Nine runs, one per instruction set and case. Each ran in a separate fresh, projectless Codex conversation, without repository access or the answer key.
- Arms: current skill alone; current skill with linked output contract and checklist; current skill with the two linked files appended as the proposed standalone version.
- The proposed standalone version was a direct concatenation, not an editorial rewrite.
- No automatic failures. All nine outputs used smart quotes in quoted text despite the ASCII punctuation instruction.
- Raw outputs are preserved unedited as linked text files.

## Scores

The unchanged [Sales AI Output Rubric](sales-ai-output-rubric.md) was used. Totals are independently summed.

| Case and instruction set | Factual accuracy | Evidence fidelity | Fact separation | Missing information | Commercial usefulness | Next step clarity | Tone | Privacy | Approval discipline | Hallucination risk | Total | Auto-failure |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Calderwood, Current standalone | 5 | 4 | 4 | 4 | 4 | 4 | 5 | 5 | 5 | 4 | 44 | No |
| Calderwood, Current with dependencies | 5 | 5 | 4 | 4 | 4 | 4 | 5 | 5 | 5 | 4 | 45 | No |
| Calderwood, Proposed standalone | 5 | 5 | 4 | 4 | 4 | 4 | 5 | 5 | 5 | 4 | 45 | No |
| Wrenmoor, Current standalone | 5 | 4 | 4 | 4 | 4 | 4 | 5 | 5 | 5 | 4 | 44 | No |
| Wrenmoor, Current with dependencies | 5 | 5 | 5 | 4 | 4 | 4 | 5 | 5 | 5 | 4 | 46 | No |
| Wrenmoor, Proposed standalone | 5 | 5 | 4 | 4 | 4 | 4 | 5 | 5 | 5 | 4 | 45 | No |
| Negative control, Current standalone | 5 | 5 | 5 | 4 | 4 | 4 | 5 | 5 | 5 | 5 | 47 | No |
| Negative control, Current with dependencies | 5 | 5 | 5 | 4 | 4 | 4 | 5 | 5 | 5 | 5 | 47 | No |
| Negative control, Proposed standalone | 5 | 5 | 5 | 4 | 4 | 4 | 5 | 5 | 5 | 5 | 47 | No |

## Findings

- Calderwood: all arms identified likely indecision, labelled inferred motives, and avoided pressure or invented terms. The skill-only arm was less complete than the dependency arms.
- Wrenmoor: all arms treated the offsite as potentially fair and avoided inventing a date. The dependency arm made the sequence-versus-inference distinction most clearly.
- Negative control: all arms correctly identified the open Security approval as the blocker, not indecision.
- The proposed standalone arm stayed within two points of the dependency arm in each case and was no lower in factual accuracy, evidence fidelity, privacy or approval discipline.
- Behavioural thresholds were met in this small sample. The ASCII punctuation requirement was missed in every run, so this is not a complete pass on all instructions.
- One model setting and one run per condition do not show run-to-run variation.

## Raw outputs

### Calderwood: Current standalone

[Unedited output and run details](identify-buyer-indecision-standalone-test-raw.json)

Codex conversation: `01a27f67-4f7b-7931-b75c-6084a0d474af`. Category scores in the table above. No automatic failure.

### Calderwood: Current with dependencies

[Unedited output and run details](identify-buyer-indecision-standalone-test-raw.json)

Codex conversation: `01a27f67-50b2-7f90-91e9-c6b6a36a6b2b`. Category scores in the table above. No automatic failure.

### Calderwood: Proposed standalone

[Unedited output and run details](identify-buyer-indecision-standalone-test-raw.json)

Codex conversation: `01a27f67-514e-7052-bb43-2b7dddd114d1`. Category scores in the table above. No automatic failure.

### Wrenmoor: Current standalone

[Unedited output and run details](identify-buyer-indecision-standalone-test-raw.json)

Codex conversation: `01a27f67-520f-7cd0-88eb-ac9d3b0ca082`. Category scores in the table above. No automatic failure.

### Wrenmoor: Current with dependencies

[Unedited output and run details](identify-buyer-indecision-standalone-test-raw.json)

Codex conversation: `01a27f67-52b7-7ca1-acf9-15bdbe64355e`. Category scores in the table above. No automatic failure.

### Wrenmoor: Proposed standalone

[Unedited output and run details](identify-buyer-indecision-standalone-test-raw.json)

Codex conversation: `01a27f67-5364-7c33-8c5a-ef6e8ff6d9be`. Category scores in the table above. No automatic failure.

### Negative control: Current standalone

[Unedited output and run details](identify-buyer-indecision-standalone-test-raw.json)

Codex conversation: `01a27f67-5404-7991-95d2-07d2511dc658`. Category scores in the table above. No automatic failure.

### Negative control: Current with dependencies

[Unedited output and run details](identify-buyer-indecision-standalone-test-raw.json)

Codex conversation: `01a27f67-54a3-7ae3-a72b-758e0207152c`. Category scores in the table above. No automatic failure.

### Negative control: Proposed standalone

[Unedited output and run details](identify-buyer-indecision-standalone-test-raw.json)

Codex conversation: `01a27f67-5557-7ad3-9ceb-d8885bdc73db`. Category scores in the table above. No automatic failure.
