# Arquitectura de observabilidad

```mermaid
flowchart LR
    K[k6] -->|Genera tráfico HTTP| P[Pedidos]
    K -->|Consulta stock| I[Inventario]
    P -->|Reserva stock y propaga traceparent| I
    M[Prometheus] -->|Consulta métricas de Actuator| P
    M -->|Consulta métricas de Actuator| I
    P -->|Exporta spans por OTLP| J[Jaeger]
    I -->|Exporta spans por OTLP| J
    G[Grafana] -->|Consulta métricas con PromQL| M
    G -->|Consulta trazas por ID| J
```

Pedidos e inventario usan la misma imagen con perfiles Spring distintos. Actuator expone las métricas de Micrometer y Prometheus consulta cada servicio cada cinco segundos. OpenTelemetry exporta los spans a Jaeger. El encabezado `traceparent` conserva el contexto cuando pedidos llama a inventario. Grafana consulta las fuentes aprovisionadas al iniciar.
