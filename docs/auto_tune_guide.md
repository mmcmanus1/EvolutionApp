# Auto-Tune V2 System Guide

Automated prompt optimization for forecasting models using LLM-based Generator/Critic loop.

---

## Overview

Auto-Tune V2 is an automated system that iteratively improves forecasting prompts by:
1. Running benchmarks with the current prompt
2. Analyzing errors (highest Brier score forecasts)
3. Using LLMs to propose prompt improvements
4. Validating improvements with a Critic LLM to prevent overfitting
5. Repeating until convergence or stopping criteria

**Key Innovation:** Unlike V1 (local orchestrator), V2 runs the entire optimization loop as a single long-running Anyscale job, eliminating:
- Local machine dependencies
- Network fragility
- Credential refresh complexity
- S3 polling overhead

---

## Architecture Components

### 1. V2 Orchestrator (`v2_orchestrator.py`)

**Role:** Master control loop coordinating the entire auto-tuning pipeline.

**Main Function:** `run_tuning_loop(config_path: str)`

**Workflow:**

```
Initialize:
├── Load YAML config → AutoTuneConfig
├── Extract settings (max_iterations, baseline_prompt, stopping criteria)
├── Auto-detect LLM slug from benchmark config
└── Create baseline prompt if needed

Main Loop (for each iteration 1 to max_iterations):
├── 1. Run Benchmark
│   ├── Set PROMPT_OVERRIDE_FILE env var to current prompt
│   ├── Execute benchmark_forecaster.py as subprocess
│   ├── Stream output (filter out noisy logs)
│   ├── Extract FINAL_S3_URI from stdout
│   └── Get Brier score from S3 results
│
├── 2. Evaluate Performance
│   ├── Compare to best_brier_score
│   ├── If improved: Update best, reset regression counter
│   └── If worse: Increment consecutive_regressions
│
├── 3. Check Stopping Criteria
│   ├── If consecutive_regressions >= 3: STOP
│   └── If iteration >= max_iterations: STOP
│
├── 4. Analyze Errors
│   ├── Call error_analyzer.analyze_errors(s3_uri, top_n=25)
│   └── Get worst forecasts with full context
│
├── 5. Generate New Prompt
│   ├── Call prompt_generator_auto_tune.generate_new_prompt()
│   ├── Pass: current prompt, errors, iteration history
│   ├── Generator LLM proposes improvements
│   ├── Critic LLM validates (prevents overfitting)
│   └── Get new PromptConfig
│
├── 6. Save Prompt
│   ├── Save to local file (iteration_N.json)
│   ├── Upload to S3
│   └── Update iteration metadata
│
└── 7. Continue to next iteration

Finalization:
├── Save best_prompt.json
├── (Optional) Run final benchmark on full dataset
├── Create summary.json with all metrics
├── Upload iteration_log.json to S3
└── Print results
```

---

### 2. Error Analyzer (`error_analyzer.py`)

**Role:** Identifies the worst-performing forecasts for LLM analysis.

**Main Function:** `analyze_errors(s3_uri: str, top_n: int = 50) -> List[Dict]`

**Process:**
1. Download benchmark results from S3
2. Parse forecast data (question, resolution, probability, reasoning_trace)
3. Calculate Brier scores
4. Sort by Brier score (descending - worst first)
5. Return top N errors with full context

**Output Format:**
```python
[
    {
        "question": "Will X happen by Y?",
        "resolution": 1.0,
        "probability": 0.15,
        "brier_score": 0.7225,
        "reasoning_trace": "The model reasoned that..."
    },
    # ... more errors
]
```

---

### 3. Prompt Generator (`prompt_generator_auto_tune.py`)

**Role:** Uses LLMs to generate improved prompts through a Generator/Critic loop.

**Main Function:** `generate_new_prompt(...) -> PromptConfig`

#### Stage 1: Generator LLM

**Persona:** "You are {llm_slug}, the LLM that made these mistakes..."

**Input Structure:**
```python
{
    "current_prompt": {
        "user_prompt": "...",
        "system_prompt": "..."
    },
    "errors": [
        {
            "question": "...",
            "resolution": 1.0,
            "probability": 0.15,
            "brier_score": 0.7225,
            "reasoning_trace": "..."
        }
    ],
    "iteration_history": [
        {
            "iteration": 1,
            "brier_score": 0.156,
            "prompt": {...}
        }
    ]
}
```

**Task:** Analyze failures and propose improvements.

**Output (GeneratedPrompt schema):**
```python
{
    "new_user_prompt": "Improved prompt text...",
    "new_system_prompt": "Improved system prompt...",
    "rationale": "I noticed the model was overconfident because..."
}
```

**Constraints:**
- MUST preserve XML format: `<prediction>0.65</prediction>`
- MUST output probability 0.0-1.0
- Can modify reasoning steps, instructions, tone
- Should teach generalizable principles, not memorize specific answers

#### Stage 2: Critic LLM

**Persona:** "You are a senior prompt engineer reviewing another engineer's work..."

**Input:**
- All previous iterations (full history)
- Generator's proposed prompts
- Generator's rationale
- Full error context

**Task:** Detect overfitting and validate improvements.

**Output (CriticResponse schema):**
```python
{
    "final_user_prompt": "Validated/modified prompt...",
    "final_system_prompt": "Validated/modified system prompt...",
    "overfitting_detected": false,
    "critic_notes": "The Generator's improvements look solid because..."
}
```

**Critical Role:**
- Prevents memorization of specific questions
- Ensures changes are generalizable
- Can override Generator if overfitting detected
- Compares against best iteration from history

