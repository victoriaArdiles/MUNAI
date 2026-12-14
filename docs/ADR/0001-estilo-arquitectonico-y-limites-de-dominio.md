# ADR-001 · Estilo arquitectónico y límites de dominio

**Estado:** Aprobado

## Contexto

Frobit requiere microservicios Spring Boot para una carga moderada.

## Alternativas

Servicios pequeños, servicios agrupados por dominio o monolito modular (si el instructor lo permite).

## Decisión

Agrupar los microservicios por dominio y aplicar DDD estratégico para delimitar responsabilidades. Usar arquitectura hexagonal en los servicios con reglas de negocio complejas (cursos, entregas y notas); evitar capas innecesarias en los demás.

## Consecuencias y validación

Los límites de dominio y los puertos/adaptadores facilitan las pruebas y el cambio de infraestructura, pero aumentan el trabajo de coordinación. Revisar C2/C3 y comprobar NFR-03 como parte de la validación del diseño aprobado.

## Condiciones que justificarían revisar la decisión

Cambios en los límites de dominio o incumplimiento de los objetivos de NFR-03.
