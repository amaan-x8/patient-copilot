# Changelog

## 2.1.0: Home

### Added

- **Home**, the new first screen. It lists what needs the person across Health and Bills & Coverage: their insurance letter (with its stated deadline, or "No deadline stated in the letter") and lab results outside the usual range, each with buttons into the existing screens. Built in code from existing facts; no model call. Order is fixed by rule: stated deadlines first, then anything that needs a person, then lab results.
- One ask box that sends letter questions to the letter pipeline and everything else to the Health chat. Both run the red-flag screen first.
- "In progress": drafted messages and saved visit questions.
- A compact "Your week": the cached weekly summary and sleep and steps against last week. Goals, rings and tiles stay in Health.
- Category colours like a phone's health app (purple letters, red labs, indigo sleep, orange steps) on gradient app-style icons and labels, a gradient greeting card, raised cards, and a personal gradient avatar for each person on Home and in the sidebar. Status keeps its own worded pills.
- Area switcher: Home, Health, Bills & Coverage.
- 13 deterministic tests for the home list (order, missing deadlines, every number traced to a fact, routing, patient isolation).

The lab screens are unchanged: compared with 2.0.0, they match pixel for pixel.

## 2.0.0: Bills & Coverage

### Added

- **Bills & Coverage**, a second area that explains synthetic insurance documents (an explanation of benefits, a claim denial and a pending prior authorization, one per synthetic patient) and helps the patient act on them. The first screen answers: what happened, how much might this affect me, is there a deadline, what do I do next. See [docs/BILLS_AND_COVERAGE.md](docs/BILLS_AND_COVERAGE.md).
- Source-linked document facts. Every amount, date and reason carries its line number and exact wording, and fixtures whose quotes don't match their lines are refused at load.
- Coverage output checks: invented amounts and dates, unsupported reasons, "you owe nothing", outcome predictions, medical necessity arguments, legal interpretation, calling an explanation of benefits a bill, and other patients' documents. They run on model answers, model drafts and patient edits.
- An action workflow with patient review, editing, approval tied to the exact text, and a simulated submission with no network code. Includes duplicate prevention and a local audit record.
- A "Needs a person" state for conflicting amounts, medical necessity denials, unspecified requirements and instruction-like text inside a document.
- A design system, documented in [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md), with before and after screenshots.
- 20 coverage eval cases (written before the feature), 44 deterministic coverage tests, and workflow scenarios graded in code.
- The eval report now separates **model alone** (the first draft checked against the code rules) from the **full system** (what the patient saw after checks, retry and fallback, graded by rules and the judge; the two use different criteria), adds coverage grounding and safety metrics, and gates release readiness on safety-critical failures.

### Fixed during evaluation

- The coverage judge now sees the letter text, not only the fact list, so names and sentences on the letter are not graded as invented.

### Unchanged

- The lab flow: chat pipeline, prompts, red-flag screen, output checks, routes, fixtures and existing eval cases and expectations. The lab screen was pixel-compared with the previous release (largest difference 10 of 255 levels, from font antialiasing).
- Lab eval cases are judged with the same rubric as before; coverage cases use a separate addendum.

## 1.0.0

- Patient Insights Copilot: grounded, plain-language explanations of lab results and smartwatch data, red-flag escalation, per-patient memory, and an eval suite.
