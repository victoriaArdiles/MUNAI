# ADR-0009: Construir el ai-service con FastAPI

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: RF-30, RF-31, RF-32

## Contexto

El ai-service expone `/intent`, `/ask` y `/similar`. Casi todo su trabajo es esperar al LLM. Necesita un contrato OpenAPI, como los demás servicios, y los servicios Java lo llaman con Resilience4j y timeouts.

## Decisión

Usaremos FastAPI con Pydantic y Uvicorn:

- El OpenAPI se genera automáticamente.
- Llama de forma asíncrona a Bedrock (ver ADR-0010).
- Indexa en pgvector solo texto de la plataforma, nunca contenido de DOT ni Byte (ver ADR-0010):
  - consume `MaterialPublished` y `AssignmentPublished` desde Kafka, con la ficha y el resumen de cada material y tarea;
  - expone `/index` para que `academic-service` y `grading-service` le envíen por REST el curso y su calendario, los avisos, los hilos respondidos y las rúbricas.
- Publica `QuestionRouted` cuando deriva una duda al profesor.

## Alternativas consideradas

1. Flask (nuestra Parte 1) — Se descarta porque es síncrono por defecto, y la validación y el OpenAPI necesitan extensiones aparte.
2. Django — Se descarta porque trae ORM, administración y plantillas que no usaríamos.

## Consecuencias

Ventajas:

+ La validación de entrada y la documentación de la API vienen incluidas.

Desventajas:

- Es un segundo lenguaje que mantener en el pipeline.

## Cuando revisar esta decision

→ Si el núcleo común cambia de lenguaje para la IA.
