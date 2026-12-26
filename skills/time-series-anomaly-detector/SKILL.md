---
name: time-series-anomaly-detector
description: "Detects and explains anomalies in a metric time series with seasonality-aware baselines. Use when dashboards show spikes or drops and nobody knows if they matter."
---

# Time Series Anomaly Detector

Separate real incidents from predictable seasonality and noise, with evidence for each alert.

## Inputs to gather first
- Timestamped metric series with sampling interval and timezone
- Known events: releases, campaigns, holidays, outages
- Alerting tolerance: how many false alarms per week are acceptable

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Resample to a regular interval and document gaps, duplicates and timezone handling
2. Decompose trend, weekly and daily seasonality, and residual noise
3. Fit a robust baseline using median and MAD so past incidents do not poison it
4. Score each point and group consecutive anomalies into single incidents
5. Correlate incidents with known events and with related metrics that moved together
6. Tune the threshold against labelled past incidents to hit the false-alarm budget

## Output format
Incident list with severity, expected versus actual values, likely cause, and tuned detector settings.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never alert on a single point without checking data pipeline gaps first
- State the baseline window; a baseline containing an outage hides the next one
- Distinguish missing data from zero values in every chart and alert
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Explain why checkout conversions dropped 18% on Tuesday and whether it repeats every payday cycle.
