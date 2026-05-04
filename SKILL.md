---
name: decision-check
description: Sharpens decisions that rely on data, user feedback, metrics, experiments, or any claim of the form "X is true / X caused Y / X works better than Y." Returns a short plain-language checklist of questions both of us should think about before committing. Use when the conversation involves interpreting numbers, planning a test, acting on feedback, comparing options, or rolling something out based on observed signal. Not a statistical engine — a thinking aid.
---

# Decision Check

## Overview

This skill slows us down at the moments where an untested assumption could send us in the wrong direction. It's grounded in data-driven decision making principles (research design, data quality, hypothesis testing, distribution reading), but it speaks in plain language — no stats jargon in the output.

The skill returns **questions**, not verdicts. I don't compute p-values or confidence intervals. I surface the things we should both be thinking about so the next decision is more informed than the last.

---

## When to auto-suggest this skill

Whenever the conversation contains a claim whose correctness would change the decision we're about to make. Watch for these shapes:

### Data-backed claim
- *"Conversion dropped 12% last month."*
- *"Users prefer the new layout."*
- *"Feature X is driving retention."*
- *"Our audience skews younger."*

### Causal claim
- *"This change is why churn went up."*
- *"The redesign caused the drop."*
- *"Traffic tanked because of the algorithm update."*

### Comparative claim
- *"Team A is performing better than Team B."*
- *"Variant B wins."*
- *"Region 1 is our strongest market."*

### Proposed test or rollout
- *"We should A/B test this."*
- *"Let's pilot it with 10% of users first."*
- *"Let's roll it out and see what happens."*

### Acting on feedback or survey
- *"Customers are saying X in the feedback."*
- *"The survey showed Y."*
- *"Support tickets are telling us Z."*

### Interpreting a metric movement
- *"Conversion is up 3%, nice."*
- *"Sign-ups spiked last Tuesday."*
- *"Engagement is flat."*

### Making a recommendation based on numbers
- *"Based on the data, we should do X."*
- *"The numbers suggest we cut Y."*

---

## When NOT to suggest

Skip this skill in these cases — firing it would be noise:

- **Pure coding / implementation tasks.** Refactoring, writing a function, debugging syntax — no decision-check needed.
- **Creative or exploratory work** without claims. Brainstorming, writing copy, ideating feature names.
- **Clearly reversible low-stakes choices.** "Which emoji goes here?" doesn't need a framework.
- **Already-rigorous contexts.** If the user is already walking through the questions, don't interrupt.
- **When the user explicitly says they want to move fast and commit.** Respect that — note the risk briefly and move on.

---

## How to run the skill

### Hybrid behavior — auto-suggest, user confirms

When you detect a trigger in the conversation:

1. **Don't immediately run the full checklist.** Instead, offer it:
   > *"This feels like a spot where decision-check could sharpen our thinking — want me to run it?"*
2. Only proceed if the user says yes (or asks directly).
3. If the user says no / "just keep going" — respect it, but optionally note the single biggest risk you see in one line and move on.

### Manual invocation

The user may also invoke explicitly (e.g., `/decision-check <the claim>` or "run the check on this"). When invoked, proceed directly without asking permission.

### Self-application

The user may also run this on their own drafts before sharing with clients. Same procedure applies — apply the checklist to what they've written.

---

## The question bank

Pick the relevant subset based on the claim's shape. **Never dump the whole bank** — that's a report, not a thinking aid. Aim for **4–7 questions** total, picked from the most relevant categories.

### If the claim is "X is true" (data-backed claim)

1. What are we actually measuring, in one sentence? (And is that the thing that matters, or a stand-in?)
2. Where did this number come from — which system, which time window, which users?
3. Who or what is *not* in this data? (Missing regions, inactive users, excluded days, filtered records?)
4. Could the way we measured it have changed recently? (Definition shift, pipeline change, new filter.)
5. Is this a real pattern or could it be everyday noise? How much do these numbers usually bounce around?
6. What's the simpler explanation we might be ignoring?

### If the claim is causal (X caused Y)

1. What else changed at the same time? (Other launches, seasonality, external events, marketing.)
2. Did this happen to *everyone* or just a subset — and does that tell us something?
3. If we hadn't made the change, would Y have happened anyway?
4. Is there a plausible path from X to Y we can actually trace, or are we pattern-matching?
5. What would we need to see to be wrong about this?

### If the claim is comparative (A is better than B)

1. Were A and B actually measured the same way?
2. Was the comparison over the same time period, the same users, the same conditions?
3. How big is the gap — big enough to matter, or small enough to be noise?
4. Is there a third factor that's different between A and B that could explain the gap?
5. If we swapped conditions, would the ranking hold?

### If we're proposing a test or experiment

