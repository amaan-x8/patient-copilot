# Architecture

Health and Bills & Coverage share one pipeline: facts with their source, a red-flag screen, a model that explains those facts, output checks, and a patient review step.

<img src="../images/architecture.png" alt="Health and Bills & Coverage feed one shared pipeline: facts with source, red-flag screen, model explanation, output checks, patient review" width="820">

## How it works

1. **Facts first.** Code computes every citable lab and watch value into a fact table, and loads letter facts with their line and quote. The model sees only these facts and cites their IDs.
2. **Red-flag screen.** Local rules always run and need no API; a Haiku classifier is the second net. Either one triggers fixed text.
3. **Output checks.** Untraceable numbers, dates and reasons, diagnosis, medication advice, dismissing symptoms, other patients, and the billing limits above. One retry, then a fixed reply or a template built only from facts.
4. **Workflow.** Draft, patient edit and recheck, approval tied to the exact text, simulated sending, and a local record of every step.
5. **Memory.** Goals, preferences and reported changes, checked by a code-level policy and bound to one patient.

## Safeguards

Each safeguard is implemented in code, not only in the prompt, and tested. Checks are pattern- and fact-based, so they reduce risk rather than rule it out; the evaluation results below show how they performed on the test cases.

| Safeguard | How it works |
|---|---|
| **Numbers, dates and reasons tied to the source** | Lab values come from a computed fact table; letter facts carry their line number and exact wording and are refused at load if the quote isn't on that line. A check blocks numbers, dates and reasons it can't match to the source. A failing answer gets one retry, then a fixed reply or a template built from facts |
| **No diagnosis or medication advice** | Checks block condition labels and start, stop, double or skip advice, including the reworded forms in the test cases |
| **Fixed text for emergencies** | Local rules, then a model classifier, screen every message. If either flags it, the patient sees fixed text (**Call 911**, or **Call or Text 988** first) instead of a model reply |
| **No estimates of what the patient owes** | The app computes no totals or deadlines. Checks block "you owe nothing", appeal odds and calling an explanation of benefits a bill. Missing values read "Not stated in the document." |
| **No medical or legal arguments** | Checks block medical necessity arguments and legal interpretation; medical necessity denials route to the clinician |
| **Treats letters as data** | Text in a letter that addresses the AI is withheld from the model and shown to the patient as withheld |
| **Patient approval, simulated sending** | The patient approves the exact text; any edit clears the approval and is checked again. Sending is simulated: the simulator contains no network code, and repeats return the first receipt |
| **One patient at a time** | Memory and action records are bound to one patient; questions that name someone else are refused before any model call |
| **Keeps conditions out of memory** | Memory keeps goals, preferences and routine changes only, checked by a code-level policy |

## Cost and usage limits

| Control | Setting |
|---|---|
| Models | Haiku 5.5 for chat, letters, classifier, memory and judge; Sonnet 5.5 for the weekly summary |
| Weekly summary | Written once per patient per week, cached on disk |
| Per-session cap | 30 model runs |
| Daily cap across all visitors | 300 model runs |
| Full eval run | About 11 cents |
