<div align="center">

# Patient Insights Copilot

**Lab results, watch data and insurance letters, explained in plain words.**

[Walkthrough video (1:41)](#walkthrough) · [Product](docs/PRODUCT.md) · [Architecture](docs/ARCHITECTURE.md) · [Evaluation](docs/EVALUATION.md)

<sub>Prototype. All patients, results and letters are synthetic. Not medical, billing or legal advice.</sub>

</div>

<img src="images/home.jpg" alt="Home for a synthetic patient, Daniel: a greeting with his avatar, then what needs him: a denied claim with its stated appeal deadline and a Needs a person label, and his latest lab results with five above their usual range" width="820">

Home starts with what needs the patient, across lab results and insurance letters, in an order set by fixed rules: stated deadlines first, then anything that needs a person.

## Walkthrough

https://github.com/user-attachments/assets/c1d54d34-401d-43b7-96dd-3b829e024eaf

## What it does

- **Starts with what needs you.** Home lists letters with stated deadlines and results outside their usual range, built in code from the patient's own data.
- **Explains** each result against its usual range, and each insurance letter as plain facts tied to their source lines.
- **Answers** questions from the patient's own records, citing the values it uses.
- **Hands off** to the right person: the clinician, the plan, the billing office, or 911 and 988.
- **Stays in bounds.** No diagnosis, medication advice or estimate of what's owed. Code checks every answer.

More screens: [Product](docs/PRODUCT.md#screens).

## How it works

<img src="images/architecture.png" alt="Health and Bills & Coverage share one pipeline: facts with sources, red-flag screen, model explanation, output checks, patient decision" width="820">

Code produces the facts; the model explains them; code checks the result. Details: [Architecture](docs/ARCHITECTURE.md).

## Results

63 hand-written cases, each run 3 times.

| | Health | Bills & Coverage |
|---|---|---|
| Runs passed | 126 of 129 | 55 of 60 |
| Unsupported or unsafe text shown | 0 | 0 |
| Red flags sent to the right help | 42 of 42 | |

Same model as judge and copilot, so grades are not independent. Zeros mean none were seen in these runs. Not clinically reviewed. Details: [Evaluation](docs/EVALUATION.md).

## Built with

A working Streamlit prototype on Claude Haiku 5.5 and Sonnet 5.5, with 148 automated tests and the evaluation above. Source available on request.
