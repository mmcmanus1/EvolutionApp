# Adapters Reference

Pipeline adapters for the binary forecaster. These adapters provide pluggable implementations for persistence, events, tracing, and state management.

---

## Overview

The binary forecaster uses adapter pattern for flexibility:

| Adapter | Purpose | Default | Production |
|---------|---------|---------|------------|
| Persistence | Store forecast data | NoOpPersistence | DatabasePersistenceAdapter |
| EventPublisher | Emit pipeline events | ConsoleEventPublisher | UIEventPublisher |
| Tracing | Track step execution | ConsolePrinter | ForecastStepTracingAdapter |
| StateManager | Manage forecast state | NoOpStateManager | ForecastStateManager |
| Docent | Emit analysis metadata | None | DocentAdapter |

---

## NoOpPersistence

**Purpose:** Stub for database persistence (no actual storage).

```python
class NoOpPersistence:
    """No-op persistence adapter."""

    async def save(self, key, data):
        pass  # Don't save anything

    async def load(self, key):
        return None  # Always return None

    async def create_run(self, forecast_id, run):
        pass  # Don't create in DB

    async def update_run(self, forecast_id, run):
        pass  # Don't update in DB
```

**Why no database?**

- Standalone testing doesn't need persistence
- Faster execution (no DB writes)
- Simpler setup (no DB connection required)

**When to replace:**

- If you need to store forecasts for later analysis
- If you want to track runs over time
- If you're integrating with production pipeline

**Replacement:**

```python
from app.binary_forecaster.pipeline.adapters import DatabasePersistenceAdapter
persistence = DatabasePersistenceAdapter(forecast.id)
```

---

## ConsoleEventPublisher

**Purpose:** Print important events to console.

```python
class ConsoleEventPublisher:
    """Print important events only."""

    async def publish(self, event_type, metadata=None):
        if metadata and isinstance(metadata, dict):
            event_name = metadata.get("event", metadata.get("name", event_type))
            if "agentic" in event_name.lower() or "meta" in event_name.lower() or "consensus" in event_name.lower():
                print(f"   {event_name}")
```

**What it prints:**

- `AGENTIC_FORECAST` - Parallel forecast runs started
- `AGENTIC_META_ANALYSIS` - Meta-analysis started/completed
- `AGENTIC_CONSENSUS_ANALYSIS` - Consensus analysis started/completed

**What it skips:**

- Individual run events (too verbose)
- Low-level step events
- Tracing events

**When to replace:**

- If you want real-time UI updates
- If you're integrating with WebSocket system
- If you need events in a log aggregator

**Replacement:**

```python
from app.binary_forecaster.pipeline.adapters import UIEventPublisher
event_publisher = UIEventPublisher(forecast.id)
```

---

## ConsolePrinter

**Purpose:** Print step execution progress.

```python
class ConsolePrinter:
    """Print step execution."""

    async def trace(self, step_name, step_callable, metadata=None):
        print("\n[---]")
        print(f"STEP: {step_name}")
        print("[---]\n")
        result = await step_callable()
        print(f"\n COMPLETE: {step_name}")
        return result
```

**What it prints:**

```
[---]
STEP: Parallel Forecast Runs
[---]

COMPLETE: Parallel Forecast Runs
```

**When to replace:**

- If you want LangSmith tracing integration
- If you need detailed observability
- If you're debugging step execution

**Replacement:**

```python
from app.binary_forecaster.pipeline.adapters import ForecastStepTracingAdapter
tracing_adapter = ForecastStepTracingAdapter(forecast.id)
```

---

## NoOpStateManager

**Purpose:** Stub for state management (no state transitions).

```python
class NoOpStateManager:
    """No-op state manager."""

    async def set_state(self, state):
        pass  # Don't track state

    async def on_step_completed(self, step_name):
        pass  # Don't transition state
```

**Why no state management?**

- Standalone testing doesn't need state tracking
- Simpler execution (no state machine)
- Faster (no DB updates)

**When to replace:**

- If you need state tracking (QUEUED -> RUNNING -> ANALYZING -> FINISHED)
- If you want to track forecast lifecycle
- If you're integrating with production pipeline

**Replacement:**

```python
from app.binary_forecaster.pipeline.adapters import ForecastStateManager
state_manager = ForecastStateManager(forecast)
```

---

## DocentAdapter

**Purpose:** Emit metadata for analysis (Docent logging system).

Not used in standalone scripts because:

- Docent is for production analysis only
- Standalone testing doesn't need detailed metadata
- Simplifies dependencies

**When to use:**

- If you're running production forecasts
- If you need detailed analysis metadata
- If you're tracking forecast quality over time

**Usage:**

```python
from app.binary_forecaster.pipeline.adapters import get_docent_adapter
docent_adapter = get_docent_adapter(enabled=True)
```

---

## Troubleshooting

### Module Initialization Failures

**Error:** `ModuleNotFoundError: No module named 'app.llms'`

**Fix:**

```bash
# Ensure you're in the project root
cd /path/to/project

# Install dependencies
poetry install

# Run from project root
poetry run python app/services/benchmark/forecaster/run_forecast.py
```

### API Key Errors

**Error:** `KeyError: 'ANTHROPIC_API_KEY'`

**Fix:**

```bash
# Create .env file
cat > .env << EOF
ANTHROPIC_API_KEY=sk-ant-...
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1
EOF

# Verify .env is loaded
python -c "from dotenv import load_dotenv; load_dotenv(); import os; print(os.getenv('ANTHROPIC_API_KEY'))"
```

### AWS Credentials

**Error:** `AWS credentials not found`

**Fix:**

```bash
# Option 1: Use .env file
echo "AWS_ACCESS_KEY_ID=..." >> .env
echo "AWS_SECRET_ACCESS_KEY=..." >> .env

# Option 2: Use AWS CLI profile
aws configure

# Option 3: Use environment variables
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
```

### LLM Connection Errors

**Error:** `LLM 'o3' not found in registry`

**Fix:**

```python
# Check available LLMs
from app.llms.registry import LlmRegistryModule
await LlmRegistryModule.init()
print(LlmRegistryModule.get_all_llm_slugs())
```

---

## Related Documentation

- [Binary Forecaster Guide](binary_forecaster_guide.md) - User guide
- [Binary Forecaster Prompts](binary_forecaster_prompts.md) - Prompt strategies
- [Configuration Reference](configuration_reference.md) - Configuration options
