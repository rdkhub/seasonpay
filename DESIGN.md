# DESIGN.md — sistema de diseño de SeasonPay

Documenta el sistema que **ya existe** en el código (al 6-dic-2026). No es una propuesta: si algo de aquí no coincide con el código, manda el código y se corrige este archivo.
Regla: en pantallas nuevas o cambiadas no se usa ningún color, tamaño, radio ni sombra que no esté aquí. La app está en piloto: no se mueven botones ni flujos sin el OK de Rodrigo.

Fuentes: `tailwind.config.ts`, `src/index.css`, `src/shared/ui/`.

## Colores

Se definen como variables CSS (canales RGB) en `src/index.css` y se usan con las clases de Tailwind (`bg-surface`, `text-ink-2`, `ring-line/70`…). Modo oscuro automático por `prefers-color-scheme` (`darkMode: 'media'`), sin interruptor manual. En componentes no se escribe hex ni colores de la paleta de Tailwind (`blue-500`, etc.).

| Token (clase) | Claro | Oscuro | Uso |
|---|---|---|---|
| `bg` | `#F4F6FA` | `#090E19` | Fondo de la app |
| `surface` | `#FFFFFF` | `#121928` | Tarjetas, hojas (sheets), botón secundario |
| `surface-2` | `#EEF1F6` | `#1A2335` | Campos de texto, controles segmentados, fondos de ícono, hover |
| `line` | `#DFE4EC` | `#253045` | Bordes y divisores (normalmente `ring-line/70`, `divide-line/70`) |
| `ink` | `#0C1321` | `#ECF1F8` | Texto principal; fondo de toast y botón `ink` |
| `ink-2` | `#4A5568` | `#A5B1C4` | Texto secundario, etiquetas de campo |
| `ink-3` | `#5F6A7C` | `#8290A6` | Texto terciario: ayudas, notas, íconos de campo |
| `accent` | `#1A5FD2` | `#60A5FF` | Primario: botón principal, enlaces, selección, foco |
| `accent-ink` | `#FFFFFF` | `#051024` | Texto sobre `accent` |
| `accent-soft` | `#E4EFFD` | `#152848` | Fondo de opción elegida y de íconos de acento |
| `positive` | `#0D9668` | `#34D399` | Montos a favor, estados correctos |
| `warn` | `#C27803` | `#FBBF24` | Avisos, estrellas de la encuesta |
| `danger` | `#D63040` | `#F87171` | Errores, botón de borrar |
| `danger-soft` | `#FCEBED` | `#3A151E` | Fondo del botón `danger-soft` |
| `--shadow` (solo sombras) | `#0F172A` | `#000000` | Color base de las sombras |

### Colores fuera de los tokens (existentes, documentados)

- **Tarjeta hero** (`.hero-card` en `index.css`, variante `hero` de `Card`): degradado azul hielo. Claro `#123A7A → #1C5FCF → #3A86F0` con brillos `rgb(140 200 255 / .35)` y `rgb(20 60 140 / .6)`; oscuro `#0E2550 → #16408C → #2563C9` con brillo `rgb(110 180 255 / .22)`. Encima va texto blanco (`text-white`, `/90`, `/85`, `/80`, `/75`, `/70`, `/65`) y fondos `bg-white/10`, `/15`, `/20`, `border-white/15`.
- **Logo** (`src/shared/ui/Logo.tsx`): `#123A7A`, `#1C5FCF`, `#4A93F5`, `#FFFFFF`, `#BFE0FF`.
- **Toggle**: perilla `bg-white` con sombra `0 2px 6px rgb(0 0 0 / .2)`.
- **Botón `danger`**: texto `text-white` fijo (no `accent-ink`).
- `#ffffff` en `src/features/feedback/feedbackStore.ts` (dato, no estilo).
- Manifiesto PWA (`vite.config.ts`): `theme_color` y `background_color` `#0B1220` (no coincide con ningún token; el más cercano es `bg` oscuro `#090E19`).

## Tipografía

