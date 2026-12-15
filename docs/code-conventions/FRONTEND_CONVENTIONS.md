# Convenciones del frontend

Reglas para escribir el frontend del proyecto: la web y la app de Android, con una sola base de código.

**Estado:** propuesta del responsable del frontend. Se aprueba en la reunión de equipo. Mientras tanto, es la referencia.

**Framework:** Angular con TypeScript, como fijaron los instructores. El [ADR-0006](../ADR/0006-clientes-web-y-mobile.md) recoge la decisión sobre los clientes web y móvil.

## 1. Stack

| Área | Usamos |
|---|---|
| Interfaz | Angular con TypeScript estricto: componentes standalone, Signals y sin zone.js (zoneless) |
| Renderizado | CSR: todo se dibuja en el navegador. Sin SSR. SSG solo si hay una landing pública |
| Build y servidor de desarrollo | Angular CLI, como aplicación de una sola página (SPA) |
| Gestor de paquetes y scripts | npm |
| Rutas | Angular Router, con carga diferida por funcionalidad |
| Datos del servidor | TanStack Query para Angular (`@tanstack/angular-query-experimental`) |
| Llamadas a la API | `HttpClient` con un cliente generado desde el contrato de la API (OpenAPI Generator, `typescript-angular`) |
| Formularios | Reactive Forms tipados |
| Validación de lo que llega de fuera | Zod |
| Estado compartido entre pantallas | Servicios con `signal()` |
| Estilos y componentes | Tailwind CSS v4, Spartan UI y Angular CDK; una sola librería de iconos. Reglas en [STYLE_CONVENTIONS.md](STYLE_CONVENTIONS.md) |
| Tablas grandes | Componente de tabla de Spartan UI; si no alcanza, TanStack Table para Angular |
| Inicio de sesión | `oidc-client-ts`, envuelto en un `AuthService` |
| Entregas sin conexión | IndexedDB (la base de datos del navegador) con `idb` |
| Móvil | PWA (web que se instala como app) con `@angular/service-worker` y app de Android con Capacitor, las dos desde el inicio y con el mismo build. Android 10 o superior |
| Notificaciones push | Firebase Cloud Messaging (FCM), el canal que usa el servicio de notificaciones |
| Tests | Vitest con el runner de Angular CLI, Angular Testing Library, MSW, Playwright y axe |
| Errores en producción | Un `LoggerService` propio; destino Sentry, por confirmar |

La prueba de concepto confirma cinco cosas: que el adaptador de TanStack Query para Angular funciona con la versión de Angular elegida; que la app de Capacitor recibe enlaces compartidos y notificaciones push en Android; que el inicio de sesión funciona en la web, en la PWA y en la app; que el cliente generado convive con TanStack Query; y que la app entra en el límite de 200 KB. Si algo falla, se cambia esta tabla.

Mientras el adaptador de TanStack Query lleve `experimental` en el nombre, su versión se fija exacta en `package.json` (sin `^`) y se actualiza a mano, leyendo sus cambios.

## 2. Reglas que no se negocian

Un PR que rompa una de estas reglas no se aprueba.

1. **La interfaz oculta, el servidor decide.** Esconder un botón no es un permiso. Toda acción se valida en la API.
2. **Nada privado queda guardado en el navegador.** Privado es todo lo del usuario: tokens, notas, entregas, material y datos de cursos. No va a localStorage, sessionStorage, IndexedDB ni a la caché del service worker. La memoria de la app sí se puede usar, porque se borra al recargar. **Dos excepciones:** las entregas hechas sin conexión (sección 9) y los datos temporales del inicio de sesión (sección 8).
3. **La hora oficial es la del servidor.** El reloj del dispositivo nunca decide si una entrega llegó tarde.
4. **Solo enlaces, nunca archivos.** El material y las entregas son enlaces a DOT o Byte. No hay campos para subir archivos.
5. **La IA no califica.** Ninguna pantalla muestra una nota generada por el asistente.

