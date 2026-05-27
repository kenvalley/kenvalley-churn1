# 02 - Solution Architecture

## System Overview

The system has four layers:

```
┌─────────────────────────────────────────────────────┐
│  LAYER 4: PRESENTATION                               │
│  Streamlit dashboard for weekly risk rankings        │
│  Account managers open this every Monday morning     │
└─────────────────────────┬───────────────────────────┘
                          │ calls
┌─────────────────────────▼───────────────────────────┐
│  LAYER 3: SERVING                                    │
│  KServe InferenceService on EKS                      │
│  FastAPI + LightGBM + SHAP                           │
│  ALB endpoint --> P50 135ms, P95 189ms               │
└─────────────────────────┬───────────────────────────┘
                          │ loads model from
┌─────────────────────────▼───────────────────────────┐
│  LAYER 2: REGISTRY                                   │
│  MLflow Model Registry                               │
│  Staging → human approval → Production               │
│  Every version linked to exact training data (DVC)   │
└─────────────────────────┬───────────────────────────┘
                          │ trained by
┌─────────────────────────▼───────────────────────────┐
│  LAYER 1: TRAINING PIPELINE                          │
│  GitHub Actions + Kubernetes Job                     │
│  LightGBM on IBM Telco proxy data                    │
│  Evaluation gates: ROC-AUC >= 0.82, F1 >= 0.58      │
└─────────────────────────────────────────────────────┘
```

---

## Infrastructure

### AWS Resources

| Resource | Purpose | Cost/hr |
|----------|---------|---------|
| EKS control plane | Kubernetes API server | £0.072 |
| 2x t3.medium (system-ng) | MLflow, ArgoCD, Grafana, training jobs | £0.038 |
| 1x m5.large (serving-ng) | KServe inference pod | £0.096 |
| S3 (data bucket) | DVC artifact storage | Negligible |
| S3 (artifacts bucket) | MLflow model artifacts | Negligible |
| ECR (2 repos) | LightGBM + Streamlit containers | Negligible |

**Session management:** serving-ng scales to 0 between sessions, dropping cost from £0.244/hr to £0.148/hr; saving ~£14 overnight.

### Node Groups

**system-ng (2x t3.medium)** : always running:
- MLflow tracking server
- ArgoCD application controller
- Prometheus + Grafana
- Kubernetes training Jobs

**serving-ng (1x m5.large)** : scales to 0 when not needed:
- KServe InferenceService pod
- Streamlit dashboard pod

The taint/toleration pattern ensures inference pods only schedule on serving-ng, not system nodes.

---

## CI/CD Pipeline

```
Git push to main (training code changes)
        ↓
┌───────────────────────────────────────────────────────┐
│  GitHub Actions — train_and_promote.yml               │
│                                                       │
│  1. validate    — pytest (52 unit tests)              │
│                   pull processed data from S3         │
│                                                       │
│  2. train       — submit lgbm_job.yaml to EKS         │
│                   wait for Kubernetes Job completion  │
│                   ~2 minutes on t3.medium             │
│                                                       │
│  3. evaluate    — ROC-AUC >= 0.82?                    │
│                   F1 >= 0.58?                         │
│                   Top SHAP feature causally relevant? │
│                   All gates must pass                 │
│                                                       │
│  4. promote_staging — model → Staging in MLflow       │
└───────────────────────────────────────────────────────┘
        ↓
Human reviews metrics in GitHub Actions summary
        ↓
┌───────────────────────────────────────────────────────┐
│  GitHub Actions — promote_production.yml (manual)     │
│                                                       │
│  1. check_approval  — approve_production=true?        │
│  2. promote         — model → Production in MLflow    │
│  3. update_gitops   — commit new version to           │
│                       kenvalley-churn-gitops          │
└───────────────────────────────────────────────────────┘
        ↓
ArgoCD detects Git change (~3 minutes)
        ↓
KServe pulls new model from MLflow S3 artifacts
        ↓
InferenceService READY=True
        ↓
30-minute baking window (human monitors Grafana)
```
---

## GitOps Design

Two GitHub repositories:

- **kenvalley-churn** : training code, evaluation, CI/CD workflows
- **kenvalley-churn-gitops** : Kubernetes manifests only

📸 *The GitHub repos*
![kenvalley-churn — training code, evaluation, CI/CD workflows](../screenshots/folder_structure/07-promote-to-production-ci-pipeline.png)
![kenvalley-churn-gitops — Kubernetes manifests only](../screenshots/folder_structure/01-Gitops-Repo.png)

ArgoCD watches `kenvalley-churn-gitops/manifests/` continuously. When a commit updates the `MLFLOW_MODEL_URI` from `models:/kenvalley-churn-lgbm/1` to `models:/kenvalley-churn-lgbm/2`, ArgoCD detects the diff and syncs the cluster.

**Why two repos?** The GitOps repo is the source of truth for cluster state. Keeping it separate from the training code means:
- ArgoCD has a clean, minimal repo to watch
- Deployment history is visible in the GitOps repo commit log
- Rollback is `git revert` which implies no cluster access required
- Training code changes don't accidentally trigger deployments

---

## Deployment Cycle

```
Normal deployment:
  Git commit → ArgoCD sync → READY=True     ~5 minutes total

Rollback:
  git revert → push → ArgoCD detects        ~2 minutes total
  Old pod kept serving throughout
  Zero downtime
```

---

## Data Lineage

Every MLflow run has a `dvc_commit` tag pointing to the Git commit hash of the training data. Given any model version:

1. Find the `dvc_commit` tag in MLflow
2. `git checkout <dvc_commit>`
3. `dvc pull`
4. Exact training dataset restored

This means any historical model can be reproduced exactly.

---

## Key Component Decisions

### LightGBM over Neural Networks
SHAP TreeExplainer provides exact, fast per-prediction feature attributions for gradient boosted trees. Account managers need to know *why* an account is flagged. Neural network explainability is slower and less precise. LightGBM achieves ROC-AUC 0.833 on this dataset (sufficient for the use case without the operational complexity of GPU infrastructure).

### KServe RawDeployment over Istio mode
Weekly deployment cadence. The 30-minute manual baking window adds 0.5 hours/week (this is acceptable). Istio mode adds ~0.5 vCPU per node for traffic splitting we don't need. RawDeployment uses standard Kubernetes Ingress with the AWS ALB controller (which is simpler, cheaper, debuggable).

### Manual rollback over automated
ML rollback triggers are ambiguous. A P95 latency spike right after deployment is often a cold-start transient (settles in 2 minutes). Automated rollback on a 2-minute spike would revert a perfectly good model. A human engineer watching Grafana makes better decisions than a fixed threshold rule for an ML system affecting account manager workflows.

### IBM Telco data as SaaS proxy
Real FlowDesk CRM data was not available. IBM Telco Customer Churn maps meaningfully to SaaS patterns: tenure = account age, contract type = subscription tier, support usage = ticket volume. The model is trained on proxy data which is acknowledged explicitly in the Model Card. In production with real CRM data, performance would be expected to improve.
