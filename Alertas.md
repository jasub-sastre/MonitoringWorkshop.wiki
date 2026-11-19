# Alertas

| Regla | Umbral |
|---|---|
| `TasaDeErroresAlta` | Más de 5% de respuestas 5xx. |
| `LatenciaP95Alta` | Latencia p95 por encima de 500 ms. |

La condición observada lleva la alerta a **Pending** y, si se sostiene durante el tiempo configurado, pasa a **Firing**. Al restablecer el simulador, la alerta vuelve a **Inactive** cuando se limpia la ventana de evaluación.


![Ambas reglas en estado inicial](capturas/05-alertas-inactive.png)

## Errores 5xx

Simulamos una tasa de falla de 0,30 en inventario. En Firing, Prometheus reportó 30,26 % de 5xx en inventario y 19,08 % en pedidos en una de las evaluaciones.

![Error en Pending](capturas/06-error-pending.png)

![Error en Firing](capturas/07-error-firing.png)

![Panel de errores 5xx](capturas/08-error-grafana.png)

## Latencia p95

Al pasar a 800 ms de latencia, el simulador volvió a una tasa de error de cero. La regla de error siguió en Firing al comienzo porque su ventana móvil de un minuto todavía incluía respuestas 5xx. En ese mismo momento la regla de latencia ya estaba en Pending. Luego ambas instancias de latencia llegaron a Firing, con p95 de 799,6 ms en inventario y 881,4 ms en pedidos en la evaluación consultada.

![Latencia en Pending](capturas/10-latencia-pending.png)

![Latencia en Firing](capturas/11-latencia-firing.png)

![Panel de latencia p95](capturas/12-latencia-grafana.png)


## Recuperación

Después de restablecer el simulador con DELETE /api/fallas, ambas reglas volvieron a Inactive.

![Ambas alertas de vuelta en Inactive](capturas/14-alertas-recuperadas.png)
