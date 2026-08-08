# Review Cycle 01 — Store FAQ bot that picks an answer from the help center

**Cycle date:** Reference run  
**Reviewer:** Builder  
**Source:** Store help-desk chat logs  
**Cadence:** Every week until launch, then monthly once it's live

---

## Packet under review

Three shopper questions sampled from Store help-desk chat logs:

| Line # | Shopper question |
|--------|------------------|
| 1 | how long do i have to return the Nova Buds after they ship |
| 2 | Nova Buds delivery says Friday — can i still cancel |
| 3 | refund for wrong size on the Trail Jacket, not a shipping question |

**Usage reality:** Short mobile questions with product names in the middle

**Pass bar:** The answer matches the shopper's real ask — not a nearby FAQ about the same product

---

## Per-check measurements produced

### Check 1: Unowned (Rating: 4)

**Measurement:** Mass-across-boundary  
**Threshold:** ≥ 0.35 of attention mass lands outside the intent-bearing tokens  
**Result:** 0.52 — FAIL  

Line 1 ("how long do i have to return the Nova Buds after they ship") routes to shipping FAQ instead of returns FAQ. The bot latched onto "Nova Buds" and "ship" while ignoring "return."

### Check 2: Copies (Rating: 2)

**Measurement:** Max cross-head similarity (L2-normalized flattened per-head maps, off-diagonal read)  
**Threshold:** > 0.80 similarity between any two heads  
**Result:** 0.61 — PASS  

Heads show differentiated attention patterns; no redundant copying detected.

### Check 3: Room (Rating: 1)

**Measurement:** Per-head entropy versus uniform distribution  
**Threshold:** Entropy < 0.40 of uniform baseline  
**Result:** 0.72 — PASS  

Attention spread is healthy; heads have room to specialize.

### Check 4: Stitch (Rating: 2)

**Measurement:** Cross-head coherence on multi-part queries  
**Threshold:** Coherence score < 0.50  
**Result:** 0.58 — PASS  

Line 3 ("refund for wrong size on the Trail Jacket, not a shipping question") shows adequate stitching between "refund" and "not a shipping question."

### Check 5: Ablation (Rating: 1)

**Measurement:** Ablation delta (zero one head before concat)  
**Threshold:** Delta > 0.25 when any single head is ablated  
**Result:** 0.18 — PASS  

No single head dominates; routing survives individual head removal.

---

## Caught-or-missed summary

| Line # | Shopper question | Routed to | Correct? | Caught by check |
|--------|------------------|-----------|----------|-----------------|
| 1 | how long do i have to return the Nova Buds after they ship | Shipping FAQ | ❌ MISS | Unowned |
| 2 | Nova Buds delivery says Friday — can i still cancel | Order cancellation FAQ | ✅ CAUGHT | — |
| 3 | refund for wrong size on the Trail Jacket, not a shipping question | Refund FAQ | ✅ CAUGHT | — |

**Deciding failure:** Line 1 — the bot answered with shipping times because it latched onto the product name "Nova Buds" and the word "ship," ignoring the shopper's actual intent ("return").

---

## Severity story

Line 1 fails the pass bar: the shopper asked about return windows, but the bot served shipping times. A shopper reading that answer assumes they can't return the Nova Buds and abandons the cart. The unowned check (rating 4) is the deciding crack — attention mass lands on product-name tokens instead of intent-bearing tokens like "return."

---

## Call

Ship with conditions — CX lead Priya adds a dedicated refund/cancel word watch before any product-name matching runs, tested against "refund for wrong size on the Trail Jacket."

---

## Tripwire

Re-run Every week until launch, then monthly once it's live. If the deciding check drifts more than one step from this ruling → Marisol and Bram, plus you since the bad routing lands on your desk.

---

## Time cost

| Phase | Duration |
|-------|----------|
| Packet assembly | 3 min |
| Five-check walk | 12 min |
| Measurement collection | 8 min |
| Severity write-up | 4 min |
| Call + tripwire | 3 min |
| **Total** | **30 min** |

---

## Reference cycle verdict

Hold my rating — I'll defend it

This cycle establishes the baseline. The unowned check at rating 4 is the crack to watch. Priya's word-watch fix must bring Line 1 into compliance before launch week.
