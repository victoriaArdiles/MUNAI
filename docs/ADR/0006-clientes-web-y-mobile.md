# ADR-006 · Clientes web y mobile

**Estado:** Aprobado

## Contexto

Se puede elegir Angular o React, utilizando Capacitor para la aplicación móvil.

## Alternativas

Angular + Capacitor o React + Capacitor; app nativa independiente.

## Decisión

Reutilizar componentes y contratos entre web y móvil. Elegir Angular o React según la experiencia del equipo y una prueba de concepto.

## Consecuencias y validación

Habrá que resolver la compatibilidad con Android, el inicio de sesión y la recepción de enlaces compartidos. Probar estas funciones, accesibilidad y tiempo de primera entrega (NFR-02/14/15).

## Condiciones que justificarían revisar la decisión

Incumplimiento de los requisitos de compatibilidad, accesibilidad o reutilización entre clientes.
