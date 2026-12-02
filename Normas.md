# Normas — NexusLib

Reglas obligatorias del proyecto. Resumen operativo; las fuentes completas
viven en el repo: `AGENTS.md` (reglas del agente), `NORMS.md` del workspace
(normas globales), `docs/DISENO.md` (sistema de diseño) y `docs/PRUEBAS.md`
(checklist pre-deploy).

## Git / deploy

- `beta` = rama de trabajo; `main` = producción (GitHub Pages).
- NexusLib tiene autorización permanente de merge/push a `main` una vez
  verificado en standby (decisión del usuario 2026-12-01).
- **SW `nexuslib-cache-vNNN`**: subir `CACHE_NAME` en `service-worker.js`
  en cada cambio de `js/` o `css/` — si no, el usuario ve la versión vieja.
- **Post-deploy verificar**: curl del SW + asset clave en Pages (~1 min de
  propagación).

## Base de datos

- Prod y standby son **espejo permanente**: todo cambio de schema/RPC se
  aplica en ambos (`database/NN_*.sql` registrado en `apply_schema.py`).
- Pruebas que toquen DB → siempre contra **standby** (`?env=standby`,
  solo localhost).
- Items de biblioteca = catálogo común; tracking/stats = independientes
  por usuario (vínculos controlan visibilidad).

## UI / diseño (resumen de DISENO.md §8)

- i18n ES/EN **siempre a la par** — ninguna clave huérfana ni `t()` sin definir.
- `color-mix()` con tokens — prohibido `rgba()`/hex hardcodeado sin token.
- Estado activo = **superficie tintada `--pc`** (tinte oscuro + borde +
  glow) — nunca bloque claro que oculte textos/SVGs.
- Sin handlers inline (`onclick`/`onchange`) — `data-act`/`data-args`.
- Escapar datos de usuario en `innerHTML` (`escaparHTML`/`vinculosEsc`).
- Scrollbar global oculto — **prohibido** re-añadir por elemento.
- `overflow-x: clip` (no `hidden`) en html/body — `hidden` rompe `sticky`.
- Motion: solo transform/opacity; tokens `--t-*`/`--ease-*`; kill-switch
  `prefers-reduced-motion`.

## No-regresión

- No modificar funcionalidad que ya funciona sin motivo explícito:
  entender el flujo actual → cambio mínimo → verificar el camino tocado →
  documentar desviaciones.

## Verificación antes de deploy

`docs/PRUEBAS.md` (gate rápido) + `TESTING.md` (E2E amplio en releases
grandes). Post-deploy revisar `client_errors`.
