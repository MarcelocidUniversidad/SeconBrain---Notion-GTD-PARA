# Plan de Desarrollo — Segundo Cerebro Personal v2.0

Planificación por fases → tareas → **prompts listos para copiar/pegar en Claude Code**, indicando la skill a usar en cada una. Trazable contra `docs/requerimientos_v2.md` (RF/RNF/HU/CA).

**Cómo usar este plan:**

1. Abre Claude Code en la raíz del repo.
2. Copia el **prompt de apertura de fase** de la fase en curso.
3. Ejecuta las tareas en orden copiando el **prompt de cada tarea** (una tarea por sesión/prompt).
4. Al terminar la fase, copia el **prompt de cierre de fase**.
5. El Estado Actual vive en `CLAUDE.md` y se actualiza en cada tarea.

**Skills disponibles:** `cerebro-maestro` (orquestador, siempre), `db-migrations`, `nuevo-modulo`, `health-connect`, `ui-guidelines`.

**MCPs recomendados** (requerimientos §7.2): Supabase MCP, GitHub MCP, Context7, Puppeteer MCP.

---

## Prompt de Arranque (una sola vez, al iniciar el proyecto)

```text
Usa la skill /cerebro-maestro. Eres mi asistente de desarrollo para mi Segundo Cerebro
Personal v2.0 (GTD + PARA + Wearable Health Integration, Redmi Watch 5 Active → Mi
Fitness → Android Health Connect).

Lee CLAUDE.md (reglas y estado), docs/PLAN_DESARROLLO.md (plan) y
docs/requerimientos_v2.md (requerimientos). Confírmame que entiendes el stack
(React 18 + Vite + TS + Tailwind + shadcn/ui, Clerk, Supabase con RLS, Capacitor 5,
Vercel), las 5 skills del proyecto y cuál es la próxima tarea según el Estado Actual.
No implementes nada todavía: solo resume el plan de la fase en curso.
```

---

# FASE 1 — Fundaciones (2 semanas)

**Entregables:** proyecto React+Vite+TS+Tailwind+shadcn, Clerk auth, schema base Supabase, AppShell con navegación, Bandeja de Entrada GTD con CRUD, deploy en Vercel.

### Prompt de apertura de Fase 1

```text
Usa la skill /cerebro-maestro. Iniciamos la FASE 1 — Fundaciones del plan
(docs/PLAN_DESARROLLO.md). Lista las tareas T1.1 a T1.6 con sus dependencias,
verifica qué prerequisitos externos necesito tener listos (cuentas Supabase, Clerk,
Vercel; .env) y actualiza el Estado Actual de CLAUDE.md a "Fase 1 en curso".
```

---

### T1.1 — Setup del proyecto

- **Objetivo:** proyecto base React 18 + Vite + TypeScript estricto + Tailwind 3 + shadcn/ui (tema dark por defecto) + React Router v6 + TanStack Query + Zustand + estructura de carpetas del CLAUDE.md.
- **Skills:** `cerebro-maestro` + `ui-guidelines`
- **Cubre:** RNF-14, RNF-17, base para RNF-01/03
- **Prompt:**

```text
Usa la skill /cerebro-maestro para ejecutar la tarea T1.1 del plan. Crea el proyecto
base: React 18 + Vite + TypeScript estricto + Tailwind CSS 3 + shadcn/ui con dark
mode por defecto (apóyate en la skill /ui-guidelines), React Router v6 con lazy
loading, TanStack Query y Zustand instalados y configurados, alias @/, ESLint +
Prettier, y la estructura de carpetas definida en CLAUDE.md (src/pages, src/components,
src/services, src/hooks, src/types, src/lib). Crea también /src/lib/modules.ts con el
registro de módulos y colores. Verifica con npm run build y tsc --noEmit, y actualiza
el Estado Actual de CLAUDE.md.
```

- **Verificación:** `npm run dev` levanta la app en dark mode; build y typecheck sin errores.

### T1.2 — Autenticación con Clerk

