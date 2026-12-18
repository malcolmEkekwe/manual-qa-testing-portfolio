# Manual test case specification

21 repeatable cases. Preconditions explicitly describe the required session and cart state; cases may be run independently by preparing that state. All currency expectations are independently calculated from the documented catalogue.

## M-01 — Blank sign-in

- **Requirement:** R01 · **Priority:** P1 · **Technique:** Negative / required field
- **Preconditions:** Fresh signed-out browser context

**Steps**

1. Open sign-in.
2. leave email and password empty.
3. select Sign in.

**Expected result:** Sign-in remains visible; email is required and receives focus.

## M-02 — Incorrect password

- **Requirement:** R01 · **Priority:** P0 · **Technique:** Negative / equivalence
- **Preconditions:** Signed out

**Steps**

1. Enter demo email and bad-password.
2. select Sign in.

**Expected result:** Invalid email or password error; sign-in remains.

## M-03 — Valid authentication

- **Requirement:** R01 · **Priority:** P0 · **Technique:** Positive / state transition
- **Preconditions:** Signed out

**Steps**

1. Enter shopper@example.test and DemoPass!24.
2. select Sign in.

**Expected result:** Catalogue of 4 products; Cart (0).

## M-04 — Out-of-stock item

- **Requirement:** R02 · **Priority:** P1 · **Technique:** Boundary / stock zero
- **Preconditions:** Signed in; empty cart

**Steps**

1. Find Travel Case.
2. inspect its purchase action.

**Expected result:** Out of stock action is disabled; cart remains empty.

## M-05 — Empty cart checkout

- **Requirement:** R06 · **Priority:** P0 · **Technique:** Negative / state
- **Preconditions:** Signed in; empty cart

**Steps**

1. Select Cart.
2. inspect order summary and checkout action.

**Expected result:** Empty message; checkout disabled; all amounts $0.

## M-06 — Shipping below threshold

- **Requirement:** R04 · **Priority:** P0 · **Technique:** Boundary / below threshold
- **Preconditions:** Signed in; empty cart; no promo

**Steps**

1. Add one Transit Backpack.
2. open Cart.

**Expected result:** Subtotal $75; discount $0; shipping $6; total $81.

## M-07 — Free shipping at $100

- **Requirement:** R04 · **Priority:** P0 · **Technique:** Boundary / inclusive threshold
- **Preconditions:** Signed in; cart contains one backpack; no promo

**Steps**

1. Add one Trail Bottle.
2. open Cart.

**Expected result:** Subtotal $100; shipping $0; total $100.

## M-08 — Valid promo at threshold

- **Requirement:** R04, R05 · **Priority:** P0 · **Technique:** Decision table
- **Preconditions:** Cart contains backpack + bottle ($100); no promo

**Steps**

1. Enter NORTH10.
2. Apply.

**Expected result:** Discount $10; shipping $0; total $90; pre-discount threshold applies.

## M-09 — Reject invalid promo replacement

- **Requirement:** R05 · **Priority:** P1 · **Technique:** Negative / state preservation
- **Preconditions:** Cart subtotal $100; NORTH10 already applied

**Steps**

1. Enter INVALID.
2. Apply.
3. inspect error and amounts.

**Expected result:** Promo rejected; prior $10 discount and $90 total unchanged.

## M-10 — Refresh restores cart and coupon

- **Requirement:** R08, R05 · **Priority:** P0 · **Technique:** State persistence
- **Preconditions:** Cart backpack + bottle; NORTH10 active

**Steps**

1. Refresh browser.
2. open Cart.
3. inspect quantity, coupon, totals.

**Expected result:** Cart (2); NORTH10; total $90.

## M-11 — Increase quantity above threshold

- **Requirement:** R03, R04, R05 · **Priority:** P1 · **Technique:** Boundary / recalculation
- **Preconditions:** Cart backpack + bottle; NORTH10 active

**Steps**

1. Increase Trail Bottle from 1 to 2.
2. inspect totals.

