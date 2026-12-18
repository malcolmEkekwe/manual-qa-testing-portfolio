# Manual quality engineering test plan

## Objective and test basis

Evaluate the end-to-end purchasing experience of the Northstar Supply controlled e-commerce application using manual test design, guided browser walkthroughs, and exploratory analysis. The test basis is the [Northstar requirements](https://github.com/malcolmEkekwe/playwright-typescript-framework/blob/main/docs/requirements.md), with an additional usability criterion for meaningful keyboard-focus continuity after a non-navigation operation.

## Environment and configuration

- Application under test: Northstar Supply, original test application supplied by the [Playwright TypeScript framework](https://github.com/malcolmEkekwe/playwright-typescript-framework), application code introduced in commit `fe3b32ea0a3d8ca6dfb562cbfb244d25a422e0f9`.
- Browsers: Chromium 158.0.8127.0 on desktop; Chromium at 320×720 CSS pixels for small-viewport checks; Firefox 162.0.1 for targeted defect reproduction.
- Test data: synthetic account, fixed product data, isolated sessions, simulated checkout.
- Execution method: guided, browser-assisted interaction with captured observable states. Test cases contain human-executable steps and independent expectations; verdicts were assigned by reviewing observations, not by the Playwright regression runner.

## Scope and prioritization

| Area                   | Risk                                     | Impact | Likelihood | Priority | Test IDs               |
| ---------------------- | ---------------------------------------- | ------ | ---------- | -------- | ---------------------- |
| Authentication/session | Unauthorized access or lost state        | High   | Medium     | P0       | M-01–03, M-10, M-16–17 |
| Catalogue/quantity     | Unavailable or excessive item quantity   | Medium | High       | P1       | M-04, M-11–12, M-18–19 |
| Pricing/promotion      | Incorrect charge or discount             | High   | Medium     | P0       | M-06–09, M-11–12       |
| Checkout               | Invalid or unsuccessful order            | High   | Medium     | P0       | M-05, M-13–15          |
| Keyboard/mobile        | Unresponsive or disorienting interaction | Medium | Medium     | P1/P2    | M-20–21                |

Priorities express risk of the documented demo business rules: P0 = critical customer/business workflow; P1 = significant quality risk; P2 = usability or lower-impact issue.

## Test design

- Equivalence partitioning: valid/invalid credentials, valid/invalid coupon, empty/whitespace/valid shipping field.
- Boundary value analysis: stock ceiling 5 and attempted increment to 6, zero quantity, free shipping below/exactly/above the $100 threshold using available catalogue values.
- Decision tables: promo and shipping interactions; invalid promo must preserve existing pricing state.
- State transition analysis: signed out → signed in → cart → confirmed order → empty cart; sign out → signed out after refresh.
- Exploratory charters: consistency between catalogue and cart controls, keyboard focus retention after a DOM update, narrow viewport checkout navigation.
- Evidence: structured raw observation file, reviewed execution log, selected screenshots, cross-browser focus reproduction, traceable findings.

## Entry and exit criteria

**Entry:** fixture reachable, demo credentials supplied, fixed catalogue available, requirement IDs and test cases identified, browser configuration recorded.

**Execution completion:** every selected scenario receives PASS, FAIL or BLOCKED with observed result; findings link to the failing case or observation; discrepancies are reproducible; evidence is reviewable.

**Release assessment:** critical functional flows must pass; open risk must be explicitly classified by user impact, reproducibility and priority. A passed functional case may still have a distinct usability observation; that observation must not be silently counted as a failed business rule.

## Defect classification

| Severity | Definition                                                                                             |
| -------- | ------------------------------------------------------------------------------------------------------ |
| Critical | Fundamental workflow unavailable, incorrect critical financial outcome, or cross-session data exposure |
| High     | Major business rule fails or key customer flow is materially impaired                                  |
| Medium   | Function completes but usability or accessibility is materially degraded                               |
| Low      | Cosmetic or minor interaction inconsistency with practical recovery                                    |

Priority considers likelihood and business impact independently of severity. Findings are assigned a stable ID, steps, expected/actual results, observed environment, reproducibility, impact and supporting evidence.
