# ADR-0003: Guardar enlaces a DOT y Byte, no archivos

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: RF-09, RF-10, RF-13, RF-18, RF-37, NFR-04

## Contexto

Los materiales, videos y entregas viven en Business Media (DOT y Byte). Alojar 2.000 entregas por semana, con videos, exigiría almacenamiento, antivirus y gestión de datos personales. NFR-04 pide cero archivos académicos guardados.

Los instructores fijaron que el sistema solo guarda y abre enlaces, sin integración por API en el MVP.

## Decisión

Usaremos solo enlaces:

- Se guarda la URL y sus datos básicos: tipo (DOT o Byte), título y fecha de registro.
- Materiales y tareas tienen además un campo «Resumen» opcional, de hasta 500 caracteres, que escribe el profesor en la plataforma. Es texto propio, no contenido de DOT ni Byte, y alimenta al asistente (ver ADR-0010).
- Se valida que use `https` y que el dominio esté en la lista permitida de Business Media.
- El cliente abre el enlace. El servidor nunca lo descarga.
- Excepción: la foto de perfil (RF-04) va a S3, porque no es contenido académico.

## Alternativas consideradas

1. Alojar archivos en S3 — Se descarta porque incumple NFR-04 y la consigna de los instructores, y añade costo de almacenamiento y revisión antivirus.
2. Integrarse por API con DOT y Byte — Se descarta porque la consigna la prohíbe en el MVP y no hay una API acordada.
3. Aceptar cualquier URL (GitHub, Drive…) — Se descarta porque solo valen DOT y Byte; lo decidió el equipo.

## Consecuencias

Ventajas:

+ No se guarda ni un byte de contenido académico.

Desventajas:

- Dependemos de los permisos de Business Media y de que los enlaces sigan vigentes.
- No podemos comprobar si el contenido cambió después del plazo. Lo mitigamos con la hora del servidor y las versiones de cada entrega.

## Cuando revisar esta decision

→ Si Business Media cambia sus dominios o sus permisos de acceso.
