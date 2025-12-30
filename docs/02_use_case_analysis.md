# 02. Use Case Analysis

## Actors

| Actor | Role | Responsibilities |
| :--- | :--- | :--- |
| **Data Scientist** | Primary User | Feature engineering, model experimentation, hyperparameter tuning. |
| **ML Engineer** | Technical Lead | Pipeline automation, model packaging, serving infrastructure. |
| **Maintenance Mgr** | End User | Consumes predictions to schedule maintenance repairs. |
| **DevOps Engineer** | Support | CI/CD pipelines, resource provisioning, monitoring. |

## Key Use Cases

### UC-01: Train New Model Version
**Actor**: Data Scientist
**Goal**: Update the predictive model with recent data to capture new failure patterns.
**Trigger**: Weekly schedule or significant drop in model performance (Drift detected).
**Pre-conditions**: New labeled data is available in the Feature Store.
**Flow**:
1. DS triggers the `Training Pipeline`.
2. System fetches latest features.
3. System trains XGBoost and LSTM models.
4. Auto-evaluation against hold-out set.
5. Best model is registered in MLflow as `Staging`.

### UC-02: Monitor Model Drift
**Actor**: ML Engineer / System
**Goal**: Detect when live data diverges from training data distribution.
**Trigger**: Continuous (Real-time).
**Flow**:
1. `Monitoring Service` samples inference requests.
2. Compares statistical properties (mean, variance, KL-divergence) with baseline.
3. If drift > threshold, alert is sent to ML Engineer.

### UC-03: Deploy to Production
**Actor**: ML Engineer
**Goal**: Promote a `Staging` model to `Production` availability.
**Pre-conditions**: Model has passed offline evaluation and integration tests.
**Flow**:
1. Engineer approves model in Registry.
2. CI/CD pipeline builds new Docker container.
3. Kubernetes performs rolling update of `Inference Service`.
4. Traffic is gradually shifted (Canary Deployment).
