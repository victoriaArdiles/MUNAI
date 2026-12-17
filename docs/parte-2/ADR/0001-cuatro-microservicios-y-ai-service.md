# ADR-0001: Dividir el backend en 4 microservicios Spring Boot y un ai-service

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: NFR-01, NFR-03, NFR-05, NFR-06, RF-23, RF-24, RF-35, RF-36

## Contexto

El sistema tiene 500 usuarios registrados y 150 concurrentes. Recibe 2.000 entregas por semana, y el pico llega a 50 entregas por minuto al cierre de un plazo. Notas, avisos e IA tienen otra carga y cambian a otro ritmo.

Necesitamos:

- p95 ≤ 300 ms en la API y p95 ≤ 800 ms al confirmar una entrega.
- 99,5 % de disponibilidad mensual, unas 3,6 h de caída al mes como máximo.
- Menos del 1 % de errores 5xx por servicio.

Una caída de las notificaciones o de la IA no debe impedir entregar. Los instructores fijaron 4 microservicios y un ai-service como núcleo común, para poder comparar los proyectos en la demo.

## Decisión

Usaremos 5 servicios, cada uno con su esquema de base de datos:

| Servicio | Responsabilidad |
|---|---|
| `academic-service` | Usuarios y roles por programa, cursos, materiales, inscripciones, calendario, avisos (RF-23) e hilos con menciones (RF-24). Publica `EnrollmentCreated`, `MaterialPublished`, `AnnouncementPublished` y `MentionCreated` |
| `submission-service` | Tareas, entregas por enlace, versiones y hora del servidor. Usa outbox. Publica `AssignmentPublished` y `SubmissionCreated`, guarda una proyección local de inscripciones (`EnrollmentCreated`) y valida entregas por gRPC para `grading-service` |
| `grading-service` | Rúbricas, notas, libro de notas y dashboard (RF-35) con CQRS. Usa outbox. Publica `SubmissionGraded` y `GradesPublished`, consume `EnrollmentCreated`, `AssignmentPublished` y `SubmissionCreated`, y valida la entrega por gRPC con `submission-service` |
| `notification-service` | Avisos in-app (WebSocket/STOMP), correo, push y preferencias |
| `ai-service` | `/intent`, `/ask` y `/similar` (stretch) |

Los servicios Spring Boot usan arquitectura hexagonal, OpenAPI primero y rutas `/api/v1`. Cada servicio registra la auditoría (RF-36) en su propio esquema. Eliminamos el servicio «Reportes y auditoría» de nuestra Parte 1.

## Alternativas consideradas

1. Monolito modular — Es más simple y aguanta 150 concurrentes con una o dos instancias. Se descarta porque no permite escalar solo las entregas en el pico ni aislar fallos: una caída de notificaciones tumbaría también las entregas (NFR-05). Además, el núcleo común exige microservicios.
2. Un servicio por entidad (cursos, tareas, rúbricas…) — Se descarta porque serían más de 8 servicios para un equipo pequeño, con llamadas encadenadas que suben el p95.
3. Entregas y notas en un mismo servicio (nuestra Parte 1) — Se descarta porque mezcla la carga del pico de entregas con la de calificación y contradice el núcleo común.

## Consecuencias

Ventajas:

+ `submission-service` pasa de 1 a 3 tareas en el pico sin tocar el resto.
+ Si `notification-service` o `ai-service` fallan, las entregas siguen funcionando.

Desventajas:

- Hay que pagar 5 servicios y el gateway en Fargate.
- La consistencia entre servicios es eventual: hacen falta outbox, consumidores idempotentes y trazas distribuidas.
- `grading-service` llama por gRPC a `submission-service` (`ValidateSubmission`) antes de guardar una nota. Si `submission-service` cae, no se pueden guardar notas, pero las entregas y los avisos siguen funcionando.

## Cuando revisar esta decision

→ Si el costo de AWS supera el presupuesto, o si la prueba de carga muestra que un monolito cumple NFR-01 y NFR-03 con margen.
