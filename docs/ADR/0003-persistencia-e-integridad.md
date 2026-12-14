# ADR-003 · Persistencia e integridad

**Estado:** Aprobado

## Contexto

Ninguna entrega confirmada debe perderse y la fecha debe ser la del servidor.

## Alternativas

Base relacional por servicio o esquema, base compartida sin separación o almacenamiento documental.

## Decisión

Utilizar una base relacional con datos separados por dominio, transacciones, claves de idempotencia y copias de seguridad.

## Consecuencias y validación

Los reportes necesitarán proyecciones de datos y no deberán escribir en otros dominios. Probar concurrencia, reintentos, restauración y reconciliación de registros (NFR-10).

## Condiciones que justificarían revisar la decisión

Incumplimiento de las garantías de integridad, recuperación o idempotencia.
