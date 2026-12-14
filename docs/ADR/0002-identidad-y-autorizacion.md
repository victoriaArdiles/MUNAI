# ADR-002 · Identidad y autorización

**Estado:** Aprobado

## Contexto

El acceso se realizará mediante OIDC. Hay tres roles y las notas deben mantenerse privadas.

## Alternativas

Proveedor OIDC gestionado o propio; permisos por rol global o por rol y relación con el curso.

## Decisión

Utilizar Google como proveedor OIDC, con el flujo Authorization Code con PKCE en los clientes y comprobar los permisos de cada operación en el servidor.

## Consecuencias y validación

Dependemos del proveedor de identidad y de aplicar las mismas reglas de acceso en todos los servicios. Probar accesos no autorizados, revocación y recuperación de cuentas (RF-01/02, NFR-09).

## Condiciones que justificarían revisar la decisión

Cambios en el proveedor de identidad o incumplimiento de los requisitos de autorización y privacidad.