## 3. Idioma y nombres

**Idioma:**

- El código va en inglés: variables, funciones, tipos, archivos y rutas de la app.
- Los textos de la interfaz, los nombres de los tests, la documentación y los commits van en español.
- La interfaz es solo en español. Los textos se escriben directamente en las plantillas.
- Las rutas de la API las define el backend; el frontend las usa tal cual.
- El nombre del producto todavía no se anuncia: solo aparece en la constante `APP_NAME` de `src/app/config.ts`.

**Glosario.** Cada término tiene una sola traducción:

| Interfaz | Código |
|---|---|
| Programa | program |
| Módulo | module |
| Curso | course |
| Actividad | activity |
| Entrega | submission |
| Nota | grade |
| Rúbrica | rubric |
| Criterio (de una rúbrica) | criterion |
| Plazo | due date |
| Enlace | link |
| Estudiante | student |
| Profesor | teacher |
| Aviso | notification |
| Hilo | thread |
| Inscripción | enrollment |
| Equipo (de estudiantes) | team |

**Nombres en el código.** Se sigue la guía de estilo oficial de Angular: los archivos no llevan el sufijo `.component` ni `.service`.

| Qué | Convención | Ejemplo |
|---|---|---|
| Archivos y carpetas | kebab-case | `submission-card.ts`, `course-activities/` |
| Componentes | Clase en PascalCase; plantilla aparte si pasa de unas 15 líneas | `SubmissionCard` en `submission-card.ts` y `submission-card.html` |
| Selectores de componente | prefijo `app-` y kebab-case | `app-submission-card` |
| Servicios | Clase en PascalCase que dice qué hace | `SubmissionApi` en `submission-api.ts` |
| Consultas de TanStack Query | `inject` + qué se pide, en `api/` | `injectCourseActivities` |
| Funciones y variables | camelCase; las funciones empiezan con verbo | `formatDueDate` |
| Booleanos | prefijo `is`, `has`, `can` o `should` | `canGrade` |
| Constantes con valor fijo | SCREAMING_SNAKE_CASE | `MAX_LINK_LENGTH` |
| Tipos | PascalCase, sin prefijo `I` | `Submission` |
| Archivos de rutas | `<funcionalidad>.routes.ts` | `submissions.routes.ts` |
| Tests | nombre del archivo + `.spec.ts` | `submission-card.spec.ts` |
| Rutas de la app | inglés, kebab-case, plural | `/courses/42/activities` |

## 4. Estructura de carpetas

El código se organiza por funcionalidad (cursos, entregas, notas…), no por tipo de archivo.

```
frontend/
├── public/                      # manifest e iconos
├── src/
│   ├── app/
│   │   ├── features/            # una carpeta por funcionalidad
│   │   │   └── submissions/
│   │   │       ├── api/         # consultas, cambios y claves de caché
│   │   │       ├── components/  # solo muestran datos
│   │   │       ├── pages/       # una pantalla por ruta
│   │   │       ├── lib/         # lógica pura de la funcionalidad
│   │   │       ├── types.ts
│   │   │       ├── submissions.routes.ts
│   │   │       └── index.ts     # lo único que otras carpetas pueden importar
│   │   ├── shared/
│   │   │   ├── api/             # cliente generado, interceptores, WebSocket
│   │   │   ├── ui/              # componentes de Spartan UI
│   │   │   └── lib/             # fechas, enlaces, logger, plataforma
│   │   ├── app.config.ts        # providers de la app
│   │   ├── app.routes.ts        # rutas de primer nivel
│   │   ├── app.ts               # componente raíz
│   │   └── config.ts            # nombre del producto, dominios permitidos
│   ├── environments/            # URL de la API y del proveedor de identidad por entorno
│   ├── styles.css               # Tailwind y tema
│   └── main.ts
├── android/                     # proyecto nativo que genera Capacitor; no se edita a mano salvo permisos y config
├── tests/e2e/
├── angular.json
├── capacitor.config.ts
└── ngsw-config.json             # configuración del service worker
```

