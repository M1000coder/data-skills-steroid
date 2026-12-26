---
name: pandas-pipeline-builder
description: "Builds a tested, modular pandas pipeline from a notebook sketch or a verbal spec. Use when exploratory notebook code must become repeatable production data processing."
---

# Pandas Pipeline Builder

Convert ad-hoc notebook logic into small, typed, testable transformation functions.

## Inputs to gather first
- Notebook cells, script, or written transformation spec
- Sample input data and expected output shape
- Target runtime: script, scheduled job, or library module

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Extract each transformation into a named step with input and output columns
2. Replace chained indexing and inplace operations with explicit assignments
3. Add schema validation at entry and exit: columns, dtypes, nullability, uniqueness
4. Vectorize row loops and flag merges that can silently multiply rows
5. Write pytest cases covering empty input, missing columns and boundary values
6. Add logging of row counts per step and a main guard so the module is importable

## Output format
A Python module of pure transformation functions, a test file, and run instructions.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never use inplace=True or chained assignment that triggers SettingWithCopy warnings
- Assert row counts after every merge unless expansion is intentional and documented
- Do not hardcode file paths or dates inside transformation functions
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Turn a sales notebook that cleans, joins regions and aggregates monthly revenue into a tested pipeline module.