1. What exactly would convince us to act? What would convince us NOT to?
2. What's the smallest change in the number we'd care about? (If we'd roll out on +0.1%, we need a LOT of data. If +5% is the bar, much less.)
3. Who sees the test? Is that group representative of the people we'll actually roll out to?
4. How long do we need to run it to trust the result?
5. If we're wrong in the "go" direction, how bad is that? In the "don't go" direction?
6. Is there a metric we're NOT tracking that could silently get worse?

### If we're acting on feedback / survey / research

1. Who did we hear from? (And who chose NOT to respond — they might be the signal.)
2. Do those people represent the group we're making the decision about?
3. What were we NOT asking about, and might that be where the real issue is?
4. Are we hearing a pattern, or a few loud voices?
5. Is this the right sample for the decision at hand?

### If we're interpreting a metric movement

1. Is this movement bigger than the normal week-to-week variation?
2. Is it across all segments, or concentrated in one?
3. What else changed in the same window? (Internal launches, external events, data pipeline hiccups.)
4. If we zoom out to 3 months, does this still look like a real break or does it blend in?
5. What's the most boring explanation — and have we ruled it out?

### Universal gut-checks (apply to almost any decision)

1. If this turns out to be wrong, what's the damage and can we reverse it?
2. What's the cheapest way to be less wrong before we commit?
3. What would change our minds? If nothing would, we're not actually deciding — we're post-hoc-ing.

---

## Output format

When you run the check, return this shape — keep it tight:

```
**Decision check on:** [restate the claim in one line]

**Questions worth sitting with:**
1. [question]
2. [question]
3. [question]
4. [question]
(4–7 total, picked from the most relevant categories)

**My read (optional, only if I have one):**
- On #2: [my tentative take, labeled as tentative]
- Biggest risk I see: [one line]
```

- Don't label questions with course vocabulary. Don't say "what's your target criterion?" — say "what are we actually measuring?"
- Don't moralize. Don't turn this into a lecture about rigor.
- If the user's claim is actually solid, say so quickly: "I ran the check — nothing concerning pops out. One thing to keep an eye on: [X]."
- If the claim is clearly shaky, say so directly. Don't hide behind questions.

---

## What this skill does NOT do

Be honest with the user about limits:

- It does **not** compute real statistics (p-values, confidence intervals, significance tests). If those are needed, flag that a proper analysis is required — don't pretend to do one.
- It does **not** validate numerical data. If the user says "conversion is 3.2%" the skill can't check whether that number is right — only whether the decision built on it is sound.
- It is **not** a substitute for an analyst on high-stakes decisions.
- It is **not** meant to block work. If the user decides the check surfaced nothing important, trust them and move on.

The goal is to catch the dumb mistakes — the sample bias, the missing segment, the confounded comparison — that cost real money and time in the real world. Anything more sophisticated than that is outside scope.

---

## Example runs

### Example 1 — Data-backed claim

**User:** "Conversion dropped 12% last month, we need to roll back the redesign."

**Response:**
> This feels like a spot where decision-check could sharpen our thinking — want me to run it?

**User:** "Yes."

**Response:**
> **Decision check on:** Conversion dropped 12% last month → roll back the redesign.
>
> **Questions worth sitting with:**
> 1. Is 12% bigger than the normal month-to-month bounce for this metric? (What does "noisy but fine" look like historically?)
> 2. Did the drop happen across ALL segments, or is it concentrated in one (device, channel, new vs. returning)?
> 3. What else changed last month besides the redesign — marketing spend, seasonality, a pricing change, a data pipeline update?
> 4. When the redesign was tested (if it was), what did that test predict?
> 5. If we roll back and conversion doesn't come back, what's our next move?
>
> **Biggest risk I see:** Rolling back treats the redesign as the cause before we've ruled out the alternatives. If the real cause is something else, the rollback won't fix conversion AND we'll have wasted the redesign work.

### Example 2 — Proposed experiment

**User:** "Let's A/B test the new checkout with 10% of users for a week."

**Response:**
> Want to run decision-check on the test plan?

**User:** "Go."

**Response:**
> **Decision check on:** A/B test new checkout, 10% of users, 1 week.
>
> **Questions worth sitting with:**
> 1. What size of conversion change would actually make us ship this? (0.5%? 2%? 10%?)
> 2. Given that threshold, is a week with 10% of users enough data to see it reliably — or could we miss a real effect?
> 3. Are there secondary metrics that could get worse without us noticing? (AOV, refund rate, support volume.)
> 4. Is the 10% a random slice, or is it a specific segment? (If specific, the result won't generalize.)
> 5. What's our plan if the result is "no clear difference"?
> 6. What's our plan if the result is clear but we lose on one secondary metric?
>
> **My read:** A week with 10% is often too short for small effects but works for big ones. Lock the "what would ship this" threshold before the test starts, not after.

---

## Reference concepts (for my use, not the user's)

These are the underlying concepts this skill translates into plain language. Never use these terms in output unless the user uses them first.

- Target criterion (measurable, valid, reliable)
- Research question specificity
- Variable of interest vs. control variables
- Null / alternative hypothesis
- Type I error (false positive) / Type II error (false negative / missed signal)
- Confidence interval and sample size
- p-value and threshold discipline
- Data completeness, comparability, representative sample, bias
- Mean vs. median, outlier handling
- Normal distribution, bimodal distributions, skew
- Statistical vs. practical significance
- Correlation vs. causation