- **Objetivo:** login/logout con Clerk (Google OAuth), rutas protegidas, provider global, página de perfil mínima.
- **Skills:** `cerebro-maestro`
- **Cubre:** RNF-09, RNF-11
- **Depende de:** T1.1
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T1.2. Integra Clerk: ClerkProvider con
keys desde .env (crea .env.example, nunca commitees .env), pantalla de sign-in/sign-up,
protección de todas las rutas de la app, botón de usuario en el AppShell y hook para
obtener el user_id. Prepara el cliente de Supabase para usar el JWT de Clerk como auth
(RNF-09). Verifica el flujo completo login → app → logout y actualiza CLAUDE.md.
```

- **Verificación:** no se puede acceder a ninguna vista sin sesión; keys solo en `.env`.

### T1.3 — Schema base de Supabase

- **Objetivo:** migraciones iniciales: función `set_updated_at`, tablas `users`, `areas`, `inbox_items`, `tasks`, `projects` con RLS + interfaces TS.
- **Skills:** `cerebro-maestro` + `db-migrations`
- **Cubre:** RNF-08, RNF-19, base de RF-01/02
- **Depende de:** T1.2
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T1.3, apoyándote en la skill
/db-migrations. Crea las migraciones iniciales en /supabase/migrations/: (1) función
set_updated_at, (2) tabla users (perfil Clerk + metas de salud), (3) areas, (4)
inbox_items, (5) tasks (con tipo, fecha, contexto PC/Móvil/Casa/Salida/Llamada/Energía
Baja, área, proyecto, prioridad, tiempo estimado, notas — según RF-02), (6) projects.
Todas con RLS por auth.jwt()->>'sub' de Clerk, índices por user_id y triggers
updated_at. Genera las interfaces espejo en /src/types/ y el cliente Supabase en
/src/lib/supabase.ts. Actualiza CLAUDE.md.
```

- **Verificación:** migraciones aplican limpias; RLS activo en todas las tablas; tipos compilan.

### T1.4 — AppShell y navegación

- **Objetivo:** layout global: sidebar desktop colapsable con grupos de módulos y colores, drawer móvil, header, FAB global (aún sin lógica), estructura de rutas lazy de los 14 módulos con placeholders.
- **Skills:** `cerebro-maestro` + `ui-guidelines`
- **Cubre:** §8.3 navegación, RNF-15, base de RF-01
- **Depende de:** T1.1
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T1.4, aplicando la skill /ui-guidelines.
Construye el AppShell: sidebar izquierdo colapsable en desktop con los 14 módulos
agrupados (GTD · PARA · Salud/GYM/Hábitos · Vida) usando los colores e íconos de
/src/lib/modules.ts, drawer lateral en móvil, header con búsqueda (placeholder) y
usuario de Clerk, y un FAB flotante visible en todas las vistas (por ahora abre un
Sheet vacío). Crea las rutas lazy con página placeholder para cada módulo. Todo
funcional a 360px y en desktop. Actualiza CLAUDE.md.
```

- **Verificación:** navegación completa en móvil (360px) y desktop; dark mode; aria-labels.

### T1.5 — Bandeja de Entrada GTD (captura rápida CRUD)

- **Objetivo:** módulo GTD inicial: captura rápida desde el FAB y `Ctrl+N`, lista de bandeja, editar/eliminar ítems.
- **Skills:** `cerebro-maestro` + `nuevo-modulo` + `ui-guidelines`
- **Cubre:** RF-01, RF-02 (parcial), **HU-01 completa (CA-01a…e)**
- **Depende de:** T1.3, T1.4
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T1.5, con las skills /nuevo-modulo y
/ui-guidelines. Implementa el módulo GTD inicial en /src/pages/gtd/: captura rápida
HU-01 completa — el FAB global y Ctrl/Cmd+N abren el formulario cuyo único campo
obligatorio es Nombre (CA-01b), guarda en inbox_items en <1s con estado "Sin procesar"
(CA-01c), campos opcionales colapsados: tipo, fecha, contexto y área (CA-01d). Vista
Bandeja con lista ordenada por creación (más antiguo primero), editar y eliminar.
Contador de ítems de bandeja en el sidebar. Service + hooks TanStack Query según el
scaffold. Verifica CA-01a a CA-01e uno a uno y actualiza CLAUDE.md.
```

- **Verificación:** CA-01a…e ✅; captura funciona desde cualquier vista.

### T1.6 — Deploy en Vercel + CI

- **Objetivo:** deploy automático desde GitHub main en Vercel, GitHub Actions con typecheck+build en cada PR, PWA manifest mínimo.
- **Skills:** `cerebro-maestro`
- **Cubre:** stack §6.1 (Vercel, CI/CD), base RNF-01
- **Depende de:** T1.5
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T1.6. Prepara el deploy: configuración de
Vercel (vercel.json si hace falta, variables de entorno documentadas en README),
workflow de GitHub Actions que ejecute tsc --noEmit + build en cada PR, y manifest PWA
mínimo (nombre, íconos, theme dark). Documenta en README los pasos para conectar el
repo a Vercel. Actualiza CLAUDE.md.
```

- **Verificación:** CI verde; app desplegada accesible con login.

### Prompt de cierre de Fase 1

```text
Usa la skill /cerebro-maestro para cerrar la FASE 1. Ejecuta QA de la fase: build +
tsc sin errores, login/logout, captura rápida HU-01 (CA-01a..e) en 360px y desktop,
RLS verificado (un usuario no ve datos de otro), sin secrets en el código. Reporta
cada verificación ✅/❌, lista deuda técnica pendiente y actualiza el Estado Actual de
CLAUDE.md a "Fase 2 — Próximo: T2.1".
```

---

# FASE 2 — GTD Completo + PARA (2 semanas)

**Entregables:** flujo GTD completo (procesar, vistas, archivador, duplicados), Proyectos, Áreas, Recursos/Conocimiento, Dashboard Home, calendario básico.

### Prompt de apertura de Fase 2

```text
Usa la skill /cerebro-maestro. Iniciamos la FASE 2 — GTD Completo + PARA. Lista las
tareas T2.1 a T2.6, verifica que la Fase 1 está completa según CLAUDE.md y actualiza
el Estado Actual.
```

### T2.1 — Procesamiento de la Bandeja (Inbox Zero)

- **Skills:** `cerebro-maestro` + `ui-guidelines` · **Cubre:** **HU-02 (CA-02a…d)**, RF-02 completo · **Depende de:** T1.5
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T2.1 con la skill /ui-guidelines.
Implementa HU-02: al hacer tap en un ítem de la Bandeja se abre el panel de
procesamiento con las 5 opciones — Hacer (asignar área/fecha/contexto → pasa a tasks),
Delegar (En Espera + responsable), Incubar (Algún Día/Quizás), Archivar, Eliminar
(CA-02b). El ítem procesado desaparece de la Bandeja y aparece en su vista destino
(CA-02c); el contador del sidebar se actualiza en tiempo real (CA-02d). Verifica
CA-02a..d y actualiza CLAUDE.md.
```

