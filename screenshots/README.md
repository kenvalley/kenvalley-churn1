# Screenshots

## Infrastructure (`infrastructure/`)
- `eks_nodes.png` : kubectl get nodes showing 2x t3.medium + 1x m5.large
- `eks_pods.png` : all platform pods running across namespaces
- `eks_training_job.png` : lgbm-training Job Completed status
- `s3_buckets.png` : AWS Console showing data + artifacts buckets
- `ecr_repos.png` : AWS Console showing kenvalley-churn-lgbm + streamlit repos
- `ec2_instances.png` : AWS Console showing EKS node EC2 instances

## CI/CD (`cicd/`)
- `github_actions_pipeline.png` : Train and Promote #6 all green
- `github_actions_train_job.png` : Train job logs showing ROC-AUC 0.8326
- `github_actions_promote.png` : Promote to Production #2 all green

## MLflow (`mlflow/`)
- `mlflow_experiment.png` : kenvalley-churn experiment with training runs
- `mlflow_model_registry.png` : kenvalley-churn-lgbm v2 in Production stage
- `mlflow_shap_artifacts.png` : SHAP summary bar chart artifact

## ArgoCD (`argocd/`)
- `argocd_app_synced.png` : kenvalley-churn app Healthy + Synced
- `argocd_app_tree.png` : full resource tree (Service, Deployment, Ingress, InferenceService)
- `argocd_rollback_history.png` : deployment history showing bad deploy + revert

## Grafana (`grafana/`)
- `grafana_replica_count.png` : Replica count panel showing 1 (green)
- `grafana_cluster_health.png` : Row 3 with Node CPU spikes from training runs

## Streamlit (`streamlit/`)
- `streamlit_risk_rankings.png` : Risk Rankings tab with high/medium/low accounts
- `streamlit_risk_trends.png` : Week-over-week trend chart
- `streamlit_model_health.png` : Model Health tab (v2, Production, GREEN, ROC-AUC 0.833)
