# Requirements-to-test traceability

| Requirement | Business rule                                           | Case coverage    | Result                         |
| ----------- | ------------------------------------------------------- | ---------------- | ------------------------------ |
| R01         | Correct credentials and sign-out                        | M-01–03, M-17    | Pass                           |
| R02         | Catalogue and available stock                           | M-04, M-18–19    | Pass; MQ-002 observation       |
| R03         | Integer quantity, removal and stock ceiling (UI flows)  | M-11–12, M-18–19 | Pass                           |
| R04         | Subtotal, discount and shipping threshold               | M-06–08, M-11–12 | Pass                           |
| R05         | Promotion validation and preservation                   | M-08–10, M-11–12 | Pass                           |
| R06         | Checkout requires valid shipping and nonempty cart      | M-05, M-13–15    | Pass                           |
| R07         | Order confirmation and cart reset (UI flow)             | M-15             | Pass                           |
| R08         | Session isolation and refresh persistence               | M-10, M-16–17    | Pass                           |
| R09         | Semantic controls and extended keyboard-focus criterion | M-20             | Focus criterion failed; MQ-001 |
| R10         | Responsive cart usability                               | M-21             | Pass                           |

All ten requirement IDs are represented in the manual design at their relevant UI scope. This is scenario-based traceability, not a claim of complete coverage of every API condition or WCAG criterion. The automated companion framework complements the UI observations with API contract, session authorization, concurrency and axe-core checks.
