# Métricas y PromQL

En **Targets**, ambos endpoints del job `tienda` deben aparecer en **UP**.

| Consulta | Interpretación |
|---|---|
| 3 | Peticiones HTTP por segundo por servicio durante el último minuto, excluyendo Actuator. |
| 5 | Fracción de peticiones con estado 5xx por servicio. Se registra durante la falla simulada. |
| 6 | Latencia p95 por servicio en segundos, estimada a partir de los buckets del histograma. |
| 7 | Incremento de pedidos de los últimos cinco minutos, agrupado por resultado. |


![Ambos targets en UP](capturas/01-targets.png)

## Resultados observados

Muestra de Prometheus del 19 de noviembre a las 03:44:36 UTC, durante el ejercicio de errores con k6.

### Consulta 3

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

Inventario registró 11,25 peticiones/s y pedidos 9,60 peticiones/s. Inventario recibe consultas directas de stock y reservas desde pedidos.

### Consulta 5

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m])) / sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

Inventario registró 27,34 % de respuestas 5xx y pedidos 14,99 %. Ambos superaron el umbral del 5 % durante la muestra.

### Consulta 6

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

El p95 estimado fue 3,66 ms en inventario y 15,34 ms en pedidos. Esta muestra corresponde al ensayo de errores.

### Consulta 7

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

En la ventana móvil de cinco minutos hubo aproximadamente 210 confirmaciones, 22 productos inexistentes, 15 casos sin stock y 86 errores de inventario. Prometheus extrapola el incremento y puede devolver decimales.