- **Una sola familia: Inter Variable** (`@fontsource-variable/inter`, importada en `src/main.tsx`), con respaldo `Inter, system-ui, -apple-system, Segoe UI, Roboto, sans-serif`. Rasgos activos en `body`: `cv11`, `ss01`, `ss03`. Cumple el máximo de 2 familias.
- Cifras de dinero y horas: utilidad `.tnum` (números tabulares).
- Pesos en uso: 500 (`font-medium`), 600 (`font-semibold`), 650 (tamaños `display`/`hero`), 700 (`font-bold`, solo la etiqueta de la barra inferior).

Escala en uso (la mayoría con valores en px arbitrarios de Tailwind; estos son los permitidos):

| Tamaño | Dónde |
|---|---|
| `display` 48px / lh 1 / −0.035em / 650 | Cifra principal (1 uso) |
| `hero` 36px / lh 1.05 / −0.03em / 650 | Cifras grandes de tarjetas |
| 44, 38, 30, 28, 26px | Montos grandes puntuales |
| 22px | Título de hoja (`Sheet`) |
| 20, 19, 18px | Subtítulos, valor del `Stepper` (19) |
| 17px | Texto de campos (`Input`), botón `lg` |
| 16px (`text-base`) | Texto base, botón `md`, etiqueta de `Toggle` |
| 15px | Botón `sm`, filas de lista, toasts, descripciones |
| 14px (`text-sm`) | Texto secundario, enlaces de acción |
| 13px | Ayudas de campo, títulos de sección, subtítulos de fila |
| 12px | Notas pequeñas |
| 11px | Etiquetas de la barra inferior, notas de fuente («verificado el…») |
| 9px | Insignia de la barra inferior (1 uso) |

Tamaños de Tailwind `text-lg` (18) y `text-xl` (20) aparecen pocas veces y equivalen a la escala de arriba.

## Espaciado

Escala de Tailwind (múltiplos de 4 px). En uso, de más a menos frecuente: `3` (12px), `4` (16px), `2` (8px), `1` (4px), `1.5` (6px), `5` (20px), `2.5` (10px), `0.5` (2px), `3.5` (14px), `6` (24px). Poco usados: `7`, `8`, `9`, `10`, `11`, `20`, `24`, `40`.

- Relleno estándar de tarjeta: `p-4`. Relleno horizontal de hojas: `px-5`.
- Separación entre secciones de formulario: `mt-7`, título de sección `mb-2.5`.
- Zonas seguras: `.pt-safe` (`max(16px, safe-area-top)`), `.pb-nav` (`104px + safe-area-bottom`, deja libre la barra inferior), pies de hoja `pb-[max(16px,env(safe-area-inset-bottom))]`.

## Radios

| Clase | Valor | Uso |
|---|---|---|
| `rounded-lg` | 8px (Tailwind) | Casilla de `Checkbox` |
| `rounded-xl` | 14px | Botón `sm`, botones del `Stepper`, fondos de ícono 40×40 |
| `rounded-2xl` | 20px | Botones `md`/`lg`, campos, controles segmentados, toasts (el más usado) |
| `rounded-3xl` | 28px | Tarjetas, listas agrupadas, botón `xl`; hojas `rounded-t-[28px]` |
| `rounded-full` | — | Píldoras, botones de ícono redondos, `Toggle` |

## Sombras

| Clase | Valor | Uso |
|---|---|---|
| `shadow-card` | `0 1px 2px rgb(shadow/.06), 0 8px 24px -12px rgb(shadow/.18)` | Tarjetas, botón secundario, opción no elegida |
| `shadow-lift` | `0 2px 6px rgb(shadow/.08), 0 18px 40px -16px rgb(shadow/.35)` | Hojas, tarjeta hero, botones flotantes, toasts |
| `shadow-accent` | `0 10px 30px -10px rgb(accent/.65)` | Solo el botón primario |

Las tarjetas combinan sombra con borde fino: `ring-1 ring-line/70`.

## Botones y objetivos táctiles

Pensados para dedos con guantes: **mínimo 48 px de alto** en `Button`.

| Tamaño | Alto | Relleno | Texto | Radio |
|---|---|---|---|---|
| `sm` | 48px (`h-12`) | `px-4` | 15px | `rounded-xl` |
| `md` (por defecto) | 56px (`h-14`) | `px-5` | 16px | `rounded-2xl` |
| `lg` | 64px (`h-16`) | `px-4` | 17px | `rounded-2xl` |
| `xl` | 76px | `px-7` | 18px | `rounded-3xl` |

