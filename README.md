# DataFest 2026: Diabetes Patient Journey Analysis

## Project Overview

This analysis examines a cohort of Type 2 diabetes patients (E11) across their clinical encounters to identify two distinct patient profiles, each needing a different intervention strategy:

- Profile A (Crisis-bound): 565 patients with material hardship, at high risk of ED visits and hospitalizations.
- Profile B (Slip-away): 1,167 older, socially isolated patients, at high risk of disengagement.

Both segments are implementable from existing EHR data, with no new data collection required.

## Quick Start

1. Create and activate a virtual environment.
2. Install dependencies with `pip install -r requirements.txt`.
3. Provide the source dataset (not included in this repository).
4. Open `finalnotebook.ipynb` and run all cells from top to bottom.

The notebook will:

1. Convert CSV files to Parquet for faster reloads
2. Filter to E11 (Type 2 diabetes) diagnoses
3. Compute journey features (encounters, dates, engagement rates)
4. Classify patients into 4 archetypes
5. Analyze material hardship patterns
6. Build predictive models
7. Identify actionable segments
8. Generate 3 visualizations

## Key Findings

### Profile A: Crisis-bound (material hardship)

- Hardship rate is markedly higher than the Well-managed group.
- Model A AUC = 0.71, so the profile is predictable and suits a flag-based intervention.
- Action: care-manager outreach plus community resource navigation.
- EHR query: `n_atrisk_domains >= 2 OR housing_instability = TRUE`.

### Profile B: Slip-away (age + isolation + digital divide)

- Mostly already disengaged (Sparse / Lost-to-follow-up).
- Model B AUC = 0.58, so it is multi-factorial with no single reliable predictor.
- Action: systematic quarterly outreach rather than flag-based filtering.
- EHR query: `age >= 70 AND no_spouse AND mychart_not_activated`.

### Actionable impact

- Total targets: 565 + 1,167 patients (about 8.4% of the cohort).
- Preventable group: 190 hardship-laden patients who still stay Well-managed, showing the playbook already exists internally.
- Cost: no new data collection, no new budget.

## Method Outline

1. Imports and CSV-to-Parquet conversion
2. Diabetes (E11) filtering and journey feature computation
3. Archetype classification (4 archetypes)
4. Material hardship profile per archetype + chi-square test
5. Chart 1: asymmetric signal strength (two profiles)
6. Geographic distribution per census block
7. Chart 2: geographic separation
8. Predictive models (Model A vs Model B)
9. Actionable segments + Chart 3
10. Recommendations and limitations

## Technology Stack

- pandas: data manipulation and aggregation
- numpy: numerical computation
- matplotlib: chart generation
- scipy.stats: chi-square test (hardship vs archetype)
- scikit-learn: logistic regression and standardization

## Data Privacy

This repository does not include the source dataset. All patient-level data, geographic identifiers, and raw records are excluded. Reported figures are aggregate statistics only.
