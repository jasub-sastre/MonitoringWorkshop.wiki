# Correlación de métricas, logs y trazas

La tasa 5xx indica que aumentaron los errores. En los logs de pedidos buscamos un evento `ERROR` del intervalo y extraemos su traceId. Al buscar el mismo identificador en inventario podemos encontrar el error original. Los spanId difieren porque cada servicio registra su operación. En Jaeger el traceId abre la petición completa y permite seguir el error desde inventario hasta la respuesta de pedidos.


## Caso observado

En la muestra del incidente, inventario llegó al 27,34 % de 5xx y pedidos al 14,99 %. Los siguientes eventos comparten el traceId `7c8dc2c8c9b111eef0883e7037c63b1c`.

```text
pedidos-1  | 2026-11-19T03:44:15.051Z ERROR 1 --- [pedidos] [nio-8081-exec-9] [7c8dc2c8c9b111eef0883e7037c63b1c-b84941be466c79ea] e.u.dyas.tienda.comun.ManejadorErrores   : Error al atender la solicitud: El inventario respondió 500
inventario-1  | 2026-11-19T03:44:15.048Z ERROR 1 --- [inventario] [nio-8082-exec-9] [7c8dc2c8c9b111eef0883e7037c63b1c-dca8f4b64564653a] e.u.dyas.tienda.comun.ManejadorErrores   : Error al atender la solicitud: Falla simulada en el servicio de inventario
```

El log de inventario registra la falla simulada y el de pedidos muestra cómo se manifestó aguas arriba. La API de Jaeger devolvió la traza para ese mismo identificador.

![Traza correspondiente a ambos logs de ERROR](capturas/09-traza-error.png)