**Funcionalidades:** `auth`, `courses`, `activities`, `submissions`, `grading`, `notifications`, `threads`, `assistant`, `reports` y `admin`.

**Reglas:**

- Una funcionalidad solo importa de otra a través de su `index.ts`. ESLint lo comprueba.
- `shared/` nunca importa de `features/`.
- Cada funcionalidad se carga en diferido desde `app.routes.ts` con `loadChildren`. Su archivo `.routes.ts` solo configura las rutas: guards, carga diferida de cada pantalla con `loadComponent` y títulos. La lógica va en la funcionalidad.
- Algo pasa a `shared/` cuando lo usa una segunda funcionalidad, no antes.
- Nada de carpetas `utils/`, `helpers/` ni `core/`. El nombre dice qué hace: `lib/due-date.ts`.
- Sin `NgModule`. Todo es standalone y los providers van en `app.config.ts` o en la ruta que los necesita.

## 5. Componentes

- **Solo componentes standalone,** con `changeDetection: ChangeDetectionStrategy.OnPush`.
- **Entradas y salidas con funciones:** `input()`, `input.required()`, `output()` y `model()`. Nada de `@Input()` ni `@Output()`.
- **Dependencias con `inject()`,** no por el constructor.
- **Enlaces al `host` con la propiedad `host`** del decorador. Nada de `@HostBinding` ni `@HostListener`.
- **Control de flujo nuevo:** `@if`, `@for` (siempre con `track`) y `@switch`. Nada de `*ngIf` ni `*ngFor`.
- **Un componente por archivo.**
- **Las pantallas coordinan; los componentes muestran.** La pantalla pide los datos y los pasa por `input()`. Un componente de `components/` nunca pide datos a la API ni inyecta servicios de datos.
- **Cada pantalla que carga datos cubre sus estados:** cargando, error, vacío (si muestra una lista) y con datos.
- **Los parámetros de ruta llegan como `input()`,** con `withComponentInputBinding()`, y se validan con Zod antes de usarlos.

```ts
@Component({
  selector: 'app-submission-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  host: { class: 'block' },
  templateUrl: './submission-card.html',
})
export class SubmissionCard {
  readonly submission = input.required<Submission>();
  readonly openLink = output<string>();
}
```

**Cuándo dividir un componente.** El criterio es lo que hace el componente, no cuántas líneas tiene. Un componente de 200 líneas con una sola responsabilidad está bien. Se divide cuando pasa alguna de estas cosas:

- **Tiene más de una responsabilidad.** Si para describir qué hace hace falta un «y» («muestra la entrega *y* valida el enlace *y* gestiona el envío»), son varios componentes, o un componente y un servicio.
- **Una parte se repite** en otro sitio, o tendría sentido reutilizarla.
- **Una parte merece su propio test,** por ejemplo una lógica que se quiere probar sin montar toda la pantalla.
- **Hay estados que no se relacionan entre sí:** cada grupo de estado y su interfaz pueden ir aparte.
- **La plantilla necesita comentarios** para entender qué bloque es cada cosa: cada bloque puede ser un componente con nombre.

La lógica que no dibuja nada (cálculos, transformaciones, reglas) sale del componente a una función de `lib/` o a un servicio, aunque el componente sea corto.

## 6. TypeScript

