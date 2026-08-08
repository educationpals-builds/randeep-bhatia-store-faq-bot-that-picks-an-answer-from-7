# The Five Checks: PRISM

When a setup claims to split work across multiple paths—like an FAQ bot routing shoppers to the right answer—these five checks reveal whether the split is real or just cosmetic.

---

## P — Partition the Space

Does each path own a distinct slice of the input space, or do they overlap?

For a store FAQ bot, this means: does the refund path own refund questions, the shipping path own shipping questions, and so on—with no ambiguous middle ground where both could fire?

**What to measure:** Count inputs that could legitimately route to more than one path. If that number is high, the partition is leaky.

---

## R — Run in Parallel

Can the paths operate independently, or does one block another?

A well-split bot lets the refund-detection logic and the shipping-detection logic each do their job without waiting on each other. If product-name matching runs first and claims the input before intent matching gets a chance, the paths aren't truly parallel.

**What to measure:** Trace the execution order. Note any path that preempts others before they can vote.

---

## I — Individuate the Pattern

Does each path recognize its own pattern, or do they all latch onto the same surface feature?

When the FAQ bot sees "Nova Buds" and routes to shipping info regardless of whether the shopper asked about returns, cancellations, or delivery—every path is responding to the product name instead of the actual intent.

**What to measure:** Feed inputs that share a surface feature (like a product name) but differ in intent. Count how often the wrong path fires.

---

## S — Stitch the Spectra

When paths disagree, is there a principled way to combine their signals?

If the refund path says "maybe" and the shipping path says "definitely," does the bot have a rule for resolving that conflict? Or does it just pick whichever path spoke loudest?

**What to measure:** Identify inputs where multiple paths activate. Document how the final answer was chosen.

---

## M — Map What Each Head Sees

Can you trace exactly what each path attended to in the input?

For the store FAQ bot, this means: can you show that the refund path looked at "refund for wrong size" while the shipping path looked at "Trail Jacket"? If you can't map attention, you can't debug misroutes.

**What to measure:** For a sample of inputs, annotate which tokens or phrases each path used to make its decision.

---

## The Anti-Pattern: Collapse to Monochrome

When all five checks fail, the setup has collapsed to monochrome—every path sees the same thing and responds the same way. The "split" is an illusion.

**Symptoms:**
- One surface feature (like a product name) dominates routing
- Paths fire in a fixed order, not based on input content
- You can't explain why path A won over path B
- Changing the intent word ("refund" → "cancel") doesn't change the route
- The bot gives shipping answers to refund questions because both mention the same product

**The fix:** Rebuild so each path owns its slice, runs independently, recognizes its own pattern, combines signals deliberately, and maps its attention transparently.

---

*These five checks—Partition, Run, Individuate, Stitch, Map—form the PRISM framework. Apply them to any setup that claims to split work, and you'll see whether the split is real.*
