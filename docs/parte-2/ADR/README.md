# ADR de la Parte 2 (propuesta)

Borrador para revisión del equipo. Todavía no reemplaza a los ADR de [`docs/ADR/`](../../ADR/). Cada ADR sigue la [plantilla del repo](../../ADR/plantilla.md), con una línea extra: los requisitos que valida.

## Obligatorios

| ADR | Estado | Qué decide |
|---|---|---|
| [ADR-0001](0001-cuatro-microservicios-y-ai-service.md) | Aceptado | Backend en 4 microservicios Spring Boot y un ai-service, cada uno con su esquema |
| [ADR-0002](0002-notificar-por-eventos-de-kafka.md) | Aceptado | Los avisos viajan por eventos de Kafka, con consumidores idempotentes y DLT |
| [ADR-0003](0003-guardar-enlaces-a-dot-y-byte.md) | Aceptado | Se guardan solo enlaces `https` a DOT y Byte, nunca archivos |
| [ADR-0004](0004-frontend-angular-csr-y-estado-de-servidor.md) | Aceptado | Frontend en Angular con CSR, TanStack Query y Signals, sin BFF |
| [ADR-0005](0005-app-movil-con-pwa-y-capacitor.md) | Aceptado | La app Android es la misma app Angular, como PWA y con Capacitor |
| [ADR-0006](0006-keycloak-como-proveedor-de-identidad.md) | Aceptado | Keycloak como proveedor de identidad, con PKCE y tres roles |
| [ADR-0007](0007-un-esquema-por-servicio-en-una-instancia.md) | Aceptado | Una instancia de PostgreSQL con un esquema por servicio |
| [ADR-0008](0008-postgresql-en-rds-con-jpa-flyway-y-pgvector.md) | Aceptado | PostgreSQL 16 en RDS con JPA, Flyway y pgvector |

## Zona libre

| ADR | Estado | Qué decide |
|---|---|---|
| [ADR-0009](0009-ai-service-con-fastapi.md) | Aceptado | El ai-service se construye con FastAPI |
| [ADR-0010](0010-amazon-bedrock-y-pgvector.md) | Aceptado | Amazon Bedrock como LLM y pgvector solo sobre texto de la plataforma (nunca contenido de DOT ni Byte), con datos anonimizados |
| [ADR-0011](0011-kafka-en-contenedor.md) | Aceptado | Kafka KRaft en un contenedor sobre EC2, no MSK Serverless |
| [ADR-0012](0012-api-gateway-con-spring-cloud-gateway.md) | Aceptado | API Gateway con Spring Cloud Gateway: JWT, rutas, límites y CORS (ADR opcional) |
