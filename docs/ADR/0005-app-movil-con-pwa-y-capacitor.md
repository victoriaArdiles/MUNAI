# ADR-0005: Empaquetar la app móvil con PWA y Capacitor

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: RF-27, RF-37, NFR-14, NFR-15

## Contexto

Desde Android, el estudiante comparte un enlace de DOT o Byte con la app y confirma la entrega (RF-37). La confirmación debe tener p95 ≤ 800 ms. Necesitamos Android 10 o superior y push con FCM en menos de 1 min, sin una segunda base de código.

## Decisión

Usaremos la misma app Angular, como PWA y empaquetada con Capacitor:

- Se empaqueta con Capacitor para Android, con `minSdk` 29 (Android 10).
- Es PWA con service worker, para poder instalarla desde el navegador y cachear la interfaz.
- Usa plugins para push (FCM), para recibir enlaces compartidos (intent de Android) y para abrir DOT y Byte.
- Hace el login con PKCE en el navegador del sistema y vuelve a la app por deep link.
- No guarda notas ni otros datos sensibles en el almacenamiento local.

## Alternativas consideradas

1. App nativa en Kotlin — Se descarta porque sería una segunda base de código que el equipo no puede mantener en el plazo.
2. Solo PWA — Se descarta porque recibir enlaces compartidos (Web Share Target) solo funciona con la PWA instalada desde Chrome. Capacitor da un intent de compartir nativo y push FCM fiable.
3. React Native o Flutter — Se descarta porque son otro framework y no reutilizan el código de Angular.

## Consecuencias

Ventajas:

+ Un solo código para web y Android.

Desventajas:

- Los plugins de Capacitor pueden dar problemas de compatibilidad.
- Hace falta un paso de build de Android en el pipeline.

## Cuando revisar esta decision

→ Si algún plugin crítico (compartir o push) no funciona en Android 10.
