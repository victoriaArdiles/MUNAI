# Convenciones de estilos

| | |
|---|---|
| **Estado** | Vigente (v1.0) |
| **Última actualización** | 2026-12-14 |
| **Aplica a** | Todo el código de interfaz del proyecto (Angular + Tailwind CSS v4) |

## Contenido

1. [Alcance y principios](#1-alcance-y-principios)
2. [Tokens](#2-tokens)
3. [Colores](#3-colores)
4. [Espaciado, tamaños y radios](#4-espaciado-tamaños-y-radios)
5. [Tipografía](#5-tipografía)
6. [Estilos en Angular](#6-estilos-en-angular)
7. [Variantes con `cva`](#7-variantes-con-cva)
8. [Componentes base](#8-componentes-base)
9. [Ilustraciones, íconos y fondos](#9-ilustraciones-íconos-y-fondos)
10. [Responsive](#10-responsive)
11. [Accesibilidad](#11-accesibilidad)
12. [Modo oscuro](#12-modo-oscuro)
13. [Catálogo `/design-system`](#13-catálogo-design-system)
14. [Linting](#14-linting)
15. [Checklist de PR](#15-checklist-de-pr)

---

## 1. Alcance y principios

Este documento cubre **únicamente estilos y uso del sistema de diseño**. No define arquitectura, manejo de estado, acceso a datos ni estructura de carpetas, y no repite lo que Prettier y ESLint ya aplican de forma automática.

Las reglas son válidas con o sin una librería de componentes base (Spartan UI, PrimeNG u otra). Donde aparece la expresión "componentes base", se refiere a la carpeta donde residen los componentes de la librería o los propios del proyecto.

**Idioma.** El código, los nombres de tokens y de variantes se escriben en inglés. Los textos visibles de la interfaz se escriben en español.

**Principio base.** Las decisiones visuales viven en los **tokens**; los componentes solo los consumen. Cuando se necesita un valor que no existe como token, no se escribe en el componente: se agrega a `src/styles.css` siguiendo la sección 2.

**Metodología.** El proyecto no adopta OOCSS ni ninguna metodología de CSS propio. Sus ideas centrales ya están cubiertas por las herramientas del stack:

| Idea de OOCSS | Cómo se cubre en el proyecto |
|---|---|
| Objetos reutilizables | Componentes de Angular |
| Estructura separada de apariencia | Variantes con `cva` (base + variantes) |
| Apariencia centralizada | Tokens semánticos |
| Contenedor independiente del contenido | Componentes sin margen externo; el layout lo define el padre |

---

## 2. Tokens

### 2.1 Fuente de verdad

`src/styles.css` es la **única fuente de verdad** de los tokens (colores, radios, sombras, degradados y fuentes). Ningún otro archivo ni ningún `styles: []` de componente define valores visuales.

> Si en el futuro se incorpora una herramienta generadora de tokens (por ejemplo, Escala Tokens), esta sección es la única que cambia: la herramienta pasa a ser el origen de los valores. Las demás reglas se mantienen.

### 2.2 Gobierno

- Los tokens los modifica la persona responsable del sistema de diseño, o bien cualquier cambio pasa por revisión obligatoria.
- Un token nuevo o modificado se entrega en un **PR propio**, separado de la pantalla que lo origina.
- Todo token nuevo se registra en `/design-system` en el mismo PR.
- La paleta se define una sola vez al inicio y se modifica de forma excepcional.

### 2.3 Estructura en tres capas

```css
@import "tailwindcss";

/* 1. Primitivos: escala cruda. Solo se referencian dentro de este archivo. */
:root {
  --brand-50:  oklch(0.97 0.02 270);
  --brand-500: oklch(0.55 0.2 270);
  --brand-900: oklch(0.25 0.1 270);
  --neutral-50:  oklch(0.98 0.005 260);
  --neutral-500: oklch(0.55 0.02 260);
  --neutral-900: oklch(0.2 0.03 260);
  --success-500: oklch(0.7 0.2 145);
}

/* 2. Semánticos: los únicos que usan los componentes. */
:root {
  --background: var(--neutral-50);
  --foreground: var(--neutral-900);
  --muted-foreground: var(--neutral-500);
  --primary: var(--brand-500);
  --primary-foreground: var(--neutral-50);
  --accent: var(--success-500);
  --accent-foreground: var(--neutral-900);
  --sidebar: var(--brand-900);
  --sidebar-foreground: var(--neutral-50);
  --radius: 1rem;
}

/* 3. Exposición a Tailwind. */
@theme inline {
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-muted-foreground: var(--muted-foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-accent: var(--accent);
  --color-accent-foreground: var(--accent-foreground);
  --color-sidebar: var(--sidebar);
  --color-sidebar-foreground: var(--sidebar-foreground);
  --radius-lg: var(--radius);
}
```

> Los valores anteriores son ilustrativos. Se reemplazan por la paleta real del proyecto.

### 2.4 Nombres

- Se nombran por **función**, no por apariencia: `--primary`, `--muted-foreground`. No se usan nombres como `--blue`, `--light-gray` o `--big-radius`.
- Los pares viajan juntos: `--X` y `--X-foreground`.
- Los primitivos llevan número de escala (`--brand-500`); los semánticos no.

### 2.5 Qué se personaliza

Se personalizan los **colores, el radio, las fuentes** y los degradados o sombras decorativas que se repiten. El espaciado, los tamaños de texto y los breakpoints se usan tal como los define Tailwind.

Un degradado o una sombra utilizado en dos o más lugares se declara como token (`--gradient-hero`, `--shadow-card`) y no se escribe en línea.

### 2.6 Definición de la paleta

- La escala (50–900) se genera a partir de **un único color de marca**.
- Cada par `X` / `X-foreground` se valida contra un contraste mínimo de **4.5:1** para texto normal.
- La paleta se limita a un color de marca, un color de acento, neutros y colores de estado (éxito, error, advertencia).

---

## 3. Colores

Se usan **tokens semánticos**. No se usan colores de la paleta de Tailwind ni valores crudos.

```html
<!-- ✅ Correcto -->
<button class="bg-primary text-primary-foreground">Ver mis cursos</button>
<aside class="bg-sidebar text-sidebar-foreground">...</aside>

<!-- ❌ Incorrecto -->
<button class="bg-indigo-600 text-white">...</button>   <!-- color de paleta -->
<button class="bg-[#4f46e5]">...</button>                 <!-- valor arbitrario -->
<aside class="bg-slate-900">...</aside>                   <!-- el sidebar es un token -->
<button style="background:#4f46e5">...</button>           <!-- estilo inline -->
```

---

## 4. Espaciado, tamaños y radios

Se usa **solo la escala de Tailwind**. Los valores arbitrarios están prohibidos.

```html
<!-- ✅ Correcto -->
<div class="flex flex-col gap-4 p-6 rounded-lg"></div>

<!-- ❌ Incorrecto -->
<div class="p-[13px] mt-[22px] rounded-[7px]"></div>
```

- Ante la duda entre dos pasos de la escala, se elige el más cercano.
- Los anchos fijos en píxeles (`w-[347px]`) están prohibidos; se usan `max-w-*`, `w-full` o `grid`.

### Separación entre elementos

La separación la define el **padre** con `gap`. Los componentes reutilizables **no incluyen margen externo** (`m-*`).

```html
<!-- ✅ Correcto -->
<div class="flex flex-col gap-4">
  <app-course-card />
  <app-course-card />
</div>

<!-- ❌ Incorrecto: el hijo decide su propio margen externo -->
<app-course-card class="mb-4" />
```

---

## 5. Tipografía

- Las fuentes se cargan **una sola vez** (en `index.html` o con `@font-face` local), se asignan a una variable CSS y se exponen en `@theme` (`--font-sans`).
- Se usan como máximo **dos familias**.
- Los tamaños y pesos provienen de la escala estándar de Tailwind.

```html
<!-- ✅ Correcto -->
<h2 class="text-xl font-semibold">Mis cursos</h2>

<!-- ❌ Incorrecto -->
<h2 class="text-[19px] font-[650]">Mis cursos</h2>
<h2 style="font-family: Inter">Mis cursos</h2>
```

---

## 6. Estilos en Angular

### 6.1 Dónde se escriben los estilos

La apariencia se define con clases de Tailwind **en la plantilla o en el `host` del componente**.

```ts
// ❌ Incorrecto: CSS propio dentro del componente
@Component({
  selector: 'app-badge',
  styles: [`.badge { background: #4f46e5; padding: 4px 8px; }`],
})
```

Están prohibidos:

- `styles: []` y `styleUrl(s)` para definir apariencia.
- `::ng-deep` y `ViewEncapsulation.None` para estilar. Si se necesita modificar un componente hijo, el cambio se resuelve como **variante o input** de ese componente.
- `@apply` y clases CSS propias para componentes.
- Selectores por contexto (`.sidebar .button`).
- `!important` y el modificador `!` de Tailwind.
- `style="..."` y `[style.x]`, salvo valores realmente dinámicos (por ejemplo, el ancho de una barra de progreso).

### 6.2 `display` del componente

Los selectores de componente (`<app-card>`) son elementos personalizados con `display: inline` por defecto. Todo componente declara su `display` en el `host`.

```ts
@Component({
  selector: 'app-card',
  host: { class: 'block rounded-lg bg-background p-6 shadow-card' },
  template: `<ng-content />`,
})
export class CardComponent {}
```

### 6.3 Clases condicionales

Las clases condicionales se combinan con `cn()` o con un `computed()`. No se concatenan strings a mano.

```ts
// lib/cn.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export const cn = (...inputs: ClassValue[]) => twMerge(clsx(inputs));
```

```html
<!-- ✅ Correcto -->
<div [class]="cn('rounded-lg p-4', isActive() && 'bg-primary text-primary-foreground')"></div>

<!-- ❌ Incorrecto -->
<div class="rounded-lg p-4 {{ isActive() ? 'bg-primary' : '' }}"></div>
```

El orden de las clases lo establece el plugin de Prettier para Tailwind; no se ordena a mano.

### 6.4 Clases dinámicas

Las clases no se construyen dinámicamente, porque Tailwind no las detecta. Se declara un mapa con los nombres completos.

```ts
// ❌ Incorrecto
classes = computed(() => `bg-${this.color()}-500`);

// ✅ Correcto
const styles = { primary: 'bg-primary', destructive: 'bg-destructive' } as const;
classes = computed(() => styles[this.intent()]);
```

---

## 7. Variantes con `cva`

La estructura (base) y la apariencia (variantes) se declaran por separado. `class-variance-authority` es TypeScript puro y funciona en Angular.

```ts
import { cva, type VariantProps } from 'class-variance-authority';

const badgeVariants = cva(
  // base: estructura
  'inline-flex items-center rounded-lg px-2 py-1 text-xs font-medium',
  {
    variants: {
      // apariencia
      intent: {
        default: 'bg-primary text-primary-foreground',
        success: 'bg-accent text-accent-foreground',
      },
    },
    defaultVariants: { intent: 'default' },
  },
);

type BadgeVariants = VariantProps<typeof badgeVariants>;

@Component({
  selector: 'app-badge',
  host: { '[class]': 'classes()' },
  template: `<ng-content />`,
})
export class BadgeComponent {
  intent = input<BadgeVariants['intent']>('default');
  classes = computed(() => cn(badgeVariants({ intent: this.intent() })));
}
```

- Un mismo grupo de clases repetido en tres o más lugares se convierte en variante o componente.
- Las variantes tienen nombres **semánticos** (`intent`, `size`), no visuales (`blue`, `big`).
- Las variantes se declaran con `input()` (signals), no con `@Input()`.

---

## 8. Componentes base

- Los componentes base **no se modifican para una pantalla puntual**.
- Un aspecto distinto se resuelve con una **variante nueva** o con un componente envoltorio ubicado fuera de la carpeta base.
- Un cambio en los componentes base que afecte a todos los usos se entrega en un PR dedicado y se comunica al equipo.
- El `class` recibido desde el padre se usa solo para **layout** (posición, ancho, `col-span`), no para redefinir colores ni tipografía.

```html
<!-- ✅ Correcto -->
<button app-button class="w-full">Ver mis cursos</button>

<!-- ❌ Incorrecto -->
<button app-button class="bg-green-600 hover:bg-green-700 rounded-full">...</button>
```

- El **comportamiento accesible** (diálogos, menús, selects, overlays y manejo de foco) lo proveen Angular CDK o los primitivos de la librería. No se reimplementa a mano.
- Si la librería elegida tiene tema propio (PrimeNG, Angular Material), su tema se configura con los **mismos tokens semánticos** de la sección 2, sin valores nuevos.

---

## 9. Ilustraciones, íconos y fondos

- Las ilustraciones son **assets** ubicados en la carpeta de assets del proyecto. No incluyen texto incrustado en la imagen.
- Las imágenes se cargan con `NgOptimizedImage`, con `width` y `height` definidos y `alt` descriptivo (o `alt=""` cuando son decorativas).
- Se usa **una sola librería de íconos**, con `currentColor`. El color y el tamaño se controlan con clases (`text-primary`, `size-5`).
- Los fondos decorativos (degradados, formas) se declaran como token o como asset, no como CSS suelto dentro de un componente.

---

## 10. Responsive

- El enfoque es **mobile-first**: la clase sin prefijo corresponde a móvil, y `sm:`, `md:`, `lg:` agregan comportamiento.
- Se usan solo los breakpoints de Tailwind. No se usan `min-[...]` ni `max-[...]` arbitrarios.

```html
<!-- ✅ Correcto -->
<div class="grid grid-cols-1 gap-4 md:grid-cols-3"></div>

<!-- ❌ Incorrecto -->
<div class="grid grid-cols-3 max-[640px]:grid-cols-1"></div>
```

---

## 11. Accesibilidad

- El foco nunca se elimina sin reemplazo: `outline-none` siempre va acompañado de `focus-visible:ring-*`.
- Los estados interactivos usan `focus-visible:`, no `focus:`.
- El contraste lo garantizan los **pares de tokens**; no se combinan tokens que no son pareja.
- La información no se transmite únicamente con color (por ejemplo, los indicadores de color de una actividad incluyen también texto o ícono).
- Las animaciones no esenciales respetan `motion-reduce:`.

```html
<!-- ✅ Correcto -->
<a class="rounded-sm focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring">...</a>

<!-- ❌ Incorrecto -->
<a class="outline-none">...</a>
```

---

## 12. Modo oscuro

El MVP **no incluye modo oscuro**.

- No se usan `dark:` ni bloques de modo oscuro; se elimina el que traiga una librería.
- Los tokens semánticos tienen un solo valor.
- Un sidebar oscuro es un token (`--sidebar`), no modo oscuro.
- Si se incorpora más adelante, se implementa redefiniendo los tokens semánticos, sin modificar componentes. Por esa razón están prohibidos los colores crudos (`bg-white`, `text-black`).

---

## 13. Catálogo `/design-system`

El proyecto mantiene una ruta interna `/design-system` que documenta el sistema:

- Paleta (primitivos y semánticos), tipografía y espaciado.
- Cada componente con todas sus variantes.

El catálogo se actualiza **en el mismo PR** que cambia un token o una variante. Es la referencia para construir pantallas simples sin mockups.

---

## 14. Linting

Herramientas previstas para que las reglas se verifiquen de forma automática:

- `prettier-plugin-tailwindcss`: orden de clases en plantillas.
- `angular-eslint` junto con `eslint-plugin-better-tailwindcss`: clases duplicadas, contradictorias o inexistentes, y valores arbitrarios.
- Una regla de revisión o una búsqueda en CI para detectar: `styles:`, `styleUrl`, `::ng-deep`, `@apply`, `style="` y hexadecimales (`#[0-9a-fA-F]{3,8}`) fuera de `src/styles.css`.

> **Pendiente de verificar al configurar:** compatibilidad del plugin de Prettier con las plantillas de la versión de Angular en uso, y de `eslint-plugin-better-tailwindcss` con Tailwind v4.

---

## 15. Checklist de PR

- [ ] Sin colores de la paleta de Tailwind ni valores arbitrarios (`[...]`); sin hexadecimales fuera de `src/styles.css`.
- [ ] Sin `styles: []`, `styleUrl`, `::ng-deep`, `@apply`, `!important` ni estilos inline innecesarios.
- [ ] Cada componente define su `display` en el `host`.
- [ ] Clases condicionales con `cn()` o `computed`; ninguna clase construida dinámicamente.
- [ ] Espaciado con `gap` desde el padre; sin márgenes externos en componentes reutilizables.
- [ ] Cambios visuales repetidos resueltos con variantes `cva`.
- [ ] Componentes base sin modificar (o PR dedicado).
- [ ] Mobile-first y foco visible.
- [ ] Token nuevo entregado en PR separado, con actualización de `/design-system`.
