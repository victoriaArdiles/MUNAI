# ADR-005 · Contenido externo DOT y Byte

**Estado:** Aprobado

## Contexto

Frobit no debe alojar archivos ni integrarse por código con DOT o Byte.

## Alternativas

Guardar enlaces, integrar mediante API o almacenar los archivos. Las dos últimas quedan fuera del MVP.

## Decisión

Guardar la URL y sus metadatos básicos, validar el esquema y dominio permitido y abrir el recurso sin descargarlo desde el servidor.

## Consecuencias y validación

El acceso dependerá de los permisos externos y de que los enlaces sigan vigentes. Confirmar cuentas Business Media y permisos; comprobar los enlaces y que no se almacenan archivos (RF-09/10/13, NFR-04).

## Condiciones que justificarían revisar la decisión

Cambios en los permisos, disponibilidad o condiciones de acceso a DOT y Byte.
