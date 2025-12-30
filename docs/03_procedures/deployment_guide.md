# Procedure: Deployment Guide

## Overview
How to promote a trained model artifact to the production serving environment.

## Deployment Strategies
We leverage **Blue/Green** deployments to minimize risk.
- **Blue**: Current live version.
- **Green**: New version to be tested.

## Step-by-Step

### 1. Model Promotion
In the MLflow UI:
1. Select the model run.
2. Click "Transition to Staging".
3. Run integration tests suite:
   ```bash
   make test-integration MODEL_URI=models:/TTF-Predictor/Staging
   ```

### 2. Build Container
The CI pipeline automatically builds the serving container when a release tag is pushed.
```bash
git tag release/v1.2.0
git push origin tags/release/v1.2.0
```

### 3. Update Manifests
Update the Kubernetes `deployment.yaml` to reference the new image tag.
```diff
       containers:
       - name: inference-api
-        image: registry.corp/ml/ttf-predictor:v1.1.5
+        image: registry.corp/ml/ttf-predictor:v1.2.0
```

### 4. Rollout
Apply the configuration.
```bash
kubectl apply -f k8s/production/deployment.yaml
```
Watch the rollout status:
```bash
kubectl rollout status deployment/inference-api -n production
```

### 5. Rollback (Emergency)
If error rates spike > 1%:
```bash
kubectl rollout undo deployment/inference-api -n production
```
