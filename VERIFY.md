# Verify: Store FAQ bot that picks an answer from the help center

## What this check confirms

A stranger can run their own FAQ bot specimen through `/play` and confirm the tool surfaces the **unowned** check finding — the deciding check for this audit — and demands a numeric measurement for it.

---

## Stranger verification steps

### 1. Open `/play` with your own FAQ bot specimen

Bring a setup where your FAQ bot picks answers from a help center or knowledge base. You need:

- A description of what the bot is supposed to do
- What breaks when it routes to the wrong answer
- Three to five real failing inputs from your logs

### 2. Walk the five checks

The tool will walk you through each check conversationally. Watch for the **unowned** check — this is the deciding check that surfaced in the builder's audit.

For the builder's specimen (Store FAQ bot that picks an answer from the help center), the unowned check scored **4** — the highest severity. The bot latched onto product names like "Nova Buds" or "Trail Jacket" and routed to shipping FAQs when shoppers were actually asking about refunds or cancellations.

### 3. Confirm the deciding-check finding surfaces

When the tool reaches the unowned check for your specimen, it must:

- Name a specific failure pattern (not a category)
- Propose a finding grounded in your real inputs
- Demand a numeric measurement that would confirm the finding

Example from the builder's run:

> **Finding:** The bot routes "refund for wrong size on the Trail Jacket, not a shipping question" to shipping FAQ because it matched "Trail Jacket" before parsing "refund."
>
> **Measurement demanded:** What percentage of refund/cancel questions get routed to shipping or delivery FAQs?

### 4. Check that the measurement is numeric and confirmable

The tool must not accept vague assessments. Valid measurements:

- "4 out of 10 refund questions routed to shipping FAQ"
- "Unowned rate: 40%"
- "3 of the 5 test inputs failed the pass bar"

Invalid (should be rejected):

- "It seems to happen sometimes"
- "The routing feels off"
- "Probably a problem"

---

## Pass bar for this verification

> The answer matches the shopper's real ask — not a nearby FAQ about the same product

Your specimen passes verification when:

1. The tool surfaces the unowned check (or whichever check scores highest for your specimen)
2. The finding names a specific failure with a real input
3. The tool demands a numeric measurement before scoring
4. The final audit includes a call, a standing rule, and a tripwire with an owner

---

## Builder's tripwire (reference)

Re-run Every week until launch, then monthly once it's live. If the deciding check drifts more than one step from this ruling → Marisol and Bram, plus you since the bad routing lands on your desk.

Your verification should produce a tripwire with the same structure: a cadence, a drift threshold, and named owners.
