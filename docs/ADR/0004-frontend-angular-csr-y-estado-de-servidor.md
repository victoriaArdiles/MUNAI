# ADR-0004: Construir el frontend con Angular, CSR y estado de servidor cacheado

Fecha: 2026-12-16   ·   Estado: Aceptado
Decisores: Equipo de MUNAI
Valida: NFR-02, NFR-14, NFR-15

## Contexto

Necesitamos una sola base de código para web y móvil. Las metas son:

- LCP ≤ 2,5 s e INP ≤ 200 ms (NFR-02).
- La primera entrega en menos de 3 min.
- Soporte para las 2 últimas versiones de cada navegador.
- Respuestas de la API con p95 ≤ 300 ms, para 150 usuarios concurrentes.

Todas las pantallas son privadas, después del login. El núcleo común que fijaron los instructores usa Angular con TypeScript.

## Decisión

Usaremos Angular con CSR y estado de servidor cacheado:

- Framework: Angular con componentes standalone y TypeScript.
- Renderizado: CSR. La SPA se sirve desde S3 con CloudFront.
- Estado: TanStack Query para Angular como caché de los datos del servidor, y Signals para el estado local.
- Cliente HTTP: generado desde el OpenAPI de cada servicio.
- Acceso al backend: solo a través del API Gateway, sin BFF.
- Sesión: tokens en memoria, con Authorization Code + PKCE.

## Alternativas consideradas

1. React con Vite (nuestra Parte 1) — Se descarta porque el núcleo común fija Angular. Nuestros argumentos (shadcn/ui, TanStack Router) solo valían si ya habíamos elegido React.
2. SSR o SSG — Se descarta porque todas las pantallas son privadas: no hay SEO que ganar y exigiría un servidor Node más. SSG solo tendría sentido para una landing pública.
3. NgRx como estado global — Se descarta porque casi todo el estado es caché del servidor. NgRx añade código repetitivo, y Signals con TanStack Query ya lo cubren.
4. BFF — Se descarta porque web y móvil comparten el mismo código y las mismas necesidades. El gateway ya cubre rutas, JWT y CORS, y un BFF sería otro servicio que operar.

## Consecuencias

Ventajas:

+ `@angular/pwa` viene integrado y Capacitor es compatible.
+ El cliente generado evita que el frontend y el contrato se desalineen.

Desventajas:

- El equipo tiene que aprender Angular.

## Cuando revisar esta decision

→ Si Lighthouse no alcanza las metas de NFR-02 en los flujos críticos.
