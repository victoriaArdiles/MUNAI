# ADR-008 · IA responsable y límites de RAG

**Estado:** Aprobado

## Contexto

El asistente de IA tiene un alcance controlado: no podrá asignar notas y deberá trabajar con datos anonimizados.

## Alternativas

RAG con fuentes autorizadas, clasificación mediante reglas o aplazar el asistente hasta definir su alcance.

## Decisión

Mantener Flask como servicio independiente. Activar `/intent` y `/ask` cuando se delimite su alcance funcional; `/similar` queda como funcionalidad adicional (Stretch). Utilizar fuentes autorizadas y anonimizadas, sin integrar por código DOT o Byte.

## Consecuencias y validación

Las respuestas dependerán de las fuentes y del modelo. Si el asistente falla, los cursos y entregas deben seguir funcionando. Comprobar calidad de respuesta, privacidad y ausencia de calificaciones por IA (NFR-19).

## Condiciones que justificarían revisar la decisión

Cambios en el alcance autorizado, las fuentes de información, la privacidad o la calidad de las respuestas.
