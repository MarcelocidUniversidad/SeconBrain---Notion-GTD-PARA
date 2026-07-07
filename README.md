# Segundo Cerebro Personal v2.0

Sistema personal de gestión de vida: **GTD + PARA + Wearable Health Integration** (Redmi Watch 5 Active → Mi Fitness → Android Health Connect). PWA multiplataforma + APK Android.

**Stack:** React 18 + Vite + TypeScript + Tailwind + shadcn/ui · Clerk · Supabase (RLS) · Capacitor 5 · Vercel.

## Documentación del proyecto

| Documento | Descripción |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Reglas de desarrollo, convenciones, skills y estado actual del proyecto. |
| [`docs/requerimientos_v2.md`](docs/requerimientos_v2.md) | Requerimientos completos: RF, RNF, historias de usuario y arquitectura. |
| [`docs/PLAN_DESARROLLO.md`](docs/PLAN_DESARROLLO.md) | Plan por fases y tareas, con prompts listos para copiar/pegar en Claude Code. |

## Skills de Claude Code (`.claude/skills/`)

- **`cerebro-maestro`** — orquestador: ejecuta tareas del plan de forma trazable.
- **`db-migrations`** — migraciones Supabase + RLS + tipos TypeScript.
- **`nuevo-modulo`** — scaffold estándar de módulos.
- **`health-connect`** — integración wearable (plugin Kotlin, WorkManager, sync).
- **`ui-guidelines`** — dark mode, mobile-first, colores por módulo, accesibilidad.

## Cómo empezar

1. Abre Claude Code en la raíz del repo.
2. Copia el **Prompt de Arranque** de [`docs/PLAN_DESARROLLO.md`](docs/PLAN_DESARROLLO.md).
3. Avanza tarea por tarea (T1.1 → T6.4) copiando el prompt de cada una.
