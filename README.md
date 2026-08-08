# Store FAQ bot that picks an answer from the help center

A five-check audit for FAQ bots that latch onto product names instead of answering the shopper's actual question.

---

## Verdict

**Ship with conditions** — CX lead Priya adds a dedicated refund/cancel word watch before any product-name matching runs, tested against "refund for wrong size on the Trail Jacket."

---

## The problem

Shoppers ask about refunds, but the FAQ bot answers with shipping times because it latched onto the product name. Fix that before the busy sale week.

**What breaks:** Shoppers get the wrong policy and leave the cart

**Pass bar:** The answer matches the shopper's real ask — not a nearby FAQ about the same product

---

## Tripwire

Re-run Every week until launch, then monthly once it's live. If the deciding check drifts more than one step from this ruling → Marisol and Bram, plus you since the bad routing lands on your desk.

---

## Deciding check

**Unowned** — scored 4/5

The bot has no dedicated owner for refund/cancel intent. Product-name matching fires first, so "refund for wrong size on the Trail Jacket" routes to Trail Jacket shipping info instead of the refund policy.

---

## Worked example

**Specimen:** Store FAQ bot that picks an answer from the help center

**Real inputs tested** (from Store help-desk chat logs):

- how long do i have to return the Nova Buds after they ship
- Nova Buds delivery says Friday — can i still cancel
- refund for wrong size on the Trail Jacket, not a shipping question

**Usage reality:** Short mobile questions with product names in the middle

**Check scores:**
| Check | Score |
|-------|-------|
| Unowned | 4 |
| Copies | 2 |
| Room | 1 |
| Stitch | 2 |
| Ablation | 1 |

---

## One-paste rebuild

To run this audit on your own FAQ bot:

1. Name the bot and what it's supposed to do
2. State what breaks when it routes wrong
3. Paste 3–5 real failing inputs from your logs
4. Walk the five checks — score each 1–5
5. Identify the deciding check (highest score = biggest crack)
6. Make a call: ship, hold, or ship with conditions
7. Set a tripwire: cadence, trigger, and who wakes up

See [charter.md](charter.md) for the full audit. See [METHOD.md](METHOD.md) for the five checks explained.

---

## Sample asks

A stranger with their own FAQ bot can paste inputs like:

- "My checkout bot keeps answering warranty questions with return-window info because both mention '30 days'"
- "Support bot routes 'cancel my subscription' to 'how to subscribe' because it matches on the word 'subscription'"
- "Product finder answers sizing questions with availability info when the item name appears in both"

The audit walks the same five checks and returns a scored finding, a call, and a tripwire for their bot.

<!-- educationpals-build-verified -->
