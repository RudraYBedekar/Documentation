# Procedure: Model Training Workflow

## Overview
Standard operating procedure for training the 'Time-to-Failure' (TTF) prediction model.

## Configuration
Training parameters are defined in `configs/training_config.yaml`.
```yaml
model_type: xgboost
hyperparameters:
  max_depth: 6
  eta: 0.1
  subsample: 0.8
data_window_days: 90
target_metric: rmse
```

## Running a Training Job

### Option A: Automated (Pipeline)
Trigger via GitOps or Airflow DAG `train_ttf_daily`.
1. Navigate to Airflow UI.
2. Filter for `ttf_prediction`.
3. Trigger DAG.

### Option B: Manual (Notebook/CLI)
For ad-hoc experimentation.
1. Spin up a GPU instance.
2. Initialize the environment:
   ```bash
   conda activate maintenance-ml
   ```
3. Run the training script:
   ```bash
   python src/train.py --config configs/experiment_v2.yaml --register-model
   ```

## Evaluation Criteria
A model is deemed successful if:
1. **RMSE** < 12.5 hours (on hold-out set).
2. **False Positive Rate** < 5% (at 0.8 probability threshold).
3. **Training Time** < 4 hours.

## Troubleshooting
- **OOM Errors**: Reduce `batch_size` in config or scale up node instance type.
- **Loss not converging**: Check for 'NaN' values in the input features using the `data_validator.py` utility.
