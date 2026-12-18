# Findings and triage

| ID     | Title                                          | Classification                           | Severity | Priority | Status     | Case |
| ------ | ---------------------------------------------- | ---------------------------------------- | -------- | -------- | ---------- | ---- |
| MQ-001 | Keyboard focus lost after cart quantity update | Confirmed usability/accessibility defect | Medium   | P1       | Reproduced | M-20 |
| MQ-002 | Catalogue add control at stock ceiling         | UX consistency observation               | Low      | P2       | Observed   | M-19 |

## MQ-001 — Keyboard focus lost after cart quantity update

**Environment:** Chromium 158.0.8127.0 and Firefox 162.0.1, desktop 1365×850; isolated synthetic session.

**Preconditions:** Signed in with one Trail Bottle in the cart; stock permits a second unit.

**Steps to reproduce**

1. Open the cart and navigate keyboard focus to the "Increase Trail Bottle quantity" control.
2. Press Enter.
3. Wait for the cart count to update from 1 to 2.
4. Observe the active element immediately after the update.
5. Press Tab and observe which control receives focus.

**Expected:** After a cart quantity change, focus remains on the activated quantity control or moves predictably to a meaningful equivalent, enabling continued keyboard interaction.

**Actual:** Quantity updates to 2, but focus is moved to the document body. The next Tab targets the Decrease quantity button rather than enabling continued use of the previously focused increase control.

**Impact:** Keyboard users lose their interaction position after a successful cart operation and must reorient themselves while adjusting quantities. The purchase workflow still functions; severity is Medium and priority P1 due to a repeated essential cart interaction.

**Reproducibility:** 3/3 observed attempts across the initial Chromium walkthrough and targeted Chromium/Firefox reproductions.

**Evidence:**

- [Initial observation](../evidence/observations.json)
- [Reproduction records, both engines](../evidence/focus-reproduction.json)
- [Chromium before](../evidence/screenshots/focus-chromium-before.png) and [after](../evidence/screenshots/focus-chromium-after.png)
- [Firefox before](../evidence/screenshots/focus-firefox-before.png) and [after](../evidence/screenshots/focus-firefox-after.png)

**Acceptance criterion:** When a quantity update leaves the activated control available, focus remains there; when the control becomes unavailable, focus moves to the next meaningful control without being reset to body. Recheck with keyboard-only interaction across both engines.

## MQ-002 — Catalogue add control at stock ceiling

**Environment:** Chromium 158.0.8127.0, desktop 1365×850.

**Preconditions:** Signed in; the cart contains five Trail Bottles (the advertised stock maximum).

**Steps to reproduce**

1. Open the cart and verify that the increase quantity button is disabled.
2. Select Shop to return to the catalogue.
3. Inspect the Trail Bottle Add to cart button.
4. Activate the button.

**Expected interaction:** The catalogue communicates the maximum quantity consistently with the cart's disabled increment control.

**Actual:** The add button remains enabled and activation returns the message “Quantity exceeds available stock or is invalid.” Cart count remains 5.

**Impact:** Users can initiate an action already known to be unavailable. The business rule is correctly enforced, so this is a usability observation, not a failed inventory check.

**Evidence:** [Catalogue stock-limit warning](../evidence/screenshots/M-19.png) and [observations](../evidence/observations.json).

**Acceptance criterion:** Both catalogue and cart convey the stock limit consistently while preserving server-side validation.
