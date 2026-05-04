# Example: conversion dropped 12% last month

A common shape. Someone in a leadership meeting says *"conversion dropped 12% last month, we should roll back the redesign that shipped on the 1st."* Pressure builds toward a decision before anyone has stress-tested the inference.

## What you'd type

> /decision-check conversion dropped 12% last month, we should roll back the redesign

## What the skill returns

**Decision check on:** Conversion dropped 12% last month → roll back the redesign.

**Questions worth sitting with:**

1. Is 12% bigger than the normal month-to-month bounce for this metric? What does "noisy but fine" usually look like over the last 12 months?
2. Did the drop happen across all segments, or is it concentrated in one (device, channel, new vs. returning, geography)?
3. What else changed last month besides the redesign? Marketing spend, seasonality, a pricing change, a data pipeline update, an external event?
4. When the redesign was tested before launch (if it was), what did that test predict?
5. If we roll back and conversion does not come back, what is our next move?

**Biggest risk I see:** Rolling back treats the redesign as the cause before we have ruled out the alternatives. If the real cause is something else, the rollback will not fix conversion AND the redesign work is wasted.

## Why this matters

The 12% number sounds urgent. The rollback sounds decisive. Both can be wrong if the drop is partly seasonal noise, partly a pricing change that shipped on the 3rd, and partly a tracking pipeline glitch on the 17th.

The skill does not answer the question for you. It refuses to let the question stay underspecified.
