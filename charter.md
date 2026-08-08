# Store FAQ bot that picks an answer from the help center

## Audit charter

**Situation:** Shoppers ask about refunds, but the FAQ bot answers with shipping times because it latched onto the product name. Fix that before the busy sale week.

**Stakes:** Shoppers get the wrong policy and leave the cart

---

## Pass bar

> The answer matches the shopper's real ask — not a nearby FAQ about the same product

---

## Usage reality

Short mobile questions with product names in the middle

---

## Pasted inputs

Source: Store help-desk chat logs

```
how long do i have to return the Nova Buds after they ship
Nova Buds delivery says Friday — can i still cancel
refund for wrong size on the Trail Jacket, not a shipping question
```

---

## Check findings

| Check | Rating | Notes |
|-------|--------|-------|
| Unowned | 4 | Deciding check — product-name tokens pull the bot toward shipping FAQs even when the shopper's intent is clearly refund or cancel |
| Copies | 2 | Some overlap between refund and cancellation answer paths |
| Room | 1 | Minimal concern |
| Stitch | 2 | Handoff between intent detection and answer retrieval shows seams |
| Ablation | 1 | Minimal concern |

---

## Deciding check: Unowned

**Top crack:** unowned

The "unowned" check scores highest (4) because no single routing step owns the distinction between "question about a product" and "question about a policy that mentions a product."

### Severity story

When a shopper types "refund for wrong size on the Trail Jacket, not a shipping question," the bot latches onto "Trail Jacket" and returns shipping-time content for that product. The shopper wanted the return window and sizing-exchange policy. Instead they see delivery estimates. The CX team fields the escalation, the shopper may abandon the cart, and the sale-week queue backs up.

---

## Verdict

Hold my rating — I'll defend it

---

## Call

**Ship with conditions** — CX lead Priya adds a dedicated refund/cancel word watch before any product-name matching runs, tested against "refund for wrong size on the Trail Jacket."

---

## Tripwire

Re-run Every week until launch, then monthly once it's live. If the deciding check drifts more than one step from this ruling → Marisol and Bram, plus you since the bad routing lands on your desk.

---

## Worked example summary

This audit walked the store FAQ bot through five checks. The unowned check surfaced the core failure: product-name tokens hijack routing even when the shopper explicitly names a policy intent. The condition — a dedicated refund/cancel word watch inserted before product-name matching — addresses the gap. The tripwire keeps Marisol, Bram, and the desk owner accountable if the deciding check drifts.
