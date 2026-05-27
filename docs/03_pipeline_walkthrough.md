# 03 - Pipeline Walkthrough

## Step 1 : Infrastructure Provisioning

📸 *Screenshot: Terraform provisions 96 AWS resources*
![Terraform Infra Provisioning](../screenshots/folder_structure/05-terraform-folder.png)
![Terraform Infra Provisioning](../screenshots/infrastructure/01-terraform-plan.png)

Terraform provisions 96 AWS resources in a single `terraform apply`:
- VPC with 3 private subnets across eu-west-2 availability zones
- EKS 1.33 cluster with two managed node groups
- S3 buckets for DVC data and MLflow artifacts
- ECR repositories for LightGBM and Streamlit containers
- IAM roles with IRSA for EBS CSI driver and ALB controller



**Time to provision:** 12–18 minutes

📸 *Screenshot: EKS cluster nodes (2x t3.medium system-ng + 1x m5.large serving-ng)*
![EKS Nodes](../screenshots/infrastructure/08-all-nodes.png)
![EKS Nodes](../screenshots/infrastructure/11-scaling-nodegroup-serving-ng-to-zero-03.png)

📸 *Screenshot: S3 buckets : data and artifacts*
![S3 Buckets](../screenshots/infrastructure/02-s3-buckets.png)
![S3 Buckets](../screenshots/infrastructure/03-s3-buckets-01.png)
![S3 Buckets](../screenshots/infrastructure/04-s3-buckets-02.png)
![S3 Buckets](../screenshots/infrastructure/05-s3-buckets-03.png)
![S3 Buckets](../screenshots/infrastructure/06-s3-buckets-05.png)


---

## Step 2 : Platform Installation

Six platform components installed in dependency order:

1. **cert-manager v1.15.1** : TLS certificate management for KServe webhooks
2. **AWS ALB Controller** : creates real AWS Load Balancers from Kubernetes Ingress resources
3. **KServe v0.13.1** : manages the LightGBM InferenceService lifecycle
4. **MLflow 2.16.2** : experiment tracking and model registry (SQLite on gp2 PVC, S3 artifacts)
5. **ArgoCD v2.11.3** : GitOps controller watching kenvalley-churn-gitops
6. **kube-prometheus-stack 61.3.2** : Prometheus metrics + Grafana dashboards

Notable fix: `gcr.io/kubebuilder/kube-rbac-proxy:v0.13.1` no longer exists (Google deprecated the registry). Patched to `quay.io/brancz/kube-rbac-proxy:v0.13.0`.

📸 *Screenshot: Platform provisioning scripts*
![Platform Provisioning](../screenshots/folder_structure/06-install-argocd.png)

📸 *Screenshot: All platform pods running*
![Platform Pods](../screenshots/infrastructure/07-eks-pods.png)

---

## Step 3 : Data Pipeline

DVC manages data versioning with S3 as the remote store.

```
dvc repro
```

Two pipeline stages:
- **download** : fetches IBM Telco CSV from Kaggle (955KB, 7,043 rows)
- **preprocess** : cleans, one-hot encodes, splits 80/20 stratified → 5 parquet files

Every Git commit hash maps to an exact dataset version via the `dvc_commit` tag on MLflow runs.

📸 *Screenshot: DVC pipeline (dvc.yaml)*
![DVC pipeline diagram](../screenshots/folder_structure/03-dvc-dot-yaml.png)


---

## Step 4 : Training Run

GitHub Actions submits a Kubernetes Job to the cluster:

```yaml
# training/lgbm_job.yaml (simplified)
containers:
  - name: lgbm-training
    image: 5XXXXXXXXX2.dkr.ecr.eu-west-2.amazonaws.com/kenvalley-churn-lgbm:latest
    command: ["python", "train.py"]
```

📸 *Screenshot: training/lgbm_job.yaml*
![lgbm_job.yaml](../screenshots/folder_structure/04-lightgbm-job.png)

The Job runs on system-ng nodes (t3.medium). Training completes in ~2 minutes.

📸 *Screenshot: GitHub Actions train job : all 4 jobs green*
![GitHub Actions](../screenshots/cicd/09-train-and-promote-passed-to-staging.png)
![GitHub Actions](../screenshots/cicd/09-promoting-to-production.png)
![GitHub Actions](../screenshots/cicd/09-promote-to-production.png)
![GitHub Actions](../screenshots/cicd/09-promote-to-staging.png)

📸 *Screenshot: Kubernetes training Job completed*
![Training Job](../screenshots/infrastructure/eks_jobs.png)

---

## Step 5 : Evaluation Gates

After training, `evaluate_lgbm.py` checks three gates:

| Gate | Threshold | Result |
|------|-----------|--------|
| ROC-AUC | >= 0.82 | **0.8326 ✅** |
| F1 score | >= 0.58 | **0.6242 ✅** |
| Top SHAP feature | Not an identifier | **Contract_Two year ✅** |

