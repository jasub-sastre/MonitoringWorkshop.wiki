# Dashboard en Grafana

**Tienda - Observabilidad** combina tráfico, tasa de errores 5xx y latencia p95. El panel por endpoint y estado ayuda a ubicar la operación afectada. Los paneles de negocio muestran pedidos por resultado y unidades disponibles. Los paneles de JVM muestran memoria heap y CPU del proceso.

El panel **Peticiones por endpoint de inventario** separa el tráfico HTTP por ruta y excluye Actuator. Ayuda a distinguir, por ejemplo, las consultas de stock de las reservas. Se aprovisiona desde `grafana/dashboards/tienda.json`.


![Dashboard con tráfico de k6](capturas/02-dashboard.png)

![Panel de tráfico por ruta](capturas/03-panel-inventario.png)
