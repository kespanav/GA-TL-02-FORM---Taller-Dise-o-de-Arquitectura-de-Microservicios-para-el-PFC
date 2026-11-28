# Guía de preparación para la revisión de diseño (10 min)

Todos los integrantes deben poder responder estas preguntas. Las respuestas cortas están pensadas para decirse en voz alta; el detalle está en `docs/main.pdf` y en los ADR.

## Guion de presentación (≈3 min)
1. **Contexto (30 s):** Bolsa de Empleos UTEQ con 3 actores y 10 RF. Partimos del C4 Nivel 2 de E1.
2. **Gateway (40 s):** Kong como puerta única para la web y el móvil. La solicitud pasa por TLS, ID de correlación, JWT, RBAC, limitación de solicitudes y traducción REST→gRPC.
3. **Servicios (60 s):** siete servicios, todos con la misma estructura interna (servidor gRPC → dominio → repositorio → BD propia, más outbox o consumidor).
4. **Canales (40 s):** línea azul = sincrónico (gRPC, solo cuando no se puede confirmar sin el otro); línea naranja = asincrónico (RabbitMQ).
5. **Cambios respecto a E1 (10 s):** Identidad y Reportes separados (ADR-003).

## Preguntas probables y respuestas

**¿Qué pasa si cae Perfiles?**
Postulaciones llama a `VerificarElegibilidad` con un *deadline* de 2 s. Si no responde, la postulación se rechaza con `UNAVAILABLE` y el graduado ve "intente más tarde". Preferimos rechazar a aceptar a alguien no habilitado (CP, RNF-05). La búsqueda de ofertas sigue funcionando porque está en otro servicio.

**¿Qué pasa si cae RabbitMQ?**
Ninguna operación del usuario falla. Los eventos quedan en la tabla `outbox` de cada servicio y el publicador reintenta. Al volver el bróker, se publican. Solo se retrasan los correos y los reportes.

**¿Qué pasa si cae el servidor SMTP?**
Notificaciones reintenta con *backoff* y, tras 5 intentos, manda el mensaje a la DLQ. Las postulaciones no se enteran (RNF-02). Para el 2FA de administradores existen códigos de recuperación/TOTP (riesgo R2 de E1).

**¿Qué pasa si cae Identidad?**
No se puede iniciar sesión, pero quien ya tiene un token válido (15 min) sigue trabajando, porque el gateway valida la firma con la clave pública en caché y no llama a Identidad.

**¿Qué pasa si cae el API Gateway?**
Hay dos réplicas. Si cae Redis (los contadores), el *plugin* está en `fault_tolerant` y deja pasar el tráfico sin limitar en lugar de bloquearlo.

**¿Por qué Perfiles e Identidad no son uno solo?**
Tienen motivos de cambio distintos: los datos académicos frente a la política de seguridad. Un cambio de algoritmo de hash o de 2FA no debería redesplegar el servicio que responde la elegibilidad, que es crítico. Además, escalan distinto: Identidad tiene picos al iniciar sesión.

**¿Por qué Ofertas y Postulaciones no son uno solo?**
El catálogo prioriza la disponibilidad (AP): se puede mostrar una oferta con unos segundos de retraso. Las postulaciones exigen consistencia fuerte (CP) y cero duplicados. Juntos obligarían a aplicar la política más estricta a las búsquedas, que son la mayor carga (RNF-01, RNF-03).

**¿Por qué Notificaciones no está dentro de Postulaciones?**
Porque SMTP es lento y externo; si estuviera adentro, su caída tumbaría las postulaciones. Además, Notificaciones atiende eventos de cuatro servicios, no solo de uno.

**¿Cómo se mantiene la consistencia entre BD Postulaciones y BD Ofertas?**
- Al **postular**, se verifica de forma sincrónica (`VerificarVacante`) que la oferta esté aprobada y vigente.
- Al **cerrar una oferta**, se usa una saga coreografiada: Ofertas publica `oferta.cerrada` y Postulaciones cierra las solicitudes abiertas. Es consistencia eventual de segundos.
- No hay transacción distribuida (2PC). El *outbox* asegura que el evento salga solo si el cambio se guardó.

**¿Cómo se mantiene la consistencia entre BD Perfiles y BD Notificaciones?**
Notificaciones guarda una copia de las preferencias (correo, carrera) que actualiza con `perfil.actualizado`. Si el evento llega tarde, como mucho una alerta se envía con datos de hace segundos. Es aceptable (AP).

**¿Y si un evento llega dos veces?**
Cada consumidor guarda el `id_evento` con `UNIQUE` y descarta los repetidos (idempotencia). En Postulaciones, además, `UNIQUE(graduado, oferta)` más la cabecera `Idempotency-Key`.

**¿Cómo ve la empresa la hoja de vida si está en Perfiles?**
Perfiles consume `postulacion.registrada` y guarda la relación empresa–postulante. Cuando la empresa pide `GET /perfiles/{id}/cv`, Perfiles verifica esa relación localmente, sin llamar a Postulaciones (RF-08).

**¿Por qué RabbitMQ y no Kafka?**
El volumen es bajo (~1 000 ofertas/mes), necesitamos enrutamiento por tipo de evento, ack por mensaje y DLQ, y es un solo contenedor. Kafka sirve para volúmenes altos y para reprocesar historia, lo que hoy no necesitamos (ADR-004).

**¿Por qué gRPC y no REST entre servicios?**
Por los contratos tipados en `.proto`, el *deadline* nativo y HTTP/2. En PE-U1 medimos un p95 < 1 ms con concurrencia, 300 veces menor que el umbral de RNF-01.

**¿Dónde se aplica la limitación de solicitudes y con qué valores?**
En el gateway, con *token bucket*: 100 solicitudes/min por usuario y 10 inicios de sesión/min por IP, contadores en Redis del gateway. Al superar el límite se responde `HTTP 429`.

**¿Redis no es una base de datos compartida?**
No. Solo la usa el gateway; ningún microservicio de negocio accede a ella.
