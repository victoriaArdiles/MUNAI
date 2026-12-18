# ADR-0007: Separar los datos con un esquema por servicio en una sola instancia

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: NFR-05, NFR-10

## Contexto

Los servicios no deben compartir tablas, para poder cambiar cada uno sin romper a los demás. El presupuesto alcanza para una sola instancia de RDS.

La carga es moderada: 500 usuarios registrados, 150 concurrentes y 2.000 entregas por semana. La meta de disponibilidad es del 99,5 % mensual, unas 3,6 h de caída al mes como máximo, y no se puede perder ninguna entrega confirmada.

## Decisión

Usaremos una instancia de PostgreSQL con un esquema por servicio: `academic`, `submission`, `grading`, `notification` y `ai`. Keycloak usa además su propio esquema, `keycloak` (ver ADR-0006).

- Cada servicio tiene su propio usuario de base de datos, con permisos solo sobre su esquema.
- Cada servicio tiene sus migraciones de Flyway.
- No hay joins ni claves foráneas entre esquemas.
- Los datos de otro servicio llegan por eventos (como proyecciones locales) o por su API.

## Alternativas consideradas

1. Una instancia por servicio — Da aislamiento total. Se descarta porque costaría unas 4 veces más, con 4 backups, para solo 500 usuarios.
2. Una base compartida sin separación — Se descarta porque cualquier servicio podría escribir en tablas ajenas y las migraciones chocarían.

## Consecuencias

Ventajas:

+ Una sola instancia que pagar y respaldar.

Desventajas:

- Un servicio puede afectar a los demás si acapara conexiones o CPU. Lo limitamos con un pool máximo de 10 conexiones por tarea.
- Si la instancia cae, caen todos los servicios (ver RPO y RTO en ADR-0008).

## Cuando revisar esta decision

→ Si un servicio necesita escalar su base de datos por separado o la carga se multiplica por 10.
