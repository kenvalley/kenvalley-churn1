# 05 - Lessons Learned

## What Broke and How it was fixed

### 1. KServe kube-rbac-proxy Image Not Found

**What broke:** KServe controller pod stuck in `ErrImagePull`.

**Root cause:** `gcr.io/kubebuilder/kube-rbac-proxy:v0.13.1` : Google deprecated and shut down the `gcr.io/kubebuilder/` registry.

**Fix:**
```bash
kubectl patch deployment kserve-controller-manager -n kserve \
  --type='json' \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/1/image",
        "value":"quay.io/brancz/kube-rbac-proxy:v0.13.0"}]'
```

**Lesson:** When using Kubernetes operators, always check image availability before provisioning. Public registry deprecations happen without warning.

---

### 2. MLflow Helm Chart Schema Mismatch

**What broke:** `helm upgrade --install mlflow` failed with schema validation errors on `extraEnvVars`, `artifactRoot.s3`, and `backendStore`.

**Root cause:** The `community-charts/mlflow` chart v0.14.1 changed its values schema. Our `mlflow-values.yaml` was written for an older schema.

**Fix:** Replaced the Helm chart entirely with a direct Kubernetes Deployment manifest (`mlflow-k8s.yaml`). This gives full control over the configuration without Helm schema drift.

**Lesson:** Community Helm charts can change schemas between versions without clear migration guides. For critical components with complex configuration, a direct K8s manifest is often more maintainable.

---

### 3. PVCs Not Binding : No Storage Class

**What broke:** MLflow and Prometheus pods stuck in `Pending` because their PVCs had no `storageClassName`.

**Root cause:** EKS with the EBS CSI driver does not have a default storage class configured automatically in all versions. PVCs without an explicit `storageClassName` had no provisioner.

**Fix:** Added `storageClassName: gp2` to all PVC definitions. For StatefulSet PVCs (Prometheus), created the PVC manually since StatefulSet volumeClaimTemplates cannot be updated in-place.

**Lesson:** Always specify `storageClassName` explicitly in EKS. Never rely on a default storage class being present.

---

### 4. DVC pathspec Conflict

**What broke:** `dvc repro` and `dvc pull` failing with `ImportError: cannot import name '_DIR_MARK' from pathspec`.

**Root cause:** `pathspec==1.1.1` (latest) is incompatible with DVC 3.51.2.

**Fix:** `pip install "pathspec==0.10.3"` : pinned in `requirements-pipeline.txt`.

**Lesson:** DVC has strict dependency constraints that aren't always reflected in its published requirements. Always pin `pathspec` when using DVC.

---

### 5. Training Container - Missing Files

**What broke:** Training Job failing with S3 404 errors and `params.yaml not found`.

**Two root causes:**
1. `params.yaml` not copied into the Docker container
2. DVC stores files under content-addressed paths (`dvc/files/md5/xx/...`), not under `processed/`; `train.py` was reading from `s3://bucket/processed/` which didn't exist

**Fix:**
1. Updated Dockerfile to `COPY params.yaml .`
2. Uploaded processed parquet files directly to `s3://bucket/processed/` with `aws s3 cp`
3. Changed GitHub Actions evaluate job to pull from S3 directly instead of via `dvc pull`

**Lesson:** DVC's content-addressed storage is great for versioning but requires explicit handling when other systems need to read the files. The training Job reads files, not DVC metadata; it needs the actual file paths.

---

### 6. GitOps Manifest - Duplicate Commented Content

**What broke:** ArgoCD synced the manifest but reported zero managed resources.

**Root cause:** The manifest file had the full manifest repeated twice; once active, once commented out. ArgoCD could parse the file but the commented section confused its resource detection.

**Fix:** Rewrote the manifest cleanly with no duplicate content.

**Lesson:** Keep GitOps manifests clean and minimal. Comments are fine, but duplicate content (even commented) creates maintenance confusion.

---

### 7. Feature Column Order Mismatch

**What broke:** Retrospective validation on live cluster returning Precision@top-20% = 0.62 instead of the expected 0.98.

**Root cause:** `feature_columns.json` was not present in the serving container. Without it, `serve.py` returned features in arbitrary dict insertion order. The test was sending features in a different order than the model expected, causing scrambled predictions.

**Fix:** Fixed the test to send features in the exact order specified by `feature_columns.json`. Updated Dockerfile to copy `feature_columns.json` into the container for future robustness.

**Lesson:** Feature ordering is silent and deadly in ML serving. Always validate end-to-end that your test client sends features in the same order the model was trained with. Add a feature order validation check to the serving startup.

---

### 8. ArgoCD Workflow Dispatch Permission

**What broke:** `promote_production.yml` failing with `Resource not accessible by personal access token` when trying to dispatch `update_gitops.yml` in the GitOps repo.

**Root cause:** The GitHub classic PAT had `Contents: write` permission but not `Actions: write`. Dispatching a workflow requires `Actions: write` on the target repository.

**Fix:** Replaced the workflow dispatch approach entirely. `promote_production.yml` now directly clones the GitOps repo, updates the manifest, and pushes; using only `Contents: write` which the PAT already had.

**Lesson:** Workflow dispatch across repositories requires `Actions: write` on the target repo. Direct git operations (clone, commit, push) only require `Contents: write`. When in doubt, prefer direct git operations.

---

### 9. Terraform Node Group Names

**What broke:** `eksctl scale nodegroup --name serving-ng` failing with ResourceNotFoundException.

**Root cause:** The EKS Terraform module appends a timestamp suffix to node group names: `serving-ng-2026052613461676150000001f`. The scripts were using the short name `serving-ng`.

**Fix:** All scripts updated to use the full timestamped name. Added a lookup pattern for future use:
```bash
SERVING_NG=$(aws eks list-nodegroups \
  --cluster-name kenvalley-churn \
  --query 'nodegroups[?starts_with(@, `serving-ng`)] | [0]' \
  --output text)
```

**Lesson:** When using Terraform EKS modules, always check the actual resource names created rather than assuming they match the configured names exactly.

---

## What would be done differently

**1. Test DVC compatibility locally before CI**
The pathspec conflict would have been caught in 30 seconds locally. Run `dvc repro` in a clean environment before committing.

**2. Use a dedicated IAM role for GitHub Actions (IRSA) instead of IAM user**
An IAM user with access keys for GitHub Actions was used. IRSA (IAM Roles for Service Accounts) with OIDC federation is more secure; no long-lived credentials to manage.

**3. Add feature order validation to serve.py startup**
Load `feature_columns.json` at startup and fail loudly if it's missing. The silent feature scrambling issue cost debugging time that an early error would have saved.

**4. Pre-create the Prometheus StatefulSet PVCs in Terraform**
Helm charts that use StatefulSets with volumeClaimTemplates can't have their PVCs patched after installation. Creating them in Terraform with explicit `storageClassName` would have avoided the manual PVC creation step.

**5. Pin ALL dependency versions in requirements files from day one**
pathspec, kube-rbac-proxy, MLflow chart schema; all were version-related failures. Explicit pinning prevents these.
