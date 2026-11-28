# ADR-005: API Gateway con Kong (enrutamiento, autenticación y limitación de solicitudes)

- **Estado:** Propuesto (pendiente de confirmar tras la revisión de diseño GA-TL-02)
- **Fecha:** 2026-11-27
- **Autor:** Luis Alberto Paca Pilataza (Responsable de Documentación)

## Contexto
El C4 Nivel 2 define un API Gateway como punto único de entrada con "REST / Enrutamiento y RBAC", pero no especifica la tecnología ni cómo cumple tres funciones que el taller exige mostrar: **enrutamiento**, **autenticación** y **limitación de solicitudes**. Además, los clientes (SPA web y app móvil) hablan REST/JSON, mientras que los servicios internos exponen gRPC (ADR-002), así que alguien debe traducir entre ambos formatos.

Requisitos relacionados: RNF-04 (TLS 1.3 y RBAC en el 100 % del tráfico externo), RNF-06 (ID de correlación en cada solicitud), RNF-01 (p95 ≤ 300 ms) y RNF-02 (el gateway no debe ser un punto único de fallo).

## Opciones consideradas
1. **Gateway propio en Python (FastAPI):** control total y mismo lenguaje del equipo, pero obliga a programar a mano la validación de JWT, la limitación de solicitudes distribuida, la traducción JSON↔Protobuf y el *logging*. Son muchas superficies de error de seguridad.
2. **Envoy Proxy:** muy eficiente y con transcodificación gRPC-JSON nativa, pero su configuración (YAML de *listeners*, *clusters* y *filters*) tiene una curva alta y no trae un esquema RBAC por consumidor listo para usar.
3. **Kong Gateway OSS 3.x (modo sin base de datos, configuración declarativa `kong.yml`):** sus *plugins* oficiales cubren cada función: `jwt`, `acl`, `rate-limiting`, `grpc-gateway`, `correlation-id` y `http-log`. Corre como un solo contenedor y la configuración se versiona en el repositorio.

## Decisión tomada
Adoptar **Kong Gateway OSS 3.x en modo declarativo**, con esta cadena de componentes (de izquierda a derecha en el diagrama C4 Nivel 3):

1. **Terminación TLS 1.3 y enrutador:** rutas `/api/v1/perfiles/*`, `/postulaciones/*`, `/ofertas/*`, `/auth/*` y `/reportes/*` hacia el servicio dueño.
2. **Trazabilidad:** `correlation-id` genera `X-Correlation-ID`, que se propaga como metadato gRPC hasta los eventos AMQP (RNF-06).
3. **Autenticación:** el *plugin* `jwt` valida la firma RS256 con la **clave pública** que publica el Servicio de Identidad. El gateway **no** llama a Identidad en cada solicitud, por lo que si Identidad cae, los tokens vigentes (15 min) siguen funcionando.
4. **Autorización RBAC:** el *plugin* `acl` aplica grupos `graduado`, `empresa` y `admin` por ruta. El control fino (por ejemplo, que una empresa solo vea a sus postulantes, RF-08) se repite en el servicio dueño.
5. **Limitación de solicitudes:** algoritmo *token bucket* con 100 solicitudes/min por usuario autenticado y 10 intentos de inicio de sesión/min por IP. Los contadores están en un **Redis exclusivo del gateway**, que no se comparte con ningún servicio. Al superar el límite se responde `HTTP 429`.
6. **Traducción REST → gRPC:** el *plugin* `grpc-gateway` usa las anotaciones `google.api.http` de los `.proto`.

Para no ser un punto único de fallo, se ejecutan **dos réplicas** del gateway detrás del balanceador de Docker. Al no usar base de datos (modo declarativo), las réplicas no comparten estado salvo Redis. Si Redis cae, el *plugin* se configura con `fault_tolerant: true` para que deje pasar el tráfico en lugar de bloquearlo.

## Consecuencias
- **Positivas:** las tres funciones exigidas se resuelven con *plugins* probados, no con código propio. La configuración es auditable en Git. Los servicios internos solo implementan gRPC.
- **Negativas:** hay que aprender la configuración de Kong y mantener las anotaciones HTTP en los `.proto`. Cada salto agrega latencia (~1–3 ms, insignificante frente a los 300 ms de RNF-01). Con `fault_tolerant`, la limitación de solicitudes se desactiva temporalmente si Redis cae.
