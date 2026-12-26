---
name: csv-dirty-data-cleaner
description: "Profiles a messy CSV, finds type, encoding, duplicate and outlier issues, and emits a reproducible cleaning script. Use when a raw export will not load cleanly into analysis."
---

# CSV Dirty Data Cleaner

Turn an untrusted CSV into a clean, typed, documented dataset without silently losing rows.

## Inputs to gather first
- Path or sample of the CSV file
- Expected columns and their intended types
- Rules for duplicates, missing values and date formats

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Profile row count, delimiter, encoding, header names and per-column null rates
2. Infer types and flag mixed types, stray whitespace, currency symbols and thousand separators
3. Detect exact and near duplicates, impossible dates and numeric outliers with counts
4. Propose a cleaning decision for each issue and mark destructive ones for approval
5. Generate a standalone Python script using only the standard library or pandas if requested
6. Report rows kept, rows quarantined to a rejects file, and before/after column statistics

## Output format
Cleaned CSV, rejects CSV with reasons, cleaning script, and a short data-quality report.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never drop rows silently; quarantine them with an explicit reason
- Never guess ambiguous dates such as 03/04/2026 without stating the assumption
- Keep the original file untouched and write outputs to new filenames
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Clean orders_export.csv where prices contain euro signs, dates mix ISO and DD/MM/YYYY, and 4% of emails are duplicated.
