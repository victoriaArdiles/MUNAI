# Diagramas C4 de la Parte 2 (propuesta)

Borrador para revisión del equipo. Todavía no reemplaza a los diagramas de [`docs/C4/`](../C4/). Coinciden con los ADR de [`docs/ADR-propuesta-parte2/`](../ADR-propuesta-parte2/README.md): lo que decide un ADR se ve en algún diagrama, y cada tecnología dibujada sale de un ADR o del núcleo común que fijaron los instructores.

El sistema aparece como «Plataforma académica» en todos los niveles.

## Diagramas

### C1 · Contexto

Quién usa el sistema y con qué sistemas externos habla. Aparecen los cuatro roles. El mentor va con borde punteado porque queda fuera del MVP (lo decidió el equipo); no aparece en los demás niveles.

![C1 · Contexto](01-c1-contexto.png)

### C2 · Contenedores

Clientes, API Gateway, los 4 servicios Spring Boot, `ai-service`, Kafka y PostgreSQL en RDS, dentro del límite del sistema. Los externos van en los bordes. Kafka es una banda con una sola flecha por servicio; la tabla del pie dice qué publica y qué consume cada uno. La base de datos tiene una sola flecha desde el grupo de servicios porque cada servicio usa solo su esquema. Las flechas que salen del centro de un recuadro valen para todo el grupo: las dos apps inician sesión en Keycloak y llaman al gateway, y el gateway enruta a todos los servicios. `ai-service` va encima de los demás servicios porque lo llaman `academic-service`, `submission-service` y `grading-service`.

![C2 · Contenedores](02-c2-contenedores.png)

### C3 · Componentes de submission-service

Los componentes de `submission-service` por capas de la arquitectura hexagonal: adaptadores de entrada, seguridad y casos de uso, dominio y adaptadores de salida. El API Gateway, `grading-service`, Kafka, PostgreSQL en RDS y `ai-service` son contenedores del mismo sistema, fuera del límite del servicio. DOT y Byte quedan fuera del sistema, con línea punteada.

![C3 · Componentes de submission-service](03-c3-componentes-submission-service.png)

### C4 · Código: entregar un enlace

Diagrama de clases UML del caso de uso `SubmitLink` (RF-13, RF-37), con atributos, métodos y relaciones: realización, composición, asociación con multiplicidad y dependencia. Cada paquete es una capa: `adapter.in.web`, `application`, `adapter.out`, `domain` y `domain.event`.

![C4 · Código: entregar un enlace](04-c4-codigo-entregar-enlace.png)

Cada diagrama tiene también su versión `.svg` en esta carpeta.

## Leyenda común

| Forma o color | Significa |
|---|---|
| Azul claro | Persona |
| Verde | Nuestro sistema, un contenedor nuestro o un componente |
| Gris | Sistema externo |
| Ámbar | Datos (cilindro) o bus de eventos (doble borde) |
| Recuadro verde | Límite del sistema o del contenedor |
| Línea continua | Llamada; la etiqueta dice el protocolo (HTTPS, REST, gRPC, Kafka, WSS/STOMP, OIDC, JDBC) |
| Línea punteada | Solo enlace a DOT y Byte, sin integración por código. En el C4, dependencia o realización UML |
| Borde punteado | Elemento opcional, fuera del MVP (solo el mentor, en el C1) |

## ADR y dónde se ve cada uno

