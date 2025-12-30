# 01. System Overview

## Architecture Diagram

```mermaid
graph TD
    subgraph Data Sources
        IoT[IoT Sensors] -->|MQTT| Gateway[Edge Gateway]
        Gateway -->|Raw JSON| Kafka[Kafka Stream]
    end

    subgraph Data Engineering
        Kafka -->|Spark Streaming| Ingestion[Ingestion Service]
        Ingestion -->|Parquet| DataLake[(Data Lake)]
        DataLake -->|ETL| FeatureStore[(Feature Store)]
    end

    subgraph ML Pipeline
        FeatureStore -->|Training Data| Trainer[Model Training Job]
        Trainer -->|Model Artifact| Registry[(Model Registry)]
    end

    subgraph Serving
        Registry -->|Load Model| ServingAPI[Inference API]
        ClientApp -->|HTTP POST| ServingAPI
        ServingAPI -->|Prediction| ClientApp
        ServingAPI -->|Inference Logs| Monitoring[Prometheus/Grafana]
    end
```

## Component Descriptions

### 1. Data Sources
- **IoT Sensors**: Vibration, temperature, and acoustic sensors mounted on manufacturing equipment.
- **Edge Gateway**: Aggregates sensor data and forwards it to the cloud via MQTT.

### 2. Data Engineering Layer
- **Kafka**: Buffers high-throughput streams of sensor data.
- **Spark Streaming**: Processes raw data for validation and basic transformation.
- **Data Lake (S3/GCS)**: Stores raw and processed data in Parquet format.
- **Feature Store**: Manages curated features (e.g., *avg_temp_1h*, *vibration_spike_count*) for consistent training and serving.

### 3. ML Pipeline
- **Training Service**: Periodically (or trigger-based) retrains models using the latest data from the Feature Store.
- **Model Registry (MLflow)**: Version controls model artifacts, parameters, and metrics.

### 4. Serving & Monitoring
- **Inference API**: A RESTful service (FastAPI/TensorFlow Serving) that provides real-time failure probabilities.
- **Monitoring**: Tracks data drift, model latency, and prediction distribution.
