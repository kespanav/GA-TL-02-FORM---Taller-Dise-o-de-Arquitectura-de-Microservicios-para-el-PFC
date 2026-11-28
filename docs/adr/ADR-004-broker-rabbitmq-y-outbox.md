# ADR-004: RabbitMQ como bróker de eventos y patrón *outbox* transaccional

- **Estado:** Propuesto (pendiente de confirmar tras la revisión de diseño GA-TL-02)
- **Fecha:** 2026-11-27
- **Autor:** Luis Alberto Paca Pilataza (Responsable de Documentación)
- **Complementa a:** ADR-002 (que ya fijó AMQP para los flujos asincrónicos)

## Contexto
ADR-002 decidió usar mensajería AMQP para notificaciones e ingesta externa, pero no comparó tecnologías ni resolvió cómo publicar un evento **sin perderlo** cuando el servicio ya guardó el cambio en su base de datos. El taller pide justificar el mecanismo (REST, gRPC, Kafka o RabbitMQ) según los RNF del PFC.

Los datos de volumen del levantamiento son modestos: unas 1 000 ofertas externas al mes (E2, bloque 4), 50 usuarios simultáneos (RNF-01) y unos cuantos eventos por postulación. Lo que sí es crítico es que la caída del correo o del *scraping* no afecte a las postulaciones (RNF-02) y que no se dupliquen registros (RNF-05).

Sin mecanismo de *outbox*, el servicio de Postulaciones podría hacer `INSERT` en su base de datos y caerse antes de publicar `postulacion.registrada` (evento perdido). También podría publicarlo y luego fallar el `COMMIT` (evento "fantasma").

## Opciones consideradas
1. **Apache Kafka:** registro distribuido con retención y reprocesamiento de eventos, y un rendimiento muy alto. Exige operar un clúster (KRaft, particiones, *offsets*) desproporcionado para unos 1 000 eventos al mes y un equipo de cuatro personas. Además, el enrutamiento por tipo de evento hay que implementarlo en el consumidor.
2. **RabbitMQ (AMQP 0-9-1):** *exchange* de tipo *topic* con enrutamiento por clave (`oferta.*`, `postulacion.#`), confirmación por mensaje (*ack*), colas de mensajes fallidos (DLQ) nativas y un solo contenedor liviano. Ya está decidido en ADR-002 y figura en el C4 Nivel 2.
3. **Llamadas REST o gRPC sincrónicas en lugar de eventos:** acoplan la disponibilidad. Si SMTP o Notificaciones están caídos, la postulación fallaría, lo que viola RNF-02.

## Decisión tomada
1. Usar **RabbitMQ 3.13** con un único *exchange* de tipo *topic* `bolsa.eventos`, una cola durable por consumidor, *publisher confirms* y una DLQ tras 5 reintentos con *backoff* exponencial.
2. Aplicar el patrón **outbox transaccional** en los servicios que publican cambios de estado (Identidad, Perfiles, Ofertas y Postulaciones). El cambio de negocio y la fila del evento en la tabla `outbox` se guardan en **la misma transacción local** de PostgreSQL. Un componente `Publicador outbox` lee las filas pendientes, publica en RabbitMQ y las marca como enviadas al recibir la confirmación.
3. Todos los **consumidores son idempotentes**: guardan el `id_evento` procesado con una restricción `UNIQUE` e ignoran los duplicados, porque *outbox* garantiza entrega "al menos una vez".
4. El **cierre de una oferta** se resuelve como **saga coreografiada**. Ofertas publica `oferta.cerrada`, Postulaciones cierra sus solicitudes abiertas y publica `postulacion.estado_cambiado`, y Notificaciones avisa a los graduados. No hay transacción distribuida ni 2PC.

## Consecuencias
- **Positivas:** ningún evento se pierde ni aparece sin su cambio en la base de datos. Las caídas de SMTP, del *scraping* o de Reportes solo acumulan mensajes en la cola, sin afectar a los servicios núcleo (RNF-02). Es un solo contenedor fácil de levantar en PE-U2.
- **Negativas:** los consumidores ven los cambios con retraso (consistencia eventual de segundos). Cada servicio publicador necesita una tabla `outbox` y un proceso que la lea. No se puede "reproducir" la historia completa de eventos como en Kafka; si Reportes necesitara reconstruirse, habría que hacerlo desde su propia base de datos.
- **Revisión futura:** si en E3 o E4 el volumen supera unos 10 000 eventos por segundo o se necesita reprocesar el historial, se reevaluará Kafka en un nuevo ADR.
