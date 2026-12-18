# Test design techniques

## Equivalence partitions

| Input      | Valid class                      | Invalid class                            | Cases         |
| ---------- | -------------------------------- | ---------------------------------------- | ------------- |
| Sign-in    | Correct synthetic credentials    | Blank required value, incorrect password | M-01–03       |
| Promo code | NORTH10                          | Unrecognized code                        | M-08–09       |
| Shipping   | Nonblank name, address, postal   | Missing or whitespace-only postal        | M-13–15       |
| Quantity   | 1 to advertised stock, 0 removes | Above advertised stock                   | M-12, M-18–19 |

## Boundary value table

| Rule                           | Below / lower bound | Exact boundary                   | Above / invalid               | Cases            |
| ------------------------------ | ------------------- | -------------------------------- | ----------------------------- | ---------------- |
| Free shipping at $100 subtotal | $75 → $6 shipping   | $100 → $0 shipping               | $125 → $0 shipping            | M-06, M-07, M-11 |
| Trail Bottle stock (5)         | 1 or 2 units        | 5 units; cart increment disabled | Attempt 6; warning, retains 5 | M-11, M-18–19    |
| Quantity removal               | Existing unit(s)    | Remove line → zero quantity      | —                             | M-12             |

The pricing boundary tests use reachable catalogue totals, not arbitrary cent values.

## Pricing decision table

| Subtotal | Promo state                           | Discount | Shipping | Total   | Cases      |
| -------- | ------------------------------------- | -------- | -------- | ------- | ---------- |
| $75      | None                                  | $0       | $6       | $81     | M-06       |
| $100     | None                                  | $0       | $0       | $100    | M-07       |
| $100     | NORTH10                               | $10      | $0       | $90     | M-08       |
| $100     | Invalid replacement; NORTH10 retained | $10      | $0       | $90     | M-09       |
| $125     | NORTH10                               | $12.50   | $0       | $112.50 | M-11       |
| $75      | NORTH10                               | $7.50    | $6       | $73.50  | M-12, M-15 |
| $0       | None                                  | $0       | $0       | $0      | M-05       |

## State transition model

```mermaid
stateDiagram-v2
  [*] --> SignedOut
  SignedOut --> SignedOut: Invalid credentials
  SignedOut --> Catalogue: Valid credentials
  Catalogue --> Cart: View cart
  Cart --> Cart: Change quantity / apply coupon
  Cart --> Checkout: Nonempty cart
  Checkout --> Checkout: Invalid shipping
  Checkout --> Confirmed: Valid shipping
  Confirmed --> Catalogue: Continue shopping
  Catalogue --> SignedOut: Sign out
  Cart --> SignedOut: Sign out
```

Tests verify client validation, backend validation surfaced to the customer, successful confirmation, reset cart state, refresh persistence and session isolation.
