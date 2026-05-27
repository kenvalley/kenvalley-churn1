# 04 - Results and Metrics

## Model Performance

Trained on IBM Telco Customer Churn dataset (7,043 rows, 23 features).
Test set: 1,409 rows, stratified split.

| Metric | Value | Gate threshold |
|--------|-------|---------------|
| ROC-AUC | **0.8326** | >= 0.82 ✅ |
| F1 score | **0.6242** | >= 0.58 ✅ |
| Precision | 0.5365 | — |
| Recall | 0.7460 | — |
| PR-AUC | 0.6407 | — |
| Test churn rate | 26.5% | — |

### Top SHAP Features

| Rank | Feature | SaaS Analogy | Direction |
|------|---------|--------------|-----------|
| 1 | Contract_Two year | Long-term subscription | Absence ↑ churn risk |
| 2 | tenure | Account age (months) | Short tenure ↑ churn risk |
| 3 | Contract_One year | Annual subscription | Absence ↑ churn risk |
| 4 | MonthlyCharges | Monthly subscription value | High charges ↑ churn risk |
| 5 | InternetService_Fiber optic | Premium service tier | Presence ↑ churn risk |

The top SHAP feature (`Contract_Two year`) is causally relevant : accounts without long-term contracts are more likely to churn. This passes the causal relevance gate (top feature must not be an identifier like customerID).

---

## System Performance

### Inference Latency (via AWS ALB, live cluster)

| Metric | Value | Target |
|--------|-------|--------|
| P50 | **135ms** | — |
| P95 | **189ms** | < 200ms ✅ |
| P99 | 234ms | — |
| Average | 158ms | — |

Measured over 30 consecutive requests against the production ALB endpoint. The P95 warning threshold (200ms) was met in steady-state traffic after initial warm-up.

### Load Test Results

50 requests via port-forward (local overhead included):
- 50/50 successful : **zero errors**
- P50: 204ms, P95: 277ms

30 requests via ALB (production path):
- 30/30 successful : **zero errors**
- P50: 138ms, P95: **189ms** ✅ `[PASS]`

---

## Retrospective Validation (Live Cluster)

**Scenario:** 420 synthetic accounts matching the Q3 2023 churn profile.
120 of 420 accounts are true churners (28.6% churn rate — consistent with training data).

**Question:** Would the model have identified at-risk accounts before they churned?

| Metric | Value | Target | Status |
|--------|-------|--------|--------|
| Precision@top-20% | **0.98** | >= 0.70 | ✅ PASS |
| Recall | 0.68 | — | — |
| True positives (top-84) | 82 of 84 | — | — |
| Language violations | **0** | 0 | ✅ PASS |

**In plain English:** Of the top 84 accounts the model flagged as highest risk, 82 were true churners. Account managers focusing their outreach on the top-20% of ranked accounts would have reached 98% of the right accounts.

---

## Deployment Metrics

| Metric | Value |
|--------|-------|
| Time from code push to READY=True | ~8 minutes |
| Baking window duration | 30 minutes |
| Baking window errors | 0 |
| Rollback trigger | Deliberate broken image tag |
| Time from rollback decision to restored service | < 2 minutes |
| Downtime during bad deployment | **0** (old pod served throughout) |

---

## Governance Checks

| Check | Status |
|-------|--------|
| No automated actions in codebase | ✅ PASS |
| No certainty language in serve.py | ✅ PASS |
| No certainty language in output code | ✅ PASS |
| RBAC: Streamlit cannot create InferenceServices | ✅ Verified (manual check) |

---

## Cost

| Phase | Duration | Estimated cost |
|-------|----------|---------------|
| Infrastructure provision | 45 min | ~£0.50 |
| Platform installation | 20 min | ~£0.30 |
| Training runs (×3) | 30 min total | ~£0.50 |
| Deployment + baking window | 60 min | ~£0.90 |
| Dashboard + monitoring | 45 min | ~£0.70 |
| Retrospective + governance | 30 min | ~£0.45 |
| Teardown | 25 min | ~£0.40 |
| **Total cloud day** | **~4 hours** | **~£3.75** |

Session management (scaling serving-ng to 0 between sessions) kept the total well under the £25 budget estimate.
