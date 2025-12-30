# Procedure: Data Ingestion

This document details the operational steps for managing the data ingestion layer.

## Overview
Ingestion handles the flow from `IoT Gateway` -> `Kafka` -> `Data Lake`.

## Prerequisites
- VPN access to the Production environment.
- Access to the `k9s` cluster dashboard or `kubectl`.
- Credentials for Confluent Kafka Control Center.

## Step-by-Step Guide

### 1. Verify Sensor Connectivity
Check if the Edge Gateway is publishing heartbeat messages.
```bash
# Listen to the 'heartbeat' topic
kafkacat -b kafka-broker:9092 -t sensors.heartbeat -C -o end
```
*Expected Output*: JSON objects with `{"device_id": "...", "status": "online"}`.

### 2. Monitor Spark Streaming Job
Access the Spark History Server UI at `http://spark-ui.internal`.
- **Check Lag**: Ensure 'Processing Time' < 'Batch Interval'.
- **Backpressure**: Verify that the system isn't rejecting records due to load.

### 3. Schema Evolution
If a new sensor type is added:
1. Update the Avro schema in the **Schema Registry**.
2. Update the `Ingestion Service` configmap to include the new field mappings.
3. Restart the Spark Streaming job:
   ```bash
   kubectl rollout restart deployment/ingestion-worker -n processing
   ```

### 4. Data Quality Checks
Query the Data Lake (via Athena/Presto) to verify partition correctness.
```sql
SELECT count(*) 
FROM sensor_data 
WHERE date = current_date
AND quality_flag = 'OK';
```
