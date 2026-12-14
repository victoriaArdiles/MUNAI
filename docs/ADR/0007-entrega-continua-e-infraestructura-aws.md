# ADR-007 · Entrega continua e infraestructura AWS

**Estado:** Aprobado

## Contexto

El proyecto requiere Jenkins, Docker, staging e infraestructura como código (IaC).

## Alternativas

ECS/Fargate, Kubernetes gestionado o VMs con contenedores.

## Decisión

Seleccionar la alternativa de AWS que cumpla las metas de capacidad y presupuesto con el menor esfuerzo de mantenimiento. Usar IaC, ambientes separados, imágenes inmutables, secretos externos y reversión de despliegues.

## Consecuencias y validación

El coste dependerá del uso de AWS y será necesario monitorear los servicios. Probar despliegue, reversión y carga frente a NFR-01/03/05/06.

## Condiciones que justificarían revisar la decisión

Cambios en la capacidad requerida, presupuesto o necesidades de operación y despliegue.
