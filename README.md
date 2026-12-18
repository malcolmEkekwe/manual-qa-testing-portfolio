# Northstar Supply | Manual QA Engineering

**Malcolm Ekekwe · Manual Quality Engineering Portfolio**

Risk-based manual test design and exploratory quality assessment for a controlled e-commerce application, with repeatable specifications, reviewed browser observations, traceability and evidence-backed defect reporting.

**21 completed scenarios · 20 passed · 1 reproduced defect · 1 UX observation**

![Verified checkout totals at the inclusive free-shipping threshold](evidence/screenshots/M-08.png)

## Quality engineering capabilities

| Capability                 | Evidence                                                                                       |
| -------------------------- | ---------------------------------------------------------------------------------------------- |
| Test planning              | Scope, environment, risk priorities, entry/exit criteria and triage                            |
| Test analysis and design   | Equivalence classes, boundaries, decision tables and state transitions                         |
| Manual test specifications | 21 human-executable cases with independent expected results                                    |
| Guided browser execution   | Reviewed expected vs observed results and selected screenshots                                 |
| Exploratory testing        | Four charters spanning pricing, inventory consistency, keyboard and mobile                     |
| Defect reporting           | Reproducible steps, impact, severity, priority, traceability, evidence and acceptance criteria |
| Cross-browser diagnosis    | Keyboard focus finding reproduced in Chromium and Firefox                                      |
| Responsive testing         | 320×720 viewport with reachable checkout and no horizontal overflow                            |

## Execution summary

| Measure                   |     Result |
| ------------------------- | ---------: |
| Scenarios executed        |         21 |
| Passed                    |         20 |
| Failed                    |          1 |
| Blocked                   |          0 |
| P0 business-flow cases    | All passed |
| Confirmed defect          |          1 |
| Additional UX observation |          1 |

Verdicts reflect reviewed browser observations from a guided, browser-assisted walkthrough, independently of the automated regression suite. The [raw observations](evidence/observations.json), screenshots and reproduction records provide the supporting evidence.

### Findings

| ID     | Finding                                                                                | Classification         | Priority |
| ------ | -------------------------------------------------------------------------------------- | ---------------------- | -------- |
| MQ-001 | Keyboard focus lost after cart quantity update; reproduced in Chromium and Firefox     | Medium-severity defect | P1       |
| MQ-002 | Catalogue add action remains enabled at stock ceiling; backend rejects excess quantity | UX observation         | P2       |

[Read detailed findings and evidence](docs/findings.md).

## Test artifacts

| Artifact                                                                   | Purpose                                                 |
| -------------------------------------------------------------------------- | ------------------------------------------------------- |
| [Test plan](docs/test-plan.md)                                             | Risk-based scope, test approach and completion criteria |
| [Test design techniques](docs/test-design.md)                              | Boundary, equivalence, decision and state models        |
| [Test cases](docs/test-cases.md) · [CSV](docs/test-cases.csv)              | Reproducible manual procedures and expected outcomes    |
| [Execution results](docs/execution-log.md) · [CSV](docs/execution-log.csv) | Expected vs observed outcomes and verdicts              |
| [Traceability matrix](docs/traceability.md)                                | Requirement-to-case mapping and result                  |
| [Exploratory charters](docs/exploratory-charters.md)                       | Investigation missions and findings                     |
| [Findings and triage](docs/findings.md)                                    | Defect and UX observation with evidence                 |
| [Raw observations](evidence/observations.json)                             | Recorded browser state                                  |
| [Focus reproduction](evidence/focus-reproduction.json)                     | Cross-browser repeatability                             |
| [Screenshots](evidence/screenshots/)                                       | Visual evidence from selected workflows                 |

## Reproduce the application and cases

The application under test is the original Northstar Supply fixture in the [Playwright TypeScript quality framework](https://github.com/malcolmEkekwe/playwright-typescript-framework). Its deterministic product catalogue and synthetic sessions allow repeatable manual checks.

```sh
git clone https://github.com/malcolmEkekwe/playwright-typescript-framework.git
cd playwright-typescript-framework
npm ci
npm start
```

Open http://127.0.0.1:4173 and sign in using the documented synthetic credentials: `shopper@example.test` / `DemoPass!24`. Use the [test case specification](docs/test-cases.md), configure the specified browser/viewport, and prepare each case's stated preconditions.

The manual case study complements the [automated framework](https://github.com/malcolmEkekwe/playwright-typescript-framework), whose hosted CI matrix verifies API, Chromium, Firefox, WebKit and mobile projects.
