# System Design

The **HyperStream Orchestration Lab** models the end-to-end data and decision flow of a real-time AI system.  
It shows how signals move through ingestion, feature extraction, model routing, and human-in-the-loop feedback.

---

## 🧠 Sequence Diagram

```mermaid
sequenceDiagram
    participant Sensor
    participant Ingest
    participant Processing
    participant FeatureStore
    participant ModelMesh
    participant Router
    participant HIL
    participant Retraining

    Sensor->>Ingest: send telemetry packets
    Ingest->>Processing: decode + time-sync
    Processing->>FeatureStore: write features (batch/stream)
    FeatureStore->>ModelMesh: provide feature vectors
    ModelMesh->>Router: inference outputs (confidence scores)
    Router->>HIL: alert / decision stream
    HIL-->>Router: override / feedback
    Router->>Retraining: store feedback for next cycle