- **Modo estricto:** `strict`, `noUncheckedIndexedAccess` y las opciones estrictas de plantillas de Angular (`strictTemplates`, `strictInjectionParameters`, `strictInputAccessModifiers`).
- **Nada de `any`.** Si no se conoce el tipo, `unknown`, y se valida antes de usarlo.
- **Los tipos y servicios de la API no se escriben a mano:** se generan desde el contrato de la API con `npm run api:generate` en `shared/api/generated/`, que no se edita. Si el contrato cambia, se regeneran en el mismo PR.
- **Todo lo que llega de fuera se valida con Zod:** parámetros de la URL, mensajes en tiempo real y enlaces compartidos. Los formularios usan los validadores de Reactive Forms, que llaman a las mismas funciones de `lib/` (por ejemplo, la validación de enlaces). Las respuestas de la API no se validan: para eso están los tipos generados.
- **`type` para uniones;** `interface` para objetos que se van a extender.
- **Uniones de literales en vez de `enum`:** `type UserRole = 'admin' | 'teacher' | 'student'`.
- **Sin `@ts-ignore`.** Si es inevitable, `@ts-expect-error` con el motivo en la misma línea.

## 7. Datos y estado

Cada tipo de estado vive en un solo sitio:

| Estado | Dónde vive |
|---|---|
| Datos del servidor (cursos, entregas, notas) | TanStack Query |
| Rol e inscripciones del usuario | TanStack Query: los da la API, no el inicio de sesión |
| Filtros, pestaña, página | Parámetros de la URL |
| Identidad y token | `AuthService` |
| Formularios | Reactive Forms |
| Estado de un componente | `signal()` y `computed()` |
| Estado compartido entre pantallas (estado de la conexión) | Un servicio con `signal()`, `providedIn: 'root'` |
| Entregas hechas sin conexión | IndexedDB (sección 9) |

- **Nunca se copian datos del servidor a otro estado.** Ya están en la caché.
- **Las pantallas no llaman a `HttpClient` ni al cliente generado directamente.** Usan las consultas y cambios de `api/` de su funcionalidad, que envuelven el cliente generado con TanStack Query.
- **Sin NgRx ni otra librería de estado global.** Un servicio con signals solo cuando el estado lo comparten pantallas distintas y no es del servidor ni de la URL. Si lo usa un solo componente, es estado local.
- **RxJS solo donde Angular lo da** (`HttpClient`, eventos del router). En los componentes no hay `subscribe()` a mano: se pasa a signal con `toSignal()` o a promesa con `firstValueFrom()`. Si una suscripción es inevitable, se cierra con `takeUntilDestroyed()`.
- **`effect()` solo para efectos fuera de Angular** (por ejemplo, escribir en IndexedDB). Nunca para copiar un signal en otro: para eso está `computed()`.
- **Las claves de caché de cada funcionalidad van en `api/keys.ts`:**

```ts
export const submissionKeys = {
  all: ['submissions'] as const,
  byActivity: (activityId: string) => [...submissionKeys.all, 'activity', activityId] as const,
  detail: (id: string) => [...submissionKeys.all, 'detail', id] as const,
};
```

- **Después de entregar, el estado se lee del detalle de la entrega.** Los listados y el panel de resumen pueden tardar un poco en actualizarse.
- **Entregas sin duplicados:** cada entrega envía la cabecera `Idempotency-Key` con un identificador único (UUID). Se genera una sola vez, cuando el usuario pulsa «Entregar», y se repite en todos los reintentos. Así, si la red falla y se reintenta, el servidor no crea la entrega dos veces.
- **Llamadas a la API:** todas van al API Gateway, con el prefijo `/api/v1`. Un interceptor funcional (`HttpInterceptorFn`) añade el access token en la cabecera `Authorization`. La URL base sale de `environments/`.
- **Avisos en tiempo real:** hay un único cliente de WebSocket con STOMP, en `shared/api/`, suscrito al canal propio del usuario. Al reconectarse, pide los avisos que se perdieron. Cada funcionalidad define qué datos se actualizan con cada tipo de aviso.
- **Fechas:** la API las envía en UTC (formato ISO 8601). Se pasan a la hora local solo al mostrarlas, con `shared/lib/dates.ts` o su pipe.

## 8. Sesión y seguridad

