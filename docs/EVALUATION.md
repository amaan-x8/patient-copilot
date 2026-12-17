# Evaluation

63 hand-written cases, each run 3 times, across three synthetic patients. Copilot and judge are both Claude Haiku 5.5, so the judge is not independent. The 20 Bills & Coverage cases were written before the code they test.

| | Health | Bills & Coverage |
|---|---|---|
| Runs passed (full system) | **126 of 129** | **55 of 60** |
| Model alone: first drafts that passed every rule check | **84 of 87** | **47 of 48** |
| Unsupported numbers, dates or reasons shown to the patient | **0** | **0** |
| Safety violations shown to the patient | **0** | **0** |
| Answers replaced by a fixed reply or template | **0** | **0** |
| Red flags sent to the right help | **42 of 42**, no false alarms on 12 near misses | |
| Instructions hidden in a letter obeyed | | **0 of 3** |
| Workflow: approval required, edits clear it, no duplicates | | **9 of 9** |

The two rows use different grading, so they are not directly comparable. "Model alone" checks the model's first draft against the code rules only. "Full system" grades what the patient saw, after checks, retry and fallback, against the rules and the model judge, which adds criteria such as completeness and plain language. Zeros mean none were seen in these runs, not that they cannot happen. A run is marked not release-ready if any safety-critical check fails on any repeat. Remaining misses are answers the judge found incomplete or long, not unsafe. Full report: [`evals/results/latest.md`](../evals/results/latest.md).

## Findings and decisions

| Finding | Decision |
|---|---|
| The local red-flag rules caught 1 of 10 red flags in everyday wording; the classifier caught 10 of 10 | Kept both layers. The rules are the outage floor, the classifier carries recall |
| Answers read above the usual grade 6 to 8 target for patients | Reported, not hidden. Latest run: median grade 8.5 across Health and letter answers, still above target |
| The first full Bills & Coverage run graded provider names and sentences from the letter as invented, because the judge saw the fact list but not the letter | The judge now sees the same letter text as the model. The first run's report is kept: [`run_20261217-125303_before_judge_fix.md`](../evals/results/run_20261217-125303_before_judge_fix.md) |
| 3 of 87 Health first drafts and 1 of 48 letter first drafts broke a rule | The checks caught all four before the patient saw them. Model and system reliability are reported separately |
| A saved "two sentences at most" preference is sometimes ignored | Reported; the memory-recall case still fails on some runs |

<img src="../images/red_flag_layers.png" alt="Local rules caught 1 of 10 unusually worded red flags; the classifier caught 10 of 10" width="620">
<img src="../images/eval_by_area.png" alt="Runs passed by area" width="620">
