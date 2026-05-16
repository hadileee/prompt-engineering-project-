# Cross-Lingual Prompt Politeness Study
## Statistical Analysis

This project analyzes how prompt politeness and language affect LLM performance. we tested 3,671 outputs from different AI models on multiple benchmarks to see if being more polite in prompts actually improves accuracy.

**Dataset:** 3,671 experimental outputs  
**Benchmarks:** MMLU, ArabicMMLU, TruthfulQA  
**Languages:** English and Arabic  
**Models:** GPT-4o-mini, Llama-3.1-8b-instruct, Mixtral-8x7b-instruct  
**Politeness Levels:** 8 levels (extremely_rude → extremely_polite)

**All analysis is in:** `Data_Analysis.ipynb` (just run all the cells)

---

## How to Run This

Just open `Data_Analysis.ipynb` and run all the cells in order. The notebook has 8 sections:

1. Import libraries
2. Load the data
3. Test politeness effect (Polite vs Neutral, Polite vs Rude)
4. Test language effect (English vs Arabic for accuracy and response time)
5. Token usage and response length patterns (how prompt politeness affects input/output size)
6. Interaction analysis (does politeness matter differently across languages?)
7. Heatmap showing which politeness level comparisons are statistically significant
8. Summary with all findings

As you run each cell, you'll see the statistical results and charts right there in the notebook.

---

## What we Tested 

- ✓ t-tests for comparing different conditions
- ✓ p-values for everything  
- ✓ Heatmap showing which comparisons are significant
- ✓ Does politeness actually matter?
- ✓ Does language (English vs Arabic) matter?
- ✓ Does politeness affect different languages differently?

All of this is in the notebook with the actual code and results shown.

---

## What I Found

### Overall Results

| Metric | Value |
|--------|-------|
| Overall Accuracy | 57.62% |
| Average Response Time | 1.0656 seconds |
| Median Response Time | 0.7976 seconds |

### Politeness Effect

Here's the surprising part: **politeness doesn't really matter**. Accuracy ranges from 53.21% to 61.22%, but the differences aren't statistically significant. LLMs just don't care if you're rude or polite.

| Politeness Level | Accuracy |
|-----------------|----------|
| Extremely Rude | 54.96% |
| Rude | 55.64% |
| **Slightly Rude** | **53.21%** |
| Neutral | 56.95% |
| Slightly Polite | 56.68% |
| **Polite** | **61.22%** |
| Very Polite | 60.99% |
| Extremely Polite | 60.16% |



### Language Matters (A Lot)

**English is way better than Arabic:**

| Language | Accuracy | Sample Size |
|----------|----------|------------|
| **English** | **60.75%** | 1,923 |
| **Arabic** | **54.19%** | 1,748 |

**Statistical results:**
- t = 3.926, p = 0.000103 (definitely significant)
- English is 6.56 percentage points better
- Language is actually important for LLM performance

### Which Model You Use Matters Most

| Model | Accuracy | Correct/Total |
|-------|----------|--------------|
| **GPT-4o-mini** | **76.02%** | 1,288/1,695 |
| **Llama-3.1-8b** | **47.68%** | 806/1,691 |
| **Mixtral-8x7b** | **49.38%** | 835/1,691 |

GPT-4o-mini crushes the other models. All the differences are statistically significant (p < 0.05).
- GPT-4o is way better than Llama or Mixtral
- Llama and Mixtral are about the same

Basically, model choice matters way more than anything else in this study.

### Response Times

#### By Language:
| Language | Mean RT | Median RT | Std Dev |
|----------|---------|-----------|---------|
| English | 0.9952s | 0.7284s | 0.9631s |
| Arabic | 1.1479s | 0.8951s | 1.0823s |

**Result:** t = -2.109, p = 0.035 (significant)
Arabic prompts take about 15% longer, probably because of how the language gets tokenized.

#### By Model:
| Model | Mean Response Time |
|-------|-------------------|
| GPT-4o-mini | 0.6503s (fastest) |
| Mixtral-8x7b | 1.4312s |
| Llama-3.1-8b | 1.1264s |



#### By Politeness Level:
Response times remain relatively consistent across politeness levels (range: 1.02s - 1.10s), with no systematic pattern related to prompt length or complexity.