**Expected result:** Bottle quantity 2; subtotal $125; discount $12.50; shipping $0; total $112.50.

## M-12 — Decrease and remove cart line

- **Requirement:** R03, R04, R05 · **Priority:** P1 · **Technique:** State / removal
- **Preconditions:** Cart backpack + 2 bottles; NORTH10 active

**Steps**

1. Decrease bottle to 1.
2. remove bottle line.
3. inspect cart and totals.

**Expected result:** Cart (1); bottle absent; $75 subtotal; $7.50 discount; $6 shipping; $73.50 total.

## M-13 — Missing postal code

- **Requirement:** R06 · **Priority:** P0 · **Technique:** Negative / required field
- **Preconditions:** Signed in; backpack in cart; checkout available

**Steps**

1. Open Checkout.
2. enter Alex Morgan and 12 Test Street.
3. leave postal blank.
4. select Place order.

**Expected result:** Checkout remains; missing postal is highlighted/focused.

## M-14 — Whitespace-only postal code

- **Requirement:** R06 · **Priority:** P0 · **Technique:** Negative / server validation
- **Preconditions:** Checkout with valid name and address; backpack cart

**Steps**

1. Fill postal code with three spaces.
2. select Place order.

**Expected result:** Complete all shipping details error; cart unchanged; no confirmation.

## M-15 — Successful order confirmation

- **Requirement:** R06, R07 · **Priority:** P0 · **Technique:** End-to-end / state transition
- **Preconditions:** Checkout; one backpack; NORTH10; $73.50 total

**Steps**

1. Enter valid name, address, postal 10001.
2. submit.

**Expected result:** Thank-you heading; order reference; $73.50 order total; Cart (0).

## M-16 — Independent session cart isolation

- **Requirement:** R08 · **Priority:** P0 · **Technique:** Isolation
- **Preconditions:** Session A signed in with 1 Desk Light; fresh context B

**Steps**

1. Sign in to B using same synthetic account.
2. compare cart counts.

**Expected result:** A retains Cart (1); B begins Cart (0).

## M-17 — Sign out and refresh

- **Requirement:** R01, R08 · **Priority:** P0 · **Technique:** State transition
- **Preconditions:** Signed in

**Steps**

1. Select Sign out.
2. reload page.

**Expected result:** Sign in visible after refresh; cart nav unavailable.

## M-18 — Stock ceiling cart control

- **Requirement:** R02, R03 · **Priority:** P1 · **Technique:** Boundary / exact stock
- **Preconditions:** Fresh signed-in session; empty cart

**Steps**

1. Add Trail Bottle 5 times.
2. open Cart.

**Expected result:** Quantity 5; increase button disabled; subtotal $125; total $125.

## M-19 — Reject quantity beyond stock

- **Requirement:** R02, R03 · **Priority:** P1 · **Technique:** Boundary / attempted overflow
- **Preconditions:** Cart contains five Trail Bottles

**Steps**

1. Return to Shop.
2. attempt to add sixth bottle.
3. inspect warning and cart count.

**Expected result:** Quantity remains 5; excess addition rejected with warning.

## M-20 — Focus continuity after quantity update

- **Requirement:** R09 + UX criterion · **Priority:** P1 · **Technique:** Exploratory / keyboard
- **Preconditions:** Fresh sign-in; cart contains one Trail Bottle

**Steps**

1. Open Cart.
2. focus Increase Trail Bottle quantity.
3. press Enter.
4. inspect focus.
5. press Tab.

**Expected result:** Quantity 2; activated control retains focus or meaningful equivalent is focused.

## M-21 — Small viewport checkout navigation

- **Requirement:** R10 · **Priority:** P1 · **Technique:** Responsive / narrow viewport
- **Preconditions:** 320×720 CSS viewport; signed in

**Steps**

1. Add one Trail Bottle.
2. open Cart.
3. compare page/viewport width.
4. scroll to Checkout.
5. activate it.

**Expected result:** No horizontal document overflow; Checkout reachable and opens checkout view.
