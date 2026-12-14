# ADR-004 · Contratos y comunicación

**Estado:** Aprobado

## Contexto

El proyecto requiere REST/OpenAPI, Kafka y WebSocket.

## Alternativas

Comunicación síncrona, comunicación por eventos o una combinación de ambas.

## Decisión

Usar REST para operaciones y consultas, Kafka para eventos y WebSocket para avisos. Publicar eventos con outbox transaccional y evitar efectos duplicados en los consumidores.

## Consecuencias y validación

Algunas vistas se actualizarán con cierto retraso y Kafka añade trabajo de operación. Versionar contratos y probar retrasos, duplicados, caídas y colas de mensajes fallidos (NFR-07/10).

## Condiciones que justificarían revisar la decisión

Incumplimiento de los requisitos de comunicación, latencia o entrega de eventos.
