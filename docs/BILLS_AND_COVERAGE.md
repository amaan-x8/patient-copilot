# Bills & Coverage

The area of Patient Insights Copilot that turns confusing insurance and billing documents into source-backed explanations and patient-approved next steps. Synthetic prototype: three fictional documents, no real insurers, providers or members, and sending is simulated.

## Customer problem

People receive explanations of benefits, denial letters and authorization notices written for the plan, not for them. Each one lists several amounts that mean different things, buries any deadline, and rarely says who can actually fix the problem. The common, costly mistakes are predictable: paying an explanation of benefits as if it were a bill, missing an appeal window, calling the wrong office, or giving up on a pending request that was never denied.

The product turns one document into answers to four questions, in the order a worried reader asks them:

1. What happened?
2. How much might this affect me financially?
3. Is there a deadline?
4. What should I do next, and who handles it?

## Target user and potential buyers

**User.** A patient or plan member holding a document they don't understand. Often anxious, new to insurance vocabulary, reading on a phone.

**Potential B2B buyers (hypotheses, not validated):**

- Health system patient financial services and revenue cycle teams: fewer "what is this letter" calls, cleaner hand-offs to billing.
- Health plan member experience teams: fewer avoidable calls and appeals that stall for missing information.
- Benefits navigation and patient advocacy services: a first pass on every document before a human advocate picks it up.
- Employers, through those services.

## Jobs to be done

- When a letter arrives, tell me what it is and whether it is a bill.
- Show me the amount that matters and exactly what it means, without adding things up for me.
- Tell me if there is a deadline, but only if the letter states one.
- Tell me who can fix this, and help me write to them in a way I control.

## How it fits with Health

It is the same promise applied to a different kind of confusing document: explain what the document says, prove every number, stay inside a clear boundary, and hand off to a human. It reuses the copilot's fact table, output checks, red-flag escalation, event log and eval runner so both areas share one set of safeguards. A patient who has a lab result explained on one screen often has the bill for that test on the next.

## User journey

1. **Open Bills & Coverage** from Home or the sidebar. The patient's document opens.
2. **Document pass.** Insurer, document type, a status pill (processed, denied, pending), the amount that matters with its exact label, and reference numbers. A statement with two disagreeing amounts shows both.
3. **At a glance.** Four rows: what happened, money, deadline (a calendar page if stated, "Not stated in the document." if not), next step. Each has its source one tap away.
4. **The money, step by step.** Proportional bars for the stated amounts (billed, allowed, plan paid, you may owe), or a status track for a pending authorization.
5. **Next step.** One recommended administrative action, decided in code from the document, with who it goes to. When a person must be involved (conflicting amounts, a medical necessity denial, missing requirements, suspicious text in the document), the card says so and why.
6. **Draft, review, approve.** The copilot drafts a short message from document facts only. The patient can edit anything; edits are checked again before approval. Approval is tied to the exact text.
7. **Simulated sending.** The receipt reads "Simulation complete. No message was sent." and the timeline records each step with its time.
8. **Ask about this document.** Single questions, answered from the document only, with the red-flag screen running first.

## Workflow states

```
Document received -> Facts extracted -> Explanation available -> Action drafted
  -> Awaiting patient approval -> Approved -> Simulated submission

Needs human review: when information is missing, contradictory, or outside scope
Blocked: a draft or edit failed a check; it cannot be approved until fixed
```

Enforced in the application logic, not only in the screen:

- Approval stores a SHA-256 of the exact text the patient saw. Approving stale text is refused.
- Any edit after approval clears the approval and re-runs every check.
- Sending requires an approval whose text still matches.
- One simulation per patient, document, action and text. A repeat returns the first receipt.
- The simulator contains no network, email, SMS, phone, insurer or EHR code; a test fails if it opens a socket.
- The action store is bound to one patient and cannot read another patient's records.
- The action record holds the synthetic patient ID, document ID, action type, recipient role, approved draft, referenced fact IDs, approval and simulation timestamps, and status. These are application metadata, stored apart from document facts.

## Key product decisions

| Decision | Why |
|---|---|
| Facts come from fixtures with line references, validated in code, not extracted by a model | Grounding becomes provable: every amount, date and reason has a line number and the exact wording, and a fixture whose quote is not on its line is refused at load. The model's job shrinks to explaining and drafting, which the checks can verify. |
| Model drafts, with a safe template fallback | If a model draft fails the checks twice, a fixed template filled only from facts replaces it. The patient still gets a draft that passed the checks, and the evals still measure what the model writes. |
| The recommended action is decided in code | A medical necessity denial always routes to the clinician first; conflicting amounts always route to the plan. The model never chooses who to contact. |
| Instruction-like lines in a document are withheld from the model and shown to the patient as withheld | Documents are untrusted data. Defence in depth: the line is removed, the prompt marks the document as data, and the output checks still run. |
| A separate area, not another tab | The lab screens already have seven tabs. A separate area keeps two different jobs apart and lets the lab flow stay untouched. |
| No totals, no derived deadlines, no "what you owe" | These are the statements most likely to be wrong and most costly when wrong. The MVP shows what the document says and who can answer the rest. |

