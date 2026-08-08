# Store FAQ Bot That Picks an Answer From the Help Center

## Blueprint: Conversational Auditor Spec

### What This Audits

A store FAQ bot that routes shopper questions to help-center answers. The bot currently latches onto product names and returns shipping FAQs when shoppers ask about refunds or cancellations.

**Stakes:** Shoppers get the wrong policy and leave the cart.

**Pass bar:** The answer matches the shopper's real ask — not a nearby FAQ about the same product.

---

## Usage Reality

Short mobile questions with product names in the middle.

**Source:** Store help-desk chat logs.

---

## The Five Checks

This auditor walks five checks against any FAQ-routing setup. Each check produces a measurement; thresholds determine pass/fail.

| Check | What It Measures | Learner Rating |
|-------|------------------|----------------|
| Unowned | Mass of query intent that no single FAQ category claims | 4 |
| Copies | Duplicate routing paths that could fire on the same input | 2 |
| Room | Headroom between top-match score and second-best | 1 |
| Stitch | Whether multi-part questions get stitched or split | 2 |
| Ablation | What breaks when you remove one routing rule | 1 |

**Deciding check:** Unowned (rated 4 — highest severity).

---

## Worked Example: Failing Inputs

These lines came from store help-desk chat logs:

1. **"how long do i have to return the Nova Buds after they ship"**
   - Shopper intent: return policy timing
   - Bot failure mode: matches "Nova Buds" + "ship" → returns shipping FAQ
   - Unowned mass: the return-policy intent has no dedicated owner

2. **"Nova Buds delivery says Friday — can i still cancel"**
   - Shopper intent: cancellation window
   - Bot failure mode: matches "Nova Buds" + "delivery" + "Friday" → returns delivery tracking FAQ
   - Unowned mass: cancellation intent orphaned

3. **"refund for wrong size on the Trail Jacket, not a shipping question"**
   - Shopper intent: refund for sizing issue (explicitly not shipping)
   - Bot failure mode: matches "Trail Jacket" → returns shipping FAQ despite explicit negation
   - Unowned mass: refund intent unrouted; negation ignored

---

## Severity Story

The deciding check is **unowned**. Here's how it plays out:

A shopper types "refund for wrong size on the Trail Jacket, not a shipping question." The bot sees "Trail Jacket" and routes to the shipping FAQ. The shopper wanted refund policy. They get shipping times. They leave the cart. CX gets a complaint ticket. The refund intent had no owner in the routing logic — it fell through to product-name matching, which grabbed the wrong FAQ.

---

## Ship Call

Ship with conditions — CX lead Priya adds a dedicated refund/cancel word watch before any product-name matching runs, tested against "refund for wrong size on the Trail Jacket."

---

## Tripwire

Re-run Every week until launch, then monthly once it's live. If the deciding check drifts more than one step from this ruling → Marisol and Bram, plus you since the bad routing lands on your desk.

---

## How a Stranger Uses This

A stranger describes their own FAQ bot or routing setup:
- What it routes
- Who gets hurt when it misroutes
- Three or more real failing inputs from their logs

The auditor walks all five checks against their setup, proposes findings with the measurement that would confirm each, and returns:
- Scored findings (one per check)
- Severity story (which check decides, how it fails on a real line)
- Ship call (go / hold / ship-with-conditions)
- Tripwire (cadence, drift threshold, who wakes)

---

## Acceptance Criteria

- [ ] The routine reads a stranger's FAQ bot setup with all five checks
- [ ] Every finding names the measurement that would confirm it
- [ ] Each run ends with a call, the standing rule it became, and an alarm with trigger and owner
- [ ] The builder's own run (Nova Buds / Trail Jacket examples above) is visible as the worked example
- [ ] Output is scored findings + severity + call + tripwire — never a coaching question
