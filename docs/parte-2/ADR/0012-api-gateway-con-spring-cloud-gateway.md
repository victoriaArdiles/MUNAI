# ADR-0012: Implementar el API Gateway con Spring Cloud Gateway

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: NFR-01, NFR-06, NFR-09

## Contexto

Todo el tráfico de web y móvil entra por un único punto. Ese punto debe enrutar, validar el JWT, limitar peticiones, aplicar CORS y pasar el WebSocket/STOMP a `notification-service`. Debe funcionar igual en local y en AWS.

Las metas que afectan al gateway son:

- 150 usuarios concurrentes.
- API con p95 ≤ 300 ms (NFR-01).
- Menos del 1 % de errores 5xx por servicio (NFR-06).
- Nadie ve notas ajenas (NFR-09).

## Decisión

Usaremos Spring Cloud Gateway en ECS, detrás de un balanceador de carga (ALB):

- Valida el JWT con el JWKS de Keycloak (ver ADR-0006).
- Enruta `/api/v1/**` a cada servicio y `/ws` a `notification-service`.
- Limita a 100 peticiones por minuto por usuario, en memoria en cada tarea.
- Solo acepta CORS desde el dominio de CloudFront.
- Propaga el correlation id.

## Alternativas consideradas

1. AWS API Gateway (HTTP API) — Es gestionado y trae JWT y límites. Se descarta porque no corre igual en local, y su WebSocket API es otro modelo que no pasa STOMP de forma transparente.
2. Kong — Se descarta porque es otra tecnología que configurar y operar, sin ventaja para 150 concurrentes.

## Consecuencias

Ventajas:

+ Es el mismo stack Spring que el resto.

Desventajas:

- Con 3 tareas, el límite real por usuario es hasta 3 veces el configurado. Si hace falta un límite global, se añade Redis.

## Cuando revisar esta decision

→ Si el límite de peticiones necesita ser exacto o el gateway pasa a ser el cuello de botella.
