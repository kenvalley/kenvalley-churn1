# An MLOps Churn Prediction System

**A production-grade MLOps pipeline for SaaS customer churn prediction, built and deployed on AWS EKS.**

---

## Stack

| Layer | Technology |
|-------|-----------|
| Cloud | AWS EKS (eu-west-2) |
| Infrastructure as Code | Terraform |
| Model | LightGBM 4.3.0 |
| Explainability | SHAP TreeExplainer |
| Experiment tracking | MLflow 2.16.2 |
| Data versioning | DVC 3.51.2 |
| CI/CD | GitHub Actions |
| GitOps | ArgoCD v2.11.3 |
| Model serving | KServe v0.13.1 (RawDeployment) |
| Dashboard | Streamlit 1.36.0 |
| Monitoring | Prometheus + Grafana |
| Container registry | AWS ECR |

---

## The Problem

FlowDesk (a B2B SaaS company) lost 47 accounts in a single month in Q3 2023. Post-cancellation interviews revealed that 14 of 19 accounts had submitted 3+ support tickets, 11 had reduced seat count by 20%+, and 9 had downloaded a full data export all weeks before they cancelled.

The signals were present, however, there was no system watching them.

**This project builds that system.**

---

## What Was Built

A complete ML lifecycle system that:

1. **Trains** a LightGBM churn classifier weekly on account behavioural signals
2. **Evaluates** the model against quality gates before it can reach Production
3. **Deploys** it via GitOps (every deployment is a Git commit, every rollback is a `git revert`)
4. **Serves** real-time inference via KServe on AWS EKS with SHAP explanations
5. **Presents** risk scores to account managers via a Streamlit dashboard
6. **Monitors** system health via Grafana and triggers alerts on degradation

---

## Results

| Metric | Value |
|--------|-------|
| Model ROC-AUC | 0.8326 |
| Model F1 | 0.6242 |
| Retrospective Precision@top-20% | **0.98** (live cluster) |
| Inference P50 latency | 135ms |
| Inference P95 latency | 189ms |
| Baking window (30 min) | Zero errors |
| Rollback time | < 2 minutes |
| Language violations (420 predictions) | 0 |

The retrospective validation simulated the Q3 2023 incident: given 420 accounts with the same risk profile as the churned cohort, the model correctly flagged **82 of 84** top-ranked accounts as true churners; **4–6 weeks before cancellation**.


---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    GitHub (two repos)                        │
│  kenvalley-churn (training)  kenvalley-churn-gitops (deploy) │
└──────────────┬──────────────────────────┬───────────────────┘
               │ push triggers            │ ArgoCD watches
               ▼                          ▼
┌──────────────────────┐      ┌──────────────────────────────┐
│   GitHub Actions     │      │     AWS EKS Cluster          │
│                      │      │                              │
│  validate            │      │  ┌─────────┐  ┌──────────┐  │
│  train (K8s Job)     │─────▶│  │ MLflow  │  │  ArgoCD  │  │
│  evaluate            │      │  └─────────┘  └──────────┘  │
│  promote_staging     │      │                              │
│  promote_production  │      │  ┌─────────────────────────┐ │
└──────────────────────┘      │  │  KServe InferenceService │ │
                              │  │  kenvalley-churn-lgbm   │ │
┌──────────────────────┐      │  └─────────────────────────┘ │
│   MLflow Registry    │      │                              │
│                      │      │  ┌─────────────────────────┐ │
│  v1 → Staging        │      │  │  Streamlit Dashboard    │ │
│  v2 → Production ✓   │      │  └─────────────────────────┘ │
└──────────────────────┘      └──────────────────────────────┘
```

---

## Repository Contents

| Path | Contents |
|------|----------|
| `docs/01_problem_statement.md` | FlowDesk case study and business context |
| `docs/02_solution_architecture.md` | System design and component decisions |
| `docs/03_pipeline_walkthrough.md` | End-to-end flow with screenshots |
| `docs/04_results_and_metrics.md` | Model performance and system metrics |
| `docs/05_lessons_learned.md` | What broke and how it was fixed |
| `screenshots/` | Evidence screenshots from the live deployment |
| `evidence/` | Retrospective report, evaluation results, governance output |

---

## Key Design Decisions

**Why GitOps (ArgoCD) instead of `kubectl apply` in CI/CD?**
Every deployment is a Git commit. Every rollback is a `git revert`. The full deployment history is auditable without touching the cluster.

**Why KServe RawDeployment instead of Istio mode?**
Deploying once per week. The operational overhead of a 30-minute baking window is acceptable. Istio's canary splitting adds ~0.5 vCPU overhead per node for a capability we don't need at this cadence.

**Why manual rollback instead of automated?**
ML rollback triggers are ambiguous. A P95 latency spike right after deployment is often a cold-start transient. A score distribution shift might mean the model is detecting more risk or it might mean it learned spurious patterns. A human with 5 minutes of Grafana context makes a better decision than a fixed threshold rule.

**Why LightGBM instead of a neural network?**
SHAP TreeExplainer provides exact, fast feature attributions for tree models. Account managers need to know *why* an account is flagged and not just that it is. Inference at 135ms P50 without a GPU. Trains in under 2 minutes on a t3.medium.

---

## Governance

All model outputs use prediction language, not certainty language.

✅ **Required:** *"Signals associated with churn include: tenure, contract type. This does not predict with certainty that the account will churn."*

❌ **Prohibited:** *"This account will churn."*

Zero certainty language violations detected across 420 live predictions.
