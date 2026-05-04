# decision-check

A Claude skill that surfaces the right questions before you commit to a data-driven decision.

## What it does

You feed it a claim ("conversion dropped 12%", "users prefer the new layout", "let's A/B test this with 10% for a week") and it returns 4-7 plain-language questions you should think about before acting.

It does not compute statistics. It is not a substitute for an analyst. The goal is catching the dumb mistakes (sample bias, missing segments, confounded comparisons) that cost real money in production.

## When to use it

- You are about to interpret a metric movement
- You are planning an A/B test or rollout
- Someone said "the data shows..." and you want to gut-check the inference
- You are reading user feedback and trying to decide if it is signal or noise

## When not to use it

Pure coding tasks. Brainstorming. Reversible low-stakes choices. If you are already walking through the questions yourself, skip it.

## Install

```bash
git clone https://github.com/rgoulartai/decision-check.git ~/.claude/skills/decision-check
```

Claude will auto-discover the skill on the next session.

## Use

Two ways:

1. Auto-suggest. When Claude detects a triggering claim in conversation, it offers to run the check. Say yes.
2. Manual. Type `/decision-check <the claim>` or "run the check on this".

## Output shape

```
Decision check on: [restated claim]

Questions worth sitting with:
1. ...
2. ...
3. ...

My read (optional):
- Biggest risk I see: [one line]
```

## Examples

See `examples/` for case studies.

## License

MIT.
