# Trazas distribuidas

Una petición de creación de pedido debe mostrar tres spans en Jaeger. El span raíz recibe la petición en pedidos, el segundo representa la llamada HTTP saliente y el tercero registra la reserva en inventario. Los tres comparten el mismo traceId.

Para la traza lenta, comparamos la duración del span de inventario con la llamada saliente y la duración total del pedido.

## Traza normal

La petición `81c838ec84a88750b53fe270d5879f09` devolvió HTTP 201 en pedidos y HTTP 200 en inventario. Jaeger registró los tres spans de la operación.

![Traza exitosa con tres spans](capturas/04-traza-normal.png)

## Traza lenta

La petición `7531d6b7dc59dcc8a7531c8851885c04` duró 806 ms. La llamada saliente ocupó 805 ms y su span hijo de inventario ocupó 800 ms. Los spans están anidados, así que sus tiempos no se suman. La demora se concentró en inventario.

![Traza lenta con el span de inventario](capturas/13-traza-lenta.png)
