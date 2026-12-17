# ADR-0008: Usar PostgreSQL en Amazon RDS con JPA, Flyway y pgvector

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: NFR-05, NFR-10, RF-30

## Contexto

Los datos son relacionales: cursos, inscripciones, entregas y notas. El outbox exige guardar la entrega y su evento en la misma transacción.

Las metas son:

- Cero entregas confirmadas perdidas, con la hora del servidor como hora oficial (NFR-10).
- Disponibilidad del 99,5 % mensual, unas 3,6 h de caída al mes como máximo (NFR-05).

El asistente necesita búsqueda vectorial para `/ask`.

## Decisión

Usaremos PostgreSQL 16 en Amazon RDS:

- Una instancia pequeña (`db.t4g.small`) en una sola zona.
- Backups automáticos de 7 días con restauración a un punto en el tiempo: RPO ≤ 5 min y RTO ≤ 1 h.
- JPA con Hibernate y migraciones con Flyway.
- pgvector en el esquema `ai` para los embeddings.

## Alternativas consideradas

1. MySQL o Aurora MySQL — Se descarta porque no tiene pgvector, así que necesitaríamos otra base vectorial. Aurora además es más cara.
2. DynamoDB o MongoDB — Se descarta porque la transacción entre la entrega y el outbox es más difícil y el libro de notas necesita consultas relacionales.
3. Una base vectorial aparte (OpenSearch o Pinecone) — Se descarta porque sería otro servicio que pagar, para un corpus pequeño.
4. RDS en varias zonas (Multi-AZ) — Se descarta en el MVP porque duplica el costo y el 99,5 % admite 3,6 h de caída al mes. Se activa si la medición no cumple NFR-05.

## Consecuencias

Ventajas:

+ Un solo motor de base de datos para todo, incluidos los vectores.

Desventajas:

- Al usar una sola zona, una falla de la zona implica restaurar el backup (RTO de 1 h).
- El borrado bajo pedido (NFR-09) se aplica a los datos operativos. Los backups conservan esos datos hasta 7 días, y después desaparecen solos por la retención.

## Cuando revisar esta decision

→ Si la disponibilidad medida queda por debajo del 99,5 % o el corpus vectorial supera el millón de vectores.
