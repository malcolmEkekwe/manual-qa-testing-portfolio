# Exploratory session charters

The charters complement structured functional cases by investigating consistency, interaction behavior and edge conditions. Recorded observations were reviewed against the stated oracles.

| Charter | Mission                                                     | Approach                                                                                                                             | Result                                                                                                                                           |
| ------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| EX-01   | Investigate price and promo state as basket contents change | Cross the free-shipping threshold; replace a successful promotion with an invalid one; refresh; remove a line                        | M-06–12 passed; pricing and promo state remained consistent                                                                                      |
| EX-02   | Compare inventory enforcement across catalogue and cart     | Reach Trail Bottle stock ceiling in the catalogue, inspect cart quantity control, return to catalogue and attempt an additional unit | M-18–19 preserved max quantity; [MQ-002](findings.md#mq-002--catalogue-add-control-at-stock-ceiling) interaction inconsistency recorded          |
| EX-03   | Probe keyboard focus after a dynamic cart update            | Focus the increment control, press Enter, inspect active element and next Tab target; repeat in a second browser                     | M-20 failed usability criterion; [MQ-001](findings.md#mq-001--keyboard-focus-lost-after-cart-quantity-update) reproduced in Chromium and Firefox |
| EX-04   | Check the smallest viewport purchasing path                 | Use 320×720 CSS pixels; compare viewport and document width; scroll to checkout and activate it                                      | M-21 passed; checkout reached with no horizontal overflow                                                                                        |

## Exploration heuristic

Observe inputs, state, data and transitions. Change one factor at a time where feasible, repeat with a fresh session, record the exact observed behavior, and separate business-rule failures from usability suggestions. Use screenshots and browser state observations as complementary evidence.
