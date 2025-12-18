# Generic Workflow Framework

A clean, reusable workflow system for building complex multi-step pipelines with typed steps, explicit dependencies, and pluggable infrastructure. Designed to keep business logic pure and execution concerns injectable.

---

## Overview

This framework provides a domain-agnostic foundation for building workflows with:

- Typed steps with explicit dependencies (no raw `Dict[str, Any]` plumbing)
- Pluggable adapter patterns for infrastructure (tracing, state management, events, persistence)
- Workflow definitions as data (inspectable, serializable, versionable)
- Pure business logic separated from side effects
- Parallel execution with fan-out/fan-in patterns and quorum

---

## Core Principles

1. Zero domain knowledge — framework is business-agnostic
2. Protocol-based — adapters use Python protocols (structural typing)
3. Minimal core deps — framework itself leans on Pydantic + langchain-core
4. Data-first — workflow definitions are serializable data structures
5. Interpreter pattern — executor interprets workflow definitions

**Note on type safety**: Python gets optional static checks (mypy/pyright) and runtime validation via Pydantic. "Compile-time" is best-effort.

---

## Architecture

- WorkflowDefinition (data)
- WorkflowExecutor (interprets & orchestrates)
  - Steps (pure business logic with typed I/O)
  - Adapters (infra: tracing, state, events, persistence)

---

## Quick Start

### 1) Define I/O Types

```python
from pydantic import BaseModel

class MyStepInput(BaseModel):
    question: str

class MyStepOutput(BaseModel):
    answer: str
```

### 2) Create a Step

```python
from app.workflow import LLMStep

class MyStep(LLMStep[MyStepInput, MyStepOutput]):
    """My step description."""
    name = "My Step"
    llm_name = "base"  # the LLM key to pull from context.llms

    @property
    def input_type(self):
        return MyStepInput

    @property
    def output_type(self):
        return MyStepOutput

    async def execute(self, step_input: MyStepInput) -> MyStepOutput:
        # Pure logic; the llm is auto-injected (self.llm) based on llm_name
        answer = await self.llm.ainvoke([...])
        return MyStepOutput(answer=answer.content)
```

### 3) Build a Workflow

```python
from app.workflow import WorkflowBuilder, from_initial
from app.workflow.core import EventDefinition, EventTrigger

workflow = (
    WorkflowBuilder("My Workflow")
    .add_step(
        step_class=MyStep,  # auto step id: "my"
        inputs={
            "question": from_initial("question"),
        },
        events=[EventDefinition("MY_EVENT", EventTrigger.START)],
    )
    .build()
)
```

### 4) Provide Adapters (minimal no-ops for getting started)

```python
# Minimal stubs if you don't have real adapters yet
class NoOpTracingAdapter:
    async def trace_step(self, step_name, step_callable, metadata=None):
        return await step_callable()

class NoOpStateManager:
    async def set_state(self, state): pass
    async def on_step_complete(self, step_name): pass

class NoOpEventPublisher:
    async def publish(self, event_type, metadata=None): pass

class InMemoryPersistenceAdapter:
    def __init__(self): self._store = {}
    async def save(self, key: str, data): self._store[key] = data
    async def load(self, key: str): return self._store.get(key)
```

### 5) Execute

```python
from app.workflow import WorkflowExecutor, WorkflowContext

context = WorkflowContext(
    workflow_id="123",
    llms={"base": my_llm},
    persistence=InMemoryPersistenceAdapter(),
    event_publisher=NoOpEventPublisher(),
    tracing_adapter=NoOpTracingAdapter(),
    state_manager=NoOpStateManager(),
    config={},  # your domain config, if any
    metadata={}
)

executor = WorkflowExecutor(context)
result = await executor.execute(workflow, {"question": "what is life?"})
print(result.final_output)
```

---

## Core Components

### Workflow Definition (core.py)

Pure data structures:
- `WorkflowDefinition` — complete workflow as data
- `StepDefinition` — step metadata (class, inputs, events, config)
- `EventDefinition` — declarative events
- `EventTrigger` — START / COMPLETE / ERROR

### Workflow Builder (builder.py)

Fluent DSL:
```
.add_step(step_class, inputs=..., events=..., **step_config)
.add_parallel_step(step_class, inputs=..., **parallel_config)
.build() -> WorkflowDefinition
```

Auto-Inferred:
- Step ID from class name (MetaAnalysisStep -> meta_analysis)
- LLM injection for LLMStep via llm_name
- Converts to inspectable workflow definition

**Ordering & validation**: The builder validates that required inputs are provided, but step execution order is the authoring order. Ensure producers are added before consumers.

### Workflow Executor (executor.py)

- Resolves dependencies (dot paths like `step.field`)
- Builds typed inputs from Pydantic models
- Injects LLMs from context.llms when llm_name is set
- Emits events via EventPublisher and wraps steps with tracing
- Calls state_manager.on_step_complete(step) after each step

### Step Base Classes (steps.py)

- `Step[Input, Output]` — abstract base for all steps (typed, pure)
- `LLMStep[Input, Output]` — step that needs an LLM (llm_name required)
- `SimpleStep[Input, Output]` — pure logic without an LLM

### Parallel Step (parallel.py)

Generic fan-out/fan-in with quorum:
```
create_work_items(step_input) -> List[item_input]
execute_item(item_input, idx) -> item_output
aggregate_results(results, step_input) -> output
```

Controls & hooks:
- `num_items`, `target_successful`, `minimum_successful`, `item_timeout`
- `on_item_complete(result)`, `on_item_error(error)`, `on_surplus_complete(result)`
