# 04. Example Outputs: Logs & Metrics

## Application Logs
Standard structure for structured logging (JSON).

### Inference Log
Emitted by `inference-api` for every prediction.
```json
{
  "timestamp": "2023-10-27T10:00:01Z",
  "request_id": "req-8812-abcd",
  "model_version": "v1.2.0",
  "inputs": {
    "sensor_id": "pump-99",
    "avg_vibration": 4.5,
    "temperature": 82.1
  },
  "prediction": {
    "ttf_hours": 48.2,
    "failure_probability": 0.85
  },
  "latency_ms": 12
}
```

### Ingestion Error Log
```json
{
  "timestamp": "2023-10-27T10:05:00Z",
  "level": "ERROR",
  "component": "spark-streaming",
  "message": "Schema mismatch error",
  "details": {
    "expected": "struct<id:string, val:double>",
    "received": "struct<id:int, val:double>"
  }
}
```

## Model Metrics (Grafana)

### 1. Prediction Distribution
Histogram of predicted `ttf_hours`. Helps identify if the model is outputting trivial values.

### 2. Feature Drift (KS Test)
Plot of p-values over time for top features.
- **Green Zone**: p > 0.05 (No drift)
- **Red Zone**: p < 0.01 (Significant drift warning)

## ROC Curve Example
Performance on the test set.

![ROC Curve Placeholder](https://via.placeholder.com/400x300.png?text=ROC+Curve+Example)
*Figure 1: ROC Curve showing AUC = 0.92*