Variantes: `primary` (relleno `accent`), `secondary` (`surface` + `ring-line`), `ghost` (sin fondo, `ink-2`), `danger` (relleno `danger`), `danger-soft`, `ink` (relleno `ink`). Regla de la casa: nunca dos botones rellenos juntos; el segundo va `secondary` o `ghost`.

Otros controles: campos `h-14`; `Stepper` 56px con botones 48×48; filas de `Checkbox` `min-h-[44px]`; barra inferior 64px por ítem; botón de cerrar hoja 44×44 (`h-11 w-11`); `Toggle` 32×52 dentro de una fila más alta.
Estados: `active:scale-[0.97]` (o `0.95`/`0.90` en íconos), foco `ring-4 ring-accent/30`, desactivado `opacity-40`.

## Movimiento

Curva `ease-out` = `cubic-bezier(0.22, 1, 0.36, 1)`. Animaciones: `sheet-in` 320ms, `fade-in` 200ms, `rise-in` 280ms, `pulse-ring` 2.2s. Transiciones de botón 150ms. Con `prefers-reduced-motion` todo baja a 1ms (`index.css`).

## Contrastes (WCAG AA, texto normal ≥ 4.5:1)

Pasan: `ink`, `ink-2` y `accent` sobre `bg`/`surface`/`surface-2` en ambos modos; `ink-3` en ambos modos (mínimo 4.83 claro sobre `surface-2`); `accent-ink` sobre `accent` (5.81 claro, 7.53 oscuro); `positive`, `warn` y `danger` en modo oscuro.

### Pendientes (no corregidos; solo anotados)

| Combinación | Modo | Contraste | Dónde aparece |
|---|---|---|---|
| `text-positive` sobre `bg` / `surface` / `surface-2` | Claro | 3.48 / 3.76 / 3.32 | 8 usos (montos a favor) |
| `text-warn` sobre `bg` / `surface` / `surface-2` | Claro | 3.24 / 3.51 / 3.10 | 11 usos (avisos) |
| `text-danger` sobre `bg` / `surface-2` | Claro | 4.46 / 4.26 | 12 usos (errores de campo sobre fondo) |
| `text-danger` sobre `danger-soft` | Claro | 4.19 | Botón `danger-soft` |
| `text-white` sobre `danger` | Oscuro | 2.77 | Botón `danger` (Ajustes) |
| Texto blanco sobre la parte clara de la tarjeta hero (`#3A86F0`) | Claro | 3.59 (blanco 100%) → 2.39 (blanco 65%) | Textos secundarios `text-white/65–/85` de la tarjeta hero; en el centro (`#1C5FCF`) `/75` da 4.02 y `/65` da 3.41 |

Los valores de la tarjeta hero dependen de dónde caiga el texto sobre el degradado; los de arriba son el peor caso por color de parada.

## Otros hallazgos (no corregidos)

- **Mayúsculas espaciadas en etiquetas** (prohibido por la regla de diseño general): títulos de sección en `src/shared/ui/Card.tsx` (`uppercase tracking-[0.06em]`, 13px, `ink-3`) y uso de `uppercase` en `BottomNav.tsx`, `PaystubDetailSheet.tsx`, `PaystubFormSheet.tsx`, `PaystubsScreen.tsx`, `TodayScreen.tsx`, `WeekScreen.tsx`.
- **Texto muy chico**: 9px en la insignia de la barra inferior y 11px en etiquetas de la barra y notas de fuente (`RemitScreen`, `DeadlinesCard`, `SeasonScreen`).
- **Objetivos táctiles bajo 44px**: botón de mostrar contraseña 36×36 (`AuthSheet.tsx`), casillas del checklist 32×32 (`SeasonScreen.tsx`), botones de texto de 40px de alto en `WeekScreen.tsx`, `SettingsScreen.tsx`, `RemitScreen.tsx` y los dos de la tarjeta hero en `SeasonScreen.tsx`.
- **Tamaños de texto arbitrarios**: 17 valores distintos en px fuera del tema de Tailwind; conviene llevarlos a tokens con nombre cuando se toque la tipografía.
- Colores fuera de tokens listados arriba (hero, logo, perilla del toggle, texto del botón `danger`).
