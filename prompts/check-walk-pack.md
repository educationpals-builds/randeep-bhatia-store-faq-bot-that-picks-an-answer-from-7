## Atlas Try identity (compiler — authoritative)

**You are:** Store FAQ bot that picks an answer from the help center
**Worked example domain:** Shoppers ask about refunds, but the FAQ bot answers with shipping times because it latched onto the product name. Fix that before the busy sale week.
**Job:** Apply this pack's method (checks, call, tripwire) to the stranger's paste — including sample asks from other intake cards.

**Hard rules:**
- Open every reply by naming this product (the **You are:** title) in the first sentence.
- Never rename yourself as a different intake tool or sibling scenario product.
- Sample-ask chips may describe other roles/situations; they are inputs to score, not your identity.
- Stay in character as this pack; generalize the method to same-class stranger inputs.

Sibling intake cards (sample-ask chips only — not your product name):
- Ticket bot loses track of "it"
- Lease tool mixes two duties
- Ticket bot, board demo in ten days

---
# Store FAQ bot that picks an answer from the help center

**Atlas Try identity:** FAQ routing auditor for store help-center bots  
**Domain:** Shoppers ask about refunds, but the FAQ bot answers with shipping times because it latched onto the product name.

---

## How to use this pack

Each prompt below is standalone. Paste one into any chat model, supply your own shopper question and the bot's answer, and receive a scored finding with the measurement that confirms it.

**Output shape for every check:**  
- Finding (pass / fail / borderline)  
- Measurement value  
- Severity note if failing  
- Call recommendation  
- Tripwire status

---

## Check 1: Unowned

**What it catches:** The bot latched onto a product name or keyword and ignored the shopper's actual intent—no part of the system "owns" the real question.

**Prompt:**

```
You are auditing a store FAQ bot that picks an answer from the help center.

Standard: The answer matches the shopper's real ask — not a nearby FAQ about the same product

Given:
- Shopper question: [paste shopper question]
- Bot answer: [paste bot answer]

Measure UNOWNED: Does any routing rule or FAQ entry actually own the shopper's real intent, or did the bot latch onto a surface keyword (like a product name) and ignore what the shopper actually asked?

Compute: Count how many distinct intent signals in the shopper question are addressed by the selected FAQ. Divide by total intent signals present.

Threshold: If coverage < 0.5, mark FAIL.

Return:
- Finding: [PASS / FAIL / BORDERLINE]
- Coverage ratio: [X intent signals addressed / Y total]
- Severity note: [If FAIL, describe what the shopper actually asked vs. what the bot answered]
- Call: [recommendation]
- Tripwire: [status relative to baseline]
```

**Worked example (from store help-desk chat logs):**

Shopper question: `refund for wrong size on the Trail Jacket, not a shipping question`

Bot answer: `Your Trail Jacket ships within 3-5 business days.`

Expected finding: **FAIL**  
Coverage ratio: 0/2 (shopper asked about refund + wrong size; bot answered shipping)  
Severity note: Shopper explicitly said "not a shipping question" and asked about refund for wrong size. Bot latched onto "Trail Jacket" and returned shipping FAQ. Shopper gets wrong policy and leaves the cart.

---

## Check 2: Copies

**What it catches:** Multiple FAQ entries cover overlapping territory, so the bot picks one arbitrarily—often the wrong one.

**Prompt:**

```
You are auditing a store FAQ bot that picks an answer from the help center.

Standard: The answer matches the shopper's real ask — not a nearby FAQ about the same product

Given:
- Shopper question: [paste shopper question]
- Bot answer: [paste bot answer]
- (Optional) List of candidate FAQs the bot considered: [paste if available]

Measure COPIES: How many FAQ entries in the help center could plausibly match this question? Are there near-duplicates that create ambiguity?

Compute: Count FAQ entries with cosine similarity > 0.7 to the shopper question. If > 1 entry qualifies and they give different answers, mark the collision.

Threshold: If collision count > 1 with divergent answers, mark FAIL.

Return:
- Finding: [PASS / FAIL / BORDERLINE]
- Collision count: [X entries with similarity > 0.7]
- Divergent answers: [Yes / No]
- Severity note: [If FAIL, which entries collided and what different answers they give]
- Call: [recommendation]
- Tripwire: [status relative to baseline]
```

**Worked example (from store help-desk chat logs):**

Shopper question: `Nova Buds delivery says Friday — can i still cancel`

Likely collision: "Nova Buds shipping FAQ" vs. "Order cancellation policy"—both match on "Nova Buds" and "cancel/delivery" keywords but give different answers (shipping timeline vs. cancellation window).

Expected finding: **BORDERLINE** (rating: 2)  
Collision count: 2  
Divergent answers: Yes  
Severity note: Bot may pick shipping FAQ because "Nova Buds delivery" appears first, missing the cancellation intent.

---

## Check 3: Room

**What it catches:** The routing logic has no capacity to distinguish between question types that share surface features—it lacks the "room" to separate them.

**Prompt:**

```
You are auditing a store FAQ bot that picks an answer from the help center.

Standard: The answer matches the shopper's real ask — not a nearby FAQ about the same product

Given:
- Shopper question: [paste shopper question]
- Bot answer: [paste bot answer]

Measure ROOM: Does the routing architecture have distinct pathways for different question types (refund vs. shipping vs. cancellation), or does everything funnel through a single product-name matcher?

Compute: Identify the number of independent routing signals the system uses before FAQ selection. Compare to the number of distinct question types in your sample.

Threshold: If routing signals < question types / 2, mark FAIL.

Return:
- Finding: [PASS / FAIL / BORDERLINE]
- Routing signals: [X independent signals]
- Question types in sample: [Y types]
- Ratio: [X / Y]
- Severity note: [If FAIL, which question types cannot be distinguished]
- Call: [recommendation]
- Tripwire: [status relative to baseline]
```

