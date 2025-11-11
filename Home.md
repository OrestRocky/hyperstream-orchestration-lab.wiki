Welcome to the hyperstream-orchestration-lab wiki!
# HyperStream Orchestration Playbook

This wiki captures the architecture, runbooks, and operational playbooks for **HyperStream** — a reference system for high-intensity AI orchestration.

- **Overview:** goals, safety constraints, and SLAs
- **Architecture:** data plane, control plane, model mesh, HIL loop
- **Runbook:** starting/stopping services, reviewing alerts, cost levers
- **Observability:** metrics (RED/USE), tracing, audit logs
- **Roadmap:** next steps and experiments

## Architecture (at a glance)

```mermaid
flowchart LR
  subgraph Streams
    S1[Telemetry Bus]
    S2[Synthetic Sensors]
  end

  S1 --> IN[Ingest]
  S2 --> IN

  IN --> PRC[Processing\nSync+Features]
  PRC --> FS[(Feature Store)]

  FS --> MM[Model Mesh\n(rules+anomaly+degrader)]
  MM --> RT[Router\nA/B | Canary | Shadow]

  RT -->|alerts| API[FastAPI]
  RT -->|events| OBS[Observability\n(Otel + Metrics)]

  API --> HIL[HIL Console (Streamlit)]
  HIL -->|override/tag| API