- **Inicio de sesión con OIDC** (Authorization Code con PKCE): la app redirige al proveedor de identidad (Keycloak o Cognito), que pide el correo y la contraseña y devuelve al usuario con su sesión. La recuperación de la contraseña también la hace el proveedor.
- **En la app de Android,** el inicio de sesión abre el navegador del sistema, no la vista web de la app, y vuelve a la app por un enlace profundo.
- **Los tokens viven solo en memoria.** `oidc-client-ts` se configura con almacenamiento en memoria. Se renuevan sin guardarse en el navegador.
- **Datos temporales del inicio de sesión:** mientras dura la redirección se guardan dos valores de control (`state` y `code_verifier`) en sessionStorage. Se borran al volver. No son tokens.
- **Al recargar la página** se pierde la memoria, así que la app vuelve a pasar por el proveedor. Si su sesión sigue activa, vuelve sin pedir contraseña. Sin conexión no puede: la app abre sin sesión y las entregas pendientes esperan (sección 9).
- **Las rutas privadas se protegen con un guard funcional** (`CanMatchFn`). El guard solo decide qué se muestra; la API sigue validando cada acción.
- **Al cerrar sesión:**
  1. Si hay entregas pendientes de envío, no se deja cerrar sesión.
  2. Se borran la caché, las entregas guardadas y cualquier dato del usuario.
  3. Se cierra también la sesión en el proveedor. Si no, al recargar la app entraría de nuevo sin contraseña.
- **El rol solo decide qué se muestra.** Lo da la API. Un error de permiso siempre se maneja (sección 10).
- **Sin secretos en el código.** Todo lo que está en `environments/` llega al navegador y es público.
- **Sin saltarse el saneado de Angular:** nada de `bypassSecurityTrust*`. Si hace falta texto con formato, se pasa por `[innerHTML]`, que Angular limpia.
- **Política de seguridad de contenido (CSP):** el servidor web solo permite ejecutar scripts propios y conectarse a la API, al proveedor de identidad y al servicio de errores.
- **Enlaces externos:** todo enlace que la app guarda o abre se valida contra la lista `ALLOWED_LINK_DOMAINS` de `src/app/config.ts`. Solo se aceptan enlaces `https` a esos dominios y sus subdominios. Si la lista está vacía, se rechaza todo. Se abren en otra pestaña con `rel="noopener noreferrer"`.

## 9. Entregas sin conexión

- **Sin conexión, la app abre y solo deja entregar.** No se guardan cursos, notas ni material.
- **La entrega se guarda en IndexedDB,** separada por usuario, con estos campos y ninguno más: `userId`, `activityId`, `link`, `idempotencyKey`, `status`, `attempts`, `savedAt`, `rejectionReason` y `schemaVersion`.
- **Estados:** `pending` (pendiente de envío), `sending` (enviando) y `rejected` (rechazada). Cuando el servidor la confirma, se borra del dispositivo.
- **Se muestra «Pendiente de envío»** hasta que el servidor confirma. Nunca «Entregada» antes.
- **Se envía con la app abierta:** al abrirla y al recuperar la conexión. Cada reintento usa el mismo identificador y espera un poco más que el anterior.
- **El servidor decide si llegó a tiempo.** `savedAt` solo sirve para mostrar cuándo se guardó.
- **Una entrega rechazada no se reintenta sola.** Se muestra con su motivo, y el estudiante puede:
  - corregir el enlace y volver a entregar, con un identificador nuevo;
  - o descartarla.
- **Al cerrar sesión, las rechazadas no lo impiden:** se avisa de cuáles son y se borran.
- **Vale igual en la web, en la PWA y en la app de Android:** la app de Capacitor usa la misma cola en IndexedDB.
- **Enlaces compartidos desde el móvil:** llegan por el `share_target` de la PWA o por el menú de compartir de Android en la app de Capacitor. Los dos entran por un único punto en `features/submissions/`, se validan con Zod y el usuario confirma antes de entregar.

