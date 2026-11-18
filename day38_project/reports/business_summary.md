# Business Summary — Unsupervised Insurance Claim Triage

## Business question
Can unsupervised learning prioritize unusual insurance claims for manual investigation without using fraud labels during training?

## What was done
The analysis used 8,000 claims. The `claim_id` identifier and `is_fraud` label were excluded from model features. Missing numeric values were median-imputed, categorical values were most-frequent-imputed and one-hot encoded, and numeric features were scaled. Preprocessing was fitted on the training data only.

Two methods were compared: K-Means (with distance to the assigned centroid used as an unusualness score) and Isolation Forest. Both methods produced a review queue covering approximately 5% of the held-out test claims.

## Held-out evaluation
- K-Means centroid distance: precision 0.070, recall 0.092, average precision 0.072.
- Isolation Forest: precision 0.090, recall 0.118, average precision 0.082.

These values measure agreement with the available fraud labels; they do not prove that every flagged claim is fraudulent or that every unflagged claim is genuine.

## Reliability checks
- Stability: mean K-Means ARI across five seeds was 0.992; mean Isolation Forest queue Jaccard overlap was 0.727.
- Null case: the real training silhouette was 0.238; the independently permuted-data silhouette averaged 0.242.
- Sensitivity: RobustScaler vs StandardScaler queue overlap was 1.000 for Isolation Forest. See notebook for both methods.
- Independence: the dataset has unique claim IDs but no customer identifier, so repeated-customer dependence cannot be ruled out.

## Recommendation
Use the anomaly ranking, at most, as a pilot decision-support queue for human investigators. Do not automatically reject claims or label customers as fraudulent. Before deployment, obtain a customer/policyholder identifier, validate on a later time period, review false positives and subgroup results, and confirm that the investigation team can handle the proposed queue volume.

## What this analysis does not support
It does not establish fraud causation, prove that unusual claims are fraudulent, verify customer-level independence, or demonstrate performance on future claims.