### T2.2 — Vistas GTD: Hoy, Próximas Acciones, Algún Día

- **Skills:** `cerebro-maestro` + `ui-guidelines` · **Cubre:** RF-03, RF-04, RF-05, RF-08, **HU-03 (CA-03a…f)** · **Depende de:** T2.1
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T2.2 con la skill /ui-guidelines. Crea las
vistas GTD: "Hoy" (solo tareas con fecha = hoy, orden prioridad→contexto, checkbox de
completar en 1 tap, completadas tachadas al fondo, mensaje motivacional si está vacía
— HU-03 CA-03a..f), "Próximas Acciones" filtrada por contexto (RF-04) y "Algún Día /
Quizás" (RF-05). Cada tarea muestra nombre, ícono de contexto, color de área y tiempo
estimado. Verifica los CA y actualiza CLAUDE.md.
```

### T2.3 — Proyectos y Áreas (PARA)

- **Skills:** `cerebro-maestro` + `nuevo-modulo` · **Cubre:** RF-48 · **Depende de:** T1.3
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T2.3 con la skill /nuevo-modulo. Crea los
módulos Proyectos y Áreas: CRUD completo, proyectos con estado/objetivo/fechas y
vinculación de tareas y áreas (RF-48); áreas con color identificador usado en todo el
sistema. Vista de detalle de proyecto con sus tareas vinculadas. Actualiza CLAUDE.md.
```

### T2.4 — Recursos / Conocimiento

- **Skills:** `cerebro-maestro` + `nuevo-modulo` + `db-migrations` · **Cubre:** RF-49, **HU-12 (CA-12a…c;** 12d/e quedan para Fase 5**)** · **Depende de:** T2.3
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T2.4 con las skills /db-migrations y
/nuevo-modulo. Crea el módulo Recursos/Conocimiento unificado: tabla resources
(migración + RLS + tipos), CRUD con URL, título, tipo (Link/Nota/Video/Artículo),
nivel de pirámide (Dato/Información/Conocimiento/Sabiduría), área vinculada y notas
(CA-12a). Los nuevos entran "Por procesar" (CA-12b); al subir a Conocimiento/Sabiduría
sugerir crear Nota de Conocimiento vinculada (CA-12c). Paginación de 50. La exportación
Obsidian y Cmd+K quedan para Fase 5 — no las implementes. Actualiza CLAUDE.md.
```

### T2.5 — Dashboard Home

- **Skills:** `cerebro-maestro` + `ui-guidelines` · **Cubre:** RNF-16, §8.1 (densidad), preparación HU-05 · **Depende de:** T2.2, T2.4
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T2.5 con la skill /ui-guidelines. Crea el
Dashboard Home denso e informativo: tareas de Hoy con tick rápido, contador de Bandeja,
"Recursos por procesar", proyectos activos, y placeholders reservados para hábitos del
día y métricas del wearable (se conectan en Fases 3-4). Acciones frecuentes a ≤2 taps
(RNF-16). Mobile-first 360px. Actualiza CLAUDE.md.
```

### T2.6 — Calendario, Archivador, Revisión Semanal y anti-duplicados

