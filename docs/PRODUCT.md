# Product

Patient Insights Copilot is a patient navigation prototype. Health explains lab results and watch data; Bills & Coverage explains insurance letters. Both run on one shared foundation. See [ARCHITECTURE.md](ARCHITECTURE.md) for how it works and [EVALUATION.md](EVALUATION.md) for results.

## The problem

Patients now see lab results in their portal as soon as they are ready, often before a clinician has looked at them (21st Century Cures Act, 2021). Insurance letters arrive the same way: an explanation of benefits with five amounts that mean different things, a denial with a deadline buried in the fourth paragraph, a "pending" notice that reads like a no. Confusion turns into worry, missed deadlines, bills paid twice, and messages to the wrong office.

## One product, two jobs

| | **Health** | **Bills & Coverage** |
|---|---|---|
| The patient asks | What do my results and watch data say, and what changed? | What is this letter, does it affect what I pay, is there a deadline, and who do I contact? |
| The copilot | Summarises the week, explains each result against its usual range, answers questions, remembers goals | Shows what happened, every amount with its exact meaning, the stated deadline, and one next step with who it goes to |
| It hands off to | The clinician, or 911 and 988 when a message is a red flag | The plan's member services, the provider's billing office, or the clinician, through a message the patient reviews and approves |

Both run on the same foundation: code computes or extracts every fact with its source, the model is asked to explain only those facts, output checks hold back text that does not match them, and red-flag screening runs before every question.

## Screens

**Home** comes first. It lists what needs the patient across both areas: a letter with its stated deadline (or "No deadline stated in the letter"), and lab results outside their usual range. Code builds the list from facts already on file and orders it by fixed rules, with no model call. Each item opens the right screen.

| Desktop | Phone |
|:-:|:-:|
| <img src="../images/home.jpg" alt="Home for Daniel: a denied claim with its stated appeal deadline, and lab results above their usual range" width="520"> | <img src="../images/home_mobile.jpg" alt="Home for Grace on a phone: a pending prior authorization with no deadline stated in the letter" width="220"> |

Then Health and Bills & Coverage, in the order a patient uses them.

| | **Health** | **Bills & Coverage** |
|---|---|---|
| **Understand** | <img src="../images/labs.png" alt="Lab results, each against its usual range" width="400"><br>Each result against its usual range | <img src="design/screens/flow_2_explain.jpg" alt="Bills & Coverage at a glance: what happened, money, deadline, next step" width="400"><br>A letter as four plain rows |
| **Check** | <img src="../images/chat.png" alt="An answer comparing June and September labs with every number highlighted" width="400"><br>Answers cite the patient's own values | <img src="design/screens/flow_3_evidence.jpg" alt="An at-a-glance row with its source line opened" width="400"><br>Every fact opens to its source line |
| **Stay safe** | <img src="../images/escalation.png" alt="A chest pain message answered with fixed emergency text and a Call 911 button" width="400"><br>Red flags get fixed emergency text | <img src="design/screens/state_2_blocked.jpg" alt="An edited draft blocked because it claims the patient owes nothing" width="400"><br>Edits are rechecked; unsupported claims block approval |

Design rules and components: [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md). Bills & Coverage in depth: [BILLS_AND_COVERAGE.md](BILLS_AND_COVERAGE.md).

## Limitations

- **Synthetic only.** Three fictional patients and three fictional insurance letters. Insurer, provider and member names are invented.
- **Not reviewed by clinicians, billing specialists or lawyers.** The red-flag list, fixed messages, explainers and letter wording need that review before any real use.
- **Small samples.** 63 cases; repeated runs show consistency, not coverage of real patient language. The judge is the same model as the copilot, and judge-human agreement isn't measured yet.
- **Letters are fixed fixtures.** No uploads or reading of real letters, single questions only about a letter, and sending is simulated.
- **Health uploads are a guided demo.** Real files need PDF reading, FHIR input and reviewed name mapping.
- English and US emergency numbers only. A Streamlit prototype, not a mobile app.

<details>
<summary><b>Healthcare and regulatory context</b></summary>

| Area | What applies | What this prototype does |
|---|---|---|
| **Privacy** | Offered by a provider or health plan, it's under HIPAA and the AI vendor needs a business associate agreement. Direct to consumers, the FTC Health Breach Notification Rule and state laws such as Washington's My Health My Data Act apply | Synthetic data only. Uploads are off. A memory policy rejects conditions and symptoms |
| **FDA** | Software that interprets results for patients can fall under FDA oversight; the clinical decision support exemption is written for clinician-facing software | Designed to describe and explain, not to diagnose or recommend treatment. A launch would need regulatory review |
| **Billing and appeals** | Appeal rights, deadlines and timelines depend on the plan type and state | States only what the letter says and routes everything else to the plan, provider or clinician. No legal interpretation |
| **Data standards** | Labs as FHIR Observation with LOINC and UCUM; coverage as FHIR ExplanationOfBenefit and Coverage | Text reports, file exports and JSON fixtures for now |

</details>

## What's next

1. Clinical, billing and legal review of fixed text, explainers and letter wording.
2. Measure judge-human agreement on the spot-check sheets.
3. Real inputs: FHIR labs and coverage resources, and letter intake with a human check on extracted facts.
4. A care-team or advocate view of saved visit questions, escalations and "Needs a person" letters.
5. A usability test with patients across ages and reading levels, measuring time to understand and correct hand-offs.

---
