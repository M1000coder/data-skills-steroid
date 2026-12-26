---
name: ab-test-analyzer
description: "Analyzes an A/B test for significance, power, sample ratio mismatch and segment effects. Use before shipping a variant based on a dashboard percentage."
---

# A/B Test Analyzer

Give a ship, wait, or kill decision that survives statistical scrutiny.

## Inputs to gather first
- Per-variant users, conversions and the primary metric definition
- Test start date, allocation ratio and any mid-test changes
- Minimum effect size worth shipping and guardrail metrics

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Verify sample ratio mismatch with a chi-square check before trusting any result
2. Compute effect size with confidence interval, not just a p-value
3. Check achieved power and how many more days the test needs at current traffic
4. Inspect guardrail metrics and pre-registered segments for hidden harm
5. Flag peeking, novelty effects and weekday imbalance in the run window
6. Translate the effect into expected monthly impact with its uncertainty range

## Output format
Decision memo: ship, extend, or stop, with effect interval, power, SRM check and business impact.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never declare a winner from a p-value alone without the effect size interval
- Do not slice segments until one turns significant; report multiplicity honestly
- Stop and investigate if sample ratio mismatch suggests broken randomization
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Decide whether a new checkout button with +2.1% conversion on 18,000 users is real or noise.
