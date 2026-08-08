{
  "spec_name": "Store FAQ bot that picks an answer from the help center",
  "description": "Review routine for auditing whether the store FAQ bot routes shopper questions to the correct help-center answer instead of latching onto product names.",
  "stakes": "Shoppers get the wrong policy and leave the cart",
  "standard_line": "The answer matches the shopper's real ask — not a nearby FAQ about the same product",

  "change_triggers": [
    "Any update to the FAQ bot's matching logic or embedding model",
    "New product names added to the help center",
    "Changes to refund, cancellation, or shipping policy content",
    "Complaints about wrong answers spike above 3 per day",
    "Pre-launch or post-launch milestone reached"
  ],

  "calendar_floor": {
    "pre_launch": "weekly",
    "post_launch": "monthly",
    "note": "Re-run every week until launch, then monthly once it's live"
  },

  "reviewer_roles": [
    {
      "role": "CX lead",
      "name": "Priya",
      "responsibility": "Adds dedicated refund/cancel word watch before any product-name matching runs"
    },
    {
      "role": "Escalation contact",
      "name": "Marisol",
      "responsibility": "Notified if deciding check drifts more than one step from ruling"
    },
    {
      "role": "Escalation contact",
      "name": "Bram",
      "responsibility": "Notified if deciding check drifts more than one step from ruling"
    }
  ],

  "sampling_rule": {
    "source": "Store help-desk chat logs",
    "sample_size": "Minimum 10 questions per review cycle",
    "selection_criteria": "Include questions containing product names alongside intent keywords (refund, cancel, return, shipping)",
    "must_include_patterns": [
      "Questions mentioning product name + refund",
      "Questions mentioning product name + cancel",
      "Questions mentioning product name + return timing"
    ]
  },

  "specimen_sentences": [
    "how long do i have to return the Nova Buds after they ship",
    "Nova Buds delivery says Friday — can i still cancel",
    "refund for wrong size on the Trail Jacket, not a shipping question"
  ],

  "usage_reality": "Short mobile questions with product names in the middle",

  "checks": {
    "unowned": {
      "rating": 4,
      "description": "Does the bot leave any part of the shopper's question unaddressed?",
      "measurement": "Count of intent tokens (refund, cancel, return, exchange) in the question that receive no corresponding answer content",
      "threshold": "0 unowned intents per question",
      "is_deciding_check": true
    },
    "copies": {
      "rating": 2,
      "description": "Does the bot duplicate content or repeat the same FAQ snippet for different intents?",
      "measurement": "Max cross-answer similarity between L2-normalized answer embeddings (cosine similarity of flattened vectors)",
      "threshold": "< 0.85 similarity between answers to distinct intents in same session"
    },
    "room": {
      "rating": 1,
      "description": "Does the answer have room to address the actual question, or is it stuffed with irrelevant product info?",
      "measurement": "Ratio of answer tokens directly addressing the stated intent vs. total answer tokens",
      "threshold": ">= 0.6 relevance ratio"
    },
    "stitch": {
      "rating": 2,
      "description": "When the question has multiple parts, does the bot stitch them into a coherent response?",
      "measurement": "Count of explicit transitions or conjunctions linking multi-part answers",
      "threshold": ">= 1 stitch marker per multi-intent question"
    },
    "ablation": {
      "rating": 1,
      "description": "If you remove the product name from the question, does the bot still route to the correct policy?",
      "measurement": "Ablation delta — compare answer with product name present vs. product name removed",
      "threshold": "Answer category must remain identical when product name is ablated"
    }
  },

  "top_crack": "unowned",
  "top_crack_note": "The bot leaves the shopper's actual intent (refund, cancel) unaddressed because it latches onto the product name and returns shipping info instead",

  "attach_or_it_doesnt_count_gate": {
    "required_attachments": [
      "Screenshot or log excerpt showing the question and the bot's answer",
      "Per-check measurement values for each sampled question",
      "Comparison to previous cycle's measurements"
    ],
    "rule": "Review cycle is invalid without all three attachments"
  },

  "ship_call": {
    "decision": "Ship with conditions",
    "condition": "CX lead Priya adds a dedicated refund/cancel word watch before any product-name matching runs, tested against \"refund for wrong size on the Trail Jacket.\""
  },

  "tripwire": {
    "trigger": "If the deciding check drifts more than one step from this ruling",
    "notify": ["Marisol", "Bram", "you since the bad routing lands on your desk"],
    "cadence": "Every week until launch, then monthly once it's live"
  },

  "cycle_verdict": "Hold my rating — I'll defend it"
}