#### Error Handling

- If Generator fails → return original prompt unchanged
- If Critic fails → return original prompt (safer than Generator-only)
- Logs all errors for debugging

---

### 4. Prompt Storage (`prompt_storage.py`)

**Role:** Persists prompts to filesystem and S3.

**Directory Structure:**
```
Local:
app/services/benchmark/forecaster/auto_prompt_tune_v2/prompts/

S3:
s3://bucket/benchmarking/forecaster/auto_tune_v2/prompts/{run_name}/
```

**Key Functions:**

1. `create_baseline_prompt_file(llm_slug, run_name)`:
   - Calls `build_binary_prompt()` with default settings
   - Saves as `baseline.json`
   - Returns file path

2. `save_prompt(iteration, config, run_name)`:
   - Saves to local: `prompts/iteration_{N}.json`
   - Uploads to S3: `prompts/{run_name}/iteration_{N}.json`
   - Returns local file path

3. `load_prompt(file_path)`:
   - Loads JSON file
   - Returns PromptConfig object

**Versioning:**
- Each iteration gets unique file: `iteration_1.json`, `iteration_2.json`, etc.
- Enables tracking prompt evolution
- Allows reverting to any previous version
- Best prompt copied to `best_prompt.json` at end

---

### 5. Prompt Schema (`prompt_schema.py`)

**Role:** Data structure for prompt configurations.

```python
class PromptConfig(BaseModel):
    user_prompt: str    # Main prompt text (with [PLACEHOLDER])
    system_prompt: str  # System instructions
```

Simple Pydantic model matching PromptPair from builder. Ready-to-use format that preserves XML output structure.

---

## Configuration

### YAML Configuration Files

**Location:** `app/services/benchmark/forecaster/auto_prompt_tune_v2/configs/`

**Example (gemini_smoke.yaml):**
```yaml
name: gemini_smoke_auto_tune
auto_tune:
  max_iterations: 2
  baseline_prompt_file: "app/.../baseline.json"
  stop_after_regressions: 3
  run_final_benchmark: false
  final_benchmark_sample_size: null
benchmark_config: "app/.../auto_tune_smoke_test.yaml"
```

### Available Configs

| Config | Purpose | Iterations | Dataset |
|--------|---------|------------|---------|
| `gemini_smoke.yaml` | Quick test | 2 | 5 questions |
| `gemini_full.yaml` | Production | 10 | Full dataset |
| `gpt41_test.yaml` | GPT-4 specific | 10 | Full dataset |
| `opus45_400q.yaml` | Claude Opus | 10 | 400 questions |

### LLM Detection

- Reads `benchmark_config` YAML
- Extracts first LLM from `llms.forecast_runs` field
- Auto-configures Generator/Critic to match

---

## Running Auto-Tune

### Submit Script (`submit_v2.sh`)

```bash
#!/bin/bash
set -e

JOB_NAME="auto_tune_v2_$(date +%Y%m%d_%H%M%S)"

python anyscale_support/run_anyscale.py job submit \
    --name "${JOB_NAME}" \
    --max-retries 0 \
    --entrypoint "python app/services/benchmark/forecaster/auto_prompt_tune_v2/v2_orchestrator.py \
        --config app/services/benchmark/forecaster/auto_prompt_tune_v2/configs/gemini_full.yaml"
```

### Local Testing

```bash
# Quick smoke test
python app/services/benchmark/forecaster/auto_prompt_tune_v2/v2_orchestrator.py \
    --config app/services/benchmark/forecaster/auto_prompt_tune_v2/configs/gemini_smoke.yaml

# Full production run
python app/services/benchmark/forecaster/auto_prompt_tune_v2/v2_orchestrator.py \
    --config app/services/benchmark/forecaster/auto_prompt_tune_v2/configs/gemini_full.yaml
```

---

## Output

### Results Files

After completion, you'll find:

```
results/
├── auto_tune_chart.png      # Brier score over iterations
├── auto_tune_table.png      # Summary table
├── best_prompt.json         # Best performing prompt
├── iteration_log.json       # Full iteration history
└── summary.json             # Final metrics
```

### Iteration Log Format

```json
{
    "run_name": "gemini_full_auto_tune",
    "total_iterations": 7,
    "best_iteration": 5,
    "best_brier_score": 0.142,
    "iterations": [
        {
            "iteration": 1,
            "brier_score": 0.156,
            "prompt_file": "iteration_1.json",
            "s3_uri": "s3://..."
        }
    ]
}
```

---

## Stopping Criteria

The tuning loop stops when ANY of these conditions are met:

1. **3 Consecutive Regressions:** If 3 iterations in a row fail to improve Brier score
   - Rationale: Likely found local optimum or are degrading

2. **Max Iterations Reached:** Configured limit (default: 10)
   - Prevents runaway costs

3. **Error Analysis Failure:** If errors cannot be extracted from S3

4. **Prompt Generation Failure:** If both Generator and Critic LLMs fail

---

## Best Practices

1. **Start with smoke test:** Use `gemini_smoke.yaml` to verify setup
2. **Monitor costs:** Each iteration runs a full benchmark (~$5-50 depending on LLM)
3. **Review critic notes:** Check if overfitting was detected
4. **Compare to baseline:** Always compare final prompt to original
5. **Test on held-out data:** Run final benchmark on unseen questions

---

## Related Documentation

- [Binary Forecaster Guide](binary_forecaster_guide.md) - Core forecasting system
- [Binary Forecaster Prompts](binary_forecaster_prompts.md) - Prompt strategies
- [Configuration Reference](configuration_reference.md) - Configuration options