---

## The Details (If You Need Them)

### Did Politeness Actually Matter?
- Rude vs Neutral: t = -1.478, p = 0.140 (nope)
- Polite vs Neutral: t = 1.364, p = 0.173 (nope)
- Polite vs Rude: t = 2.276, p = 0.023 (barely)

**Conclusion:** Politeness doesn't really matter. The difference between polite and rude is almost nothing.

### Did Language Matter?
- Accuracy: t = 3.926, p = 0.000103 (yes, definitely)
- Response time: t = -2.109, p = 0.035 (yes, Arabic is slower)
- Difference: English is 6.56 percentage points better

**Conclusion:** Language actually matters a lot.

### Did Model Matter?
- GPT-4o-mini vs Llama: huge difference (p < 0.001)
- GPT-4o-mini vs Mixtral: huge difference (p < 0.001)
- Llama vs Mixtral: basically the same (p = 0.374)

**Conclusion:** Model choice is the biggest factor overall.

### Interactions
- English is better than Arabic at every politeness level (no interaction)
- All models show flat accuracy across politeness levels
- Nothing weird going on with the combinations

---

## Token Analysis

Polite prompts use more tokens (because they're longer), but the model's responses are the same length:

| Politeness Level | Prompt Tokens | Response Tokens |
|-----------------|--------------|----------------|
| Extremely Rude | 101.2 | 42.8 |
| Neutral | 111.4 | 42.4 |
| Extremely Polite | 151.3 | 43.2 |

So politeness just makes the input longer—it doesn't change how much the model writes back. English prompts also use fewer tokens than Arabic prompts, probably due to language compression differences.

---

## Performance by Benchmark

| Benchmark | Accuracy | Samples |
|-----------|----------|---------|
| **MMLU** | 60.24% | 1,928 |
| **ArabicMMLU** | 56.69% | 1,276 |
| **TruthfulQA** | 52.94% | 467 |

TruthfulQA is the hardest because it's designed to trick the model. That's consistent with what people find about LLMs—they're more likely to make stuff up on tricky questions.

---

## Ideas for Follow-Up Studies

1. Try other languages to see if politeness matters differently in other cultures
2. Look at multi-turn conversations—does politeness matter more in longer interactions?
3. Check if politeness affects hallucination specifically
4. See if fine-tuning a model would make it actually care about politeness
5. Ask people if they prefer polite outputs even when accuracy is the same

---

## File Organization

All output files are organized as follows:

```
prompt engineering project/
├── model_outputs.csv                          # Original experiment data
├── ANALYSIS_RESULTS.txt                       # Analysis console output
├── README.md                                  # This file
├── Visualizations/
│   ├── 01_accuracy_by_politeness.png
│   ├── 02_accuracy_by_language.png
│   ├── 03_accuracy_by_model.png
│   ├── 04_response_time_by_politeness.png
│   ├── 05_politeness_language_interaction.png
│   ├── 06_pairwise_pvalue_heatmap.png
│   ├── 07_accuracy_by_benchmark.png
│   ├── 08_response_time_distribution.png
│   ├── 09_accuracy_politeness_model_interaction.png
│   └── 10_token_usage_analysis.png
└── Statistics/
    ├── table_accuracy_politeness.csv
    ├── table_accuracy_language.csv
    ├── table_accuracy_model.csv
    ├── table_response_time_politeness.csv
    ├── table_response_time_language.csv
    ├── table_politeness_language_interaction.csv
    ├── table_politeness_model_interaction.csv
    └── table_pairwise_comparisons.csv
```

---

## How we Did This

- **Data:** 3,671 LLM outputs from our experiments
- **Significance level:** 0.05 (standard p < 0.05 threshold)
- **Tools:** Python 3.10 with pandas, scipy, matplotlib, seaborn
- **Code:** Everything is in the Jupyter notebook
- **Status:** All analysis complete and working

---

## Bottom Line

Language and which model you use matter way more than how polite you are. With 3,671 tests, we found that language definitely affects accuracy (p < 0.001) but politeness pretty much doesn't (p > 0.05).

So if you're trying to get better results from LLMs, pick the right model and use the right language. Don't waste time being extra polite—the models don't care.
