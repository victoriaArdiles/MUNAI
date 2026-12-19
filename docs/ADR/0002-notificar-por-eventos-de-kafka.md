# ADR-0002: Implementar comunicación asíncrona entre microservicios mediante eventos de Kafka

## Contexto

Los microservicios necesitan intercambiar información sobre inscripciones, tareas, entregas, calificaciones, materiales y notificaciones sin generar dependencias innecesarias entre sus procesos.

La indisponibilidad de un consumidor no debe impedir que otro servicio complete sus operaciones de negocio.

## Decisión

Adoptar una arquitectura orientada a eventos (Event-Driven Architecture), utilizando Apache Kafka como infraestructura de comunicación asíncrona entre microservicios.

- Publish/Subscribe para distribuir eventos de dominio.
- Transactional Outbox para garantizar la publicación confiable de eventos asociados a transacciones.
- Consumidores idempotentes para evitar procesamientos duplicados.
- Reintentos y Dead Letter Topics para gestionar errores.
- Contratos de eventos versionados.
- Comunicación síncrona mediante REST o gRPC cuando se requiera una respuesta inmediata.

Las notificaciones, la indexación de materiales, la propagación de inscripciones y la actualización de vistas de consulta son casos de uso de esta arquitectura.

## Consecuencias

Se reduce el acoplamiento temporal entre servicios y se facilita su evolución independiente.

Como contrapartida, se introduce consistencia eventual, complejidad operativa y la necesidad de monitorear el procesamiento de eventos.
