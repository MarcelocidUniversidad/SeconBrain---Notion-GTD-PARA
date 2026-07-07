# Segundo Cerebro Personal v2.0 — Contexto y Reglas de Desarrollo

Sistema personal de gestión de vida: **GTD + PARA + Wearable Health Integration**.
PWA multiplataforma + APK Android para Marcelo Cid Cisternas.

## Documentos clave

| Documento | Ruta | Uso |
|---|---|---|
| Requerimientos v2.0 (Markdown) | `docs/requerimientos_v2.md` | Fuente de verdad de RF, RNF, HU y criterios de aceptación. Consultar SIEMPRE antes de implementar. |
| Requerimientos v2.0 (original) | `docs/requerimientos_v2.docx` | Documento original del usuario. No editar. |
| Plan de desarrollo | `docs/PLAN_DESARROLLO.md` | Fases, tareas (T#.#), prompts y skill a usar en cada tarea. |

## Dispositivo Wearable

- **Reloj:** Redmi Watch 5 Active
- **App puente:** Mi Fitness (Android)
- **Integración:** Android Health Connect SDK (`androidx.health.connect:connect-client`)
- **Datos disponibles:** pasos, FC, SpO₂, sueño (fases), peso, ejercicios, pausas activas, VO₂ máx
- **Flujo:** Reloj → Bluetooth → Mi Fitness → Health Connect → Plugin Capacitor (Kotlin) → React → Supabase

## Stack

- **Frontend:** React 18 + Vite + TypeScript + Tailwind CSS 3 + shadcn/ui
- **Routing:** React Router v6 (lazy loading por módulo)
- **Estado:** Zustand (UI) + TanStack Query (server state)
- **Auth:** Clerk (keys en `.env`)
- **BD:** Supabase PostgreSQL con RLS usando JWT de Clerk
- **Mobile:** Capacitor 5 + plugin Kotlin custom para Health Connect
- **Background sync:** WorkManager (Android, cada 30 min)
- **Deploy:** Vercel (auto desde GitHub main) · CI/CD: GitHub Actions

## Módulos del sistema (14) y sus colores

| Módulo | Color | Módulo | Color |
|---|---|---|---|
| GTD / Bandeja | `#2E86AB` | Biblioteca | `#27AE60` |
| Salud / Wearable | `#148F77` | Media | `#00BCD4` |
| GYM | `#C0392B` | Metas y Sueños | `#E91E63` |
| Hábitos | `#17A589` | Proyectos | `#E67E22` |
| Finanzas | `#1E8449` | Áreas | `#7D3C98` |
| Recursos | `#D4AC0D` | Recetas | `#FF7043` |
| Journal | `#607D8B` | Cronograma | (gris neutro) |

## Reglas de desarrollo (OBLIGATORIAS)

1. **Migraciones SQL** siempre en `/supabase/migrations/` con timestamp (`YYYYMMDDHHMMSS_descripcion.sql`) para cualquier cambio de BD. Nunca modificar el schema sin migración.
2. **TypeScript estricto** (`strict: true`). Interfaces en `/src/types/` para todas las tablas de Supabase.
3. **Cada módulo en su carpeta** `/src/pages/[modulo]/`. Los módulos son independientes: cambios en uno no rompen otros.
4. **Dark mode por defecto. Mobile-first** (funcional a 360px de ancho) en todos los componentes.
5. **RLS en toda nueva tabla** de Supabase usando el `user_id` derivado del JWT de Clerk. El usuario solo accede a sus propios datos.
6. **El plugin de Health Connect vive en** `/android/app/src/main/java/.../HealthConnectPlugin.kt` (Kotlin). Los WorkManager jobs también van en `/android` en Kotlin, no en React.
7. **Los hooks de React que leen Health Connect** son `useHealthConnect()` en `/src/hooks/`.
8. **Nunca hardcodear** `user_id`, API keys ni datos de salud en el código. Todo secret va en `.env` (nunca commiteado).
9. **Acciones frecuentes en máximo 2 taps** desde el dashboard (nueva tarea, tick de hábito, transacción).
10. **Accesibilidad:** componentes shadcn/ui, todos los íconos con `aria-label`, contraste WCAG AA en dark mode.
11. **Rendimiento:** lazy loading de rutas, paginación máx. 50 registros, sync HC no bloqueante para la UI.
12. **CLAUDE.md se actualiza al final de cada tarea/fase** (sección "Estado Actual" más abajo).
13. **Trazabilidad:** cada implementación debe citar los RF/HU/CA que cubre (están en `docs/requerimientos_v2.md`).

## Convenciones de código

- Tablas Supabase: `snake_case`, plural (`inbox_items`, `gym_sessions`)
- Componentes React: `PascalCase` (`InboxList.tsx`)
- Hooks: prefijo `use` (`useInbox.ts`, `useHealthConnect.ts`)
- Services de Supabase: `/src/services/` (uno por dominio: `tasksService.ts`)
- Tipos: `/src/types/` (uno por dominio, espejo de las tablas)
- Componentes compartidos: `/src/components/` · Componentes de módulo: `/src/pages/[modulo]/components/`
- Plugin Health Connect: `/android/.../HealthConnectPlugin.kt` · WorkManager: `/android/.../HealthSyncWorker.kt`

## Skills del proyecto (`.claude/skills/`)

| Skill | Cuándo usarla |
|---|---|
| `cerebro-maestro` | **Siempre al empezar una tarea del plan.** Orquesta: lee el estado, localiza la tarea en el plan, verifica requerimientos, delega en la skill especializada y cierra la tarea. |
| `db-migrations` | Crear/modificar tablas Supabase: migración SQL + RLS + índices + interfaces TS. |
| `nuevo-modulo` | Crear un módulo nuevo del sistema (carpeta, service, hooks, ruta, sidebar, CRUD). |
| `health-connect` | Todo lo relacionado con Fase 4: plugin Kotlin, WorkManager, mapeo HC → Supabase, `useHealthConnect()`. |
| `ui-guidelines` | Construir/revisar UI: dark mode, mobile-first, colores por módulo, FAB, navegación, accesibilidad. |

## Flujo de trabajo por tarea

1. Invocar `cerebro-maestro` con el ID de la tarea (ej: `T1.3`).
2. Leer la tarea en `docs/PLAN_DESARROLLO.md` y los RF/HU citados en `docs/requerimientos_v2.md`.
3. Implementar usando la skill especializada que indica el plan.
4. Verificar los criterios de aceptación (CA) listados en la tarea.
5. Actualizar la sección **Estado Actual** de este archivo.
6. Commit descriptivo (`feat(modulo): descripción — cubre RF-XX`).

## Estado Actual

- **Fase en curso:** Fase 0 — Planificación (skills + reglas + plan creados)
- **Último completado:** Skill maestra, skills especializadas, CLAUDE.md y PLAN_DESARROLLO.md
- **Próximo:** T1.1 — Setup del proyecto React + Vite + TypeScript + Tailwind + shadcn/ui