- **Skills:** `cerebro-maestro` + `ui-guidelines` · **Cubre:** RF-07, RF-09, RF-10, vista calendario básica · **Depende de:** T2.2
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T2.6 con la skill /ui-guidelines.
Implementa: (1) vista Calendario mensual básica de tareas con fecha; (2) Archivador —
tareas completadas con timestamp de cierre movidas automáticamente (RF-09); (3)
Revisión Semanal guiada con checklist GTD (RF-07); (4) detección de duplicados al
crear tareas/ítems con título similar (normalización + similitud) con aviso y opción
de crear igual (RF-10). Verifica y actualiza CLAUDE.md.
```

### Prompt de cierre de Fase 2

```text
Usa la skill /cerebro-maestro para cerrar la FASE 2. QA: flujo GTD end-to-end
(capturar → procesar → Hoy → completar → Archivador), HU-02 y HU-03 completas,
Proyectos/Áreas/Recursos con RLS, dashboard a 360px, duplicados detectados. Reporta
✅/❌ por CA, registra deuda técnica y actualiza CLAUDE.md a "Fase 3 — Próximo: T3.1".
```

---

# FASE 3 — Módulos Específicos (5 semanas)

**Entregables:** Hábitos, GYM (manual), Finanzas, Biblioteca, Media, Metas/Sueños, Recetas, Journal, Cronograma.

### Prompt de apertura de Fase 3

```text
Usa la skill /cerebro-maestro. Iniciamos la FASE 3 — Módulos Específicos (T3.1 a
T3.8). Verifica Fase 2 completa y actualiza el Estado Actual de CLAUDE.md.
```

### T3.1 — Módulo Hábitos

- **Skills:** `cerebro-maestro` + `db-migrations` + `nuevo-modulo` + `ui-guidelines` · **Cubre:** RF-31, RF-33, RF-34, RF-35, **HU-13 (CA-13a…d)** · **Depende de:** Fase 2
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T3.1 con las skills /db-migrations,
/nuevo-modulo y /ui-guidelines. Crea el módulo Hábitos: tablas habits (nombre, tipo
Sí/No o Cantidad, meta diaria, ícono, color, campo hc_metric opcional para Fase 4) y
habit_logs (con flag is_auto). Checklist del día con tick rápido en la vista y en el
Dashboard (RF-33), grid semanal filas=hábitos columnas=días navegable por semanas
(RF-35, CA-13b), racha actual/máxima y % cumplimiento día/semana/mes/año (RF-34,
CA-13a/d). Verifica HU-13 y actualiza CLAUDE.md.
```

### T3.2 — Recordatorios de hábitos

- **Skills:** `cerebro-maestro` · **Cubre:** RF-36, CA-13c · **Depende de:** T3.1
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T3.2. Agrega recordatorios de hábitos:
notificaciones push/web a horarios configurables por hábito (RF-36) y alerta cuando un
hábito lleva 3 días consecutivos sin completar (CA-13c). En web usa la Notification
API con permiso del usuario; deja la capa preparada para notificaciones locales de
Capacitor en Fase 6. Actualiza CLAUDE.md.
```

### T3.3 — GYM: catálogo y rutinas

- **Skills:** `cerebro-maestro` + `db-migrations` + `nuevo-modulo` · **Cubre:** RF-27, RF-28, RF-30 · **Depende de:** Fase 2
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T3.3 con las skills /db-migrations y
/nuevo-modulo. Crea el módulo GYM (parte 1): tablas gym_exercises y gym_routines.
Catálogo de ejercicios con grupo muscular, tipo, equipamiento y recursos vinculados
(RF-28, integrando el módulo Recursos filtrado por área GYM — RF-30). Gestión de
rutinas vinculando ejercicios del catálogo (RF-27). Actualiza CLAUDE.md.
```

### T3.4 — GYM: sesiones y progresión

- **Skills:** `cerebro-maestro` + `db-migrations` + `ui-guidelines` · **Cubre:** RF-24, RF-26, RF-29 (parte manual), **HU-11 (CA-11a…d;** 11e en Fase 4**)** · **Depende de:** T3.3
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T3.4 con las skills /db-migrations y
/ui-guidelines. GYM parte 2: tabla gym_sessions (peso, series, reps objetivo/logradas,
RIR, RPE, notas; campos avg_hr/max_hr/source reservados para HC). Registro de sesión
desde rutina o libre (CA-11a/b), detección de nuevo récord de peso al guardar
(CA-11c), historial con volumen total (CA-11d), gráfico de progresión por ejercicio
peso máx/semana-mes con Recharts (RF-26), y dashboard GYM con última sesión y días
desde el último entreno (RF-29 parte manual). Verifica CA-11a..d y actualiza CLAUDE.md.
```

### T3.5 — Finanzas: transacciones y dashboard

- **Skills:** `cerebro-maestro` + `db-migrations` + `nuevo-modulo` + `ui-guidelines` · **Cubre:** RF-37, RF-38, RF-42, **HU-09 (CA-09a…e)** · **Depende de:** Fase 2
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T3.5 con las skills /db-migrations,
/nuevo-modulo y /ui-guidelines. Módulo Finanzas (parte 1): tablas
finance_transactions, finance_categories, finance_accounts. Registro rápido HU-09:
botón "+" en el dashboard de finanzas que abre bottom sheet/modal (CA-09a), campos
mínimos monto/tipo/categoría (CA-09b), categoría más usada preseleccionada (CA-09c),
actualización sin recarga (CA-09d/e). Dashboard financiero: ingresos, gastos, saldo
neto del mes y gráfico de gastos por categoría (RF-38). Verifica HU-09 y actualiza
CLAUDE.md.
```

