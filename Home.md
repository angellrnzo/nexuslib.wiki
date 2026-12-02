# NexusLib Wiki

Documentación del proyecto **NexusLib** — biblioteca personal compartida en pareja
(PWA vanilla HTML/CSS/JS + Supabase). Producción: GitHub Pages desde `main`.

## Páginas

- [[Diseño]] — sistema de diseño web: tokens, componentes, breakpoints,
  motion y el criterio generalizable a otros proyectos (fuente de verdad visual)
- [[Pruebas]] — checklist de verificación pre-deploy (estático, DB, live,
  manual, post-deploy)
- [[Normas]] — reglas obligatorias: git/deploy, DB espejo, diseño,
  no-regresión, verificación

## Documentos en el repo

La documentación viva vive junto al código en
[`master_nexuslib/NexusLib/docs/`](https://github.com/angellrnzo/nexuslib/tree/main/docs)
y estas páginas son su espejo en la wiki:

- `docs/DISENO.md` → [[Diseño]]
- `docs/PRUEBAS.md` → [[Pruebas]]
- `docs/standards/` — estándares por flujo (diseño UI/UX, desarrollo,
  coincidencia de elementos)
- `AGENTS.md` — reglas del agente (normas obligatorias, git/deploy,
  sección de diseño web)
- `HANDOFF.md` — estado granular del proyecto para la próxima sesión
- `AUDIT.md` — auditorías y deuda técnica (pendientes/resueltos)
- `MAPA.md` — mapa del código

## Reglas rápidas

- `beta` = rama de trabajo; `main` = producción (GitHub Pages).
- SW `nexuslib-cache-vNNN` — subir versión en cada cambio de assets.
- DB: prod + standby en espejo; migraciones en `database/NN_*.sql`
  registradas en `apply_schema.py`.
