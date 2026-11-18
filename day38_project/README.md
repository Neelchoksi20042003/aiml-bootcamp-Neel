# Week 7 Project: Unsupervised Insurance Claim Triage

## Objective
Identify unusual insurance claims using unsupervised learning and create a review-priority queue for human investigation. An unusual claim is not necessarily fraudulent.

## Dataset
`data/insurance_claims.csv` — supplied project dataset.

- `claim_id` is an identifier and excluded from modelling.
- `is_fraud` is excluded from training and used only for final evaluation.
- The dataset has no customer identifier, so repeated-customer dependence cannot be verified.

## Methods
1. K-Means clustering; distance to the assigned centroid is used as an unusualness score.
2. Isolation Forest anomaly detection.

## Evaluation
The notebook includes:
- Data quality checks and leakage-safe preprocessing.
- PCA visualization.
- Comparison of methods and their disagreements.
- Stability over five random seeds.
- Independence limitation assessment.
- Null experiment using independently permuted feature columns.
- Sensitivity analysis comparing RobustScaler and StandardScaler.
- Held-out comparison with fraud labels and subgroup error analysis.
- Export of an investigation queue and generation of a business summary.

## Folder structure
```text
Week_7_Insurance_Claim_Triage/
├── data/insurance_claims.csv
├── notebooks/week7_unsupervised_analysis.ipynb
├── reports/business_summary.md
├── README.md
└── requirements.txt
```

## Setup
Python 3.10 or newer is recommended.

```bash
python -m venv .venv
```

Windows:
```bash
.venv\Scripts\activate
```

macOS/Linux:
```bash
source .venv/bin/activate
```

Install dependencies:
```bash
pip install -r requirements.txt
```

Launch Jupyter:
```bash
jupyter notebook
```

Open `notebooks/week7_unsupervised_analysis.ipynb` and run all cells from top to bottom.

## Key decisions
- Median imputation for numeric columns and most-frequent imputation for categorical columns.
- RobustScaler is the primary scaler because numeric features may contain extreme values.
- One-hot encoding is used for categorical variables.
- Preprocessing is fitted on training data only.
- A 5% review rate is an illustrative operational capacity assumption, not a fraud prevalence estimate.
- Outliers are not automatically removed.

## Method blind spot
Isolation Forest can miss collective anomalies when individual observations are not easy to isolate. K-Means centroid distance can miss observations that are close to the centroid of a small but unusual cluster.

## Important limitations
- Anomaly detection does not prove fraud.
- The dataset does not identify customers, so customer-level independence cannot be checked.
- Random row splitting may be optimistic if multiple claims belong to the same customer.
- Offline results do not establish future-period performance or deployment readiness.

## Outputs
After running the notebook:
- `reports/insurance_claim_investigation_queue.csv`
- `reports/business_summary.md`

Review the generated business summary and results before submission. Do not invent or manually assume performance values.
