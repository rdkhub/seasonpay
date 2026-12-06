# SeasonPay

PWA offline-first para trabajadores de temporada (J-1, H-2B): turnos, propinas, pago bruto estimado con overtime federal y estatal, boletas y FICA, ahorro con tipo de cambio BCRP/SUNAT, envío de plata a Perú, checklist de impuestos. Piloto gratuito del 18-dic-2026 al 30-mar-2027 en https://seasonpay.vercel.app. Reglas generales en `../CLAUDE.md`. El README es largo y está al día: leerlo antes de tocar algo de dominio.

## Stack

- React 18 + TypeScript 5.6 + Vite 5 + Tailwind 3, react-router 6, i18next (es/en), vite-plugin-pwa.
- Datos locales en IndexedDB con Dexie (fuente de verdad) + cola outbox de sincronización.
- Supabase: Postgres con RLS, Auth (usuario+contraseña sin correo), Edge Functions, pg_cron, Vault, Web Push.
- Vercel Functions en `api/` (tipo de cambio BCRP/SUNAT). Tests con Vitest (+ PGlite para RLS).

## Correrlo

```bash
npm install
npm run dev        # http://localhost:5173
npm test           # 15 archivos, 134 tests
npm run lint
npm run build      # tsc -b + vite build
npm run preview    # dist/ con service worker
```

## Estructura

```
src/
  app/        router, providers, layout, barra inferior
  features/   una carpeta por pantalla (shifts, week, season, paystubs, remit, settings, account, admin, landing…)
  shared/     ui/ (sistema de diseño), lib/, i18n/
  data/       db.ts (Dexie), repos/, sync/, seed/ (rules.json, remitProviders.json), outbox, push, telemetry
  domain/     cálculos puros + __tests__ (no importa React, Dexie ni data/features; ESLint lo bloquea)
api/          fx.js / fx-local.js (Vercel Functions) + tests
supabase/     migrations/, functions/, tests/ (RLS con PGlite)
scripts/      generadores de reglas por estado (Python) e i18n
docs/         fuentes oficiales, pruebas en celular, paquete de revisión del Enrolled Agent
```

Reglas: dinero siempre en centavos enteros, tiempos en epoch ms; las cifras legales salen de `tax_rules` (con fuente y fecha), nunca hardcodeadas. Toda regla nueva va en migración **y** en `src/data/seed/rules.json`.

## Diseño

- Sistema de diseño en `DESIGN.md` (colores con hex, Inter, espaciado, radios, sombras, botones y contrastes pendientes). Ningún color ni tamaño fuera de ese archivo.

## Datos sensibles

- `.env.production` está commiteado a propósito (solo URL y llave anon pública). Aun así, no pasarlo a OpenCode.
- Nunca guardar SSN ni datos bancarios. Boletas, ahorros y feedback de usuarios son datos personales.

## Pendientes / estado al 18-nov-2026

- Build y los 134 tests pasan. Avisos: chunk principal de 640 kB; `eslint@9` y `glob@11` deprecados.
- Pendientes del README (sección «Pendientes»): Rodrigo crea su usuario admin, pruebas en celular, revisión del Enrolled Agent, reglas federales del año 2026 cuando salga la Pub 519, MoneyGram/Xoom fuera de Perú, doble tiempo de California y 12 h seguidas de Colorado, `pg_net` fuera de `public`.
- Lanzamiento: dominio + Resend (login por correo), Google OAuth, pagos.