### T3.6 — Finanzas: presupuestos, metas y wishlist

- **Skills:** `cerebro-maestro` + `db-migrations` + `ui-guidelines` · **Cubre:** RF-39, RF-40, RF-41, **HU-10 (CA-10a…e)** · **Depende de:** T3.5
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T3.6 con las skills /db-migrations y
/ui-guidelines. Finanzas parte 2: tablas finance_budgets, finance_goals y wishlist.
Presupuesto mensual por categoría con barra real/presupuesto y semáforo — rojo
excedido, amarillo 80-100% (HU-10 CA-10a..c), configuración en Ajustes de Finanzas
(CA-10d), reinicio automático el día 1 (CA-10e). Metas de ahorro con progreso (RF-40)
y lista de deseos vinculada a áreas (RF-41). Verifica HU-10 y actualiza CLAUDE.md.
```

### T3.7 — Biblioteca y Media

- **Skills:** `cerebro-maestro` + `db-migrations` + `nuevo-modulo` · **Cubre:** RF-43, RF-44 · **Depende de:** Fase 2
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T3.7 con las skills /db-migrations y
/nuevo-modulo. Crea dos módulos: Biblioteca (tabla books: estado de lectura, página
actual, calificación, notas vinculadas a Recursos — RF-43) y Media (tabla media:
películas/series/anime con estado, temporada/capítulo actual y calificación — RF-44).
CRUD completo con el scaffold estándar. Actualiza CLAUDE.md.
```

### T3.8 — Metas/Sueños, Recetas, Journal y Cronograma

- **Skills:** `cerebro-maestro` + `db-migrations` + `nuevo-modulo` · **Cubre:** RF-45, RF-46, RF-47 (sin HC), RF-50 · **Depende de:** Fase 2
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T3.8 con las skills /db-migrations y
/nuevo-modulo. Crea los módulos restantes: (1) Metas y Sueños — dreams_goals con
horizonte corto/medio/largo plazo y vínculo a proyectos (RF-46); (2) Recetas — recipes
+ weekly_menu con ingredientes, preparación, macros y menú semanal (RF-45); (3)
Journal — daily_journal con preguntas estructuradas y sección "Biométricos del día"
con campos manuales por ahora (el auto-llenado HC llega en Fase 4) (RF-47); (4)
Cronograma — ideal_schedule con bloques semanales editables (RF-50). Actualiza
CLAUDE.md.
```

### Prompt de cierre de Fase 3

```text
Usa la skill /cerebro-maestro para cerrar la FASE 3. QA: los 9 módulos nuevos operan
con CRUD + RLS, HU-09/10/11/13 verificadas CA por CA, dashboard Home muestra hábitos
del día, todo usable a 360px, paginación en listas largas, módulos independientes
(ningún import cruzado entre pages). Reporta ✅/❌ y actualiza CLAUDE.md a
"Fase 4 — Próximo: T4.1".
```

---

# FASE 4 — Health Connect (2 semanas)

**Entregables:** APK base Capacitor, plugin Kotlin HC, WorkManager sync 30 min, Dashboard Salud, auto-fill Journal, auto-complete hábitos, GYM con datos HC.

### Prompt de apertura de Fase 4

```text
Usa la skill /cerebro-maestro con la skill /health-connect. Iniciamos la FASE 4 —
Health Connect (T4.1 a T4.6). Lee la sección 2 completa de docs/requerimientos_v2.md
(arquitectura wearable), verifica Fase 3 completa y que tengo: Android Studio, un
dispositivo/emulador Android 9+, Mi Fitness con Health Connect habilitado. Actualiza
CLAUDE.md.
```

### T4.1 — Capacitor + APK base

- **Skills:** `cerebro-maestro` + `health-connect` · **Cubre:** RNF-23, RNF-24 · **Depende de:** Fase 3
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T4.1 con la skill /health-connect. Agrega
Capacitor 5 al proyecto: plataforma Android (minSdk 28), configuración de build, la
PWA corriendo como APK en emulador/dispositivo, con la sesión de Clerk funcionando en
el WebView. Sin plugin HC todavía. Documenta en README cómo compilar el APK debug.
Actualiza CLAUDE.md.
```

### T4.2 — Tablas de salud + plugin Kotlin de Health Connect

