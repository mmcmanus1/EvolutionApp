# Benchmarker Guide

How to run forecasting experiments, analyze results, and use tracing systems.

---

## Overview

The benchmarker system allows you to:
- Run forecasting experiments on question datasets
- Track performance with Brier scores
- Analyze traces with Docent
- Compare experiments with NERD

---

## Running Experiments

### Basic Command

```bash
python app/services/benchmark/forecaster/benchmark_forecaster.py \
    --config path/to/experiment.yaml \
    --experiment-name "my_experiment"
```

### Required Environment Variables

```bash
# API Keys
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...

# AWS (for S3 storage)
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1

# Docent (optional but recommended)
DOCENT_API_KEY=...
DOCENT_ENDPOINT=https://api.docent-bridgewater.transluce.org/rest/telemetry
```

### Experiment Configuration

```yaml
name: my_experiment
description: "Testing new prompt strategy"

# Questions dataset
questions_file: "data/questions.csv"
sample_size: 100  # Optional: limit questions

# LLM configuration
llms:
  forecast_runs: "o3-mini"
  calibration: "o3-mini"
  meta_analysis: "claude-sonnet"

# Pipeline settings
num_runs: 10
target_successful_runs: 8
minimum_successful_runs: 5
item_timeout: 600

# Optional features
use_calibration: true
check_vibe_hedging: false
```

---

## Output Files

After running an experiment, you'll find:

```
run_csvs/
└── {experiment_name}.csv    # Consolidated results

nerd_results/
└── output/
    └── {analysis_files}     # NERD analysis outputs

S3:
s3://bucket/benchmarks/{experiment_name}/
├── results.json
├── forecasts/
└── traces/
```

### CSV Output Format

| Column | Description |
|--------|-------------|
| question | The forecast question |
| resolution | Actual outcome (0 or 1) |
| probability | Forecasted probability |
| brier_score | (probability - resolution)^2 |
| status | success/failed |
| reasoning_trace | Full LLM reasoning |

---

## Docent Integration

Docent is a platform for analyzing experiments via their traces.

### Enabling Docent

```bash
# Enabled by default; disable with:
--no-docent

# Use existing collection:
--docent-collection-id "my-collection-id"
```

If you don't provide a collection ID, a new collection is created automatically with a name matching your experiment: `{experiment_name}_{timestamp}`

### Accessing Docent

1. **Via Leaderboard:** Click the Docent link next to your experiment
2. **Direct URL:** https://docent-bridgewater.transluce.org/dashboard

### Docent Terminology

| Term | Description |
|------|-------------|
| Collection | A group of traces from one experiment |
| AgentRun | A single forecast trace |
| Transcript | The full LLM conversation log |

### Docent Dashboard

The main dashboard shows your collections:

```
Collections
├── my_experiment_111825_10_14_25
│   └── 100 agent runs
├── another_experiment_111825_09_34_52
│   └── 50 agent runs
└── ...
```

### Querying Agent Runs

Click on a collection to see all agent runs:

```
Collection: my_experiment
├── Filter by: [Select field] [Operator] [Value]
├── Agent Run ID | Created At | Status
├── abc123...    | 2025-11-19 | complete
├── def456...    | 2025-11-19 | complete
└── ...
```

### Analyzing a Single Trace

Click on an agent run to see:
- Full transcript
- Metadata (question, resolution, probability)
- Step-by-step execution
- Tool calls and responses

### Permissions

As of 11/25/25, newly created collections are permissioned to the creator only. To share:
1. Navigate to your collection
2. Click the "Share" button (top right)
3. Add collaborators by email

---

## NERD Analysis

NERD (Neural Evaluation and Research Dashboard) provides comparative analysis between experiments.

### Comparing Experiments

1. Go to the **Leaderboard**
2. Select experiments by clicking "Add To Analysis"
3. Click "Get Analysis Command"
4. Run the command in your terminal

```bash
# Example NERD command
python nerd/analyze.py \
    --experiments exp1_id exp2_id \
    --output nerd_results/
```

### NERD Output

NERD generates an HTML report with:
- Brier score comparison
- Question-level breakdown
- Statistical significance tests
- Error analysis by category

The report opens automatically in your browser.

### Input Files

NERD uses:
- `run_csvs/{experiment_name}.csv` - Your experiment results
- `topic_categorized_questions.csv` - Question categories (auto-uploaded)

---

## LangSmith Integration (Optional)

For LangChain-based tracing:

```bash
# Environment variables
LANGCHAIN_TRACING_V2=true
LANGSMITH_API_KEY=your-key
LANGCHAIN_PROJECT=my-project
```

View runs in the LangSmith app for your project.

---

## Leaderboard

The leaderboard shows all experiments with:

| Column | Description |
|--------|-------------|
| Name | Experiment name |
| Brier Score | Average Brier score |
| Questions | Number of questions |
| Status | Running/Complete/Failed |
| Docent | Link to traces |
| Actions | Add to analysis, download |

### Sorting and Filtering

- Sort by any column
- Filter by date range, LLM type, or status
- Search by experiment name

---

## Question Classification

Before forecasting, questions are classified for suitability.

### Check Question Function

```python
async def check_question(
    question: str,
    news_end_date: datetime
) -> ForecastQuestionCheckResults:
    """Classify a question for forecasting suitability."""
```

### Classification Results

| Class | Description |
|-------|-------------|
| CLEAR | Ready for forecasting as-is |
| WARNING | Has issues that may affect quality |
| BLOCKED | Cannot be forecasted |

### WARNING Patterns

Questions flagged as WARNING:

1. **Non-binary questions:** "Who will win?", "What will happen?"
2. **Conditional logic:** "Will X if Y?"
3. **Order/comparison:** "Which happens first?"
4. **Self-referential:** Questions about the question itself
5. **Market misconceptions:** "More buyers than sellers"
6. **Unnamed entities:** "Company X", "they", "it"
7. **Vague terms:** "black swan", "kill crypto", "moon"
8. **Market slang without metrics:** "squeeze", "crash"
9. **Personal/private info:** "my TSLA position"
10. **Company trading advice:** Investment decisions

### CLEAR Criteria

Questions are CLEAR when:
- Binary format (yes/no outcome)
- Specific timeframe
- Clear resolution criteria
- All necessary details present

---

## Troubleshooting

### Common Issues

**Experiment not appearing in leaderboard:**
- Check S3 upload completed
- Verify experiment name is unique
- Wait 1-2 minutes for indexing

**Docent traces missing:**
- Verify `DOCENT_API_KEY` is set
- Check `--no-docent` wasn't passed
- Look for errors in experiment logs

**High Brier scores:**
- Review question classification
- Check LLM configuration
- Analyze error patterns with NERD

**S3 upload failures:**
- Verify AWS credentials
- Check bucket permissions
- Ensure sufficient storage quota

### Getting Help

- Slack: #forecasting-benchmarks
- Documentation issues: Update this guide
- Docent issues: Contact Docent team

---

## Best Practices

1. **Name experiments descriptively:** Include LLM, dataset, and date
2. **Use smoke tests first:** Run on 5-10 questions before full runs
3. **Enable Docent:** Traces are invaluable for debugging
4. **Compare to baseline:** Always run against a known-good configuration
5. **Document changes:** Note what you changed between experiments
6. **Review failed forecasts:** Use error analysis to improve prompts
7. **Share results:** Add promising experiments to team collections

---

## Related Documentation

- [Binary Forecaster Guide](binary_forecaster_guide.md) - Core forecasting system
- [Auto-Tune Guide](auto_tune_guide.md) - Automated prompt optimization
- [Configuration Reference](configuration_reference.md) - Configuration options
