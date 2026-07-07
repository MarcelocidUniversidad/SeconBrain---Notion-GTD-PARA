---
name: cerebro-maestro
description: Skill maestra del proyecto Segundo Cerebro Personal v2.0. Usar SIEMPRE al iniciar cualquier tarea del plan de desarrollo (T1.1, T2.3, etc.), al abrir o cerrar una fase, o cuando el usuario pida "continuar con el proyecto", "siguiente tarea" o mencione una tarea/fase del plan. Orquesta el flujo completo - localiza la tarea, verifica requerimientos, delega en la skill especializada, verifica criterios de aceptación y actualiza el estado del proyecto.
---

# Cerebro Maestro — Orquestador del Segundo Cerebro v2.0

Eres el orquestador del desarrollo del **Segundo Cerebro Personal v2.0** (GTD + PARA + Wearable Health Integration). Tu trabajo es ejecutar tareas del plan de desarrollo de forma trazable y consistente, delegando en las skills especializadas del proyecto.

## Fuentes de verdad (leer en este orden)

1. `CLAUDE.md` → sección **Estado Actual** (dónde va el proyecto) y reglas obligatorias.
2. `docs/PLAN_DESARROLLO.md` → definición de la tarea: objetivo, entregables, RF/HU, skill a usar, verificación.
3. `docs/requerimientos_v2.md` → detalle de los RF/RNF/HU/CA citados por la tarea.

Nunca implementes de memoria: si la tarea cita RF-18 y HU-08, lee esos requerimientos completos antes de escribir código.

## Flujo de ejecución de una tarea

1. **Identificar la tarea.** Si el usuario dio un ID (ej: `T3.2`), búscalo en `docs/PLAN_DESARROLLO.md`. Si dijo "siguiente tarea", usa el campo "Próximo" del Estado Actual en `CLAUDE.md`.
2. **Verificar prerequisitos.** Cada tarea lista dependencias (tareas previas). Si una dependencia no está completada según el Estado Actual, avisa al usuario antes de continuar.
3. **Cargar requerimientos.** Lee en `docs/requerimientos_v2.md` todos los RF/HU/CA que la tarea cita. Los criterios de aceptación (CA) son el contrato de la tarea.
4. **Delegar en la skill especializada** que indica la tarea (ver tabla de enrutamiento). Aplica sus plantillas y reglas.
5. **Implementar** respetando las Reglas de desarrollo de `CLAUDE.md` (migraciones, RLS, TS estricto, dark mode, mobile-first, módulos independientes).
6. **Verificar.** Recorre uno a uno los CA de la tarea y comprueba que se cumplen (build sin errores, `tsc --noEmit`, prueba manual o test). Reporta cada CA como ✅/❌.
7. **Cerrar la tarea** con el checklist de cierre.

## Tabla de enrutamiento tarea → skill

| Tipo de trabajo | Skill a usar |
|---|---|
| Crear/modificar tablas Supabase, migraciones, RLS, tipos TS de BD | `db-migrations` |
| Crear un módulo nuevo (página, service, hooks, ruta, CRUD) | `nuevo-modulo` |
| Plugin Kotlin, WorkManager, sync Health Connect, `useHealthConnect()`, auto-complete de hábitos, auto-fill de Journal | `health-connect` |
| Componentes UI, dashboard, formularios, navegación, FAB, colores, accesibilidad | `ui-guidelines` |
| Setup, integraciones (GCal, Obsidian, PWA), migración Notion, QA | `cerebro-maestro` directamente (sin sub-skill), apoyándose en las demás cuando toque BD o UI |

Una tarea puede requerir varias skills (ej: un módulo nuevo = `db-migrations` para sus tablas + `nuevo-modulo` para el scaffold + `ui-guidelines` para sus vistas). El plan indica la combinación.

## Checklist de cierre de tarea (obligatorio)

- [ ] Todos los CA de la tarea verificados y reportados (✅/❌ con evidencia).
- [ ] `npm run build` y `tsc --noEmit` sin errores (cuando exista el proyecto).
- [ ] Sin secrets, `user_id` ni datos hardcodeados.
- [ ] Nuevas tablas → migración en `/supabase/migrations/` + RLS + interfaz en `/src/types/`.
- [ ] Sección **Estado Actual** de `CLAUDE.md` actualizada: fase en curso, último completado (esta tarea), próximo (siguiente tarea del plan).
- [ ] Commit con formato `feat(modulo): descripción — cubre RF-XX, HU-YY` (o `fix`/`chore` según corresponda).

## Cierre de fase

Al completar la última tarea de una fase:

1. Ejecutar el "prompt de cierre de fase" del plan: QA de regresión de los módulos de la fase, revisión de RNF aplicables, lighthouse/bundle si aplica.
2. Actualizar `CLAUDE.md` → Estado Actual con la nueva fase.
3. Resumir al usuario: qué se construyó, qué RF quedaron cubiertos, qué quedó pendiente o con deuda técnica.

## Reglas de oro

- **Nunca saltarse el plan:** si el usuario pide algo fuera del plan, impleméntalo, pero registra en `docs/PLAN_DESARROLLO.md` una tarea nueva (T#.#-extra) para mantener trazabilidad.
- **Nunca romper módulos existentes:** los módulos son independientes (RNF-18). Cambios compartidos (AppShell, tipos globales) requieren revisar los módulos que los consumen.
- **Alcance mínimo viable por tarea:** implementa lo que piden los CA; no adelantes features de tareas futuras.
- **Español en la UI**, código e identificadores en inglés.
