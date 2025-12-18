# World Model Architecture

## Overview

The World Model forecasting approach decomposes complex forecasting questions into manageable sub-questions, researches each independently, and synthesizes results into a final forecast.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    World Model Workflow                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐      │
│  │   Planning   │───▶│   Research   │───▶│ Mini Forecasts│      │
│  │    Agent     │    │    Agent     │    │    (Parallel) │      │
│  └──────────────┘    └──────────────┘    └──────────────┘      │
│         │                                        │              │
│         │                                        ▼              │
│         │                              ┌──────────────┐         │
│         └─────────────────────────────▶│  Synthesis   │         │
│                                        │    Agent     │         │
│                                        └──────────────┘         │
│                                               │                 │
│                                               ▼                 │
│                                      ┌──────────────┐           │
│                                      │    Output    │           │
│                                      │  Formatter   │           │
│                                      └──────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```

## Agents

### 1. Planning Agent (`planning_agent.py`)

**Purpose**: Create a structured plan for answering the forecast question.

**Input**:
- Question
- Background context (optional)

**Output**:
- `ForecastPlan` containing:
  - `decomposition`: List of sub-questions
  - `key_factors`: Important factors to consider
  - `research_priorities`: What to research first
  - `methodology`: Recommended approach

### 2. Factual Research Agent (`factual_research_agent.py`)

**Purpose**: Gather current factual information using search tools.

**Input**:
- Question
- Research plan

**Output**:
- `ResearchOutput` containing:
  - `findings`: List of factual findings with sources
  - `summary`: Overview of research
  - `search_queries_used`: Queries executed

### 3. Mini Forecast Runner (`run_mini_forecasts.py`)

**Purpose**: Run focused forecasts for each sub-question.

**Input**:
- Sub-questions from planning
- Research context

**Output**:
- `MiniForecastBatch` containing:
  - `forecasts`: List of mini forecast results
  - `total_time_seconds`: Execution time

### 4. Synthesis Agent (`synthesis_agent.py`)

**Purpose**: Combine all information into a final forecast.

**Input**:
- Research findings
- Mini forecasts
- Planning context

**Output**:
- `SynthesisResult` containing:
  - `final_estimate`: The synthesized estimate
  - `confidence`: Confidence level (0-1)
  - `reasoning`: Explanation
  - `key_insights`: Main takeaways
  - `factors_for`/`factors_against`: Supporting evidence

### 5. Reconciliation Agent (`reconciliation_agent.py`)

**Purpose**: Reconcile multiple forecasts when they disagree.

**Input**:
- Multiple forecast results
- Question context

**Output**:
- `ReconciliationResult` containing:
  - `final_estimate`: Reconciled value
  - `reasoning`: How disagreements were resolved
  - `sources_weighted`: How sources were weighted

## Cache (`cache.py`)

Simple caching layer to avoid redundant LLM calls for identical questions.

## Workflow Execution

```python
from point_forecaster.world_model_workflow import run_world_model_workflow

result = await run_world_model_workflow(
    question="What will the GDP growth rate be in Q4 2025?",
    units_label="percent",
    background="Current GDP is growing at 2.1%...",
    max_searches=5,
    debug=True,
)

print(f"Estimate: {result.estimate}%")
print(f"Confidence: {result.confidence}")
print(f"Reasoning: {result.reasoning}")
```

## Configuration

```python
from point_forecaster.world_model_workflow import WorldModelConfig

config = WorldModelConfig(
    max_mini_forecasts=5,
    research_depth="medium",  # "shallow", "medium", "deep"
    use_reconciliation=True,
)
```

## Benefits of World Model Approach

1. **Decomposition**: Complex questions broken into manageable parts
2. **Transparency**: Clear reasoning chain from research to conclusion
3. **Robustness**: Multiple perspectives synthesized
4. **Adaptability**: Easy to add new research sources or forecasting methods
