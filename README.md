# A/B Testing & Statistical Experimentation Framework

A practical Python notebook for designing, analyzing, and interpreting A/B tests from an end-to-end experimentation perspective.

## Overview

This project demonstrates how to perform statistical analysis for common A/B testing scenarios, including:

- Pre-experiment sample sizing using MDE and statistical power
- Binary metrics such as CTR and conversion rate
- Continuous metrics such as revenue and order value
- Ratio metrics such as revenue per session
- Central Limit Theorem (CLT) and sampling distributions
- Automated business-oriented experiment decisions

The notebook uses simulated data so it can be run without an external dataset.

## Contents

### 1. Pre-Experiment Design & Sample Sizing
Calculates the required sample size per experiment variant using:

- Baseline conversion rate
- Minimum Detectable Effect (MDE)
- Significance level (alpha)
- Statistical power
- Cohen's h effect size

### 2. Discrete Metrics
Compares Control (A) and Treatment (B) for binary outcomes using:

- Fisher's Exact Test
- Pearson's Chi-Squared Test

### 3. Continuous Metrics
Demonstrates multiple approaches for comparing continuous outcomes:

- Z-Test with known variance
- Student's t-Test with equal variance
- Welch's t-Test with unequal variance
- Mann-Whitney U Test

### 4. Ratio Metrics & Delta Method
Demonstrates statistical testing for ratio metrics such as:

`Revenue per Session = Total Revenue / Total Sessions`

The notebook applies the Delta Method to estimate the asymptotic variance of the ratio and calculate a corresponding z-score and p-value.

### 5. Central Limit Theorem
Demonstrates how the sampling distribution of the mean becomes approximately normal as sample size increases, even when the underlying data is highly skewed and zero-inflated.

### 6. Automated Business Decision Summary
Converts statistical test results into an executive-style summary containing:

- Statistical significance
- Recommendation
- Observed lift
- Supporting interpretation

## Technologies & Libraries

- Python
- NumPy
- Pandas
- SciPy
- Statsmodels
- Matplotlib
- Jupyter Notebook

## How to Run

1. Clone or download this repository.
2. Create a virtual environment (recommended).
3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `ab_testing_framework.ipynb` and run the cells from top to bottom.

## Project Structure

```text
.
├── ab_testing_framework.ipynb
├── README.md
└── requirements.txt
```

## Key Statistical Concepts

This notebook is intended as a hands-on reference for understanding:

- Null and alternative hypotheses
- Statistical significance
- Type I error
- Statistical power
- Minimum Detectable Effect (MDE)
- Effect size
- p-values
- t-tests and z-tests
- Non-parametric hypothesis testing
- Ratio-metric variance
- Delta Method
- Central Limit Theorem

## Notes

The data in the notebook is simulated for demonstration purposes. The framework is designed to illustrate statistical methodology rather than provide results for a real production experiment.

For real experiments, decisions should also consider experiment design, randomization quality, practical significance, confidence intervals, guardrail metrics, and business context.

## Author

Built as a practical A/B testing and statistical experimentation project using Python.
