# Binary Forecaster User Guide

A complete guide to the binary forecasting pipeline for probabilistic yes/no predictions.

---

## Overview

The binary forecaster executes a production-validated pipeline that generates calibrated probability forecasts through:

- **10-12 Parallel Forecast Runs** - Multiple independent forecasts with quorum logic
- **Statistical Aggregation** - Mean, variance, 95% confidence intervals
- **Meta-Analysis** - Synthesizes insights across all runs
- **Consensus Analysis** - Identifies agreements and divergences
- **Consistency Checking** - Validates logical coherence
- **Final Probability** - Single probability output with analysis

---

## When to Use

**Use this pipeline when:**
- Testing the full production pipeline end-to-end
- Benchmarking LLM performance on forecasting tasks
- Generating high-quality forecasts with multiple runs
- Analyzing forecast quality with statistical rigor

**Don't use when:**
- You need a quick single forecast (use single-run mode instead)
- You want to test a specific step in isolation (use step unit tests)

---

## Quick Start

### Prerequisites

1. Python 3.12+ with Poetry installed
2. Environment variables in `.env`:
   ```
   ANTHROPIC_API_KEY=sk-ant-...
   AWS_ACCESS_KEY_ID=...
   AWS_SECRET_ACCESS_KEY=...
   AWS_REGION=us-east-1
   ```
3. Dependencies installed:
   ```bash
   poetry install
   ```

### Basic Usage

```bash
python app/services/benchmark/forecaster/bradly_run_dvorak_full.py
```

### Expected Output

```
Starting FULL WORKFLOW test (10 runs + aggregation)...
  Initializing modules...
  All modules initialized
  Initializing LLMs...
    base: o3
    calibration: o3
    meta_analysis: o3
    consensus: o3
  Building FULL workflow (10 runs + aggregation)...
  Workflow has 5 steps:
    - Parallel Forecast Runs
    - Meta Analysis
    - Consensus Analysis
    - Consistency Check
    - Final Scaling

EXECUTING FULL WORKFLOW

STEP: Parallel Forecast Runs
  AGENTIC_FORECAST
  Parallel Forecast Runs COMPLETE

[... additional steps ...]

FULL WORKFLOW COMPLETE

-----------------------------------------------------
FULL FORECAST RESULTS
-----------------------------------------------------

Question: Will Alcatraz be reopened as a federal prison by December 31, 2025?

Final Probability: 2.0%

Statistics:
  Mean: 2.5%
  Variance: 0.0012
  95% CI: [0.0%, 4.0%]
  Successful runs: 10

Analysis:
  Alcatraz has been a popular tourist attraction since closing as a federal 
  prison in 1963. There is no credible evidence or government plans to reopen 
  it as a federal prison...

Key Facts (5):
  1. Alcatraz served as a federal prison from 1934 to 1963
  2. Currently operated by National Park Service as tourist attraction
  3. No federal budget allocations for prison conversion
  4. Historical preservation requirements would prevent conversion
  5. Federal Bureau of Prisons has not indicated interest

Brier Score: 0.0004
  (Resolution: 0.0, Forecast: 2.0%)
```

**Typical Runtime:** 5-15 minutes depending on LLM response times and research depth.

---

## Architecture

### High-Level Flow

```
┌─────────────────────────────────────────────────────────────┐
│                  Module Initialization                       │
│   (Features, Logging, AWS Bedrock, LLM Registry)            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    LLM Initialization                        │
│         (base, calibration, meta_analysis, consensus)       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Workflow Definition                        │
│                  (WorkflowBuilder DSL)                       │
│     - ParallelForecastRunsStep (12 runs, need 10)           │
│     - MetaAnalysisStep                                       │
│     - ConsensusStep                                          │
│     - ConsistencyCheckStep                                   │
│     - FinalScalingStep (conditional)                         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Workflow Execution                         │
│                  (WorkflowExecutor)                          │
│     - Creates WorkflowContext (LLMs + adapters + config)    │
│     - Executes each step sequentially                        │
│     - Resolves dependencies between steps                    │
│     - Emits events and traces execution                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Results Output                          │
│     - Final probability                                      │
│     - Statistical analysis                                   │
│     - Analysis text and key facts                            │
│     - Brier score (if resolution provided)                   │
└─────────────────────────────────────────────────────────────┘
```

### Pipeline Stages

| Stage | Step | LLM | Purpose |
|-------|------|-----|---------|
| 1 | ParallelForecastRunsStep | base | Generate 10-12 independent forecasts |
| 2 | MetaAnalysisStep | meta | Synthesize common insights |
| 3 | ConsensusStep | consensus | Identify agreements/divergences |
| 4 | ConsistencyCheckStep | None | Validate logical coherence |
| 5 | FinalScalingStep | None | Scale extreme probabilities (optional) |

---

## Output Explained

### Final Probability

The main output is a single probability (0.0 to 1.0):

```
Final Probability: 2.0%
```

**How it's calculated:**
1. Each run produces a calibrated probability
2. Mean is calculated across all successful runs
3. Consistency check may adjust slightly
4. Vibe hedging may scale extreme values (if enabled)

### Statistical Analysis

```
Statistics:
  Mean: 2.5%
  Variance: 0.0012
  95% CI: [1.0%, 4.0%]
  Successful runs: 10
```

**Interpretation:**
- **Mean**: Average probability across runs
- **Variance**: How much runs disagree (lower = more consensus)
- **95% CI**: 95% of runs fall within this range
- **Successful runs**: How many runs completed successfully

**Variance Guidelines:**
- `< 0.001`: Very high consensus (tight agreement)
- `0.001-0.01`: Moderate consensus (acceptable)
- `> 0.01`: Low consensus (significant disagreement)

### Analysis Text

Synthesized reasoning including:
- Key insights from meta-analysis
- Consensus assessment
- Agreements and divergences
- Confidence assessment

### Key Facts

Deduplicated facts from all runs, typically 5-10 most important:
- Verified information sources
- Most relevant facts to the question

### Brier Score

Accuracy metric when resolution is known:

```
Brier Score: 0.0004
(Resolution: 0.0, Forecast: 2.0%)
```

**Formula:** `brier_score = (probability - resolution)²`

**Interpretation:**
- `0.0`: Perfect forecast
- `< 0.1`: Excellent forecast
- `0.1-0.2`: Good forecast
- `> 0.25`: Poor forecast

**Examples:**
- Forecast 2%, Resolution 0%: 0.0004 (excellent)
- Forecast 50%, Resolution 0%: 0.25 (poor)
- Forecast 80%, Resolution 100%: 0.04 (good)

---

## Related Documentation

- [Workflow Framework](workflow_framework.md) - Generic workflow system
- [Configuration Reference](configuration_reference.md) - Configuration options
- [Prompts & Strategies](binary_forecaster_prompts.md) - Forecasting prompts
- [Adapters Reference](adapters_reference.md) - Infrastructure adapters