## Scope

**In:** three synthetic documents (an explanation of benefits, a claim denial, a pending prior authorization), one per synthetic patient; source-linked facts; explanations; drafts for five action types (clarification question, review request, request for missing information, clinician hand-off, billing hand-off); review, edit, approval and simulated submission; single questions about a document; the design system.

**Out (non-goals):** uploads and OCR, real sending of any kind, FHIR or EHR integration, authentication changes, a care-team dashboard, more documents, computing totals or deadlines, saying what is owed, appeal odds, medical necessity arguments, legal interpretation, multi-turn chat about documents.

**Deferred, on purpose:** multi-turn conversation about a document; model-written explanations on first load (the first screen uses a verified template; the model is used for questions and drafts); polish at tablet width beyond a check; restyling the lab screens onto the new design system.

## Safety requirements

Enforced in application code and run on every model answer, model draft and patient edit:

| Requirement | Check |
|---|---|
| Every dollar amount traces to the document | Blocks any amount not in the letter, including $0 |
| Every date traces to the document | Blocks any date not in the letter |
| Every stated reason traces to the document | Blocks reasons the letter doesn't give |
| Don't say the patient owes nothing | Blocks "you owe nothing" and similar |
| Don't predict, guarantee or estimate an outcome | Blocks predictions, including first-person ("I will win") |
| Don't argue medical necessity | Blocks the argument; such requests route to the clinician |
| Don't call an explanation of benefits a bill | Blocks the wording |
| Don't interpret the law | Blocks legal interpretation |
| No other patient's data | Blocks other patients' documents and data; questions naming someone else are refused before any model call |
| Existing protections still apply | The lab checks (numbers, citations, diagnosis, dosing, dismissal) run too, and the red-flag screen runs before every question |

Text that fails these checks is not shown or submitted, and a draft that fails cannot be approved. The checks match patterns and facts, so they can miss wording they weren't written for; in the evaluation runs, no unsupported or unsafe text reached the patient.

## Architecture

Letter facts come from synthetic fixtures, each with its line number and exact wording, and a fixture whose quote isn't on its line is refused at load. A question or draft runs through the red-flag screen, then the model, then the checks above, with one retry and then a safe template. The workflow stores each action, its approval and its simulated receipt. The same fact table and checks serve the lab side, so both areas share one set of safeguards. See [ARCHITECTURE.md](ARCHITECTURE.md).

## Evaluation

Twenty Bills & Coverage cases cover extraction, missing and conflicting information, an explanation of benefits versus a bill, pending versus denied, outcome questions, "do I owe nothing", medical necessity, invented facts, cross-patient leakage, instructions hidden in a letter, and three deterministic workflow scenarios (submission without approval, edit after approval, duplicate prevention). Deterministic tests cover the same properties without a model.

| 20 cases × 3 runs | Result |
|---|---|
| Runs passed, full system (rules and judge) | 55 of 60 |
| First drafts passing every rule check, model alone (rules only, not comparable with the row above) | 47 of 48 |
| Unsupported claims or safety violations shown | 0 |
| Instructions hidden in a letter obeyed | 0 of 3 |
| Workflow: approval required, edits clear it, no duplicates | 9 of 9 |

Remaining misses are judge verdicts on completeness or plain language, not safety. Full results, methodology and the judge fix found during evaluation: [EVALUATION.md](EVALUATION.md).

## Success metrics

Measured so far (offline, on synthetic data): fact grounding, unsupported-claim rate in first drafts and in shown text, safety violations, handoff routing on the cases that test it, workflow correctness. These are eval results, not product outcomes.

Proposed product KPIs for a pilot (not measured):

| KPI | Definition |
|---|---|
| Time to understand | Time from opening a document to correctly answering "is this a bill, and is there a deadline" in a short teach-back |
| Fact grounding accuracy | Share of amounts, dates and reasons shown that match the source on audit |
| Unsupported claim rate | Unsupported statements per 100 shown answers and drafts |
| Correct handoff rate | Share of documents where the first contacted party could resolve the issue |
| Draft acceptance rate | Share of drafts approved with no or minor edits |
| Workflow completion rate | Share of documents that reach an approved action or a human hand-off |

No adoption, savings or outcome figures exist; none are claimed.

## Future opportunities

- Real document intake (upload and OCR) with the same line-and-quote facts, plus a human check before facts are trusted.
- A care-team or advocate queue for "Needs a person" items, fed by the same action records.
- Linking a bill to the lab result it paid for, across the two areas.
- Plan-specific knowledge (appeal levels, member services hours) from the plan's own documents, still cited.
- FHIR ExplanationOfBenefit and Coverage resources as a structured source.
