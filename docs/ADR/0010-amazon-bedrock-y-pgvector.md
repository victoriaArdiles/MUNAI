# ADR-0010: Usar Amazon Bedrock como LLM y pgvector sobre el texto de la plataforma

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: RF-30, RF-31, RF-23, RF-24, NFR-04, NFR-19

## Contexto

El asistente responde dudas del curso con fuentes autorizadas (RF-30) y las deriva a quien corresponde (RF-31). Nunca pone notas y solo recibe datos anonimizados (NFR-19). Trabajamos con datos de estudiantes y con presupuesto limitado.

Los instructores fijaron pgvector para los embeddings de `/ask`, pero también dijeron que no hay acceso al contenido de DOT ni de Byte. Los materiales y las tareas viven allí, así que el asistente no puede leerlos. Lo que sí está en la plataforma es el texto que escriben los usuarios: fichas de tareas y materiales, rúbricas, calendario, avisos e hilos.

## Decisión

Usaremos Amazon Bedrock, en la misma cuenta y región que el resto:

- Un modelo de texto económico para `/intent` y `/ask`, y un modelo de embeddings de Bedrock. Hay que confirmar qué modelos y precios hay en la región.
- Los vectores se guardan en pgvector (ver ADR-0008).

Corpus: solo texto escrito en la plataforma, nunca el contenido de DOT ni de Byte.

| Fuente | Qué se indexa | Cómo llega al ai-service |
|---|---|---|
| Tareas (RF-12) | Título, fecha límite, si acepta entregas tardías, tipo de entrega y resumen | Evento `AssignmentPublished` |
| Materiales (RF-09, RF-10) | Título, tipo, fecha, enlace y resumen | Evento `MaterialPublished` |
| Rúbricas (RF-12, RF-19) | Criterios, pesos y descripción de cada nivel | REST `/index` desde `grading-service` |
| Curso y calendario (RF-05, RF-07) | Nombre, descripción, módulos y checkpoints | REST `/index` desde `academic-service` |
| Avisos (RF-23) | Texto del aviso del profesor | REST `/index` desde `academic-service` |
| Hilos respondidos (RF-24) | La pregunta y la respuesta del profesor, como pregunta frecuente | REST `/index` desde `academic-service` |

- El resumen es un campo opcional de hasta 500 caracteres que el profesor escribe al registrar un material o una tarea (ver ADR-0003).
- Cada fragmento se guarda con el id de su origen. Si el origen cambia, el servicio dueño lo reenvía y el fragmento se reemplaza.
- Cada fragmento lleva el curso al que pertenece. `/ask` solo busca en los cursos del usuario que pregunta.

Cómo responde:

- `/intent` clasifica la duda: organización del curso (qué, cuándo, dónde, cómo se evalúa) o contenido del tema.
- Si es de organización, `/ask` busca en pgvector y responde citando la fuente, con su fecha y su enlace.
- Si es de contenido, o la confianza es baja, responde que no lo sabe, da el enlace al DOT o Byte que corresponde y deriva la duda al profesor (`QuestionRouted`).

Política de datos:

- Antes de indexar o de llamar al modelo, se cambian los nombres, correos e identificadores de las personas por marcadores.
- De los hilos solo se indexan la pregunta y la respuesta del profesor, sin el nombre de quien preguntó.
- No se envían ni notas ni entregas.
- No se guardan los prompts en los logs.

## Alternativas consideradas

1. Indexar el contenido de DOT y Byte — Se descarta porque los instructores dijeron que no hay acceso a ese contenido, y la consigna prohíbe integrarse por código con DOT y Byte.
2. Sin RAG: solo clasificar y derivar — Se descarta porque los instructores fijaron pgvector para `/ask` y RF-30 pide responder preguntas, no solo derivarlas.
3. Que el profesor pegue la transcripción de un Byte — Queda fuera por ahora: es contenido de Business Media aunque lo pegue una persona. Se reconsidera solo si los instructores lo aprueban.
4. OpenAI o Anthropic por API directa — Se descarta porque los datos saldrían de AWS hacia otro proveedor, con otra factura y otra clave que proteger.
5. Un modelo propio en Fargate (por ejemplo, Llama) — Se descarta porque Fargate no tiene GPU: la latencia sería alta y el costo también.
6. OpenSearch como almacén vectorial — Se descarta porque sería otro servicio que pagar, para un corpus pequeño.

## Consecuencias

Ventajas:

+ Los datos no salen de AWS y los permisos se gestionan con IAM.
+ No se toca el contenido de DOT ni de Byte (NFR-04).
+ El corpus es pequeño y controlado: cada fragmento tiene un dueño y un curso.

Desventajas:

- El asistente no explica el contenido de los temas; solo orienta y deriva.
- La calidad depende de que el profesor escriba resúmenes y descripciones.
- Si un servicio no reenvía un cambio, el asistente puede citar una ficha desactualizada. Por eso cada respuesta muestra la fecha de su fuente.
- Dependemos de qué modelos ofrece la región.
- Hay que confirmar por escrito, en la documentación de AWS, que Bedrock no usa los prompts para entrenar.

## Cuando revisar esta decision

→ Si los instructores dan acceso al contenido de DOT o Byte, si la calidad de las respuestas no alcanza la meta o si el costo por pregunta supera el presupuesto.
