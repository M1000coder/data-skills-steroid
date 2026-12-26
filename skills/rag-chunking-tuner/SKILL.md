---
name: rag-chunking-tuner
description: "Designs and evaluates chunking and retrieval settings for a document corpus. Use when a retrieval-augmented assistant answers from the wrong passages or misses key facts."
---

# RAG Chunking Tuner

Choose chunk size, overlap and metadata strategy from evidence instead of defaults.

## Inputs to gather first
- Sample documents with their structure: headings, tables, code
- 20 to 50 real user questions with expected source passages
- Current embedding model, vector store and retrieval settings

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Classify documents by structure and pick splitters that respect headings and tables
2. Generate candidate configurations: chunk sizes, overlap, and metadata fields to attach
3. Build a small evaluation set mapping each question to its gold passage
4. Measure recall at k and mean reciprocal rank for each configuration
5. Inspect failures: split tables, orphaned headings, near-duplicate chunks crowding results
6. Recommend one configuration with the metric table and the failure modes it fixes

## Output format
Recommended chunking configuration, evaluation table, and a failure analysis with examples.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never tune on questions written from the chunks themselves; use real user phrasing
- Keep tables and code blocks intact rather than splitting mid-row or mid-function
- Report retrieval metrics separately from generation quality; do not conflate them
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Tune chunking for 300 support PDFs where answers hide in tables and the assistant cites the wrong product version.
