Welcome to the hyperstream-orchestration-lab wiki!
flowchart LR
  subgraph Streams
    S1[Telemetry Bus]
    S2[Synthetic Sensors]
  end

  S1 --> IN[Ingest]
  S2 --> IN

  IN --> PRC[Processing<br/>Sync + Features]
  PRC --> FS[(Feature Store)]

  FS --> MM[Model Mesh<br/>(rules + anomaly + degrader)]
  MM --> RT[Router<br/>A/B | Canary | Shadow]

  RT -->|alerts| API[FastAPI]
  RT -->|events| OBS[Observability<br/>(OTel + Metrics)]

  API --> HIL[HIL Console<br/>(Streamlit)]
  HIL -->|override/tag| API

