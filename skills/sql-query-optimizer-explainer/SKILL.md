---
name: sql-query-optimizer-explainer
description: "Explains a slow SQL query in plain language, spots full scans and bad joins, and rewrites it with index suggestions. Use when a query is slow or nobody understands what it returns."
---

# SQL Query Optimizer and Explainer

Make a query faster and understandable while proving the rewrite returns the same result.

## Inputs to gather first
- The SQL query and database dialect
- Table schemas with row counts and existing indexes
- EXPLAIN output or observed runtime if available

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Restate what the query returns, grain by grain, including NULL and duplicate behaviour
2. Identify full table scans, functions on indexed columns, implicit casts and N+1 style joins
3. Check join cardinality and whether DISTINCT or GROUP BY is masking a fan-out bug
4. Rewrite with sargable predicates, explicit joins and early filtering or aggregation
5. Suggest composite indexes in column order and estimate their write cost
6. Provide an equivalence check query comparing old and new result counts and checksums

## Output format
Plain-language explanation, optimized query, index DDL, and an equivalence validation query.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never change result semantics for speed without flagging the difference
- Do not recommend an index without naming the query pattern it serves
- Warn before any rewrite that could lock tables or require a migration window
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Optimize a 40-second PostgreSQL report joining orders, customers and payments with DATE(created_at) filters.
