# Configuration Reference

Complete reference for configuring the binary forecaster pipeline.

---

## ExperimentalConfig

Location: `app/services/forecaster/experimental_config.py`

```python
class ExperimentalConfig(BaseModel):
    """Experimental configuration options."""

    # Calibration
    use_calibration: bool = True

    # Resolution information
    resolution_criteria: Optional[str] = None
    resolution_date: Optional[str] = None
    background_information: Optional[str] = None

    # Baseline forecast
    baseline_forecast: Optional[str] = None
    baseline_forecast_explanation: Optional[str] = None

    # Blueprint settings
    blueprint_type: Optional[str] = None
    use_dynamic_blueprints: bool = False

    # Vault search settings
    use_agentic_vault_search_as_secondary_article_provider: bool = False

    # Pipeline settings
    use_binary_forecaster_pipeline: bool = True
    run_consistency_analysis: bool = True
    check_vibe_hedging: bool = False
```

### Option Details

#### use_calibration

Enable/disable probability calibration:

- `True`: Calibrate probabilities based on historical performance
- `False`: Use raw LLM probabilities

```python
use_calibration=True
```

#### use_deep_research

Enable/disable deep research mode:

- `True`: More thorough research, longer execution time
- `False`: Standard research (recommended)

```python
use_deep_research=False
```

#### check_vibe_hedging

Enable/disable vibe hedging (final scaling):

- `True`: Apply vibe hedging to extreme probabilities
- `False`: No scaling (recommended)

```python
check_vibe_hedging=False
```

#### resolution_criteria

Defines how to evaluate forecast resolution:

```python
resolution_criteria="""
Alcatraz will be considered reopened as a federal prison if it
officially begins housing at least 50 federal inmates and is
recognized by the Federal Bureau of Prisons as an active federal
correctional facility.
"""
```

#### resolution_date

When to check forecast resolution:

```python
resolution_date="December 31, 2025"
```

#### background_information

Context for the forecast:

```python
background_information="""
Alcatraz served as a federal prison from 1934 to 1963 and is now
a popular tourist attraction.
"""
```

#### baseline_forecast

Starting probability estimate:

```python
baseline_forecast="0"
baseline_forecast_explanation="""
Historical precedent suggests reopening abandoned federal prisons
is extremely rare.
"""
```

---

## Parallel Execution Settings

```python
num_runs=12                          # Total runs to launch
required_successful_runs=10          # Target successful runs
minimum_successful_runs=5            # Minimum acceptable
run_timeout=600                      # Timeout per run (seconds)
```

### Quorum Logic

- Launches `num_runs` tasks
- Waits until `required_successful_runs` complete
- Fails if less than `minimum_successful_runs` succeed

### Example Configurations

```python
# Default: 12 runs, need 10
num_runs=12
required_successful_runs=10
minimum_successful_runs=5

# Fast mode: 6 runs, need 5
num_runs=6
required_successful_runs=5
minimum_successful_runs=3

# High quality: 20 runs, need 15
num_runs=20
required_successful_runs=15
minimum_successful_runs=10
```

### Trade-offs

- More runs = better statistics, higher cost, longer time
- Fewer runs = faster, cheaper, less reliable

---

## LLM Configuration

### Available LLM Types

The script uses `get_llm(llm_type="")` to initialize LLMs:

```python
base_llm = await get_llm(llm_type="o3")
calibration_llm = await get_llm(llm_type="o3")
meta_llm = await get_llm(llm_type="o3")
consensus_llm = await get_llm(llm_type="o3")
```

### Supported LLM Types

| Type              | Model               | Provider  | Use Case              |
|-------------------|---------------------|-----------|----------------------|
| o3                | o3-mini-2026-01-31  | OpenAI    | Best reasoning       |
| o3-mini           | o3-mini-2026-01-31  | OpenAI    | Fast, good reasoning |
| 4o                | gpt-4o-2024-11-20   | OpenAI    | General purpose      |
| claude-3.7-sonnet | claude-3-7-sonnet   | Anthropic | Long context         |
| claude-sonnet     | claude-sonnet-4-5   | Anthropic | Latest Claude        |
| deepseek          | deepseek-chat       | DeepSeek  | Alternative reasoning|

### LLM Cutoff Dates

Critical: LLMs have knowledge cutoff dates. Questions about events after the cutoff will have limited information.

| Model             | Cutoff Date    |
|-------------------|----------------|
| o3-mini           | October 2023   |
| gpt-4o            | October 2023   |
| claude-3.7-sonnet | April 2024     |
| claude-sonnet-4-5 | April 2024     |
| deepseek-chat     | September 2024 |

**Best Practice:** For questions about recent events, use models with later cutoff dates or rely on news gathering (Perplexity) for recent information.

### LLM Roles

The workflow uses 4 separate LLM instances for different roles:

1. **base_llm**: Generates individual forecasts (10 runs)
   - Most important role
   - Should be high-quality reasoning model (o3, o3-mini)

2. **calibration_llm**: Calibrates probabilities
   - Can be same as base or different
   - Recommended: o3 or claude-3.7-sonnet

3. **meta_llm**: Synthesizes meta-analysis
   - Needs strong synthesis capabilities
   - Recommended: o3 or claude-sonnet

4. **consensus_llm**: Analyzes consensus
   - Needs strong reasoning about reasoning
   - Recommended: o3 or claude-sonnet

### Mixing LLMs

You can use different LLMs for different roles:

```python
# Example: Mix models for cost optimization
base_llm = await get_llm(llm_type="o3")           # Best for forecasting
calibration_llm = await get_llm(llm_type="4o")    # Cheaper for calibration
meta_llm = await get_llm(llm_type="claude-sonnet") # Claude for synthesis
consensus_llm = await get_llm(llm_type="o3-mini") # Fast reasoning
```

