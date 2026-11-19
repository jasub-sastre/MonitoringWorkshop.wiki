# Reflexión final

1. **Monitoreo y observabilidad.** Monitorear permite detectar que la proporción de respuestas 5xx superó el umbral. Observar el sistema permite explicar una petición concreta consultando su traza y los logs correlacionados.
2. **Percentiles.** El p95 muestra el tiempo por debajo del cual termina aproximadamente el 95% de las peticiones. Un promedio puede diluir las demoras que afectan al grupo más lento.
3. **Respuestas 404 y 409.** En este ejercicio representan respuestas de negocio esperadas, como un producto inexistente o stock insuficiente. La alerta se centra en 5xx para detectar fallas del servidor.
4. **Propagación del contexto.** Construir el cliente con `RestClient.create()` omite la configuración de observabilidad que aporta el builder inyectado. Sin ese contexto HTTP, los spans de inventario se registrarían en otra traza.
5. **Entrega 3.** Podemos instrumentar los servicios del proyecto, medir latencia p95, tasa de error y throughput, y versionar un tablero que muestre los objetivos de nivel de servicio y sus umbrales. Los logs centralizados con búsqueda son la otra vía de bonificación.