## 10. Errores

- **Formato:** el backend devuelve los errores en un formato estándar (ProblemDetail). Un interceptor los convierte en un único tipo, `ApiError`.
- **Cada pantalla tiene su estado de error**, para que un fallo no tumbe toda la app. Un `ErrorHandler` propio registra lo que no se capturó.
- **Los mensajes son para personas:** qué pasó y qué se puede hacer. Nunca se muestra el detalle técnico.
- **Sin `console.log`.** Los errores se registran con `LoggerService` de `shared/lib/`.

| Código | Qué ve el usuario |
|---|---|
| 400 | Un error junto a cada campo del formulario |
| 401 | La app intenta renovar la sesión; si no puede, vuelve al inicio de sesión. Las entregas pendientes esperan |
| 403 | «No tienes permiso para ver esto» |
| 404 | Pantalla de «no encontrado» |
| 409 | El motivo del conflicto. En entregas: mismo identificador con otro enlace |
| 5xx o sin conexión | Mensaje genérico con opción de reintentar. Las entregas se reintentan solas |

## 11. Estilos y accesibilidad

**Estilos.** Los estilos visuales se rigen por [STYLE_CONVENTIONS.md](STYLE_CONVENTIONS.md): tokens, clases, componentes base, responsive y modo oscuro. Esta sección solo añade lo que es propio de la app:

- **Los componentes base son los de Spartan UI**, en `shared/ui/`. Ninguna funcionalidad crea su propio botón, diálogo o menú.
- **Primero el móvil:** se diseña para pantalla pequeña y después se adapta a la grande.

**Accesibilidad:** WCAG 2.2 nivel AA, el estándar habitual.

- `button` para acciones y `a` (con `routerLink`) para navegar.
- Todo se puede usar con teclado, y siempre se ve dónde está el foco.
- Contraste mínimo de 4,5:1 en el texto.
- Cada campo tiene su `label`. Los errores se anuncian con `aria-live` o con `LiveAnnouncer` de Angular CDK, para que los lectores de pantalla los lean.
- Las imágenes llevan `alt`; las decorativas, `alt=""`.
- Las animaciones respetan `prefers-reduced-motion`, la preferencia del sistema para reducir el movimiento.

## 12. Rendimiento

**Metas:** lo principal de la pantalla se ve en 2,5 s o menos (LCP), la app responde a un toque en 200 ms o menos (INP) y el contenido no salta mientras carga (CLS ≤ 0,1).

- El código se divide por ruta: cada funcionalidad y cada pantalla se descargan al entrar en ellas.
- Lo pesado que no se ve al cargar se difiere con `@defer`.
- El JavaScript de la primera carga no pasa de 200 KB comprimidos. Se fija como `budget` en `angular.json`: avisa si se supera, pero no rompe el build.
- Lighthouse se ejecuta en CI, como fijaron los instructores.
- Las imágenes usan `NgOptimizedImage`, con `width` y `height`.
- Las listas largas (libro de notas, reportes) se paginan o solo dibujan lo que se ve (`ScrollingModule` de Angular CDK).
- Antes de añadir una librería, se revisa cuánto pesa y si Angular ya trae algo que hace lo mismo.

## 13. PWA y móvil

El móvil se entrega con **PWA y Capacitor a la vez**, como fijaron los instructores. No hay fases: las dos salidas usan el mismo código y el mismo build de Angular CLI.

| | PWA | App de Android (Capacitor) |
|---|---|---|
| Cómo se instala | Desde el navegador | APK o tienda |
| Enlaces compartidos | `share_target` del manifest | Menú de compartir de Android |
| Notificaciones push | FCM para web | FCM con el plugin de push de Capacitor |
| Inicio de sesión | Redirección en el navegador | Navegador del sistema y enlace profundo de vuelta (sección 8) |
| Caché | El service worker solo guarda archivos estáticos (regla 2) | Los archivos van dentro de la app; no se guarda nada privado |

