# Binary Forecasting Pipeline - Complete Reference

> Complete technical documentation for the AI forecasting system, workflow framework, and supporting infrastructure.

---

## Table of Contents

1. [Overview & Getting Started](#part-1-overview--getting-started)
2. [Architecture & Framework](#part-2-architecture--framework)
3. [Pipeline Implementation](#part-3-pipeline-implementation)
4. [Configuration](#part-4-configuration)
5. [Prompting & LLM Integration](#part-5-prompting--llm-integration)
6. [Scripts & Usage](#part-6-scripts--usage)
7. [Adapters & Infrastructure](#part-7-adapters--infrastructure)
8. [Troubleshooting](#part-8-troubleshooting)
9. [Technical Reference](#part-9-technical-reference)

---

## Part 1: Overview & Getting Started

### Executive Summary

The Binary Forecasting Pipeline is an AI-powered system for generating calibrated probability forecasts on yes/no questions. It combines:

- **Workflow Framework**: A domain-agnostic foundation for multi-step pipelines
- **Binary Forecaster**: 5-stage pipeline for probability estimation
- **Benchmarking System**: Tools for experiment tracking and analysis
- **Auto-Tune**: Automated prompt optimization

### Core Capabilities

- Generate calibrated probability forecasts (0.0 to 1.0)
- Run parallel forecast attempts with statistical aggregation
- Validate forecasts through meta-analysis and consensus
- Track experiments with Docent and NERD analysis
- Optimize prompts automatically with Generator/Critic LLM loops

### Prerequisites

```bash
# Required Environment Variables
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1

# Optional: Tracing
DOCENT_API_KEY=...
DOCENT_ENDPOINT=https://api.docent-bridgewater.transluce.org/rest/telemetry
LANGCHAIN_TRACING_V2=true
LANGSMITH_API_KEY=...
```

### Quick Start

```python
from app.binary_forecaster.pipeline.execute import execute_binary_forecast_pipeline

result = await execute_binary_forecast_pipeline(
    question="Will X happen by Y?",
    resolution_date="2025-06-01",
    mode=ForecastMode.DEEP
)

print(f"Probability: {result.probability}")
print(f"Reasoning: {result.reasoning}")
```

---

## Part 2: Architecture & Framework

### Workflow Framework Overview

A clean, reusable workflow system for building complex multi-step pipelines with typed steps, explicit dependencies, and pluggable infrastructure.

**Core Principles:**

1. **Zero domain knowledge** - Framework is business-agnostic
2. **Protocol-based** - Adapters use Python protocols (structural typing)
3. **Minimal core deps** - Pydantic + langchain-core
4. **Pure data** - Workflow definitions are serializable data structures
5. **Interpreter pattern** - Executor interprets workflow definitions

### Architecture Layers

```
WorkflowDefinition (data)
    ↓
WorkflowExecutor (interprets & orchestrates)
    ↓
Steps (pure business logic with typed I/O)
    ↓
Adapters (infra: tracing, state, events, persistence)
```

### Component Overview

#### WorkflowDefinition (`core.py`)

Pure data structures:

- `WorkflowDefinition` - Complete workflow as data
- `StepDefinition` - Step metadata (class, inputs, events, config)
- `EventDefinition` - Declarative events
- `EventTrigger` - START / COMPLETE / ERROR

#### WorkflowBuilder (`builder.py`)

Fluent DSL for creating workflows:

```python
from app.workflow import WorkflowBuilder, from_initial, from_step

workflow = (
    WorkflowBuilder("My Workflow")
    .add_step(
        step_class=FetchDataStep,
        inputs={
            "query": from_initial("query"),
        }
    )
    .add_step(
        step_class=AnalyzeStep,
        inputs={
            "data": from_step(FetchDataStep, "result"),
            "context": from_initial("context"),
        }
    )
    .build()
)
```

**Builder Methods:**

- `.add_step(step_class, inputs=..., events=..., **step_config)`
- `.add_parallel_step(step_class, inputs=..., **parallel_config)`
- `.add_step_if(condition, step_class, inputs=..., ...)`
- `.build()` → `WorkflowDefinition`

**Auto-inferred:**

- Step ID from class name (`MetaAnalysisStep` → `meta_analysis`)
- LLM injection for `LLMStep` via `llm_name`
- Tracing display name from `step.name`

#### WorkflowExecutor (`executor.py`)

- Resolves dependencies (dot paths like `"step.field"`)
- Builds typed inputs from Pydantic models
- Injects LLMs from `context.llms` when `llm_name` is set
- Emits events per `EventDefinition` and wraps steps with tracing
- Calls `state_manager.on_step_complete(step)` after each step

#### WorkflowContext (`context.py`)

Execution context providing access to:

```python
@dataclass
class WorkflowContext:
    # Identification
    workflow_id: str

    # LLM registry
    llms: Dict[str, BaseChatModel]

    # Adapters (pluggable infrastructure)
    persistence: Any        # Persistence adapter
    event_publisher: Any    # Event publisher adapter
    tracing_adapter: Any    # Tracing adapter
    state_manager: Any      # State manager
    docent_adapter: Any     # Docent integration

    # Domain configuration
    config: Any             # Domain-specific config
    metadata: Dict[str, Any]

    def get_llm(self, name: str) -> Optional[BaseChatModel]:
        """Get LLM by name from registry."""
        return self.llms.get(name)
```

### Step Base Classes (`steps.py`)

| Class | Description |
|-------|-------------|
| `Step[TInput, TOutput]` | Abstract base for all steps (typed, pure) |
| `LLMStep[TInput, TOutput]` | Step that needs an LLM; `llm_name` required |
| `SimpleStep[TInput, TOutput]` | Pure logic without an LLM |

**Example Step:**

```python
from pydantic import BaseModel
from app.workflow import LLMStep

class MyStepInput(BaseModel):
    question: str

class MyStepOutput(BaseModel):
    answer: str

class MyStep(LLMStep[MyStepInput, MyStepOutput]):
    name = "My Step"
    llm_name = "base"  # LLM key from context.llms

    @property
    def input_type(self):
        return MyStepInput

    @property
    def output_type(self):
        return MyStepOutput

    async def execute(self, step_input: MyStepInput) -> MyStepOutput:
        # Pure logic; LLM auto-injected as self.llm
        result = await self.llm.ainvoke([...])
        return MyStepOutput(answer=result.content)
```

### Parallel Step (`parallel.py`)

Generic fan-out/fan-in with quorum support:

```python
class ParallelStep:
    def create_work_items(self, step_input) -> List[ItemInput]:
        """Define work items to process in parallel."""
        pass

    def execute_item(self, item_input, idx) -> ItemOutput:
        """Process single work item."""
        pass

    def aggregate_results(self, results, step_input) -> Output:
        """Combine results from all items."""
        pass
```

**Controls & Hooks:**

- `num_items` - Number of parallel items
- `required_successful` - Minimum successes for quorum
- `item_timeout` - Timeout per item
- `on_item_complete(result)` - Callback on success
- `on_item_error(error)` - Callback on failure
- `on_surplus_complete(result)` - Callback for extra completions after quorum

### Dependency Resolution

Use helpers for explicit dependencies:

```python
from app.workflow import WorkflowBuilder, from_step, from_initial

.add_step(
    step_class=AnalyzeStep,
    inputs={
        "data": from_step(FetchStep, "data"),        # Specific field
        "full": from_step(FetchStep),                # Entire output
        "question": from_initial("question"),        # Initial inputs
    }
)
```

---

## Part 3: Pipeline Implementation

### Binary Forecasting Pipeline Flow

The pipeline executes 5 stages to produce a calibrated probability forecast:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Binary Forecast Pipeline                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Stage 1: ParallelForecastRunsStep (10-12 runs)                 │
│     ├── News gathering (web search)                             │
│     ├── Blueprint creation                                       │
│     ├── Individual forecast generation                          │
│     └── Calibration check                                        │
│           ↓                                                      │
│  Stage 2: MetaAnalysisStep                                      │
│     ├── Synthesize results from all runs                        │
│     ├── Extract common facts and patterns                       │
│     └── Generate unified analysis                                │
│           ↓                                                      │
│  Stage 3: ConsensusStep                                         │
│     ├── Identify areas of agreement                             │
│     ├── Highlight divergences                                    │
│     └── Assess confidence level                                  │
│           ↓                                                      │
│  Stage 4: ConsistencyCheckStep (no LLM)                         │
│     ├── Validate logical coherence                              │
│     └── Merge analyses                                           │
│           ↓                                                      │
│  Stage 5: FinalScalingStep (no LLM)                             │
│     ├── Optional vibe hedging                                    │
│     └── Adjust extreme probabilities                             │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Stage Details

#### Stage 1: ParallelForecastRunsStep

Creates 10-12 parallel forecast runs, each executing independently:

**Sub-steps per run:**
1. **News Gathering** - Web search for relevant information
2. **Blueprint Creation** - Structure reasoning approach
3. **Forecast Generation** - LLM produces probability estimate
4. **Calibration** - Frequentist sanity check

**Output:**
- Mean probability across successful runs
- Variance and confidence intervals
- Individual reasoning traces

#### Stage 2: MetaAnalysisStep

Synthesizes results from all parallel runs:

- Extracts common factual points
- Identifies reasoning patterns
- Generates unified analysis document

#### Stage 3: ConsensusStep

Evaluates agreement across forecasts:

- Measures forecast distribution
- Identifies outliers and divergences
- Assesses overall confidence

#### Stage 4: ConsistencyCheckStep

Pure logic validation (no LLM calls):

- Checks logical coherence
- Validates probability constraints
- Merges analysis components

#### Stage 5: FinalScalingStep

Mathematical adjustments (no LLM calls):

- Optional vibe hedging for extreme values
- Applies calibration corrections
- Produces final probability

### Statistical Aggregation

```python
# After parallel runs complete
mean_probability = sum(probs) / len(probs)
variance = sum((p - mean) ** 2 for p in probs) / len(probs)
confidence_interval = (
    mean - 1.96 * sqrt(variance / n),
    mean + 1.96 * sqrt(variance / n)
)
```

---

## Part 4: Configuration

### ExperimentalConfig Parameters

```python
from app.services.forecaster.experimental_config import ExperimentalConfig

config = ExperimentalConfig(
    # Pipeline behavior
    check_vibe_hedging=True,           # Apply vibe hedging in final step
    use_calibration=True,              # Enable calibration step
    use_deep_research=False,           # Use extended research mode

    # Mini research settings
    give_mini_research_to_workers=False,
    give_mini_research_to_reconciliation=False,
    mini_research_llm="sonnet_4",

    # Custom strategy
    forecasting_strategy="safe_ai",    # Or "naive", custom text
)
```

### LLM Configuration

```python
from app.binary_forecaster.pipeline.llm_config import LLMConfig

llm_config = LLMConfig(
    base_llm_name="sonnet_4",           # Individual forecast runs
    calibration_llm_name="sonnet_4",    # Calibration step
    meta_llm_name="sonnet_4",           # Meta-analysis
    consensus_llm_name="sonnet_4",      # Consensus building
)
```

**Available LLM Types:**

| Type | Description |
|------|-------------|
| `sonnet_4` | Claude Sonnet 4 |
| `haiku` | Claude Haiku |
| `gpt-4o` | GPT-4o |
| `o1-preview` | OpenAI o1-preview |
| `o3-mini` | OpenAI o3-mini |

### BinaryForecastConfig

```python
from app.binary_forecaster.pipeline.config import BinaryForecastConfig

# Fast mode (fewer runs, faster)
config = BinaryForecastConfig.fast()

# Deep mode (more runs, higher quality)
config = BinaryForecastConfig.deep()

# Custom configuration
config = BinaryForecastConfig(
    num_runs=10,
    target_successful_runs=8,
    minimum_successful_runs=5,
    item_timeout=600,
    experimental=experimental_config,
    use_calibration=True,
    use_deep_research=False,
)
```

### Experiment YAML Configuration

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

## Part 5: Prompting & LLM Integration

### Forecasting Strategies

#### SAFE_AI Strategy (Default)

Production-quality 7-step structured reasoning:

```
1. Gather key facts about the question using <facts></facts> tags
2. Provide reasons why the answer might be NO using <no></no> tags
   - Rate each reason's strength (1-10)
3. Provide reasons why the answer might be YES using <yes></yes> tags
   - Rate each reason's strength (1-10)
4. Aggregate considerations using <thinking></thinking> tags
   - Investigate how competing factors interact
   - Adjust for news negativity and sensationalism bias
5. Output initial probability using <tentative></tentative> tags
6. Reflect and perform sanity checks using <thinking></thinking> tags
   - Check for over/underconfidence
   - Consider priors/base rates
   - Evaluate treatment of conjunctive/disjunctive conditions
7. Output final prediction using <prediction></prediction> tags
   - Number between 0.0 and 1.0
```

#### NAIVE Strategy

Minimal instructions for research/experimentation:

```
Provide your reasoning and analysis, then output your final
probability between 0.0 and 1.0.

You must still include:
- <facts> tags with key factual points
- <reasoning> tags with your analysis
- Final prediction using <prediction></prediction> tags
```

**Warning:** Produces lower quality forecasts than SAFE_AI.

#### CUSTOM Strategy

User-provided analytical framework:

```python
builder.with_custom_strategy("""
ANALYSIS FRAMEWORK:
1. Identify key stakeholders
2. Map causal relationships
3. Estimate base rates
4. Apply Bayesian updating
5. Generate confidence intervals
""")
```

### BinaryPromptBuilder

Constructs forecasting prompts with dynamic components:

```python
from app.services.forecaster.agentic.prompt_generator_v2 import (
    build_binary_prompt,
    BinaryPromptBuilder,
    PromptPair
)

prompt_pair = build_binary_prompt(
    question="Will X happen by Y?",
    as_of_date="2025-01-15",
    cutoff_date="2025-01-01",
    has_search_tools=True,
    max_searches=3,
    has_vault_search=False,
    use_only_prefetched_news=False,
    resolution_criteria="Event must occur before midnight UTC",
    resolution_date="2025-06-01",
    background_information="Additional context...",
    forecasting_strategy="safe_ai",
)

print(prompt_pair.system)  # System prompt
print(prompt_pair.user)    # User prompt
```

**Builder Pattern:**

```python
builder = (
    BinaryPromptBuilder(
        question=question,
        as_of_date=as_of_date,
        cutoff_date=cutoff_date,
        has_search_tools=True,
        max_searches=3,
    )
    .add_resolution_criteria(criteria)
    .add_resolution_date(date)
    .add_background_information(info)
    .add_baseline_forecast(baseline, explanation)
    .add_base_rate(rate)
    .add_conditional_events(events)
    .add_user_documents(docs)
    .add_extra_news(news)
    .add_user_notes(notes)
    .add_web_search_tool_info()
    .with_safe_ai_strategy()  # or .with_naive_strategy()
    .build()
)
```

### Question Validation Framework

Questions are classified before forecasting:

```python
async def check_question(
    question: str,
    news_end_date: datetime
) -> ForecastQuestionCheckResults:
    """Classify a question for forecasting suitability."""
```

**Classification Results:**

| Class | Description |
|-------|-------------|
| `CLEAR` | Ready for forecasting as-is |
| `WARNING` | Has issues that may affect quality |
| `BLOCKED` | Cannot be forecasted |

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

## Part 6: Scripts & Usage

### Complete Pipeline Script

`bradly_run_ddvorak_full.py` - Full 5-stage pipeline execution:

```python
import asyncio
from app.binary_forecaster.pipeline.execute import execute_binary_forecast_pipeline
from app.binary_forecaster.models import ForecastMode

async def main():
    result = await execute_binary_forecast_pipeline(
        question="Will the S&P 500 close above 5000 on 2025-06-01?",
        resolution_date="2025-06-01",
        mode=ForecastMode.DEEP,
        experimental_config=ExperimentalConfig(
            check_vibe_hedging=True,
            use_calibration=True,
        )
    )

    print(f"Probability: {result.probability}")
    print(f"Confidence Interval: {result.confidence_interval}")
    print(f"Reasoning: {result.reasoning}")

asyncio.run(main())
```

### Quick Forecast Script

`bradly_run_forecast_ddvorak.py` - Simplified single forecast:

```python
from app.services.forecaster.agentic.prompt_generator_v2 import (
    build_binary_prompt,
    preview_prompt
)

# Build and preview prompt
prompt_pair = build_binary_prompt(
    question="Will the stock market go up or down tomorrow?",
    as_of_date="2025-01-15",
    cutoff_date="2025-01-01",
    has_search_tools=True,
    max_searches=3,
)

preview_prompt(prompt_pair)
```

### Running Benchmarks

```bash
# Basic benchmark run
python app/services/benchmark/forecaster/benchmark_forecaster.py \
    --config path/to/experiment.yaml \
    --experiment-name "my_experiment"

# With specific options
python app/services/benchmark/forecaster/benchmark_forecaster.py \
    --config configs/gemini_full.yaml \
    --experiment-name "gemini_test_2025" \
    --sample-size 100 \
    --no-docent  # Disable tracing
```

### Output Format

After running a forecast, results include:

```python
{
    "question": "The forecast question",
    "resolution": 1,                    # Actual outcome (0 or 1)
    "probability": 0.75,                # Forecasted probability
    "brier_score": 0.0625,             # (probability - resolution)^2
    "status": "success",               # success/failed
    "reasoning_trace": "Full LLM reasoning...",
    "mean_probability": 0.75,
    "variance": 0.02,
    "confidence_interval_low": 0.68,
    "confidence_interval_high": 0.82,
}
```

---

## Part 7: Adapters & Infrastructure

### Adapter Protocols

#### TracingAdapter

```python
class TracingAdapter(Protocol):
    async def trace_step(
        self,
        step_name: str,
        step_callable: Callable,
        metadata: Optional[Dict] = None
    ) -> Any:
        """Wrap step execution with tracing."""
        pass
```

#### StateManager

```python
class StateManager(Protocol):
    async def set_state(self, state: Any) -> None:
        """Update workflow state."""
        pass

    async def on_step_complete(self, step_name: str) -> None:
        """Handle step completion."""
        pass
```

#### EventPublisher

```python
class EventPublisher(Protocol):
    async def publish(
        self,
        event_type: str,
        metadata: Optional[Dict] = None
    ) -> None:
        """Publish workflow event."""
        pass
```

#### PersistenceAdapter

```python
class PersistenceAdapter(Protocol):
    async def save(self, key: str, data: Any) -> None:
        """Persist data."""
        pass

    async def load(self, key: str) -> Any:
        """Load persisted data."""
        pass
```

### No-Op Adapters (Development)

```python
class NoOpTracingAdapter:
    async def trace_step(self, step_name, step_callable, metadata=None):
        return await step_callable()

class NoOpStateManager:
    async def set_state(self, state): pass
    async def on_step_complete(self, step_name): pass

class NoOpEventPublisher:
    async def publish(self, event_type, metadata=None): pass

class NoOpPersistenceAdapter:
    async def save(self, key, data): pass
    async def load(self, key): return None
```

### Production Adapters

```python
from app.binary_forecaster.pipeline.adapters import (
    DatabasePersistenceAdapter,
    UIEventPublisher,
    ForecastStateManager,
    ForecastStepTracingAdapter,
)

# Create production context
context = WorkflowContext(
    workflow_id="forecast_123",
    llms={"base": base_llm, "calibration": calib_llm},
    persistence=DatabasePersistenceAdapter(db),
    event_publisher=UIEventPublisher(websocket),
    tracing_adapter=ForecastStepTracingAdapter(),
    state_manager=ForecastStateManager(forecast_id),
    docent_adapter=get_docent_adapter(enabled=True),
    config=flow_config,
    metadata={},
)
```

### Docent Adapter

```python
from app.binary_forecaster.pipeline.docent import (
    DocentAdapter,
    DocentAdapterImpl,
    NoOpDocentAdapter,
    get_docent_adapter,
)

class DocentAdapterImpl(DocentAdapter):
    async def on_run_start(
        self,
        context: WorkflowContext,
        forecast_question: str,
        experimental_config: Optional[ExperimentalConfig],
        llm_config: LLMConfig,
    ) -> None:
        """Log run start to Docent."""
        payload = {
            "question": forecast_question,
            "experimental_config": to_jsonable_python(experimental_config),
            "finished": False,
            "base_llm_name": llm_config.base_llm_name,
            # ...
        }
        dt.agent_run_metadata(payload)

    async def on_run_end(
        self,
        context: WorkflowContext,
        success: bool,
        duration_seconds: float,
    ) -> None:
        """Log run completion."""
        dt.agent_run_metadata({"finished": True})

    async def on_step_start(self, step_id, step_class, step_input, context):
        """Log step start with metadata."""
        pass

    async def on_step_end(self, step_id, step_class, step_input, step_output, context):
        """Log step completion with results."""
        pass

# Factory function
def get_docent_adapter(*, enabled: bool) -> DocentAdapter:
    if enabled:
        return DocentAdapterImpl()
    dt.set_disabled(True)
    return NoOpDocentAdapter()
```

---

## Part 8: Troubleshooting

### Common Issues

#### Experiment not appearing in leaderboard

- Check S3 upload completed successfully
- Verify experiment name is unique
- Wait 1-2 minutes for indexing
- Check AWS credentials are valid

#### Docent traces missing

- Verify `DOCENT_API_KEY` is set correctly
- Check `--no-docent` wasn't passed to benchmark
- Look for errors in experiment logs
- Ensure `DOCENT_ENDPOINT` is configured

#### High Brier scores

- Review question classification (WARNING/BLOCKED)
- Check LLM configuration is appropriate
- Analyze error patterns with NERD
- Consider using more runs (DEEP mode)
- Review prompt strategy selection

#### S3 upload failures

- Verify AWS credentials and permissions
- Check bucket exists and is accessible
- Ensure sufficient storage quota
- Check network connectivity

#### LLM Connection Issues

```python
# Test LLM connectivity
from app.services.forecaster.agentic.forecaster_llm_utils import get_llm

try:
    llm = await get_llm(llm_type="sonnet_4")
    response = await llm.ainvoke("Test message")
    print("LLM connection successful")
except Exception as e:
    print(f"LLM connection failed: {e}")
```

#### Prompt too long (token limits)

- Reduce `max_searches` parameter
- Trim background information
- Use shorter resolution criteria
- Consider chunking large documents

#### LLM not following format

- Ensure prompt includes explicit format instructions
- Check for XML tag requirements
- Verify strategy is correctly set
- Review recent prompt changes

### Debugging Strategies

#### Enable verbose logging

```python
import logging
logging.basicConfig(level=logging.DEBUG)
logger = logging.getLogger("app.binary_forecaster")
logger.setLevel(logging.DEBUG)
```

#### Inspect intermediate outputs

```python
# After workflow execution
for step_name, output in result.step_outputs.items():
    print(f"\n=== {step_name} ===")
    print(output)
```

#### Check Docent traces

1. Navigate to https://docent-bridgewater.transluce.org/dashboard
2. Find your experiment collection
3. Click on specific agent runs
4. Inspect transcript details

---

## Part 9: Technical Reference

### Type System

#### Core Input/Output Types

```python
from pydantic import BaseModel
from typing import Optional, List

class ForecastAnalysis(BaseModel):
    prediction: float
    prediction_units: str
    prediction_confidence: float
    confidence_interval: Optional[ConfidenceInterval]

class ConfidenceInterval(BaseModel):
    low: float
    high: float

class ConsistencyStepInput(BaseModel):
    mean_probability: float
    variance: float
    confidence_interval_low: float
    confidence_interval_high: float

class ConsistencyStepOutput(BaseModel):
    forecast: BinaryForecast
    probability: float
```

#### Pipeline Configuration Types

```python
@dataclass
class BinaryForecastConfig:
    num_runs: int = 10
    target_successful_runs: int = 8
    minimum_successful_runs: int = 5
    item_timeout: int = 600
    experimental: Optional[ExperimentalConfig] = None
    use_calibration: bool = True
    use_deep_research: bool = False

@dataclass
class LLMConfig:
    base_llm_name: str
    calibration_llm_name: str
    meta_llm_name: str
    consensus_llm_name: str
```

### Error Handling

```python
from app.binary_forecaster.models import BinaryForecastState

# Forecast states
class BinaryForecastState(Enum):
    PENDING = "pending"
    RUNNING = "running"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"

# Error handling in pipeline
try:
    result = await execute_binary_forecast_pipeline(...)
except TimeoutError:
    logger.error("Pipeline timed out")
    forecast.state = BinaryForecastState.FAILED
except Exception as e:
    logger.error(f"Pipeline failed: {e}")
    forecast.state = BinaryForecastState.FAILED
    raise
```

### Performance Characteristics

| Configuration | Runs | Duration | Cost |
|--------------|------|----------|------|
| FAST mode | 5 | 2-3 min | ~$2-5 |
| DEEP mode | 12 | 5-8 min | ~$10-20 |
| Auto-Tune iteration | 1 | 5-10 min | ~$5-50 |

### File Structure

```
app/
├── binary_forecaster/
│   ├── models.py           # Core data models
│   ├── schemas.py          # Pydantic schemas
│   ├── pipeline/
│   │   ├── config.py       # Pipeline configuration
│   │   ├── execute.py      # Main execution entry
│   │   ├── llm_config.py   # LLM configuration
│   │   ├── docent.py       # Docent integration
│   │   ├── adapters.py     # Production adapters
│   │   └── forecaster_workflow.py
│   └── steps/
│       ├── parallel_runs.py
│       ├── meta_analysis.py
│       ├── consensus.py
│       └── consistency.py
├── workflow/
│   ├── __init__.py
│   ├── core.py             # Core definitions
│   ├── builder.py          # WorkflowBuilder
│   ├── executor.py         # WorkflowExecutor
│   ├── context.py          # WorkflowContext
│   ├── steps.py            # Base step classes
│   ├── parallel.py         # Parallel execution
│   └── adapters.py         # Adapter protocols
└── services/
    ├── forecaster/
    │   ├── agentic/
    │   │   ├── prompt_generator_v2.py
    │   │   └── forecaster_llm_utils.py
    │   ├── experimental_config.py
    │   └── step_context.py
    └── benchmark/
        └── forecaster/
            ├── benchmark_forecaster.py
            └── auto_prompt_tune_v2/
                ├── v2_orchestrator.py
                ├── error_analyzer.py
                ├── prompt_generator_auto_tune.py
                └── prompt_storage.py
```

---

## Summary

The Binary Forecasting Pipeline combines:

1. **Workflow Framework** - Domain-agnostic, typed, protocol-based execution
2. **5-Stage Pipeline** - Parallel runs → Meta-analysis → Consensus → Consistency → Scaling
3. **Intelligent Prompting** - SAFE_AI, NAIVE, and custom strategies
4. **Full Observability** - Docent tracing, LangSmith integration
5. **Auto-Optimization** - Generator/Critic prompt tuning
6. **Benchmarking** - NERD analysis, experiment comparison

For questions or issues:
- Slack: #forecasting-benchmarks
- Docent support: Contact Docent team