- **Skills:** `cerebro-maestro` + `health-connect` + `db-migrations` · **Cubre:** RF-11, §2.4, **HU-04 (CA-04a/b/f)** · **Depende de:** T4.1
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T4.2 con las skills /db-migrations y
/health-connect. (1) Migraciones de las 5 tablas de salud: daily_health_summary,
sleep_sessions, heart_rate_series, biometric_logs, health_sync_logs (campos en
requerimientos §2.4) + tipos TS. (2) Plugin Capacitor custom HealthConnectPlugin.kt:
dependencia connect-client, permisos en AndroidManifest (READ_STEPS, READ_HEART_RATE,
READ_SLEEP, READ_EXERCISE, READ_TOTAL_CALORIES_BURNED, READ_WEIGHT,
READ_OXYGEN_SATURATION, READ_DISTANCE, READ_RESTING_HEART_RATE, READ_VO2_MAX), métodos
isAvailable/requestPermissions/getGrantedPermissions/syncNow/getLastSyncStatus, y hook
useHealthConnect() en /src/hooks/. Solicitud de permisos en el primer uso (CA-04a),
sync inicial de 7 días (CA-04b), modo degradado sin permisos o en web (CA-04f, RF-20).
Verifica en dispositivo y actualiza CLAUDE.md.
```

### T4.3 — WorkManager: sync en background

- **Skills:** `cerebro-maestro` + `health-connect` · **Cubre:** RF-12, RNF-05, **HU-04 (CA-04c/d/e)** · **Depende de:** T4.2
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T4.3 con la skill /health-connect. Crea
HealthSyncWorker.kt: PeriodicWorkRequest cada 30 min con constraints de red y batería
(RF-12, RNF-05), lectura incremental con change tokens por Record Type, upsert en
Supabase (REST con JWT persistido), mapeo Record→tabla según la skill, registro en
health_sync_logs. Indicador "Último sync: hace X min" en el Dashboard (CA-04d) y
último valor conocido con timestamp cuando no hay datos del día (CA-04e). Verifica
HU-04 completa y actualiza CLAUDE.md.
```

### T4.4 — Dashboard de Salud