| ADR | Dónde se ve |
|---|---|
| [ADR-0001](../ADR-propuesta-parte2/0001-cuatro-microservicios-y-ai-service.md) · 4 microservicios y un ai-service | C2: los 5 servicios con su responsabilidad, sin servicio de reportes; el dashboard con CQRS está en `grading-service`; auditoría propia y outbox. C3: arquitectura hexagonal y hora del servidor (`ServerClock`) |
| [ADR-0002](../ADR-propuesta-parte2/0002-notificar-por-eventos-de-kafka.md) · Avisos por Kafka | C2: Kafka con los eventos, `notification-service` consume y entrega por STOMP, SES y FCM; consumidor idempotente y DLT. C3: `EnrollmentEventConsumer`, `OutboxWriter` y `OutboxRelay` |
| [ADR-0003](../ADR-propuesta-parte2/0003-guardar-enlaces-a-dot-y-byte.md) · Enlaces a DOT y Byte | C1, C2 y C3: DOT y Byte con línea punteada. C3: el dominio solo valida `https` y el dominio del enlace. C4: `ExternalLink.of` y `LinkKind`. C2: foto de perfil en S3 como única excepción |
| [ADR-0004](../ADR-propuesta-parte2/0004-frontend-angular-csr-y-estado-de-servidor.md) · Angular con CSR | C2: Web SPA con Angular y TypeScript en S3 + CloudFront, CSR, TanStack Query y Signals, sin BFF y solo a través del API Gateway |
| [ADR-0005](../ADR-propuesta-parte2/0005-app-movil-con-pwa-y-capacitor.md) · PWA y Capacitor | C2: App Android con Angular PWA y Capacitor (Android 10+), recibe enlaces compartidos y push de Firebase Cloud Messaging |
| [ADR-0006](../ADR-propuesta-parte2/0006-keycloak-como-proveedor-de-identidad.md) · Keycloak | C1: Keycloak con OIDC + PKCE y tres roles en el MVP. C2: los clientes inician sesión con OIDC + PKCE y el gateway valida con el JWKS; esquema `keycloak`. C3: `AccessPolicy` comprueba rol e inscripción |
| [ADR-0007](../ADR-propuesta-parte2/0007-un-esquema-por-servicio-en-una-instancia.md) · Un esquema por servicio | C2: PostgreSQL en RDS, una instancia con un esquema por servicio. C3: `submission-service` usa solo el esquema `submission` |
| [ADR-0008](../ADR-propuesta-parte2/0008-postgresql-en-rds-con-jpa-flyway-y-pgvector.md) · PostgreSQL en RDS | C2: PostgreSQL 16 con JPA y Flyway, pgvector en el esquema `ai`. C3: `SubmissionJpaAdapter` y `OutboxWriter` en la misma transacción |
| [ADR-0009](../ADR-propuesta-parte2/0009-ai-service-con-fastapi.md) · ai-service con FastAPI | C2: `ai-service` con Python y FastAPI; los servicios Java lo llaman con Resilience4j; `academic-service` y `grading-service` le envían texto a `/index`; consume `MaterialPublished` y `AssignmentPublished`, y publica `QuestionRouted`. C3: `AiServiceClient` |
| [ADR-0010](../ADR-propuesta-parte2/0010-amazon-bedrock-y-pgvector.md) · Bedrock y pgvector | C1 y C2: Amazon Bedrock como LLM, solo con datos anonimizados. C2: indexación en pgvector solo del texto de la plataforma, nunca del contenido de DOT ni Byte |
| [ADR-0011](../ADR-propuesta-parte2/0011-kafka-en-contenedor.md) · Kafka en contenedor | C2: Kafka KRaft en ECS sobre EC2 con EBS y 7 días de retención |
| [ADR-0012](../ADR-propuesta-parte2/0012-api-gateway-con-spring-cloud-gateway.md) · Spring Cloud Gateway | C2: API Gateway con Spring Cloud Gateway en ECS tras un ALB; valida el JWT, enruta `/api/v1/**` y `/ws`, limita peticiones, aplica CORS y propaga el correlation id. C3: el gateway es un contenedor del mismo sistema |

Tres elementos del C2 y del C3 vienen del núcleo común que fijaron los instructores y todavía no tienen ADR propio: la llamada gRPC `ValidateSubmission` de `grading-service` a `submission-service`, los avisos en tiempo real por WSS/STOMP a través del gateway y el patrón outbox.

## Eventos en Kafka

| Evento | Publica | Consumen |
|---|---|---|
| `EnrollmentCreated` | `academic-service` | `submission-service`, `grading-service`, `notification-service` |
| `MaterialPublished` | `academic-service` | `notification-service`, `ai-service` (indexa los materiales) |
| `AssignmentPublished` | `submission-service` (outbox) | `grading-service`, `notification-service`, `ai-service` (indexa la ficha de la tarea) |
| `SubmissionCreated` | `submission-service` (outbox) | `grading-service` (bandeja y dashboard), `notification-service` |
| `SubmissionGraded` | `grading-service` (outbox) | `notification-service` |
| `GradesPublished` | `grading-service` (outbox) | `notification-service` |
| `QuestionRouted` | `ai-service` | `notification-service` |
