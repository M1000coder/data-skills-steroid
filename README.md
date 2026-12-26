# Data Skills Steroid

![Data Skills Steroid](assets/hero.svg)

**Turn messy data into decisions with ten skills for SQL, analysis, charts, ML checks and honest reporting.**

Ten original, ready-to-install skills. Each one is a focused procedure with inputs, steps, an output format and guardrails — not a vague persona prompt. Works in Claude Code as `/skill-name`, and each `skills/<name>/` folder can be uploaded to Claude.ai where custom skills are supported.

## Try it in 30 seconds

```bash
git clone https://github.com/M1000coder/data-skills-steroid.git
cd data-skills-steroid
./install.sh          # copies the 10 skills to ~/.claude/skills
```

Then in Claude Code type e.g. `/csv-dirty-data-cleaner` — or just describe the task and let the skill description trigger it.

Project-only install instead: copy `skills/*` into your project's `.claude/skills/`.

## The 10 skills

| Command | Skill | What it does |
|---|---|---|
| `/csv-dirty-data-cleaner` | CSV Dirty Data Cleaner | Profiles a messy CSV, finds type, encoding, duplicate and outlier issues, and emits a reproducible cleaning script. Use when a raw export will not load cleanly into analysis. |
| `/sql-query-optimizer-explainer` | SQL Query Optimizer and Explainer | Explains a slow SQL query in plain language, spots full scans and bad joins, and rewrites it with index suggestions. Use when a query is slow or nobody understands what it returns. |
| `/pandas-pipeline-builder` | Pandas Pipeline Builder | Builds a tested, modular pandas pipeline from a notebook sketch or a verbal spec. Use when exploratory notebook code must become repeatable production data processing. |
| `/dataset-bias-auditor` | Dataset Bias Auditor | Audits a training dataset for representation gaps, label imbalance and leakage across groups. Use before training a model that will affect people or rank outcomes. |
| `/rag-chunking-tuner` | RAG Chunking Tuner | Designs and evaluates chunking and retrieval settings for a document corpus. Use when a retrieval-augmented assistant answers from the wrong passages or misses key facts. |
| `/prompt-evaluation-harness` | Prompt Evaluation Harness | Builds a repeatable test set and scoring rubric to compare prompt versions objectively. Use when a prompt change might help one case and silently break ten others. |
| `/time-series-anomaly-detector` | Time Series Anomaly Detector | Detects and explains anomalies in a metric time series with seasonality-aware baselines. Use when dashboards show spikes or drops and nobody knows if they matter. |
| `/ab-test-analyzer` | A/B Test Analyzer | Analyzes an A/B test for significance, power, sample ratio mismatch and segment effects. Use before shipping a variant based on a dashboard percentage. |
| `/data-lineage-mapper` | Data Lineage Mapper | Traces where each field in a report or table comes from and what breaks if a source changes. Use when nobody can say which upstream job feeds a critical number. |
| `/ml-model-card-writer` | ML Model Card Writer | Writes an honest model card covering intended use, training data, metrics by slice and known limitations. Use before sharing or deploying a model others will rely on. |

## Also inside

- `.claude/agents/data-specialist.md` — a subagent that routes work to these 10 skills.
- `.claude/commands/data.md` — a `/data` command that picks the right skill for your task.
- `.claude-plugin/plugin.json` — plugin manifest for Claude Code plugin installs.
- `index.html` — offline catalog page listing every skill with copy-ready install commands.
- `tests/test.js` — validation suite (frontmatter rules, uniqueness, structure). Run `node tests/test.js`.

## Honest limits

Skills are instructions, not new model abilities or tools. They cannot browse, run code or access accounts unless your Claude setup already can. Quality still depends on the inputs you give; each skill says what it needs and refuses to invent the rest.

Free to use, modify and share. No account, no tracking, no uploads.