- **Skills:** `cerebro-maestro` + `health-connect` + `ui-guidelines` · **Cubre:** RF-13, RF-14, RF-15, RF-21, RF-23, **HU-05 (CA-05a…e)** · **Depende de:** T4.3
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T4.4 con las skills /health-connect y
/ui-guidelines. Construye el Dashboard de Salud (módulo Salud, color #148F77) con las
5 filas de widgets de requerimientos §2.5: actividad del día, cardiovascular
(FC 24h), sueño con fases en barras apiladas (RF-15, CA-05e), bienestar
(estrés/peso/vitalidad) y entrenamientos recientes. Barras de progreso vs metas
personales configurables en Ajustes (RF-21) con semáforo verde/amarillo/rojo
(CA-05d), tap en métrica → detalle con gráfico 7 días (CA-05c) y tendencias 7/30/90
días (RF-14), peso con línea de meta (RF-23). En web: ingreso manual (RF-20).
Verifica HU-05 y actualiza CLAUDE.md.
```

### T4.5 — Auto-complete de hábitos + auto-fill de Journal

- **Skills:** `cerebro-maestro` + `health-connect` · **Cubre:** RF-18, RF-19, RF-32, **HU-07 (CA-07a…d)**, **HU-08 (CA-08a…e)** · **Depende de:** T4.3
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T4.5 con la skill /health-connect.
Implementa los post-procesos de sync: (1) HU-08 — vincular hábitos a métricas HC
(pasos/calorías/pausas activas) (CA-08a), auto-completar con is_auto=true cuando
valor ≥ meta (CA-08b), ícono de reloj en auto-completados (CA-08c), desmarcable por
el usuario (CA-08d), racha cuenta días auto (CA-08e). (2) HU-07 — el Journal del día
se pre-llena con sueño, FC promedio, SpO₂, estrés y pasos desde daily_health_summary
(CA-07a), editable (CA-07b), placeholder "No hay datos del reloj" si faltan (CA-07c),
sección "Biométricos del día" diferenciada (CA-07d). Verifica ambas HU y actualiza
CLAUDE.md.
```

### T4.6 — GYM con datos de Health Connect + alertas

- **Skills:** `cerebro-maestro` + `health-connect` · **Cubre:** RF-16, RF-17, RF-22, RF-25, RF-29 completo, **HU-06 (CA-06a…e)**, CA-11e · **Depende de:** T4.3
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T4.6 con la skill /health-connect.
Completa el GYM con datos del reloj: importar ExerciseSessionRecord como gym_sessions
con source='health_connect' y dedup por hc_record_id (RF-16, CA-06a), mostrando tipo,
duración, distancia, kcal y FC prom/máx (CA-06b), ícono de reloj diferenciador
(CA-06c), notas del usuario sin perder datos originales (CA-06d). Fusionar FC con
sesiones manuales solapadas (CA-11e). Carga de entrenamiento semanal calculada
(RF-17) y dashboard GYM completo con FC, VO₂ máx y carga (RF-29). Alerta de FC en
reposo fuera de rango configurable (RF-22). Verifica HU-06 — incluida la sesión de
ciclismo del 24/06 visible (CA-06e) — y actualiza CLAUDE.md.
```

### Prompt de cierre de Fase 4

```text
Usa la skill /cerebro-maestro para cerrar la FASE 4. QA en dispositivo Android real:
HU-04/05/06/07/08 CA por CA, sync background 30 min verificado, RNF-05 (UI no
bloqueada), RNF-10 (solo resúmenes salvo FC de sesión), RNF-12 (revocar permisos no
rompe), modo web degradado. Reporta ✅/❌ y actualiza CLAUDE.md a
"Fase 5 — Próximo: T5.1".
```

---

# FASE 5 — Integraciones (2 semanas)

**Entregables:** Google Calendar sync bidireccional, export Obsidian, PWA completa offline, búsqueda global Cmd+K.

### Prompt de apertura de Fase 5

```text
Usa la skill /cerebro-maestro. Iniciamos la FASE 5 — Integraciones (T5.1 a T5.4).
Verifica Fase 4 completa y que tengo Google Cloud Console con OAuth2 configurado.
Actualiza CLAUDE.md.
```

### T5.1 — Google Calendar sync bidireccional

- **Skills:** `cerebro-maestro` + `db-migrations` · **Cubre:** RF-06 · **Depende de:** Fase 2
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T5.1 con la skill /db-migrations.
Implementa la sincronización bidireccional con Google Calendar (API v3 + OAuth2):
tareas con fecha se crean/actualizan como eventos, y cambios de fecha en GCal
actualizan la tarea. Tabla gcal_sync para estado de sincronización y mapeo
task↔event, resolución de conflictos por updated_at más reciente, tokens OAuth
seguros (nunca en código, RNF-11). Verifica RF-06 con una cuenta real y actualiza
CLAUDE.md.
```

### T5.2 — Exportación a Obsidian

- **Skills:** `cerebro-maestro` · **Cubre:** RF-49 (export), CA-12d · **Depende de:** T2.4
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T5.2. Implementa la exportación a
Obsidian: recursos y notas de conocimiento como archivos .md con frontmatter YAML
(título, tipo, nivel, área, fecha) y [[wikilinks]] entre recursos/áreas/proyectos
(CA-12d). Exportación individual y masiva (zip). Verifica abriendo el resultado en un
vault de Obsidian y actualiza CLAUDE.md.
```

### T5.3 — PWA completa: offline + cola de operaciones

- **Skills:** `cerebro-maestro` · **Cubre:** RNF-06, RNF-07, RNF-01/02 · **Depende de:** Fase 3
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T5.3. Completa la PWA: service worker
(vite-plugin-pwa) con precache del shell y cache de datos de TanStack Query
persistido, modo offline mostrando los últimos datos sincronizados (RNF-06), cola de
operaciones offline que reintenta al recuperar conexión (RNF-07), indicador de estado
de conexión. Mide carga inicial <3s en 4G y TTI <5s (RNF-01/02) con Lighthouse y
reporta los números. Actualiza CLAUDE.md.
```

### T5.4 — Búsqueda global Cmd+K

- **Skills:** `cerebro-maestro` + `ui-guidelines` · **Cubre:** §8.3, CA-12e · **Depende de:** Fase 3
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T5.4 con la skill /ui-guidelines.
Implementa la búsqueda global Cmd+K (cmdk de shadcn): busca en tareas, recursos
(título/URL/etiquetas — CA-12e), proyectos, notas, hábitos y demás módulos, con
resultados agrupados por módulo con su color, navegación por teclado y acciones
rápidas (nueva tarea, ir a módulo). Actualiza CLAUDE.md.
```

### Prompt de cierre de Fase 5

```text
Usa la skill /cerebro-maestro para cerrar la FASE 5. QA: sync GCal en ambos sentidos,
export Obsidian válido, PWA instalable + offline + cola verificada cortando la red,
Cmd+K desde cualquier vista, Lighthouse reportado. Reporta ✅/❌ y actualiza CLAUDE.md
a "Fase 6 — Próximo: T6.1".
```

---

# FASE 6 — Mobile + Pulido (3 semanas)

**Entregables:** APK final, widget Android, responsive completo, migración de datos Notion, QA general.

### Prompt de apertura de Fase 6

```text
Usa la skill /cerebro-maestro. Iniciamos la FASE 6 — Mobile + Pulido (T6.1 a T6.4).
Verifica Fase 5 completa y que tengo los exports de Notion (CSV/Markdown) y de Mi
Fitness (90 días JSON/CSV) disponibles. Actualiza CLAUDE.md.
```

### T6.1 — APK final: tab bar + widget Android

- **Skills:** `cerebro-maestro` + `health-connect` + `ui-guidelines` · **Cubre:** §8.3 (tab bar), widget (§1.2), RF-36 nativo · **Depende de:** Fase 5
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T6.1 con las skills /health-connect y
/ui-guidelines. Pule el APK: tab bar inferior nativa-like con Dashboard/GTD/Salud/
Hábitos/GYM (§8.3), notificaciones locales de Capacitor para recordatorios de hábitos,
y widget Android de pantalla de inicio con hábitos del día y pasos (Capacitor
Community Widget o AppWidget nativo). Build de release firmado documentado en README.
Actualiza CLAUDE.md.
```

### T6.2 — Responsive y pulido móvil

- **Skills:** `cerebro-maestro` + `ui-guidelines` · **Cubre:** RNF-15, RNF-16, RNF-21, RNF-22 · **Depende de:** T6.1
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T6.2 con la skill /ui-guidelines. Auditoría
responsive y de accesibilidad de TODOS los módulos: cada vista funcional a 360px
(RNF-15), acciones frecuentes ≤2 taps (RNF-16), aria-labels en todos los íconos
(RNF-21), contraste AA en dark (RNF-22), targets táctiles ≥44px. Recorre módulo por
módulo, lista los problemas encontrados y corrígelos. Actualiza CLAUDE.md.
```

### T6.3 — Migración de datos desde Notion y Mi Fitness

- **Skills:** `cerebro-maestro` + `db-migrations` · **Cubre:** §9 completo · **Depende de:** T6.1
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T6.3 con la skill /db-migrations. Crea
scripts de migración (en /scripts/) desde los exports de Notion según el inventario de
requerimientos §9.1: tareas/bandeja (deduplicando las 8+ entradas repetidas de
"Revisar y arreglar filtros del dashboard de finanzas" — §9.2), proyectos, áreas,
recursos, hábitos+logs, GYM, finanzas históricas, libros, media, recetas, metas y
cronograma. Además importa los 90 días de export de Mi Fitness a
daily_health_summary/sleep_sessions/biometric_logs. Los scripts son idempotentes,
reportan filas insertadas/omitidas y validan contra los tipos TS. Actualiza CLAUDE.md.
```

### T6.4 — QA general y cierre del proyecto

- **Skills:** `cerebro-maestro` · **Cubre:** verificación global RF-01…RF-50, RNF-01…RNF-25, HU-01…HU-13 · **Depende de:** T6.2, T6.3
- **Prompt:**

```text
Usa la skill /cerebro-maestro para la tarea T6.4 — QA final. Recorre la matriz
completa de docs/requerimientos_v2.md: los 50 RF, los 25 RNF y las 13 HU con todos
sus CA. Genera docs/QA_FINAL.md con el estado ✅/⚠️/❌ de cada uno, evidencia y
pendientes. Corrige los ❌ de prioridad ALTA. Actualiza CLAUDE.md a "v2.0 completada"
con el resumen final.
```

### Prompt de cierre de Fase 6

```text
Usa la skill /cerebro-maestro para cerrar la FASE 6 y el proyecto. Confirma:
docs/QA_FINAL.md completo, APK instalado y funcionando con el Redmi Watch 5 Active
real, datos de Notion migrados y verificados, deploy de producción en Vercel al día.
Actualiza CLAUDE.md con el estado final y lista las ideas para v2.1.
```

---

## Matriz de trazabilidad rápida

| Requerimiento | Tarea(s) |
|---|---|
| RF-01, RF-02, HU-01 | T1.5, T2.1 |
| RF-03…05, RF-08, HU-03 | T2.2 |
| RF-06 | T5.1 |
| RF-07, RF-09, RF-10 | T2.6 |
| RF-11 | T4.2 |
| RF-12 | T4.3 |
| RF-13…15, RF-21, RF-23, HU-05 | T4.4 |
| RF-16, RF-17, RF-22, RF-25, RF-29, HU-06 | T4.6 (base manual: T3.4) |
| RF-18, RF-19, RF-32, HU-07, HU-08 | T4.5 |
| RF-20 | T4.2, T4.4 |
| RF-24, RF-26, HU-11 | T3.4 |
| RF-27, RF-28, RF-30 | T3.3 |
| RF-31, RF-33…35, HU-13 | T3.1 |
| RF-36 | T3.2, T6.1 |
| RF-37, RF-38, RF-42, HU-09 | T3.5 |
| RF-39…41, HU-10 | T3.6 |
| RF-43, RF-44 | T3.7 |
| RF-45…47, RF-50 | T3.8 (+T4.5 auto-fill) |
| RF-48 | T2.3 |
| RF-49, HU-12 | T2.4, T5.2 |
| HU-02 | T2.1 |
| HU-04 | T4.2, T4.3 |
| RNF seguridad/mantenibilidad | T1.3 y toda migración (skill db-migrations) |
| RNF rendimiento/offline | T1.6, T5.3 |
| RNF usabilidad/accesibilidad | skill ui-guidelines + T6.2 |
| Migración Notion (§9) | T6.3 |
