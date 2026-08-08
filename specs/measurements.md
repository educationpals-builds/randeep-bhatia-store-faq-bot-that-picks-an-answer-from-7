# Measurements for Store FAQ bot that picks an answer from the help center

This document defines the five per-check measurements used to audit whether the FAQ bot correctly routes shopper questions to the right help-center answer—rather than latching onto a product name and returning an unrelated FAQ.

**Pass bar:** The answer matches the shopper's real ask — not a nearby FAQ about the same product

**Stakes:** Shoppers get the wrong policy and leave the cart

---

## 1. Unowned Mass (Check: unowned)

**What it measures:** How much of the shopper's intent goes unassigned to any routing category before the bot picks an answer.

**How to compute:**
1. Tokenize the shopper question (e.g., "how long do i have to return the Nova Buds after they ship").
2. For each token, check whether it activates a recognized intent category (refund, cancel, shipping, sizing, etc.).
3. Sum the tokens that activate no category.
4. Divide by total tokens to get the unowned fraction.

**Threshold:** Flag if unowned mass > 0.25 (more than 25% of the question has no routing home).

**Example failure:**
- Input: "refund for wrong size on the Trail Jacket, not a shipping question"
- "refund" and "wrong size" activate return/sizing, but "Trail Jacket" activates product-name matching, pulling the answer toward shipping.
- If "not a shipping question" tokens go unowned, the bot ignores the explicit negation.

---

## 2. Cross-Head Similarity (Check: copies)

**What it measures:** Whether multiple routing signals (product name, action word, negation) are duplicating the same work instead of splitting it.

**How to compute:**
1. Extract the per-head activation maps for each routing signal (e.g., product-name matcher, action-word matcher, negation detector).
2. Flatten each map into a vector.
3. L2-normalize each vector.
4. Stack the normalized vectors into a matrix.
5. Compute similarity: `S = V @ V.T` (matmul against transpose).
6. Read the off-diagonal entries; take the max.

**Threshold:** Flag if max off-diagonal similarity > 0.70 (two routing heads are doing nearly identical work).

**Example failure:**
- Input: "Nova Buds delivery says Friday — can i still cancel"
- Product-name head and action-word head both fire on "Nova Buds" and "cancel" with similar patterns.
- Max similarity = 0.82 → the heads are copies, not splitting the work.

---

## 3. Per-Head Entropy vs. Uniform (Check: room)

**What it measures:** Whether each routing head has enough decision room—or is collapsing to a single dominant answer.

**How to compute:**
1. For a given routing head, collect its output distribution over possible FAQ categories.
2. Compute entropy: `H = -Σ p(i) * log(p(i))`.
3. Compute uniform entropy for the same number of categories: `H_uniform = log(n)`.
4. Ratio: `entropy_ratio = H / H_uniform`.

**Threshold:** Flag if entropy_ratio < 0.30 (the head is collapsing to one or two answers, leaving no room for the shopper's actual intent).

**Example failure:**
- Input: "how long do i have to return the Nova Buds after they ship"
- Product-name head outputs 92% probability to "Nova Buds shipping FAQ," 8% spread across others.
- Entropy ratio = 0.18 → no room for "return policy" to win.

---

## 4. Stitch Coherence (Check: stitch)

**What it measures:** Whether the final answer stitches together signals from multiple heads coherently—or drops critical signals.

**How to compute:**
1. Identify which heads fired on the input (product-name, action-word, negation, etc.).
2. For each fired head, check whether its top signal appears in the final answer selection rationale.
3. Count stitched signals vs. total fired signals.
4. Stitch ratio = stitched / total.

**Threshold:** Flag if stitch_ratio < 0.50 (more than half the fired signals are dropped before the final answer).

**Example failure:**
- Input: "refund for wrong size on the Trail Jacket, not a shipping question"
- Fired heads: product-name (Trail Jacket), action-word (refund), negation (not shipping).
- Final answer: "Trail Jacket shipping times" — negation signal dropped entirely.
- Stitch ratio = 2/3 = 0.67 → passes, but barely. If negation were the only dropped signal and it was critical, manual review needed.

---

## 5. Ablation Delta (Check: ablation)

**What it measures:** How much the answer changes when you zero out one routing head before the final decision.

**How to compute:**
1. Run the bot normally on the input; record the selected FAQ answer.
2. Zero out one head (e.g., product-name matcher) before the final concat/decision layer.
3. Re-run; record the new selected FAQ answer.
4. If the answer changes, delta = 1; if same, delta = 0.
5. Repeat for each head. Report which heads cause a flip.

**Threshold:** Flag if ablating the product-name head causes delta = 1 AND the original answer was wrong. (The product-name head is overriding the correct routing.)

**Example failure:**
- Input: "Nova Buds delivery says Friday — can i still cancel"
- Normal run: "Nova Buds shipping FAQ" (wrong—shopper asked about cancellation).
- Ablate product-name head: "Order cancellation policy" (correct).
- Delta = 1 → product-name head is the culprit.

---

## Summary Table

| Check     | Measurement                | Threshold         | Flag Condition                                      |
|-----------|----------------------------|-------------------|-----------------------------------------------------|
| unowned   | Unowned mass fraction      | > 0.25            | More than 25% of tokens have no routing home        |
| copies    | Max cross-head similarity  | > 0.70            | Two heads doing duplicate work                      |
| room      | Entropy ratio vs. uniform  | < 0.30            | Head collapsing to single answer                    |
| stitch    | Stitch ratio               | < 0.50            | More than half of fired signals dropped             |
| ablation  | Ablation delta             | = 1 (wrong→right) | Zeroing one head fixes the answer                   |

---

## Source

Measurements are computed against inputs from: Store help-desk chat logs

**Specimen sentences for calibration:**
- how long do i have to return the Nova Buds after they ship
- Nova Buds delivery says Friday — can i still cancel
- refund for wrong size on the Trail Jacket, not a shipping question

---

## Deciding Check

**Top crack:** unowned (rated 4/5 severity)

The unowned check is the deciding factor because when shopper intent tokens (like "return" or "cancel") go unassigned, the product-name matcher wins by default—even when the shopper explicitly states their real ask.

**Ship call:** Ship with conditions — CX lead Priya adds a dedicated refund/cancel word watch before any product-name matching runs, tested against "refund for wrong size on the Trail Jacket."

**Tripwire:** Re-run Every week until launch, then monthly once it's live. If the deciding check drifts more than one step from this ruling → Marisol and Bram, plus you since the bad routing lands on your desk.