All gates must pass. Failure at evaluate stops the pipeline and implies that the model never reaches Staging.

📸 *Screenshot: MLflow experiment run with metrics*
![MLflow Metrics](../screenshots/mlflow/10-model-promoted-to-staging.png)
![MLflow Metrics](../screenshots/mlflow/10-mlflow-dashborad-cloud-day.png)
![MLflow Metrics](../screenshots/mlflow/10-mlflow-metrics.png)
![MLflow Metrics](../screenshots/mlflow/10-model-promoted-to-staging-01.png)
![MLflow Metrics](../screenshots/mlflow/mlflow_experiment.png)


📸 *Screenshot: SHAP feature importance bar chart*
![SHAP Summary](../screenshots/mlflow/11-shap-summary-png-02.png)

---

## Step 6 : Staging and Production Promotion

After evaluate passes, the model is promoted to Staging automatically.

Production promotion requires a **human approval**, a separate `promote_production.yml` workflow triggered manually with `approve_production=true`.

Once approved:
1. Model transitions to Production in MLflow registry
2. `update_gitops` job updates `lgbm-inferenceservice.yaml`:
   ```yaml
   - name: MLFLOW_MODEL_URI
     value: "models:/kenvalley-churn-lgbm/2"
   ```
3. Commit pushed to `kenvalley-churn-gitops`

📸 *Screenshot: Training Script*
![Training Script](../screenshots/folder_structure/02-train-script.png)

📸 *Screenshot: MLflow Model Registry : v2 in Production*
![MLflow Registry](../screenshots/mlflow/12-v2-now-in-prodcution.png)

---

## Step 7 : ArgoCD GitOps Deployment

ArgoCD detects the Git commit to `kenvalley-churn-gitops` within ~3 minutes and syncs the cluster.

The InferenceService pod:
1. Pulls the LightGBM container from ECR
2. Connects to MLflow and downloads model artifacts from S3
3. Builds the SHAP TreeExplainer
4. Starts serving on port 8080

📸 *Screenshot: ArgoCD app : login via terminal*
![ArgoCD Synced](../screenshots/argocd/12-argocd-login-02.png)

📸 *Screenshot: ArgoCD application resource tree / Synced / Healthy*
![ArgoCD Tree](../screenshots/argocd/12-argocd-dashboard-01.png)

---

## Step 8 : Baking Window

30-minute monitoring period after every Production deployment.

```
Baking window started: 2026-05-26 22:20 UTC
Load test: 50 requests → ALB endpoint
  P50: 135ms  P95: 189ms  Errors: 0
[PASS] Deployment confirmed healthy
```

---

## Step 9 : Rollback Test

To demonstrate the rollback mechanism, a deliberately broken image tag was deployed:

```
kenvalley-churn-lgbm:broken-v999
```

ArgoCD synced the broken manifest. The new pod entered `ErrImagePull`. The **old pod kept serving throughout** ( zero downtime).

Rollback:
```bash
git revert HEAD --no-edit
git push
```

ArgoCD detected the revert commit, terminated the broken pod, and confirmed the good pod was still serving. Total rollback time: **< 2 minutes**.

---

## Step 10 : Live Inference

Direct inference against the ALB endpoint:

```json
POST http://k8s-kserve-kenvalle-xxxxxxxxxxxx-xxxxxxxxx.eu-west-2.elb.amazonaws.com
     /v1/models/kenvalley-churn-lgbm:predict

Response:
{
  "churn_probability": 0.9413,
  "risk_tier": "high",
  "shap_summary": "Signals associated with churn include: gender,
                   streamingmovies, contract two year. This does not
                   predict with certainty that the account will churn."
}
```

📸 *Screenshot: Streamlit risk dashboard : Risk Rankings tab*
![Streamlit Rankings](../screenshots/streamlit/13-streamlit-cloud-day-01.png)

📸 *Screenshot: Streamlit : Model Health tab (v2, Production, GREEN)*
![Streamlit Health](../screenshots/streamlit/13-streamlit-cloud-day-06.png)

---

## Step 11 : Monitoring

📸 *Screenshot: Grafana : Replica count (1) and Cluster CPU utilisation*
![Grafana](../screenshots/grafana/13-grafana-cluster-health-cloudday.png)

The Node CPU chart shows visible spikes at training job submission times; direct evidence of the pipeline running on the cluster.

---

## Step 12 : Retrospective Validation

420 accounts scored against the Q3 2023 churn profile on the **live cluster**:

```
Precision@top-20%: 0.98 (82 of 84 flagged accounts were true churners)
Recall:            0.68 (82 of 120 churners found in top-84)
Language check:    PASS (0 certainty violations in 420 summaries)
```

See `evidence/retrospective_report.md` for the full report.