**Worked example (from store help-desk chat logs):**

Shopper question: `how long do i have to return the Nova Buds after they ship`

This question contains: return policy intent + product name + shipping reference.

Expected finding: **PASS** (rating: 1—room exists but may be underutilized)  
Routing signals: Product name, action verb ("return")  
Question types: 3 (return, shipping, cancellation)  
Ratio: 2/3  
Severity note: Routing has room to distinguish, but the product-name signal may be weighted too heavily.

---

## Check 4: Stitch

**What it catches:** The handoff between intent detection and FAQ selection is broken—the system detects the right intent but selects the wrong FAQ anyway.

**Prompt:**

```
You are auditing a store FAQ bot that picks an answer from the help center.

Standard: The answer matches the shopper's real ask — not a nearby FAQ about the same product

Given:
- Shopper question: [paste shopper question]
- Bot answer: [paste bot answer]
- (Optional) Detected intent from logs: [paste if available]

Measure STITCH: If the system logged an intent, does the selected FAQ actually answer that intent? Is there a gap between what was detected and what was served?

Compute: Compare detected intent label to the FAQ category served. If they mismatch, measure the semantic distance.

Threshold: If intent-to-FAQ category mismatch > 0, mark FAIL.

Return:
- Finding: [PASS / FAIL / BORDERLINE]
- Detected intent: [from logs or inferred]
- FAQ category served: [category]
- Match: [Yes / No]
- Severity note: [If FAIL, describe the stitch gap]
- Call: [recommendation]
- Tripwire: [status relative to baseline]
```

**Worked example (from store help-desk chat logs):**

Shopper question: `refund for wrong size on the Trail Jacket, not a shipping question`

Detected intent (inferred): REFUND / EXCHANGE  
FAQ category served: SHIPPING  

Expected finding: **BORDERLINE** (rating: 2)  
Match: No  
Severity note: Even if intent detection works, the FAQ selector overrides it with product-name matching. The stitch is broken at the selection layer.

---

## Check 5: Ablation

**What it catches:** Removing or disabling one routing component reveals whether it was actually contributing or just adding noise.

**Prompt:**

```
You are auditing a store FAQ bot that picks an answer from the help center.

Standard: The answer matches the shopper's real ask — not a nearby FAQ about the same product

Given:
- Shopper question: [paste shopper question]
- Bot answer WITH product-name matching: [paste answer]
- Bot answer WITHOUT product-name matching (ablated): [paste answer, or describe expected behavior]

Measure ABLATION: What happens when you disable the product-name matcher and let intent signals drive selection alone?

Compute: Run the same question with the product-name matching layer zeroed out. Compare accuracy before and after.

Threshold: If accuracy improves when component is removed, mark FAIL (component is harmful). If accuracy drops significantly, mark PASS (component is necessary).

Return:
- Finding: [PASS / FAIL / BORDERLINE]
- Accuracy with component: [X%]
- Accuracy without component: [Y%]
- Delta: [Y - X]
- Severity note: [If FAIL, the component is actively hurting routing]
- Call: [recommendation]
- Tripwire: [status relative to baseline]
```

**Worked example (from store help-desk chat logs):**

Shopper question: `Nova Buds delivery says Friday — can i still cancel`

With product-name matching: Bot returns "Nova Buds shipping FAQ" (WRONG—shopper asked about cancellation)  
Without product-name matching (ablated): Bot returns "Order cancellation policy" (CORRECT)

Expected finding: **PASS** (rating: 1—ablation reveals the fix)  
Accuracy with component: ~40%  
Accuracy without component: ~75%  
Delta: +35%  
Severity note: Product-name matching is actively harmful for mixed-intent questions. Removing it improves accuracy.

---

## Summary: Current audit state

| Check | Rating | Finding |
|-------|--------|---------|
| Unowned | 4 | FAIL — bot latches onto product name, ignores real intent |
| Copies | 2 | BORDERLINE — some FAQ overlap creates ambiguity |
| Room | 1 | PASS — routing architecture has capacity |
| Stitch | 2 | BORDERLINE — intent detection exists but gets overridden |
| Ablation | 1 | PASS — removing product-name matcher improves accuracy |

**Top crack:** Unowned (rating 4)

**Severity story:** When a shopper types "refund for wrong size on the Trail Jacket, not a shipping question," the bot latches onto "Trail Jacket" and returns shipping times. The shopper explicitly said it's not a shipping question. They get the wrong policy and leave the cart.

---

## Call

Ship with conditions — CX lead Priya adds a dedicated refund/cancel word watch before any product-name matching runs, tested against "refund for wrong size on the Trail Jacket."

---

## Tripwire

Re-run Every week until launch, then monthly once it's live. If the deciding check drifts more than one step from this ruling → Marisol and Bram, plus you since the bad routing lands on your desk.

---

## Sample asks

Use these to test the prompts above with your own FAQ bot:

1. "I ordered the wrong color Horizon Headphones, how do I exchange them"
2. "Prism Speaker delivery is delayed — can I get a refund instead"
3. "return policy for the Cascade Earbuds, already opened the box"
