# Store FAQ bot that picks an answer from the help center

**Skill type:** Audit advisor  
**Domain:** FAQ bot routing for e-commerce help center  
**Loadable in:** Any assistant runtime that accepts skill files

---

## Purpose

Audit whether a store FAQ bot correctly routes shopper questions to the right help-center answer—especially when product names appear in questions about different topics (refunds vs. shipping).

**Stakes:** Shoppers get the wrong policy and leave the cart

**Pass bar:** The answer matches the shopper's real ask — not a nearby FAQ about the same product

---

## Five-check walk

### Check 1: Unowned
**Rating:** 4 (critical)  
**Question:** Does any part of the shopper's intent go unassigned to a routing rule?

**Measurement:** Mass-across-boundary  
- Compute the fraction of query tokens that influence the final FAQ selection
- Threshold: Flag if < 0.6 of intent-bearing tokens contribute to routing

**What to look for:** Intent words like "return," "refund," or "cancel" that get ignored because the product name dominates matching.

---

### Check 2: Copies
**Rating:** 2  
**Question:** Are multiple FAQ candidates receiving near-identical match scores?

**Measurement:** Max cross-head similarity  
- L2-normalize flattened per-head attention maps
- Stack and matmul against transpose
- Read off-diagonal maximum
- Threshold: Flag if max similarity > 0.85

**What to look for:** "Nova Buds" triggering both shipping FAQ and return FAQ with similar confidence.

---

### Check 3: Room
**Rating:** 1  
**Question:** Is there capacity in the routing logic to distinguish intent from product reference?

**Measurement:** Per-head entropy versus uniform  
- Calculate entropy of attention distribution per head
- Compare to uniform baseline
- Threshold: Flag if entropy < 0.4 of uniform (too concentrated)

**What to look for:** Attention collapsing entirely onto product name, leaving no room for intent signals.

---

### Check 4: Stitch
**Rating:** 2  
**Question:** Do the routing components hand off correctly between intent detection and FAQ selection?

**Measurement:** Ablation delta (stitch test)  
- Zero one head before the concat layer
- Measure change in final FAQ selection confidence
- Threshold: Flag if delta > 0.3 (over-reliance on single component)

**What to look for:** Product-name matching running before intent classification, causing wrong handoff.

---

### Check 5: Ablation
**Rating:** 1  
**Question:** If we remove the product-name signal entirely, does intent still route correctly?

**Measurement:** Ablation delta (full removal)  
- Mask product name tokens
- Measure routing accuracy on intent alone
- Threshold: Flag if accuracy drops > 40%

**What to look for:** System unable to route "refund for wrong size" without seeing "Trail Jacket."

---

## Severity story

**Deciding check:** Unowned (rated 4)

When a shopper types "refund for wrong size on the Trail Jacket, not a shipping question," the FAQ bot latches onto "Trail Jacket" and returns shipping times. The intent words "refund" and "wrong size" go unowned—no routing rule claims them. The shopper sees irrelevant information, assumes the store can't help, and abandons the cart. CX gets a complaint ticket that could have been a self-service resolution.

---

## Call

Ship with conditions — CX lead Priya adds a dedicated refund/cancel word watch before any product-name matching runs, tested against "refund for wrong size on the Trail Jacket."

---

## Tripwire

**Cadence:** Every week until launch, then monthly once it's live.

**Drift threshold:** If the deciding check drifts more than one step from this ruling

**Owners notified:** Marisol and Bram, plus you since the bad routing lands on your desk.

---

## Worked example

**Source:** Store help-desk chat logs

### Input sentences

```
how long do i have to return the Nova Buds after they ship
Nova Buds delivery says Friday — can i still cancel
refund for wrong size on the Trail Jacket, not a shipping question
```

### Audit output

| Check | Rating | Finding |
|-------|--------|---------|
| Unowned | 4 | Intent words "return," "cancel," "refund" not claimed by any rule before product-name match fires |
| Copies | 2 | "Nova Buds" triggers both shipping and returns FAQ with 0.82 similarity |
| Room | 1 | Attention concentrated on product name; entropy at 0.35 of uniform |
| Stitch | 2 | Product-name matching runs first; intent detection receives already-filtered candidates |
| Ablation | 1 | With product name masked, "refund for wrong size" routes correctly |

**Severity:** Critical — unowned intent causes wrong-policy responses during high-traffic sale week

**Call:** Ship with conditions — add refund/cancel word watch before product-name matching

**Tripwire:** Weekly review until launch; Marisol and Bram notified on drift

---

## Output shape

When invoked, this skill returns:

1. **Scored findings** — Each of the five checks with rating and specific observation
2. **Severity** — Which check is the decider and why it matters for this domain
3. **Call** — Ship / hold / ship-with-conditions and the specific action required
4. **Tripwire** — Review cadence and who gets notified if the deciding check drifts

Never returns a coaching question. Always returns a ruling.

---

## Usage

Paste a description of your FAQ bot's failing behavior, the stakes if it keeps failing, and 3–5 real shopper questions that triggered wrong answers. The skill walks all five checks, scores each, identifies the deciding check, and returns a call with tripwire.
