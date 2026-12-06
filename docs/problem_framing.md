# Problem Framing: Customer Churn & Drift Pipeline

## 1. Business Goal & Binary Target (`is_churned`)
- **Entity & Snapshot Time (`t_0`):** Evaluated per active customer at snapshot date `t_0` using only features available on or before `t_0`.
- **Prediction Window:** The next `30` days after `t_0` — written as `(t_0, t_0 + 30d]`.
- **Target (`y`):**
  - `1` (churned): Customer cancels/deactivates or has `0` active usage/sessions during `(t_0, t_0 + 30d]`.
  - `0` (retained): Customer remains active through `t_0 + 30d`.
- **Incomplete Window Rule:** Any customer snapshot `t_0` where a full `30`-day window has not yet elapsed is excluded from labeled training rows so we don't mislabel incomplete history as "retained."

## 2. Naive Baseline Heuristic
- **Rule:** Predict high churn risk if `days_since_last_activity >= 14` (or use the historical base churn rate as a constant probability baseline).
- **Goal:** Any ML model (such as Logistic Regression or LightGBM) must beat this simple baseline cleanly before we treat extra complexity as worthwhile.

## 3. Offline Metrics vs. Online Business KPIs
- **Offline Training / Validation Metrics:**
  - **PR-AUC:** Primary metric when churners are a minority class, focusing on precision and recall on the positive (`churned`) class.
  - **Log-Loss:** Checks whether predicted probabilities are accurate/calibrated, which matters when picking decision thresholds based on business costs.
- **Online Production KPIs (Post-Launch / Experiment):**
  - Net reduction in 30-day churn or retained revenue, outreach/retention cost efficiency, and pipeline reliability/latency.
