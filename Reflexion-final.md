# Reflexión final

1. **Monitoreo y observabilidad.** 
La diferencia entre monitoreo y observabilidad es muy sencilla. Lo que pasa es que cuando uno monitorea, uno decide obtener información en tiempo real de muchos aspectos de su servicio, de su aplicación o de su sistema. Y entonces, cuando ocurre algún error, algo se sale de lo esperado o va muy bien, el monitoreo me ayuda a verlo. Sin embargo, la observabilidad me permite trazar los distintos flujos de mi información, de mi sistema, lo cual me permite no solamente saber cuál fue la falla, sino también dónde ocurrió, para poder encontrar más rápidamente el punto específico que necesita atención y que le den solución.

Y un ejemplo del taller es cuando simulamos un error 5xx en el inventario. Entonces, lo que pasó fue que primero nos dimos cuenta de que, pues, había como una alerta pendiente en Prometheus. Luego pasó a Firing después de 30 segundos, lo cual nos hizo darnos cuenta de que había un error. Pero ya después, para saber dónde fue que se originó el error y tratar de solucionarlo, nos tuvimos que ir a Jaeger, en donde seguimos *la traza* de un pedido. Con el ID de trazabilidad de una de las peticiones que falló con ese 5xx. Y ahí nos dimos cuenta de que todo se había originado en el inventario.

2. **Percentiles.** 
La razón más importante por la que usamos percentiles en vez del promedio es para estar al tanto de las peticiones que se demoran mucho. El promedio nos da una idea de cuánto tardan las peticiones en general, pero al promediarlas todas puede ocultar las más lentas. Por ejemplo, si dos peticiones tardan 10 milisegundos y una tarda 980 milisegundos, el promedio sería de unos 333 milisegundos. Al ver ese valor, podríamos pensar que estamos bien frente al umbral de 500 milisegundos, aunque una de las peticiones tardó casi el doble.

Con el percentil 95 podemos verificar si aproximadamente el 95 % de las peticiones termina dentro del tiempo permitido. Si el p95 supera el umbral, podemos revisar las trazas de algunas peticiones lentas para entender dónde se fue el tiempo, como hicimos en Jaeger con la demora en inventario.

3. **Respuestas 404 y 409.** 
Los errores HTTP 404 y 409 o similares no cuentan para la alerta de tasa de errores porque estos están enfocados hacia errores de parte del cliente. Por ejemplo, el 404 es cuando se busca algo que no existe. El 409 significa que la petición entra en conflicto con el estado actual del recurso. Sin embargo, lo que buscamos para este taller era respuestas esperadas de nuestros servidores como tal, monitorear eso. Entonces queríamos monitorear que nuestro servicio (servidores) estuviera funcionando bien
4. **Propagación del contexto.** Construir el cliente con `RestClient.create()` omite la configuración de observabilidad que aporta el builder inyectado. Sin ese contexto HTTP, los spans de inventario se registrarían en otra traza.
5. **Entrega 3.** Podemos instrumentar los servicios del proyecto, medir latencia p95, tasa de error y throughput, y versionar un tablero que muestre los objetivos de nivel de servicio y sus umbrales. Los logs centralizados con búsqueda son la otra vía de bonificación.
