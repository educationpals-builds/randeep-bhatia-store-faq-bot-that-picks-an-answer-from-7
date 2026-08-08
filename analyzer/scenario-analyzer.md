# Store FAQ Bot Routing Analyzer

Machine-readable analyzer for auditing whether the store FAQ bot correctly routes shopper questions to the right help-center answer.

## Domain

- **System under audit**: Store FAQ bot that picks an answer from the help center
- **Failure mode**: Shoppers ask about refunds, but the FAQ bot answers with shipping times because it latched onto the product name
- **Stakes**: Shoppers get the wrong policy and leave the cart
- **Input profile**: Short mobile questions with product names in the middle
- **Source**: Store help-desk chat logs

## Pass Bar

The answer matches the shopper's real ask — not a nearby FAQ about the same product

---

## Analyzer Schema

```yaml
analyzer:
  id: faq-bot-routing-analyzer
  version: 1.0.0
  domain: store-faq-routing

input:
  type: shopper_question
  format: text
  characteristics:
    - short_mobile_format
    - product_name_embedded
    - intent_keyword_present

checks:
  - id: unowned
    name: Unowned intent
    description: Does the bot recognize the shopper's actual intent (refund, cancel, return) before latching onto product name?
    severity_rating: 4
    measurement: mass-across-boundary
    threshold: "≥ 0.60 of attention mass on intent tokens before product-name tokens"
    fail_example:
      input: "refund for wrong size on the Trail Jacket, not a shipping question"
      observed: Bot routes to Trail Jacket shipping FAQ
      expected: Bot routes to refund policy FAQ

  - id: copies
    name: Duplicate signal copies
    description: Are multiple FAQ candidates receiving similar attention, causing confusion?
    severity_rating: 2
    measurement: max-cross-head-similarity
    threshold: "< 0.70 cosine similarity between L2-normalized flattened per-head maps"
    fail_example:
      input: "Nova Buds delivery says Friday — can i still cancel"
      observed: Both shipping-status and cancellation FAQs score nearly equal
      expected: Cancellation FAQ scores distinctly higher

  - id: room
    name: Headroom for disambiguation
    description: Is there enough entropy in attention distribution to distinguish intent from product?
    severity_rating: 1
    measurement: per-head-entropy
    threshold: "≥ 1.2 bits versus uniform distribution"
    fail_example:
      input: "how long do i have to return the Nova Buds after they ship"
      observed: Attention collapses to "Nova Buds" token cluster
      expected: Attention spreads across "return," "how long," and "Nova Buds"

  - id: stitch
    name: Stitch coherence
    description: Does the final answer stitch together the right FAQ section with the shopper's actual question?
    severity_rating: 2
    measurement: ablation-delta
    threshold: "≥ 0.15 output change when intent tokens are masked"
    fail_example:
      input: "refund for wrong size on the Trail Jacket, not a shipping question"
      observed: Masking "refund" and "wrong size" changes output < 5%
      expected: Masking intent tokens should flip the selected FAQ

  - id: ablation
    name: Ablation sensitivity
    description: Does zeroing the product-name head change the routing decision appropriately?
    severity_rating: 1
    measurement: ablation-delta
    threshold: "< 0.30 output change when product-name head is zeroed"
    fail_example:
      input: "Nova Buds delivery says Friday — can i still cancel"
      observed: Zeroing product-name attention flips answer entirely
      expected: Intent should drive routing even without product-name signal

deciding_check:
  id: unowned
  rating: 4
  rationale: "The bot latches onto product names before recognizing intent keywords like 'refund' or 'cancel', causing wrong-policy answers"

output:
  format: structured_findings
  fields:
    - check_id
    - pass_fail
    - measurement_value
    - threshold
    - evidence
    - severity

  summary:
    - total_checks: 5
    - passed: integer
    - failed: integer
    - deciding_check_status: pass | fail
    - overall_ruling: ship | hold | ship_with_conditions

ruling:
  call: ship_with_conditions
  condition: "CX lead Priya adds a dedicated refund/cancel word watch before any product-name matching runs, tested against \"refund for wrong size on the Trail Jacket.\""
  owner: Priya (CX lead)

tripwire:
  cadence: "Every week until launch, then monthly once it's live"
  drift_threshold: "If the deciding check drifts more than one step from this ruling"
  notify:
    - Marisol
    - Bram
    - "you since the bad routing lands on your desk"
```

---

## Execution Flow

1. **Ingest** shopper question from help-desk chat logs
2. **Tokenize** and identify intent tokens vs. product-name tokens
3. **Run five checks** in order: unowned → copies → room → stitch → ablation
4. **Measure** each check against its threshold
5. **Flag** any check below threshold with severity rating
6. **Evaluate** deciding check (unowned) status
7. **Apply** ruling logic based on check outcomes
8. **Emit** structured findings with call and tripwire

## Sample Input

```
how long do i have to return the Nova Buds after they ship
Nova Buds delivery says Friday — can i still cancel
refund for wrong size on the Trail Jacket, not a shipping question
```

## Expected Output Shape

```json
{
  "findings": [
    {
      "check_id": "unowned",
      "pass_fail": "fail",
      "measurement_value": 0.42,
      "threshold": "≥ 0.60",
      "evidence": "Intent token 'refund' received 18% attention vs 'Trail Jacket' at 64%",
      "severity": 4
    }
  ],
  "summary": {
    "total_checks": 5,
    "passed": 2,
    "failed": 3,
    "deciding_check_status": "fail",
    "overall_ruling": "ship_with_conditions"
  },
  "call": "Ship with conditions — CX lead Priya adds a dedicated refund/cancel word watch before any product-name matching runs, tested against \"refund for wrong size on the Trail Jacket.\"",
  "tripwire": "Re-run Every week until launch, then monthly once it's live. If the deciding check drifts more than one step from this ruling → Marisol and Bram, plus you since the bad routing lands on your desk."
}
```
