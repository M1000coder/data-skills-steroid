---
name: dataset-bias-auditor
description: "Audits a training dataset for representation gaps, label imbalance and leakage across groups. Use before training a model that will affect people or rank outcomes."
---

# Dataset Bias Auditor

Surface measurable bias and leakage risks before they are baked into a model.

## Inputs to gather first
- Dataset sample or column-level summary statistics
- Target label and sensitive or proxy attributes
- Intended deployment population and decision the model supports

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Compare group representation in the data against the deployment population
2. Measure label rates per group and flag gaps larger than a stated threshold
3. Search for proxy features highly correlated with sensitive attributes
4. Check for leakage: post-outcome columns, duplicated entities across splits, target encoding leaks
5. Test temporal drift by comparing feature distributions across time slices
6. Rank findings by likely harm and propose mitigation: reweighting, resampling, feature removal or more data

## Output format
Bias audit report with per-group metrics, leakage findings, and prioritized mitigations.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Report measurements, not verdicts about people; avoid labelling groups as risky
- Do not recommend removing a sensitive attribute while keeping its close proxies
- State sample-size limits; small groups produce unstable rates that must not be over-read
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Audit a loan-approval dataset for approval-rate gaps by age band and postcode proxy leakage.
