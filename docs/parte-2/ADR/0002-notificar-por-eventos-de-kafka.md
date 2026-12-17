# ADR-0002: Notificar por eventos de Kafka y no con llamadas síncronas

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: RF-23, RF-24, RF-26, RF-27, NFR-07, NFR-10

## Contexto

Una entrega o una nota no puede fallar porque el correo o el push estén caídos. Con 50 entregas por minuto en el pico, más las notas, se generan decenas de avisos por minuto.

Las metas son:

- Aviso in-app en menos de 5 s, push en menos de 1 min y correo en menos de 2 min (NFR-07).
- Confirmación de la entrega con p95 ≤ 800 ms.
- Cero entregas confirmadas perdidas (NFR-10).

## Decisión

Usaremos eventos de Kafka:

- `submission-service` (`AssignmentPublished`, `SubmissionCreated`) y `grading-service` (`SubmissionGraded`, `GradesPublished`) publican sus eventos con outbox. `ai-service` publica `QuestionRouted`.
- `academic-service` publica `EnrollmentCreated` al inscribir a un usuario, `MaterialPublished` al publicar un material, y `AnnouncementPublished` y `MentionCreated` para avisos y menciones de RF-23 y RF-24.
- `notification-service` consume los eventos publicados por el catálogo C2: `EnrollmentCreated`, `AnnouncementPublished`, `MentionCreated`, `MaterialPublished`, `AssignmentPublished`, `SubmissionCreated`, `SubmissionGraded`, `GradesPublished` y `QuestionRouted`.
- Cada consumidor es idempotente: guarda el `eventId` procesado y descarta los repetidos.
- Tras 3 reintentos con espera creciente, el mensaje va a un dead letter topic (`<topic>.DLT`).
- `notification-service` entrega por STOMP (in-app), SES (correo) y FCM (push), según las preferencias del usuario.

## Alternativas consideradas

1. REST síncrono de cada servicio a `notification-service` — Se descarta porque acopla la disponibilidad: si notificaciones cae, la entrega falla o el aviso se pierde. Además suma latencia a la confirmación de la entrega, que debe quedar por debajo de 800 ms.
2. SNS con SQS — Se descarta porque el núcleo común que fijaron los instructores usa Kafka, y porque `grading-service` y `ai-service` necesitan volver a leer eventos, cosa que SQS no permite.
3. Que cada servicio llame directamente a SES y FCM — Se descarta porque repetiría las preferencias y los reintentos en 4 servicios.

## Consecuencias

Ventajas:

+ La entrega se confirma aunque `notification-service` esté caído. Los avisos pendientes se envían al reconectar.

Desventajas:

- Hay que operar Kafka (ver ADR-0011).
- Puede haber mensajes duplicados, así que la idempotencia es obligatoria.

## Cuando revisar esta decision

→ Si el retraso del consumidor supera 5 s de forma sostenida o si Kafka sale demasiado caro.
