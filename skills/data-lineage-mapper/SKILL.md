---
name: data-lineage-mapper
description: "Traces where each field in a report or table comes from and what breaks if a source changes. Use when nobody can say which upstream job feeds a critical number."
---

# Data Lineage Mapper

Produce a field-level lineage map that makes impact analysis possible.

## Inputs to gather first
- SQL files, dbt models, pipeline code or BI report definitions
- The target table or report and its critical fields
- Known source systems and their owners if available

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Parse queries and jobs to list every table read and written
2. Trace each output column back through joins, filters and transformations
3. Mark derived fields with their formula and any hardcoded constants
4. Identify single points of failure: one job, one person, one manual spreadsheet
5. Draw the lineage as a Mermaid diagram plus a field-level table
6. List downstream consumers affected by renaming or dropping each source column

## Output format
Mermaid lineage diagram, field-level source table, and a change-impact checklist.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Mark inferred lineage as inferred; never present a guess as traced fact
- Flag manual steps and spreadsheet inputs explicitly as lineage breaks
- Do not include credentials, connection strings or personal data found in pipeline code
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Map how the board revenue figure is built from billing, refunds and a manually uploaded FX rate sheet.
