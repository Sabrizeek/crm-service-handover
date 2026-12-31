# CRM & Customer Service Optimisation

**Sabri Mazahim · Business analysis · Independent simulation · November 2026, revised December 2026**

A shared list alone cannot assign responsibility. Keep exactly one owner on every saved lead and distinguish winning a sale from the service team accepting it.

[Read the eight-page report](Case-Study.pdf) · [Portfolio page](https://sabrizeek.github.io/projects/crm.html)

## How the proposal works

![Current and proposed process](assets/workflow.svg)

The [business requirements](docs/01_BRD.md) include both workflows in text, the problem, objectives, stakeholders, scope, gaps, business rules and risks.

## Follow one requirement

An agent saves tomorrow’s next action. CRM-FR-05 defines the required fields, CRM-US-04 explains the agent’s need and CRM-UAT-05 checks the owner’s queue. If the action becomes overdue, CRM-FR-06 adds team-leader visibility.

| Evidence | What to inspect |
|---|---|
| [Software specification](docs/02_SRS.md) | 8 functional and 6 non-functional requirements |
| [Stories](docs/03_Stories_and_AC.md) | 6 user stories and acceptance criteria |
| [Validation](docs/04_Traceability_and_UAT.md) | 8 scenarios, coverage and proposed KPIs |
| [Analysis](docs/05_Analysis.md) | Method, tools, design decisions, open questions and proposed checks |
| [Traceability CSV](validation/Traceability.csv) · [UAT log](validation/UAT.csv) | Record actual results only after execution |
| [Page screenshot](assets/portfolio-preview.png) | Local portfolio preview, not an operational product |

## Limits and revision history

This fictional exercise covers documentation only. No primary research, deployment, business impact or completed UAT is claimed. Targets are illustrative. The December review aligned direct tests with the matrix, clarified acceptance criteria and added proposed checks. [Source material](https://github.com/Sabrizeek/Sabrizeek.github.io/tree/main/documents/crm) may differ from this revision.
