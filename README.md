# LLM Factual Reliability Benchmark

## Overview

This project evaluates the factual reliability and hallucination behavior of three large language models: ChatGPT, Gemini, and Qwen.

A benchmark of 50 prompts was developed across five domains:

- General Knowledge
- Science
- History
- Mathematics
- Factual Reliability & Hallucination

Responses were manually evaluated using five metrics:

- Accuracy
- Hallucination Resistance
- Completeness
- Appropriate Uncertainty
- Reasoning Quality

---

## Repository Structure

data/
figures/
scripts/
report/

---

## Methodology

1. Construct benchmark prompts.
2. Collect model responses.
3. Manually evaluate using a scoring rubric.
4. Analyze scores with Python.
5. Generate comparative visualizations.

---

## Results

### Overall Performance

![Overall Score](figures/overall_score.png)

### Accuracy

![Accuracy](figures/accuracy.png)

### Hallucination Resistance

![Hallucination Resistance](figures/hallucination.png)

### Performance by Category

![Category-wise Performance](figures/category_scores.png)

---

## Technologies Used

- Python
- pandas
- matplotlib
- Google Sheets
- Google Colab

---

## Future Work

- Larger benchmark
- More models
- Automated fact-checking
- Additional evaluation metrics

