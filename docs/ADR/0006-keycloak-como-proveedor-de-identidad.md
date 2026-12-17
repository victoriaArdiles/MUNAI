# ADR-0006: Usar Keycloak como proveedor de identidad

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: RF-01, RF-02, RF-03, NFR-09

## Contexto

RF-01 exige login con email y contraseña y recuperación de acceso. RF-02 exige roles por programa, y NFR-09 que nadie vea notas ajenas. Hay 500 usuarios, que se cargan por CSV (RF-03).

El MVP tiene tres roles: administrador, profesor y estudiante. El mentor queda fuera del MVP; lo decidió el equipo.

Los instructores pidieron el mismo proveedor en local y en AWS, y descartaron Google directo porque incumple RF-01.

## Decisión

Usaremos Keycloak:

- Un realm propio, con Authorization Code + PKCE para web y Capacitor.
- Tres roles en el realm: administrador, profesor y estudiante.
- El JWT lleva los roles del usuario.
- Los roles globales del JWT solo identifican el tipo de usuario. La pertenencia y el rol por programa de RF-02 salen de las inscripciones vigentes administradas por `academic-service`; el servicio verifica además el `programId` concreto.
- El gateway valida la firma con el JWKS de Keycloak.
- Cada servicio comprueba el permiso sobre el objeto concreto (curso o programa).
- Corre con Docker Compose en local y como una tarea de ECS en AWS, con su propio esquema en RDS.
- Envía los correos de recuperación por SES.

## Alternativas consideradas

1. Amazon Cognito — Es gestionado y no hay servidor que operar. Se descarta porque no corre igual en local, y personalizar los flujos de recuperación y roles exige Lambdas. Además nos ata a AWS.
2. Google como OIDC (nuestra Parte 1) — Se descarta porque no hay email y contraseña propios (incumple RF-01) y no todos los usuarios tienen cuenta de Google.
3. Autenticación propia con Spring Security — Se descarta por el riesgo de seguridad de implementar nosotros el hashing, la recuperación y las sesiones.

## Consecuencias

Ventajas:

+ Funciona igual en local y en AWS.
+ Trae la recuperación de cuenta y la importación de usuarios.

Desventajas:

- Hay que operarlo y actualizarlo: una tarea de ECS más y un esquema más.

## Cuando revisar esta decision

→ Si operar Keycloak cuesta más que su valor, o si el programa exige otro proveedor.
