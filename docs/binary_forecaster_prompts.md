# Binary Forecaster: Prompts & Strategies

Documentation of all prompts and forecasting strategies used in the binary forecaster pipeline.

---

## Forecasting Strategies

The binary forecaster supports 4 main forecasting strategies that define how the LLM approaches probability estimation.

### 1. SAFE_AI (Production Default)

The battle-tested 7-step structured reasoning framework:

1. **Facts** - Compress key factual information into a list (no conclusions yet)
   - Output in `<facts></facts>` tags

2. **Reasons NO** - Reasons why the answer might be NO (with strength ratings 1-10)
   - Output in `<no></no>` tags

3. **Reasons YES** - Reasons why the answer might be YES (with strength ratings 1-10)
   - Output in `<yes></yes>` tags

4. **Analysis** - Aggregate considerations, investigate competing factors
   - Adjust for news negativity bias and sensationalism bias
   - Think like a superforecaster
   - Output in `<thinking></thinking>` tags

5. **Tentative Probability** - Initial probability (0.0 to 1.0)
   - Output in `<tentative></tentative>` tags

6. **Reflection** - Sanity checks: over/underconfidence, Brier score optimization
   - Check conjunctive/disjunctive conditions
   - Consider priors/base rates
   - Output in `<thinking></thinking>` tags

7. **Final Prediction** - Final probability (0.0 to 1.0)
   - Output in `<prediction></prediction>` tags

**Key Features:**
- Structured XML output tags
- Explicit bias corrections (negativity, sensationalism)
- Brier score optimization messaging
- Base rate consideration
- Strength ratings for factors

---

### 2. NAIVE (Research Only)

Minimal structure for experimentation:

```
Provide reasoning and analysis, then output final probability.

Include:
  <facts> tags with key points
  <reasoning> tags with analysis
  <prediction></prediction> tags with final value
```

**Warning:** Produces lower quality forecasts than SAFE_AI. Use only for research.

---

### 3. CUSTOM (User-Provided Blueprint)

Allows injection of custom reasoning frameworks:

```
ANALYSIS FRAMEWORK:
Below is the client's preferred analytical framework. Follow these steps:

<begin framework>
[User's custom framework - e.g., causal graphs, specific methodologies]
</end framework>

Show your work through the framework in your search queries and thought process.
```

**Use Cases:**
- Specific analytical methodologies
- Domain-specific reasoning (medical, legal, etc.)
- Company-specific evaluation frameworks

---

### 4. AIA_LABS (Quantitative Base Rates)

9-step quantitative approach focused on base rate reasoning:

1. `<baseline>` - Historical base rate for this event type
2. `<timeline>` - 2-3 most impactful facts chronologically
3. `<facts>` - Additional relevant facts
4. `<adjustments>` - For each fact: already in base rate? Direction? Strength 1-10?
5. `<time>` - Adjust for forecast time window
6. `<aggregate>` - Start from base rate, adjust for new factors quantitatively
7. `<tentative>` - Initial probability
8. `<calibration>` - Compare to base rate and community forecasts
9. `<final>` - Final probability + factors that would change forecast

**Focus:** Statistical reasoning over narrative, explicit quantification.

---

## Prompt Usage by Pipeline Stage

| Stage | Prompt | LLM Calls | Purpose |
|-------|--------|-----------|---------|
| 1. Parallel Runs | SAFE_AI_STRATEGY | 10-12x | Generate individual forecasts |
| 1. Calibration | calibration_prompt | 10-12x | Calibrate each forecast |
| 2. Meta-Analysis | META_SAFE_AI_PROMPT | 1x | Synthesize across runs |
| 3. Consensus | CONSENSUS_ANALYSIS_PROMPT | 1x | Explain disagreements |
| 4. Consistency | None | 0x | Pure logic validation |
| 5. Final Scaling | None | 0x | Mathematical adjustment |

**Total LLM Calls:** ~22-28 per forecast (20-24 for parallel runs + 1 meta + 1 consensus)

---

## Stage 1: Parallel Forecast Runs

Each parallel run executes these sub-steps:

### 1.1 Gather News

Fetches recent news articles relevant to the question:

```python
news_summary, articles = await gather_news(
    question=question,
    as_of_date=as_of_date,
    provider=article_provider,  # e.g., Provider.PERPLEXITY
)
```

**Output:**
- `news_summary`: String with article summaries
- `articles`: List of Citation objects

### 1.2 Generate Blueprint (Optional)

If `experimental.blueprint_type` is set, generates a custom reasoning framework:

```python
if flow_config.experimental.blueprint_type:
    blueprint_output = await blueprint_step.execute(
        BlueprintGenerationInput(
            question=question,
            blueprint_type=flow_config.experimental.blueprint_type,
        )
    )
    blueprint_text = blueprint_output.blueprint
```

### 1.3 Build Forecast Prompt

Assembles the full prompt using the prompt builder:

```python
prompt = (
    BinaryPromptBuilder(
        question=question,
        as_of_date=as_of_date,
        cutoff_date=cutoff_date,
        has_search_tools=True,
    )
    .add_resolution_criteria(resolution_criteria)
    .add_background_information(background)
    .with_safe_ai_strategy()
    .build()
)
```

### 1.4 Generate Forecast

Calls the LLM with search tools to generate a forecast:

```python
result = await invoke_llm_with_tools(
    llm=base_llm,
    prompt=prompt,
    tools=[search_tool],
    response_schema=ForecastOutput,
)
```

### 1.5 Calibrate

Applies calibration to the raw probability:

```python
calibrated = await calibrate_forecast(
    llm=calibration_llm,
    raw_probability=result.probability,
    reasoning=result.reasoning,
)
```

---

## Stage 2: Meta-Analysis

Uses `META_SAFE_AI_PROMPT` to synthesize insights across all runs:

**Purpose:**
- Identify common facts across runs
- Aggregate positive and negative factors
- Synthesize overall reasoning

---

## Stage 3: Consensus Analysis

Uses `CONSENSUS_ANALYSIS_PROMPT` to analyze agreement/disagreement:

**Purpose:**
- Identify where runs agree
- Explain divergences
- Citation-driven analysis

---

## Stage 4: Consistency Check

Pure logic validation (no LLM):

- Validates logical coherence
- Merges meta & consensus analyses
- Checks for contradictions

---

## Stage 5: Final Scaling (Optional)

Mathematical adjustment (no LLM):

- "Vibe hedging" adjustment
- Scales extreme probabilities toward center
- Only applied if `check_vibe_hedging=True`

---

## Prompt Builder API

The `BinaryPromptBuilder` provides a fluent API for constructing prompts:

```python
from binary_forecaster import BinaryPromptBuilder

prompt = (
    BinaryPromptBuilder(
        question="Will X happen by date Y?",
        as_of_date="2024-12-17",
        cutoff_date="January 2025",
        has_search_tools=True,
    )
    # Optional context blocks
    .add_resolution_criteria("Resolves YES if...")
    .add_resolution_date("December 31, 2025")
    .add_background_information("Context about the question...")
    .add_baseline_forecast(probability=0.1, explanation="Based on...")
    .add_base_rate("Historical frequency is...")
    
    # Select strategy
    .with_safe_ai_strategy()  # or .with_naive_strategy(), .with_custom_strategy(framework)
    
    .build()
)
```

---

## Related Documentation

- [Binary Forecaster Guide](binary_forecaster_guide.md) - User guide
- [Configuration Reference](configuration_reference.md) - Configuration options
