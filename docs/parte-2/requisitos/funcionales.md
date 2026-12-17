# Requisitos funcionales

Los 28 requisitos funcionales (RF) del proyecto, con el número y el nombre que fijaron los instructores. Son la referencia de las citas «Valida: RF-xx» de los [ADR de la Parte 2](../ADR/README.md).

- Todos son del MVP, salvo los marcados como **Stretch**, que suman puntos.
- La numeración tiene saltos (no existen RF-14 a RF-16, RF-20, RF-22, RF-28, RF-29, RF-33 ni RF-34). Así la entregaron los instructores.
- Un RF sin ADR no es un hueco: es una funcionalidad que no necesita una decisión de arquitectura propia.

| ID | Requisito | Épica | Alcance | ADR que lo sostiene |
|---|---|---|---|---|
| RF-01 | Login OIDC y recuperación | Identidad y acceso | MVP | [0006](../ADR/0006-keycloak-como-proveedor-de-identidad.md) |
| RF-02 | Roles y permisos | Identidad y acceso | MVP | [0006](../ADR/0006-keycloak-como-proveedor-de-identidad.md) |
| RF-03 | Carga masiva por CSV | Identidad y acceso | MVP | [0006](../ADR/0006-keycloak-como-proveedor-de-identidad.md) |
| RF-04 | Perfil y preferencias | Identidad y acceso | MVP | — |
| RF-05 | Programas, módulos, cursos | Estructura académica | MVP | — |
| RF-06 | Inscripción y equipos | Estructura académica | MVP | — |
| RF-07 | Calendario y checkpoints | Estructura académica | MVP | — |
| RF-08 | Clonar programa | Estructura académica | Stretch | — |
| RF-09 | Materiales como Dots | Contenido | MVP | [0003](../ADR/0003-guardar-enlaces-a-dot-y-byte.md) |
| RF-10 | Videos de clase como Bytes | Contenido | MVP | [0003](../ADR/0003-guardar-enlaces-a-dot-y-byte.md) |
| RF-11 | Progreso del curso | Contenido | MVP | — |
| RF-12 | Tareas con fecha y rúbrica | Tareas | MVP | — |
| RF-13 | Entregas con Dot o Byte | Tareas | MVP | [0003](../ADR/0003-guardar-enlaces-a-dot-y-byte.md) |
| RF-17 | Bandeja de entregas | Calificación | MVP | — |
| RF-18 | Revisión en DOT | Calificación | MVP | [0003](../ADR/0003-guardar-enlaces-a-dot-y-byte.md) |
| RF-19 | Rúbrica y feedback | Calificación | MVP | — |
| RF-21 | Libro de notas y CSV | Calificación | MVP | — |
| RF-23 | Avisos a curso o grupo | Comunicación | MVP | [0001](../ADR/0001-cuatro-microservicios-y-ai-service.md), [0002](../ADR/0002-notificar-por-eventos-de-kafka.md), [0010](../ADR/0010-amazon-bedrock-y-pgvector.md) |
| RF-24 | Hilos estilo Dot threads | Comunicación | MVP | [0001](../ADR/0001-cuatro-microservicios-y-ai-service.md), [0002](../ADR/0002-notificar-por-eventos-de-kafka.md), [0010](../ADR/0010-amazon-bedrock-y-pgvector.md) |
| RF-25 | Mensaje privado | Comunicación | Stretch | — |
| RF-26 | In-app en tiempo real | Notificaciones | MVP | [0002](../ADR/0002-notificar-por-eventos-de-kafka.md) |
| RF-27 | Email y push | Notificaciones | MVP | [0002](../ADR/0002-notificar-por-eventos-de-kafka.md), [0005](../ADR/0005-app-movil-con-pwa-y-capacitor.md) |
| RF-30 | Preguntas sobre el curso | Asistente IA | MVP | [0008](../ADR/0008-postgresql-en-rds-con-jpa-flyway-y-pgvector.md), [0009](../ADR/0009-ai-service-con-fastapi.md), [0010](../ADR/0010-amazon-bedrock-y-pgvector.md) |
| RF-31 | Ruteo de dudas | Asistente IA | MVP | [0009](../ADR/0009-ai-service-con-fastapi.md), [0010](../ADR/0010-amazon-bedrock-y-pgvector.md) |
| RF-32 | Similitud de código | Asistente IA | Stretch | [0009](../ADR/0009-ai-service-con-fastapi.md) |
| RF-35 | Dashboard profesor y admin | Reportes | MVP | [0001](../ADR/0001-cuatro-microservicios-y-ai-service.md) |
| RF-36 | Auditoría de cambios | Administración | MVP | [0001](../ADR/0001-cuatro-microservicios-y-ai-service.md) |
| RF-37 | Entregar un Dot o Byte | Mobile | MVP | [0003](../ADR/0003-guardar-enlaces-a-dot-y-byte.md), [0005](../ADR/0005-app-movil-con-pwa-y-capacitor.md) |

En los diagramas, el [C3 de submission-service](../C4/README.md) muestra los casos de uso de RF-12, RF-13, RF-17 y RF-37, y el C4 detalla el de RF-13 y RF-37.