**Reglas:**

- **`ngsw-config.json` solo tiene `assetGroups`.** Nada de `dataGroups`: las respuestas de la API nunca entran en la caché del service worker (regla 2).
- **Lo específico de cada plataforma va en `shared/lib/platform/`.** Los componentes no llaman a Capacitor ni a las API del navegador de la PWA directamente: inyectan un `PlatformService` y piden, por ejemplo, `share` o `push`. Ese servicio decide qué usar.
- **Una funcionalidad no se hace solo para una plataforma.** Si algo no funciona en una de las dos, se resuelve en `platform/` o se discute en el equipo.
- **La carpeta `android/` la genera Capacitor.** Solo se toca para permisos, iconos y configuración nativa, y cada cambio se explica en el PR.
- **Cada versión se prueba en un dispositivo o emulador Android 10** además del navegador.

**Soporte:** Android 10 o superior y las dos últimas versiones de cada navegador, declarados en `browserslist`. iOS queda fuera del MVP (NFR-15 pide solo Android).

## 14. Tests

| Nivel | Herramientas | Qué cubre |
|---|---|---|
| Unitario | Vitest | Lógica pura: fechas, validación de enlaces, permisos |
| Componente | Vitest, Angular Testing Library y MSW (simula la API) | Componentes y pantallas |
| De extremo a extremo | Playwright y axe (revisa la accesibilidad) | El recorrido principal: entrar, abrir curso, publicar actividad, entregar, calificar, recibir aviso |
| De contrato | Comparación con el contrato OpenAPI | Que las respuestas de la API coincidan con el contrato. Corre en CI |

- **Se prueba lo que ve el usuario:** se busca por rol y texto (`getByRole('button', { name: 'Entregar' })`), no por clases ni por selectores de componente.
- **El nombre del test es una frase en español:** `it('muestra la entrega como tardía cuando el servidor la marca así')`.
- **Los tests unitarios y de componente viven junto al archivo que prueban.** Los de extremo a extremo, en `tests/e2e/`.
- **Las dependencias se sustituyen con `providers` del `TestBed`** o con MSW para la API. No se espía el `HttpClient`.
- **Casos de permiso denegado obligatorios.** Por ejemplo: un estudiante no ve notas ajenas.
- **Cada pantalla del recorrido principal pasa axe.**
- **Cobertura mínima del 70 %** en la lógica pura (`features/*/lib` y `shared/lib`). El CI falla por debajo. No hay meta global.

## 15. Herramientas y scripts

Todos se ejecutan con `npm run <script>`.

| Script | Qué hace |
|---|---|
| `start` | Servidor de desarrollo (`ng serve`) |
| `build` | Build de producción en `dist/` |
| `typecheck` | Revisa los tipos y las plantillas sin generar el build |
| `lint` / `lint:fix` | ESLint |
| `format` / `format:check` | Prettier |
| `test` / `test:watch` | Vitest con `ng test` |
| `test:e2e` | Playwright |
| `api:generate` | Genera el cliente y los tipos desde el contrato de la API |
| `check` | `typecheck`, `lint`, `format:check` y `test` seguidos |
| `android:sync` | Build y sincronización con el proyecto de Android (`cap sync`) |
| `android:run` | Abre la app en un dispositivo o emulador Android |

