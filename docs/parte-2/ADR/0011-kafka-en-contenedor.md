# ADR-0011: Correr Kafka en un contenedor y no en MSK Serverless

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: NFR-07, NFR-10

## Contexto

El volumen de eventos es bajo: con 50 entregas por minuto en el pico, del orden de cientos de eventos por minuto. Los avisos in-app deben llegar en menos de 5 s (NFR-07) y no se puede perder ninguna entrega confirmada (NFR-10).

El presupuesto de AWS es limitado. Los instructores dejaron a cada equipo elegir entre MSK Serverless y Kafka en contenedor según su presupuesto.

## Decisión

Usaremos un broker de Kafka en modo KRaft:

- En local corre en Docker Compose.
- En AWS corre en ECS sobre una instancia EC2 con un volumen EBS persistente, con 7 días de retención.

## Alternativas consideradas

1. MSK Serverless — Es gestionado y escala solo. Se descarta por costo: cobra por hora de clúster y por partición aunque no haya tráfico (hay que confirmar el precio actual).
2. Kafka en Fargate sin volumen — Se descarta porque el disco de Fargate es efímero: si la tarea se reinicia, se pierden los eventos aún no consumidos.

## Consecuencias

Ventajas:

+ Cuesta lo que una instancia pequeña.
+ Es igual en local y en AWS.

Desventajas:

- Un solo broker es un punto único de falla. El outbox lo mitiga: los eventos quedan en la base de datos hasta que se publican.
- Hay que operarlo nosotros.

## Cuando revisar esta decision

→ Si el presupuesto alcanza para MSK o si se necesita alta disponibilidad de Kafka.
