# Medical Insurance Charges

### Exploratory data analysis · Feature engineering · Statistical feature screening

An end-to-end notebook exploring how demographic and lifestyle attributes relate to individual medical insurance charges. The project moves from data quality checks and visual exploration to encoding, scaling, and exploratory feature screening.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook">
  <img src="https://img.shields.io/badge/Focus-Exploratory%20Data%20Analysis-6C63FF" alt="Exploratory data analysis">
  <img src="https://img.shields.io/badge/Status-Analysis%20complete-2E8B57" alt="Analysis complete">
</p>

> **At a glance:** 1,338 source records · 7 original columns · 1 exact duplicate removed · 0 missing values found

<p align="center">
  <a href="#project-overview">Overview</a> ·
  <a href="#key-findings">Findings</a> ·
  <a href="#analysis-workflow">Workflow</a> ·
  <a href="#run-it-yourself">Run it</a> ·
  <a href="#limitations--next-steps">Next steps</a>
</p>

---

## Project overview

The notebook investigates **medical insurance charges** using age, sex, BMI, number of children, smoking status, and region. It combines exploratory plots with basic statistical analysis to understand which variables are most strongly associated with charges and prepares a transformed dataset for potential downstream modeling.

**This is an EDA and preprocessing project—not a trained prediction model.** It does not report model accuracy or claim that the observed relationships are causal.

### Explore the project

| Resource | Description |
|---|---|
| [`main.ipynb`](./main.ipynb) | Complete, executable analysis notebook |
| [`insurance.csv`](./insurance.csv) | Input dataset used by the notebook |

<details>
<summary><strong>Dataset fields</strong></summary>

| Field | Description | Type in source data |
|---|---|---|
| `age` | Age of the individual | Numeric |
| `sex` | Sex category | Categorical |
| `bmi` | Body mass index | Numeric |
| `children` | Number of children/dependents | Numeric |
| `smoker` | Smoking status | Categorical |
| `region` | Geographic region | Categorical |
| `charges` | Medical insurance charges | Numeric |

</details>

## Key findings

The notebook reports the following results on its processed data:

| Analysis | Result | Interpretation |
|---|---:|---|
| `is_smoker` vs. charges (Pearson *r*) | **0.787** | Strongest positive linear association among the selected features |
| `age` vs. charges (Pearson *r*) | **0.298** | Moderate positive association |
| `bmi` vs. charges (Pearson *r*) | **0.196** | Weaker positive association |
| Smoker status vs. charges quartile (chi-square) | **p < 0.001** | The notebook finds an association between smoker status and charge quartile |
| Southeast region vs. charges quartile (chi-square) | **p = 0.0011** | Statistically significant in the notebook's test |
| Female indicator vs. charges quartile (chi-square) | **p = 0.0165** | Statistically significant in the notebook's test |
| Obese BMI category vs. charges quartile (chi-square) | **p = 0.0365** | Statistically significant in the notebook's test |

These are **exploratory associations**, not causal conclusions. The notebook tests several categorical features and does not apply a multiple-comparison correction; results should be treated as preliminary.

<details>
<summary><strong>How to read the statistical results</strong></summary>

- Pearson correlation measures the strength and direction of a **linear association**; it does not account for confounding or establish causation.
- The chi-square tests compare categorical features with quartiles of charges. A small p-value is evidence of association in this sample, not a measure of effect size or practical importance.
- The results are based on the notebook's transformed values. Review the precision note in [Limitations & next steps](#limitations--next-steps) before interpreting them as final.

</details>

## Analysis workflow

```mermaid
flowchart LR
    A[Load CSV] --> B[Inspect schema and summary]
    B --> C[Check missing values and duplicates]
    C --> D[Explore distributions and relationships]
    D --> E[Encode categorical features]
    E --> F[Create BMI categories and scale numeric inputs]
    F --> G[Screen features with correlation and chi-square]
    G --> H[Assemble final analysis dataframe]
```

### What the notebook covers

1. **Inspect** — reviews dimensions, sample rows, data types, and descriptive statistics.
2. **Check data quality** — finds no missing values and removes one duplicate row, leaving **1,337 records**.
3. **Explore** — plots numeric distributions, categorical counts, boxplots, and a numeric correlation heatmap.
4. **Prepare features** — encodes sex and smoking status, one-hot encodes region, derives BMI categories, and standardizes age, BMI, and children.
5. **Screen associations** — calculates Pearson correlations and chi-square tests against charge quartiles.
6. **Select a working feature set** — assembles a final dataframe for a possible later modeling step.

## Run it yourself

### Requirements

Python 3.11 is the notebook's recorded environment. Install the packages used in the analysis:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn
```

### Launch

Clone or download the project, then run these commands from the project directory (the directory containing both files):

```bash
jupyter lab main.ipynb
```

Run the cells from top to bottom. The notebook loads `insurance.csv` using a relative path, so keep the CSV beside the notebook.

## Limitations & next steps

- **Numeric precision:** the notebook converts the entire cleaned dataframe to integers before feature analysis. This truncates `bmi` and `charges`, affecting later BMI categories, scaling, and reported statistics. Preserve the original floating-point values and cast only encoded indicator columns before treating the findings as final.
- **Feature screening:** the chi-square tests use charge quartiles and multiple unadjusted p-values. Consider correcting for multiple comparisons and validating the feature choices on held-out data.
- **BMI bands:** the category boundaries are custom bins in the notebook, not a clinical classification validated by this analysis.
- **No predictive evaluation yet:** there is no train/test split, fitted model, baseline comparison, or error metric. A useful next step is a reproducible modeling pipeline that prevents preprocessing leakage and compares against a simple baseline.
- **Correlation is not causation:** this dataset analysis cannot establish that any attribute causes higher or lower charges.

## Tools used

`Python` · `Jupyter` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `SciPy` · `scikit-learn`

---

<p align="center"><sub>Built as a hands-on data analysis project — clear exploration, transparent methods, and room to iterate.</sub></p>