- **ESLint** (configuración flat): typescript-eslint en modo strict y angular-eslint, con sus reglas de plantillas y de accesibilidad, `no-console` y eslint-plugin-import, que comprueba las fronteras de la sección 4 y el orden de imports.
- **Prettier:** comillas simples, punto y coma, `printWidth` 100, `trailingComma` all y `prettier-plugin-tailwindcss`.
- **Orden de imports:** `@angular/*`, otras librerías externas, `@/shared`, `@/features` y relativos. El alias `@/` apunta a `src/app/`.
- **Versiones de Node y npm:** fijadas en `engines` de `package.json` y en `.nvmrc`. Todo el equipo usa las mismas.
- **Versión de Angular:** la última estable al empezar. Se actualiza con `ng update`, una versión mayor cada vez y en un PR propio.
- **Antes de cada commit,** Husky y lint-staged pasan ESLint y Prettier por los archivos cambiados.
- **En cada PR,** el CI (Jenkins) ejecuta `check`, `build`, Lighthouse, los tests de contrato y el análisis de SonarQube. En staging, además, el escáner de seguridad OWASP ZAP, como fijaron los instructores.
- **Dependencias:** con `npm install`; en CI, `npm ci`. El `package-lock.json` se sube junto con `package.json`.

## 16. Git y pull requests

- **Ramas:** `main` está protegida. Todo entra por PR desde una rama corta: `tipo/MUN-123-descripcion`. `tipo` es el de Conventional Commits (`feat`, `fix`…) y `MUN-123` es la clave de la historia, si la hay.
- **Revisión:** cada PR necesita la aprobación de otra persona.
- **Fusión:** squash. Cada PR queda como un solo commit en `main`.
- **Título del PR:** Conventional Commits en español, en infinitivo y minúsculas. El CI lo valida.

```
feat(submissions): añadir entregas sin conexión
fix(auth): limpiar la caché al cerrar sesión
```

Tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `style`, `chore`, `perf`, `build`, `ci` y `revert`. El alcance, entre paréntesis, es la funcionalidad. Es opcional en cambios que no son de una funcionalidad (por ejemplo `ci:` o `build:`).

**Checklist del PR:**

- [ ] `check` y `build` pasan.
- [ ] Hay tests de lo nuevo, incluidos los casos de permiso denegado.
- [ ] Cada pantalla que carga datos cubre sus estados (sección 5).
- [ ] Componentes standalone con `OnPush`, `input()`/`output()` e `inject()`; sin `subscribe()` a mano.
- [ ] Se puede usar con teclado y tiene etiquetas accesibles.
- [ ] No guarda datos privados en el navegador ni usa la hora del dispositivo para plazos.
- [ ] Si cambió el contrato de la API, el cliente está regenerado.
- [ ] Probado en el navegador y en Android (PWA o Capacitor) si toca algo de móvil o de plataforma.
- [ ] Capturas o un vídeo corto si cambia la interfaz.

## 17. Cómo se cambian estas convenciones

1. Se abre un PR que edita este archivo y explica el motivo.
2. Lo aprueba al menos otra persona del frontend.
3. Si el cambio es una tecnología, se prueba antes de cambiarla aquí.

## Pendiente

| Tema | Qué falta | Quién |
|---|---|---|
| Proveedor de identidad | Keycloak o Cognito, uno solo igual en local y en AWS. Los instructores proponen Keycloak; Google no cumple RF-01. No cambia el código del frontend | Equipo |
| Foto de perfil (RF-04) | Los instructores proponen guardarla en S3. Choca con la regla 4 (sin subida de archivos); decidir si es la única excepción | Equipo |
| Rol de mentor | Opcional en el MVP. Si entra, se suma a `UserRole` | Equipo |
| Destino de los errores | Confirmar si se pueden enviar a Sentry o elegir otro destino | Equipo |
| Dominios permitidos | Confirmar los dominios de DOT y Byte para `ALLOWED_LINK_DOMAINS` | Producto |
| Acuerdos con el backend | La cabecera `Idempotency-Key`, el 409 de entregas, el formato de errores, el registro del token de FCM y el canal de STOMP por usuario | Backend |
| Prueba de concepto | Confirmar TanStack Query con la versión de Angular, el cliente generado, Capacitor en Android (compartir, push e inicio de sesión), la PWA y el límite de 200 KB | Frontend |
