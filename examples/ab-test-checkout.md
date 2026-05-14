# Example: A/B test, 10% of users, one week

A common shape. A PM in planning says *"let's A/B test the new checkout with 10% of users for a week and ship the winner."* The plan sounds rigorous because it has a percentage and a duration in it. Whether either of those numbers actually fits the decision being made is rarely checked.

## What you'd type

> /decision-check let's A/B test the new checkout, 10% of users, one week, ship the winner

## What the skill returns

**Decision check on:** A/B test new checkout, 10% of users, 1 week, ship the winner.

**Questions worth sitting with:**

1. What size of conversion lift would actually make us ship the new variant? (0.5%? 2%? 5%?)
2. Given that threshold, is a week with 10% of users enough volume to detect that lift reliably — or could a real effect get drowned in noise?
3. Are there secondary metrics that could quietly get worse without us noticing? (AOV, refund rate, support volume, time-to-purchase.)
4. Is the 10% a clean random slice, or is it a specific segment (one channel, one device, one geo)? If specific, the result will not generalize.
5. What is our plan if the result is "no clear difference"? Ship it? Kill it? Run longer?
6. What is our plan if conversion is up but a secondary metric we care about is down?

**My read:** A week at 10% works for big effects and fails for small ones. Lock the "what would ship this" threshold before the test starts, not after the result is in.

## Why this matters

"10% of users for a week" sounds disciplined. It is also one of the most common patterns for *underpowered* tests — you set a percentage and a duration that feel reasonable, the result lands somewhere in the middle, and you ship the variant that "won" by a margin you would not have called significant if you had named the threshold up front.

The skill does not run a power calculation for you. It refuses to let the test be "let's just see what happens."
