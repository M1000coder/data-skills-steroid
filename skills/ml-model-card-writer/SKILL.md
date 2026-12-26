---
name: ml-model-card-writer
description: "Writes an honest model card covering intended use, training data, metrics by slice and known limitations. Use before sharing or deploying a model others will rely on."
---

# ML Model Card Writer

Document a model so a new team can judge fitness for their use case without reverse-engineering it.

## Inputs to gather first
- Model purpose, architecture and version
- Training data description and evaluation results
- Known failure modes, out-of-scope uses and owner contact

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. State intended use and explicit out-of-scope uses in the first section
2. Describe training data: source, period, size, labelling process and exclusions
3. Report headline metrics plus per-slice metrics for relevant subgroups and conditions
4. Document decision thresholds and what changing them trades off
5. List limitations, failure examples and monitoring signals to watch after deployment
6. Add reproducibility details: code version, data snapshot, hyperparameters and seed

## Output format
A complete model card in Markdown ready to commit beside the model artifact.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never report only aggregate metrics when slice performance differs materially
- Do not claim fairness, safety or accuracy beyond what was actually measured
- Date every metric; stale evaluation results must be labelled as such
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Write a model card for a churn predictor scoring 0.81 AUC overall but 0.63 for new customers.