### Cost Considerations

Approximate costs per full workflow (10 runs):

| Model             | Cost per Run | Total (10 runs) |
|-------------------|--------------|-----------------|
| o3-mini           | $0.50        | $5.00           |
| 4o                | $0.30        | $3.00           |
| claude-3.7-sonnet | $0.40        | $4.00           |
| claude-sonnet-4-5 | $0.45        | $4.50           |

**Cost Optimization Tips:**

- Use o3-mini instead of o3 (10x cheaper, nearly as good)
- Use 4o for calibration (cheaper, still effective)
- Reduce num_runs from 12 to 6 (50% cost savings)

---

## Customization Cookbook

### 1. Change the Question

```python
# Original
question = "Will Alcatraz be reopened as a federal prison by December 31, 2025?"

# Custom
question = "Will Apple release an AR headset by the end of 2025?"
```

**Best Practices:**

- Make questions binary (yes/no)
- Include a clear timeframe
- Define resolution criteria in ExperimentalConfig

### 2. Adjust Parallel Runs

```python
# Fast mode: 6 runs, need 5
num_runs = 6
required_successful = 5
item_timeout = 300

# High quality: 20 runs, need 15
num_runs = 20
required_successful = 15
item_timeout = 900
```

### 3. Select Different LLMs

```python
# All o3 (default)
base_llm = await get_llm(llm_type="o3")
calibration_llm = await get_llm(llm_type="o3")
meta_llm = await get_llm(llm_type="o3")
consensus_llm = await get_llm(llm_type="o3")

# Cost-optimized mix
base_llm = await get_llm(llm_type="o3-mini")
calibration_llm = await get_llm(llm_type="4o")
meta_llm = await get_llm(llm_type="claude-sonnet")
consensus_llm = await get_llm(llm_type="o3-mini")

# All Claude
base_llm = await get_llm(llm_type="claude-3.7-sonnet")
calibration_llm = await get_llm(llm_type="claude-3.7-sonnet")
meta_llm = await get_llm(llm_type="claude-3.7-sonnet")
consensus_llm = await get_llm(llm_type="claude-3.7-sonnet")
```

### 4. Enable/Disable Features

```python
experimental_config = ExperimentalConfig(
    use_calibration=True,           # Enable/disable calibration
    check_vibe_hedging=False,       # Enable/disable vibe hedging
    run_consistency_analysis=True,  # Enable/disable consistency check
    resolution_criteria="...",      # Add your criteria
    resolution_date="...",          # Add resolution date
    background_information="...",   # Add context
)
```

### 5. Change Article Provider

```python
# Perplexity (default)
article_provider=ArticleProvider(provider=Provider.PERPLEXITY)

# Tavily
article_provider=ArticleProvider(provider=Provider.TAVILY)

# Exa
article_provider=ArticleProvider(provider=Provider.EXA)

# Vault (internal)
article_provider=ArticleProvider(provider=Provider.VAULT)
```

### 6. Adjust Vault Search Level

```python
vault_search_level="mid"   # Default
vault_search_level="low"   # Faster
vault_search_level="high"  # More thorough
vault_search_level="off"   # Disable
```

### 7. Adjust Timeouts

```python
item_timeout = 600   # Default: 10 minutes
item_timeout = 300   # Faster: 5 minutes
item_timeout = 1200  # More patient: 20 minutes
```

### 8. Add Custom Adapters

Replace NoOpPersistence with real database persistence:

```python
# Original: No database
persistence=NoOpPersistence()

# Custom: Database persistence
from app.binary_forecaster.pipeline.adapters import DatabasePersistenceAdapter
persistence=DatabasePersistenceAdapter(forecast.id)
```

Replace ConsoleEventPublisher with WebSocket events:

```python
# Original: Console output
event_publisher=ConsoleEventPublisher()

# Custom: WebSocket events
from app.binary_forecaster.pipeline.adapters import UIEventPublisher
event_publisher=UIEventPublisher(forecast.id)
```

### 9. Modify Workflow Steps

Add a new step:

```python
from app.binary_forecaster.pipeline.steps.my_step import MyCustomStep

workflow = (
    WorkflowBuilder("Binary Forecast - Full Test")
    .add_parallel_step(...)
    .add_step(...)
    .add_step(...)
    .add_step(...)
    # Add custom step
    .add_step(
        step_class=MyCustomStep,
        inputs={
            "forecast": from_step(ConsistencyCheckStep, "forecast"),
        },
    )
    .add_step_if(...)
    .build()
)
```

Remove a step:

```python
workflow = (
    WorkflowBuilder("Binary Forecast - Full Test")
    .add_parallel_step(...)
    .add_step(step_class=MetaAnalysisStep, ...)
    # .add_step(step_class=ConsensusStep, ...)  # Commented out
    .add_step(step_class=ConsistencyCheckStep, ...)
    .build()
)
```

Make a step conditional:

```python
.add_step_if(
    condition=lambda ctx: ctx.config.use_meta_analysis,
    step_class=MetaAnalysisStep,
    inputs={...},
)
```

### 10. Change Resolution

Set the actual resolution for Brier score calculation:

```python
# Event did not happen
resolution = 0.0

# Event happened
resolution = 1.0

# Calculate Brier score
brier_score = (final_forecast.probability - resolution) ** 2
```

---

## Related Documentation

- [Binary Forecaster Guide](binary_forecaster_guide.md) - User guide
- [Binary Forecaster Prompts](binary_forecaster_prompts.md) - Prompt strategies
- [Adapters Reference](adapters_reference.md) - Pipeline adapters
