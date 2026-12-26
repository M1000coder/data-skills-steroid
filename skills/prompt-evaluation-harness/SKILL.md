---
name: prompt-evaluation-harness
description: "Builds a repeatable test set and scoring rubric to compare prompt versions objectively. Use when a prompt change might help one case and silently break ten others."
---

# Prompt Evaluation Harness

Replace prompt vibes with a versioned evaluation that catches regressions.

## Inputs to gather first
- Current prompt and the candidate prompt versions
- Representative inputs including edge and adversarial cases
- Scoring criteria: exact match, rubric, or human preference

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Define the task contract: required format, tone, refusal and uncertainty behaviour
2. Assemble a frozen test set split into typical, edge and adversarial cases
3. Write deterministic checks first: schema, length, forbidden phrases, required fields
4. Add rubric-based scoring with anchored examples for qualities checks cannot measure
5. Run all prompt versions on the same set and diff failures case by case
6. Record prompt version, model, temperature and scores in a results table for future runs

## Output format
Evaluation dataset, scoring script or rubric, and a comparison report with regressions highlighted.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never edit the test set to make a favourite prompt win; version it instead
- Keep judge prompts blind to which candidate produced each answer
- Flag overfitting when the test set is small enough to memorize by tweaking
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Compare three support-reply prompts on 60 tickets, checking format, empathy rubric and escalation accuracy.
