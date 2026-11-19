# Monitoreo y observabilidad de la tienda

El taller instrumenta una aplicación Spring Boot desplegada con Docker Compose para medir el comportamiento de la tienda y diagnosticar fallas entre pedidos e inventario.

**Integrantes:** Jasub Sastre.

## Ejecución

`mvn -B verify` verifica las pruebas y la cobertura. La ejecución registrada reportó 47 pruebas, sin fallos ni errores.

`docker compose up -d --build` construye la imagen y arranca los cinco servicios. `docker compose ps` permite revisar su estado.

- [Arquitectura](Arquitectura)
- [Métricas](Metricas)
- [Dashboard](Dashboard)
- [Trazas](Trazas)
- [Alertas](Alertas)
- [Correlación](Correlacion)
- [Reflexión final](Reflexion-final)

![Pruebas y cobertura](capturas/E03.png)

![Estado de Docker Compose](capturas/E04.png)
