## 📊 Project Overview

This analysis examines **20,671 diabetes patients** across 220,000+ encounters to identify two distinct patient profiles:

- **Profile A (Crisis-bound)**: 565 patients with material hardship → at high risk of ED visits/hospitalizations
- **Profile B (Slip-away)**: 1,167 elderly, socially isolated patients → at high risk of disengagement

Each profile requires a different intervention strategy, both implementable from existing EHR data.

## 📁 Project Structure

```
DataFest/
├── finalnotebook.ipynb          # Main analysis notebook (31 cells)
├── requirements.txt             # Python dependencies
├── README.md                    # This file
├── output/                      # Parquet files (data pipeline)
├── charts/                      # Output visualizations
│   ├── chart1_asymmetric_profiles.png
│   ├── chart2_geographic_distinction_v2.png
│   └── chart3_actionable_segments.png
├── encounters.csv, patients.csv, diagnosis.csv, etc.
└── .venv/                       # Virtual environment
```

## 🚀 Quick Start

### 1. Clone and Setup

```bash
# Navigate to project directory
cd "path\to\DataFest"

# Create virtual environment
python -m venv .venv

# Activate virtual environment
# On Windows:
.venv\Scripts\activate

# On macOS/Linux:
source .venv/bin/activate
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Analysis

```bash
# Launch Jupyter Notebook
jupyter notebook finalnotebook.ipynb
```

The notebook will:
1. Convert CSV files to Parquet (optimized format)
2. Filter to E11 (Type 2 Diabetes) diagnoses
3. Compute journey features (encounters, dates, engagement rates)
4. Classify patients into 4 archetypes
5. Analyze material hardship patterns
6. Build predictive models
7. Identify actionable segments
8. Generate 3 visualizations

## 📋 Data Requirements

Place these CSV files in the project root:
- `encounters.csv` — All clinical encounters
- `patients.csv` — Patient demographics + MyChart status
- `diagnosis.csv` — All diagnosis records
- `social_determinants.csv` — SDOH screening responses
- `departments.csv` — Department metadata
- `providers.csv` — Provider metadata

## 🔍 Key Findings

### Profile A: Crisis-bound (Material Hardship)
- **Hardship rate**: 17.4% (vs 5.7% in Well-managed)
- **Signal strength**: AUC = 0.693 → predictable
- **Action**: Care manager outreach + resource navigation
- **Query**: `n_atrisk_domains ≥ 2 OR housing_instability = TRUE`

### Profile B: Slip-away (Age + Isolation + Digital Divide)
- **Composition**: 70%+ already disengaged (Sparse/Lost-to-follow-up)
- **Signal strength**: AUC = 0.566 → multi-factorial, NOT predictable
- **Action**: Systematic quarterly outreach (no flag-based filtering)
- **Query**: `age ≥ 70 AND no_spouse AND mychart_not_activated`

### Actionable Impact
- **Total targets**: 1,715 patients (8.3% of cohort)
- **Preventable**: 229 Well-managed patients in target segments
- **Cost**: No new data collection, no new budget
- **Timeline**: Implementable next month from existing EHR

## 📊 Notebook Structure

| Cell | Purpose | Output |
|------|---------|--------|
| 1 | Imports | All libraries loaded |
| 2 | Setup & CSV→Parquet | 6 Parquet files created |
| 3-13 | Data filtering & journey computation | 20,671 patients, 4 archetypes |
| 14-25 | Hardship analysis, geographic analysis | Chi-square test, correlation maps |
| 21 | Chart 1: Asymmetric signal strength | Visualization of two profiles |
| 24 | Chart 2: Geographic separation | Census block-level distribution |
| 26 | Predictive model validation | AUC scores (0.693 vs 0.566) |
| 28 | Actionable segments | 565 + 1,167 target patients |
| 29 | Chart 3: Segment breakdown | Visual action plan |
| 30 | Recommendations | EHR queries + metrics |

## ⚙️ Configuration

### Path Placeholders
Update these in the notebook to match your environment:
- `CSV_DIR = Path(r'...\directory_with_csv_files')`
- `PARQUET_DIR = Path(r'...\directory_with_csv_files\output')`
- `CHART_DIR = Path(r'...\directory_with_csv_files\chart')`

### Reference Date
Default is 2023. Adjust `ref_year = 2023` in cell 15 if using different data.

## 📈 Outputs

**Charts** (saved to `chart/`):
1. `chart1_asymmetric_profiles.png` — Hardship signal vs coefficient importance
2. `chart2_geographic_distinction_v2.png` — Census block clustering
3. `chart3_actionable_segments.png` — Waterfall: 20K → 1.7K targets

**Data** (saved to `output/`):
- `journey_diabetes.parquet` — Patient-level features + archetype
- `encounters_e11_multi.parquet` — Encounter-level data

**Console Output**:
- Archetype distribution
- Hardship rates + chi-square test
- Model AUC scores + top predictors
- Segment counts + breakdown

## 🔧 Technology Stack

| Library | Purpose |
|---------|---------|
| **pandas** | Data manipulation + aggregation |
| **numpy** | Numerical computation |
| **matplotlib** | Chart generation |
| **scipy.stats** | Chi-square test (hardship vs archetype) |
| **scikit-learn** | Logistic regression + standardization |
