# Segundo Cerebro Personal v2.0 — Requerimientos

**Sistema:** GTD + PARA + Wearable Health Integration
**Wearable:** Redmi Watch 5 Active · Mi Fitness · Android Health Connect · PWA · Multiplataforma
**Autor:** Marcelo Cid Cisternas · **Versión:** 2.0 — Junio 2026 · **Estado:** Aprobado — Listo para Claude Code

> Documento fuente original: `docs/requerimientos_v2.docx`. Este Markdown es la conversión fiel para consulta por Claude Code.

---

## 1. Contexto del Sistema y Visión

### 1.1 Descripción General

El Segundo Cerebro Personal es una aplicación web progresiva (PWA) empaquetable como APK Android, diseñada para que Marcelo Cid Cisternas gestione integralmente su vida personal usando GTD + PARA. La versión 2.0 incorpora integración completa con el smartwatch Redmi Watch 5 Active a través de Android Health Connect, permitiendo que los datos de salud, entrenamiento, sueño y vitalidad del reloj se sincronicen automáticamente con el sistema.

### 1.2 Problema que Resuelve

- Notion no permite gestionar eficientemente la clasificación de recursos ni conectar módulos entre sí.
- Los datos del smartwatch (pasos, sueño, FC, SpO₂, estrés, peso) viven aislados en Mi Fitness sin poder cruzarse con hábitos, GYM o journaling.
- No existe una vista unificada que combine: tarea del día + hábitos + datos biométricos del smartwatch + entrenamiento.
- La duplicación masiva de tareas en Notion (8+ entradas iguales) indica falta de control del flujo GTD.
- Sin widget móvil para ver hábitos y métricas del reloj desde la pantalla de inicio.

### 1.3 Visión del Sistema v2.0

Construir un sistema propio que sea:

- **Multiplataforma:** PWA en desktop/móvil + APK Android con Capacitor.
- **Integrado con wearable:** el Redmi Watch 5 Active alimenta automáticamente los módulos de Salud, GYM, Hábitos y Journal vía Android Health Connect.
- **Modular y extensible:** cada área de vida tiene su BD; nuevos módulos se agregan sin romper el sistema.
- **Exportable a Obsidian:** notas + recursos como `.md` con wikilinks.
- **Sincronizado con Google Calendar:** bidireccional para tareas con fecha.
- **Personal y privado:** Clerk (auth) + Supabase (datos) + Health Connect (on-device).

---

## 2. Integración Wearable: Redmi Watch 5 Active

### 2.1 Arquitectura de la Integración

La integración NO usa una API privada de Xiaomi. Usa la arquitectura estándar de Android que Xiaomi soporta nativamente:

```
Redmi Watch 5 Active
      ↓  (Bluetooth BLE)
Mi Fitness App  (sincroniza automáticamente en background)
      ↓  (Mi Fitness escribe en Health Connect — configuración única del usuario)
Android Health Connect  (almacenamiento on-device, cifrado)
      ↓  (Capacitor Android lee vía Health Connect SDK)
Segundo Cerebro App  (recibe los datos y los guarda en Supabase)
      ↓
Dashboard / Módulo GYM / Hábitos / Journal  (visualización y cruce de datos)
```

**Setup único del usuario (una sola vez):**

1. Mi Fitness → Perfil → Ajustes → Cuentas → Agregar Health Connect.
2. Autorizar tipos de datos: pasos, FC, sueño, SpO₂, estrés, peso, ejercicios.
3. La app Segundo Cerebro solicita permisos de lectura a Health Connect.
4. Desde ese momento, la sincronización es automática en background.

### 2.2 Datos Disponibles desde el Redmi Watch 5 Active

| Dato en Mi Fitness | Record Type en Health Connect | Frecuencia | Módulo destino |
|---|---|---|---|
| Pasos diarios | `StepsRecord` | Diaria (acumulado) | Dashboard + Hábitos |
| Calorías quemadas | `TotalCaloriesBurnedRecord` | Diaria | Dashboard + GYM |
| Distancia recorrida | `DistanceRecord` | Por sesión | GYM / Entrenamientos |
| Ritmo cardíaco (FC) | `HeartRateRecord` | Continua / Por sesión | Salud + GYM + Journal |
| FC en reposo | `RestingHeartRateRecord` | Diaria | Módulo Salud |
| Oxígeno en sangre (SpO₂) | `OxygenSaturationRecord` | Spot / Nocturna | Módulo Salud |
| Sueño (duración + fases) | `SleepSessionRecord` + `SleepStageRecord` | Diaria (sesión nocturna) | Módulo Salud + Journal |
| Estrés (puntuación) | No disponible en HC — leer de Mi Fitness DB* | Periódica | Módulo Salud + Journal |
| Peso corporal | `WeightRecord` | Cada medición | Módulo Salud + GYM |
| Ejercicios / Entrenamientos | `ExerciseSessionRecord` | Por sesión | Módulo GYM |
| Pausas activas | `ExerciseSessionRecord` (tipo: PAUSE) | Diaria | Hábitos |
| VO₂ máx (estimado) | `Vo2MaxRecord` | Periódica | Módulo GYM |
| Carga de entrenamiento | Calculado desde sesiones HC | Semanal | Módulo GYM |
| Puntuación de Vitalidad | Calculado internamente en app | Diaria | Dashboard |

\* El nivel de estrés (Xiaomi) no se expone directamente en Health Connect en todos los dispositivos. Se puede leer desde la app vía companion polling o mostrar el último valor sincronizado desde Mi Fitness.

### 2.3 Implementación Técnica de la Integración

**En la app Capacitor (Android):**

- Dependencia: `androidx.health.connect:connect-client:1.1.0-stable`
- Permisos declarados en `AndroidManifest.xml`: `READ_STEPS`, `READ_HEART_RATE`, `READ_SLEEP`, `READ_EXERCISE`, `READ_TOTAL_CALORIES_BURNED`, `READ_WEIGHT`, `READ_OXYGEN_SATURATION`, `READ_DISTANCE`, `READ_RESTING_HEART_RATE`, `READ_VO2_MAX`.
- Plugin Capacitor custom (`HealthConnectPlugin.kt`): expone métodos bridge a React.
- WorkManager: sincronización en background cada 30 minutos cuando el dispositivo está en red y no en ahorro de batería.
- Change tokens por tipo de dato: evita re-leer datos ya procesados (más eficiente que polling por rango de tiempo).

**En la app React (PWA / frontend):**

- Hook `useHealthConnect()`: abstrae la lectura desde el plugin Capacitor.
- En plataforma web: los datos de salud se ingresan manualmente o se muestran los últimos sincronizados desde Supabase.
- En plataforma Android (APK): sincronización automática en background, datos frescos en cada apertura.

**En Supabase (backend):**

- Tabla `health_sync_logs`: registro de cada sincronización (fuente, tipos leídos, registros insertados, errores).
- Tabla `daily_health_summary`: resumen diario calculado a partir de los datos crudos (pasos totales, kcal totales, horas de sueño, FC promedio, etc.).
- Las métricas del smartwatch enriquecen las tablas existentes: `gym_sessions` (FC durante entrenamiento), `daily_journal` (sueño + FC + estrés del día), `habit_logs` (pasos, pausas activas completadas).

### 2.4 Nuevas Tablas en Supabase para Datos de Salud

| Tabla | Campos principales | Descripción |
|---|---|---|
| `daily_health_summary` | date, steps, steps_goal, calories, distance_km, active_minutes, sleep_hours, sleep_score, resting_hr, avg_hr, spo2_pct, stress_score, vitality_score, weight_kg | Resumen diario de todas las métricas del wearable. Una fila por día. |
| `sleep_sessions` | date, start_time, end_time, duration_min, deep_min, light_min, rem_min, awake_min, avg_spo2, avg_hr, sleep_score, source | Detalle de cada sesión de sueño con sus fases. |
| `heart_rate_series` | timestamp, bpm, context (rest/exercise/sleep), session_id, source | Serie temporal de FC. Útil para gráficos de tendencia. |
| `biometric_logs` | date, weight_kg, spo2_pct, resting_hr, vo2max, stress_score, source | Mediciones puntuales de signos vitales. |
| `health_sync_logs` | synced_at, data_types[], records_inserted, errors, device, app_version | Auditoría de sincronizaciones con Health Connect. |

### 2.5 Módulo de Salud Dashboard (Nuevo Módulo)

Nuevo módulo visual que centraliza todos los datos del smartwatch. Inspirado en la pantalla de Mi Fitness pero integrado con el resto del sistema.

**Widgets del Dashboard de Salud:**

- **Fila 1 — Actividad del Día:** Calorías quemadas vs meta (54/400 kcal) · Pasos vs meta (161/10.000) con barra de progreso · Pausas activas (2/12 horas) · Minutos en movimiento.
- **Fila 2 — Salud Cardiovascular:** FC actual y gráfico de FC de las últimas 24h · FC en reposo del día · SpO₂ última medición (99%).
- **Fila 3 — Sueño:** Horas totales de la noche anterior · Distribución de fases: Profundo / Ligero / REM / Despierto · Puntuación de calidad de sueño.
- **Fila 4 — Bienestar:** Estrés: puntuación y nivel (Leve, Moderado, Alto) · Peso actual y tendencia (gráfico 30 días) · Puntuación de Vitalidad (7 días: 77/100).
- **Fila 5 — Entrenamientos recientes (desde HC):** Última sesión: tipo, duración, distancia, kcal · Carga de entrenamiento semanal · VO₂ máx estimado.

---

## 3. Requerimientos Funcionales (RF)

### 3.1 GTD — Gestión de Tareas

| ID | Requerimiento Funcional | Prioridad |
|---|---|---|
| RF-01 | Capturar ítems en la Bandeja de Entrada desde cualquier pantalla mediante un botón flotante (FAB). | ALTA |
| RF-02 | Clasificar cada ítem con: Nombre, Tipo (Bandeja/Recordatorio/Algún Día/Referencia/En Espera), Fecha, Contexto (PC/Móvil/Casa/Salida/Llamada/Energía Baja), Área vinculada, Prioridad, Tiempo estimado y Notas. | ALTA |
| RF-03 | Vista "Hoy" que liste solo tareas con fecha igual al día actual. | ALTA |
| RF-04 | Vista "Próximas Acciones" filtrada por contexto. | ALTA |
| RF-05 | Vista "Algún Día / Quizás" para tareas incubadas. | ALTA |
| RF-06 | Sincronizar tareas con fecha hacia y desde Google Calendar de forma bidireccional. | ALTA |
| RF-07 | Proceso de Revisión Semanal guiado con checklist. | MEDIA |
| RF-08 | Marcar tareas como completadas con un solo tap desde la vista de lista. | ALTA |
| RF-09 | Las tareas completadas se registran con timestamp de cierre y se mueven al Archivador. | MEDIA |
| RF-10 | Detectar y notificar duplicados al agregar tareas con título similar. | MEDIA |

### 3.2 Salud y Wearable (Nuevo)

| ID | Requerimiento Funcional | Prioridad |
|---|---|---|
| RF-11 | Leer pasos, calorías, distancia, FC, SpO₂, sueño y peso desde Android Health Connect al sincronizar Mi Fitness. | ALTA |
| RF-12 | Sincronizar datos de Health Connect en background cada 30 minutos sin intervención del usuario. | ALTA |
| RF-13 | Dashboard de Salud con widgets de: actividad diaria, FC, SpO₂, sueño, estrés, peso y vitalidad. | ALTA |
| RF-14 | Graficar tendencias de 7/30/90 días para: pasos, peso, FC en reposo, calidad de sueño y kcal. | MEDIA |
| RF-15 | Mostrar el desglose de fases de sueño (Profundo/Ligero/REM/Despierto) de la noche anterior. | ALTA |
| RF-16 | Los entrenamientos registrados en Mi Fitness se importan automáticamente al módulo GYM como sesiones. | ALTA |
| RF-17 | Calcular la carga de entrenamiento semanal a partir de las sesiones importadas de Health Connect. | MEDIA |
| RF-18 | Los hábitos "Pasos diarios" y "Pausas activas" se marcan automáticamente como completados cuando los datos del reloj superen la meta configurada. | ALTA |
| RF-19 | La entrada de Journal del día se pre-llena automáticamente con: FC promedio, horas de sueño, calidad de sueño y pasos del día desde Health Connect. | ALTA |
| RF-20 | Funcionar en modo web con ingreso manual de datos de salud cuando no hay acceso a Health Connect (plataforma no Android). | MEDIA |
| RF-21 | El usuario puede configurar metas personales para: pasos diarios, horas de sueño, calorías, FC en reposo objetivo y peso objetivo. | ALTA |
| RF-22 | Alertar al usuario cuando la FC en reposo supere o baje de rangos configurables. | BAJA |
| RF-23 | Mostrar el peso corporal en un gráfico de tendencia con línea de meta objetivo. | MEDIA |

### 3.3 GYM y Entrenamiento

| ID | Requerimiento Funcional | Prioridad |
|---|---|---|
| RF-24 | Registrar sesiones de entrenamiento con: ejercicio, peso (kg), series, reps objetivo, reps logradas, RIR y RPE. | ALTA |
| RF-25 | Las sesiones importadas de Mi Fitness (ej: Ciclismo 22.58 km, 4h 3min, 514 kcal) aparecen en el log de entrenamiento enriquecidas con los datos de HC (FC durante la sesión, distancia GPS). | ALTA |
| RF-26 | Gráfico de progresión por ejercicio (peso máximo levantado por semana/mes). | ALTA |
| RF-27 | Crear y gestionar rutinas vinculando ejercicios del catálogo. | ALTA |
| RF-28 | Catálogo de ejercicios con: grupo muscular, tipo, equipamiento y recursos vinculados. | ALTA |
| RF-29 | Dashboard de GYM: última sesión, FC durante entrenamiento (desde HC), VO₂ máx, carga de entrenamiento semanal y días desde el último entreno. | ALTA |
| RF-30 | El módulo de GYM integra los recursos de ejercicios desde el módulo de Recursos (mismo ítem, vista filtrada por área GYM). | MEDIA |

### 3.4 Hábitos

| ID | Requerimiento Funcional | Prioridad |
|---|---|---|
| RF-31 | Crear hábitos con: nombre, tipo (Sí/No o Cantidad), meta diaria, ícono y color. | ALTA |
| RF-32 | Los hábitos de tipo actividad física (pasos, calorías, pausas activas) se sincronizan automáticamente con datos de Health Connect. | ALTA |
| RF-33 | Checklist de hábitos del día con tick rápido desde el Dashboard y desde la vista de Hábitos. | ALTA |
| RF-34 | Calcular y mostrar: racha actual, racha máxima, % cumplimiento día/semana/mes/año. | ALTA |
| RF-35 | Grid semanal de hábitos (filas = hábitos, columnas = días) con indicador de completado. | ALTA |
| RF-36 | Notificaciones push de recordatorio de hábitos a horarios configurables. | MEDIA |

### 3.5 Finanzas

| ID | Requerimiento Funcional | Prioridad |
|---|---|---|
| RF-37 | Registrar transacciones con: fecha, monto, tipo (Ingreso/Gasto/Ahorro/Inversión), categoría, cuenta y descripción. | ALTA |
| RF-38 | Dashboard financiero con: total ingresos, total gastos, saldo neto del mes y gráfico de gastos por categoría. | ALTA |
| RF-39 | Presupuesto mensual por categoría con progreso real vs planificado. | ALTA |
| RF-40 | Metas de ahorro con monto objetivo, monto actual y fecha objetivo. | MEDIA |
| RF-41 | Lista de deseos vinculada a categorías y áreas del sistema. | MEDIA |
| RF-42 | El formulario de nueva transacción debe ser accesible en 2 taps desde el dashboard de finanzas. | ALTA |

### 3.6 Otros Módulos

| ID | Requerimiento Funcional | Módulo |
|---|---|---|
| RF-43 | Gestión de biblioteca de libros con estado de lectura, página actual, calificación y notas vinculadas al sistema de recursos. | Biblioteca |
| RF-44 | Registro de películas, series y anime con estado, temporada/capítulo actual y calificación. | Media |
| RF-45 | Gestión de recetas con ingredientes, preparación, macros y planificación de menú semanal. | Recetas |
| RF-46 | Registro de metas y sueños clasificados por horizonte temporal (corto/medio/largo plazo) y vinculados a proyectos. | Metas |
| RF-47 | Journaling diario con preguntas estructuradas y auto-llenado de datos biométricos del día desde Health Connect. | Journal |
| RF-48 | Gestión de proyectos PARA con vinculación de tareas, recursos, áreas y BDs adicionales custom. | Proyectos |
| RF-49 | Módulo de recursos/conocimiento unificado con clasificación por pirámide (Dato/Información/Conocimiento/Sabiduría) y exportación a Obsidian. | Recursos |
| RF-50 | Cronograma ideal semanal editable por bloques de tiempo. | Cronograma |

---

## 4. Requerimientos No Funcionales (RNF)

| ID | Categoría | Requerimiento No Funcional |
|---|---|---|
| RNF-01 | Rendimiento | Tiempo de carga inicial de la PWA menor a 3 segundos en red 4G. |
| RNF-02 | Rendimiento | Time to Interactive menor a 5 segundos en primer acceso. |
| RNF-03 | Rendimiento | Lazy loading de módulos no activos para reducir bundle inicial. |
| RNF-04 | Rendimiento | Paginación en listas largas (recursos, transacciones, log GYM) con máximo 50 registros por página. |
| RNF-05 | Rendimiento | Sincronización con Health Connect ejecutada con WorkManager, no bloqueante para la UI. |
| RNF-06 | Disponibilidad | La PWA debe funcionar en modo offline mostrando los últimos datos sincronizados con Supabase. |
| RNF-07 | Disponibilidad | Cola de operaciones offline: los cambios hechos sin red se sincronizan automáticamente al recuperar conexión. |
| RNF-08 | Seguridad | Row Level Security (RLS) habilitado en todas las tablas de Supabase. El usuario solo accede a sus propios datos. |
| RNF-09 | Seguridad | JWT de Clerk como único método de autenticación con Supabase. |
| RNF-10 | Seguridad | Los datos de Health Connect nunca se almacenan en texto plano en Supabase. Se guardan resúmenes, no series crudas completas salvo para FC durante sesión. |
| RNF-11 | Seguridad | Variables de entorno para todas las API keys. Sin secrets en el código fuente. |
| RNF-12 | Privacidad | El usuario puede revocar permisos de Health Connect en cualquier momento desde Android. El sistema debe funcionar degradado sin esos datos. |
| RNF-13 | Privacidad | El sistema no comparte datos de salud con terceros. Todos los datos van directo a la instancia Supabase personal del usuario. |
| RNF-14 | Usabilidad | Dark mode por defecto en toda la aplicación. |
| RNF-15 | Usabilidad | Mobile-first: toda vista debe ser funcional y usable en pantalla de 360px de ancho. |
| RNF-16 | Usabilidad | Las acciones más frecuentes (nueva tarea, registrar hábito, nueva transacción) accesibles en máximo 2 taps desde el dashboard. |
| RNF-17 | Mantenibilidad | TypeScript estricto en todo el codebase. Interfaces para todos los tipos de tablas de Supabase. |
| RNF-18 | Mantenibilidad | Cada módulo es independiente en su carpeta. Cambios en un módulo no rompen otros. |
| RNF-19 | Mantenibilidad | Migraciones SQL versionadas en `/supabase/migrations/` con timestamps. |
| RNF-20 | Mantenibilidad | CLAUDE.md actualizado al final de cada fase con estado actual del proyecto. |
| RNF-21 | Accesibilidad | Componentes shadcn/ui (Radix UI) accesibles por defecto. Todos los íconos con aria-label. |
| RNF-22 | Accesibilidad | Contraste WCAG AA mínimo en modo dark para todos los textos sobre fondo. |
| RNF-23 | Compatibilidad | Android 9 (API 28) o superior para Health Connect. PWA funciona en cualquier navegador moderno. |
| RNF-24 | Compatibilidad | Capacitor 5 para empaquetado Android. Sin dependencias de plataforma iOS en la Fase 1 de mobile. |
| RNF-25 | Escalabilidad | Arquitectura Supabase con RLS permite agregar futuros usuarios sin cambios de código. |

---

## 5. Historias de Usuario

### HU-01: Captura rápida de ideas (GTD)

**COMO** usuario del sistema **QUIERO** agregar un ítem a la Bandeja de Entrada desde cualquier pantalla presionando un botón flotante o con un atajo de teclado (Ctrl+N) **PARA** no perder ideas o tareas mientras trabajo en otro módulo.

- CA-01a: Un botón FAB visible en todas las vistas permite abrir el formulario de captura rápida.
- CA-01b: El formulario mínimo solo requiere el campo "Nombre" para guardar.
- CA-01c: El ítem se guarda en Bandeja de Entrada con estado "Sin procesar" en menos de 1 segundo.
- CA-01d: Desde el formulario se puede agregar opcionalmente: tipo, fecha, contexto y área.
- CA-01e: En desktop, el atajo Ctrl+N (o Cmd+N en Mac) abre el formulario de captura.

### HU-02: Procesar la Bandeja de Entrada (GTD)

**COMO** usuario **QUIERO** revisar cada ítem de la Bandeja y decidir qué hacer con él **PARA** mantener la bandeja vacía (Inbox Zero) y tener todo organizado.

- CA-02a: La vista Bandeja muestra ítems ordenados por fecha de creación (más antiguo primero).
- CA-02b: Al hacer tap en un ítem, se abre un panel de procesamiento con opciones: **Hacer** → asignar área, fecha y contexto (pasa a Tareas) · **Delegar** → marcar "En Espera" con responsable · **Incubar** → mover a "Algún Día / Quizás" · **Archivar** → mover al Archivador · **Eliminar** → borrar definitivamente.
- CA-02c: Al procesar un ítem, desaparece de la Bandeja y aparece en la vista correspondiente.
- CA-02d: El contador de la Bandeja en el menú de navegación se actualiza en tiempo real.

### HU-03: Vista de tareas de hoy (GTD)

**COMO** usuario **QUIERO** ver una lista de mis tareas pendientes para hoy **PARA** saber exactamente qué debo hacer durante el día sin revisar múltiples listas.

- CA-03a: La vista "Hoy" muestra solo tareas con fecha = fecha actual.
- CA-03b: Las tareas se ordenan por: Prioridad (Alta→Baja), luego por contexto.
- CA-03c: Cada tarea muestra: nombre, contexto (icono), área (color) y tiempo estimado.
- CA-03d: Un checkbox permite marcar la tarea como completada directamente en la lista.
- CA-03e: Las tareas completadas se tachan y mueven al fondo de la lista durante la sesión.
- CA-03f: Si no hay tareas para hoy, se muestra un mensaje motivacional y acceso rápido a Bandeja de Entrada.

### HU-04: Sincronización automática del reloj (Salud)

**COMO** usuario con el Redmi Watch 5 Active **QUIERO** que los datos de mi reloj (pasos, sueño, FC, SpO₂) se sincronicen automáticamente **PARA** no tener que ingresar manualmente mis métricas de salud.

- CA-04a: En el primer uso en Android, el sistema solicita permisos de Health Connect.
- CA-04b: Tras conceder permisos, la sincronización inicial carga los últimos 7 días de datos.
- CA-04c: La sincronización ocurre en background cada 30 minutos sin abrir la app.
- CA-04d: Un indicador en el Dashboard muestra: "Último sync: hace X minutos" con los datos frescos.
- CA-04e: Si Health Connect no tiene datos del día (reloj sin carga, sin Bluetooth), el sistema muestra el último valor conocido con timestamp.
- CA-04f: Al revocar permisos desde Android, el sistema funciona en modo manual sin errores.

### HU-05: Dashboard de salud diario (Salud)

**COMO** usuario **QUIERO** ver en un solo lugar todas mis métricas de salud del día **PARA** tener una visión completa de mi bienestar sin salir de la app.

- CA-05a: El Dashboard de Salud muestra: pasos, calorías, distancia, pausas activas, FC, SpO₂, sueño y estrés.
- CA-05b: Cada métrica tiene una barra de progreso comparada con la meta personal configurada.
- CA-05c: Al hacer tap en cualquier métrica, se abre una vista de detalle con gráfico de los últimos 7 días.
- CA-05d: El color de las métricas indica estado: verde (meta cumplida), amarillo (>50%), rojo (<50%).
- CA-05e: La puntuación de sueño muestra el desglose por fases en un gráfico de barras apiladas.

### HU-06: Entrenamientos desde Mi Fitness en el log del GYM

**COMO** usuario que registra entrenamientos en Mi Fitness (ej: Ciclismo, Correr) **QUIERO** que esas sesiones aparezcan automáticamente en mi módulo GYM **PARA** tener un historial completo sin doble ingreso de datos.

- CA-06a: Los entrenamientos de Mi Fitness se importan como `ExerciseSessionRecord` de Health Connect.
- CA-06b: Cada sesión importada muestra: tipo de actividad, duración, distancia, kcal y FC promedio/máxima.
- CA-06c: Las sesiones importadas se diferencian visualmente de las manuales (ícono de reloj).
- CA-06d: El usuario puede agregar notas a una sesión importada sin perder los datos originales.
- CA-06e: La sesión de ciclismo del 24/06 (22.58 km, 4h 3min, 514 kcal) debe ser visible al completar setup.

### HU-07: Auto-llenado del Journal con datos de salud

**COMO** usuario que usa journaling diario **QUIERO** que mi entrada del día se pre-llene con los datos de salud del reloj **PARA** no tener que recordar ni copiar mis métricas manualmente al reflexionar.

- CA-07a: Al abrir el Journal del día, se pre-llena automáticamente: horas de sueño, FC promedio, SpO₂, estrés y pasos.
- CA-07b: Los datos pre-llenados son editables por el usuario.
- CA-07c: Si los datos del reloj no están disponibles, el campo aparece vacío con placeholder "No hay datos del reloj".
- CA-07d: Los datos de salud se muestran en una sección "Biométricos del día" dentro del Journal, diferenciada visualmente.

### HU-08: Hábitos con cumplimiento automático desde wearable

**COMO** usuario con hábitos de actividad física (pasos, pausas) **QUIERO** que el sistema marque automáticamente mis hábitos cuando el reloj confirme que los cumplí **PARA** no tener que hacer tick manualmente.

- CA-08a: El usuario puede vincular un hábito a una métrica de Health Connect (pasos, calorías, pausas activas).
- CA-08b: Al sincronizar HC, si el valor de la métrica ≥ meta del hábito, el hábito se marca automáticamente como completado.
- CA-08c: El hábito marcado automáticamente muestra un ícono de "auto-completado" (ícono de reloj/wearable).
- CA-08d: El usuario puede desmarcar un hábito auto-completado si lo considera necesario.
- CA-08e: La racha del hábito continúa contando los días auto-completados por el reloj.

### HU-09: Registro rápido de transacción (Finanzas)

**COMO** usuario **QUIERO** registrar un ingreso o gasto en menos de 30 segundos **PARA** no olvidar transacciones pequeñas por el esfuerzo de abrirlas.

- CA-09a: Desde el Dashboard de Finanzas hay un botón "+" que abre el formulario en bottom sheet (móvil) o modal (desktop).
- CA-09b: Los campos mínimos son: monto, tipo (Ingreso/Gasto), categoría. El resto es opcional.
- CA-09c: La categoría más usada se pre-selecciona por defecto.
- CA-09d: Tras guardar, el dashboard se actualiza con el nuevo saldo sin recargar la página.
- CA-09e: El historial de transacciones del día muestra la nueva entrada de inmediato.

### HU-10: Control de presupuesto mensual (Finanzas)

**COMO** usuario **QUIERO** ver cuánto he gastado vs mi presupuesto por categoría **PARA** saber si estoy dentro del límite antes de hacer un gasto.

- CA-10a: El dashboard de finanzas muestra una barra de progreso por categoría (real/presupuesto).
- CA-10b: Las categorías que superaron el presupuesto se muestran en rojo.
- CA-10c: Las categorías entre 80-100% del presupuesto se muestran en amarillo.
- CA-10d: El presupuesto mensual por categoría se configura desde Ajustes de Finanzas.
- CA-10e: El presupuesto se reinicia automáticamente el día 1 de cada mes.

### HU-11: Registro de sesión de entrenamiento (GYM)

**COMO** usuario **QUIERO** registrar mi sesión de gym con todos los ejercicios, pesos y repeticiones **PARA** llevar un historial y ver mi progresión a lo largo del tiempo.

- CA-11a: El usuario selecciona una rutina existente o crea una sesión libre.
- CA-11b: Por cada ejercicio registra: peso (kg), series realizadas, reps objetivo, reps logradas, RIR y notas.
- CA-11c: Al guardar, el sistema calcula y muestra si se mejoró el peso máximo anterior para ese ejercicio.
- CA-11d: El log queda visible en el historial con fecha, rutina y volumen total (kg × reps).
- CA-11e: Si el mismo ejercicio fue registrado vía Health Connect (ej: Ciclismo), los datos de FC de esa sesión se fusionan con el registro manual.

### HU-12: Guardar y clasificar un recurso (Recursos)

**COMO** usuario **QUIERO** guardar un link o nota y clasificarlo en la pirámide del conocimiento **PARA** encontrarlo fácilmente después y saber qué tan procesado está.

- CA-12a: Crear un recurso con: URL, título, tipo (Link/Nota/Video/Artículo), nivel (Dato/Información/Conocimiento/Sabiduría), área vinculada y notas propias.
- CA-12b: Los recursos nuevos entran con estado "Por procesar" y aparecen en "Recursos Por Procesar" del Dashboard.
- CA-12c: Al cambiar el nivel a "Conocimiento" o "Sabiduría", el sistema sugiere crear una Nota de Conocimiento vinculada.
- CA-12d: El recurso puede exportarse a formato Obsidian (`.md` con frontmatter YAML y `[[wikilinks]]`).
- CA-12e: La búsqueda global (Cmd+K) encuentra el recurso por título, URL o etiquetas.

### HU-13: Seguimiento de hábitos con racha (Hábitos)

**COMO** usuario **QUIERO** ver mi racha de cumplimiento de cada hábito y el % de cumplimiento mensual **PARA** mantenerme motivado y detectar hábitos que estoy descuidando.

- CA-13a: La vista de hábitos muestra: racha actual, racha máxima, % cumplimiento del mes actual.
- CA-13b: El grid semanal (filas = hábitos, columnas = días) muestra checkboxes o valores y se puede navegar por semanas pasadas.
- CA-13c: Un hábito no completado durante 3 días consecutivos genera una notificación de alerta.
- CA-13d: Las barras de progreso muestran: Día X%, Semana X%, Mes X%, Año X% (igual al widget actual de Notion).

---

## 6. Arquitectura del Sistema

### 6.1 Stack Tecnológico Completo

| Capa | Tecnología | Justificación |
|---|---|---|
| Frontend / PWA | React 18 + Vite + TypeScript | Ecosistema maduro, hot reload, tipo estricto. |
| UI Components | shadcn/ui + Tailwind CSS 3 | Componentes accesibles, dark mode nativo, customizable. |
| Routing | React Router v6 | Routing declarativo, lazy loading de rutas. |
| Estado Global | Zustand + TanStack Query | Zustand para estado de UI, React Query para server state y cache. |
| Autenticación | Clerk | Auth completo, sesiones PWA + Capacitor, Google OAuth. |
| Base de Datos | Supabase (PostgreSQL) | RLS integrado, Realtime, PostgREST API, Storage. |
| Health Connect | `androidx.health.connect:connect-client` | SDK oficial de Android para leer datos de Mi Fitness. |
| Bridge HC → React | Capacitor Plugin custom (Kotlin) | Expone Health Connect API a JavaScript/React. |
| Background Sync | WorkManager (Android) | Sync de HC en background cada 30 min con gestión de batería. |
| Mobile App | Capacitor 5 | Empaqueta la PWA como APK Android sin reescribir código. |
| Widget Android | Capacitor Community Widget | Widget de pantalla de inicio con hábitos y pasos. |
| Google Calendar | Google Calendar API v3 + OAuth2 | Sync bidireccional de tareas con fecha. |
| Deploy Web | Vercel | Deploy automático desde GitHub main, CDN global. |
| CI/CD | GitHub Actions | Tests automáticos y build en cada PR. |

### 6.2 Diagrama de Integración Wearable

```
┌─────────────────────────────────────────────────────────────┐
│  REDMI WATCH 5 ACTIVE                                       │
│  • Pasos  • FC  • SpO₂  • Sueño  • Estrés  • Ejercicios     │
└───────────────────┬─────────────────────────────────────────┘
                    │ Bluetooth BLE (automático)
┌───────────────────▼─────────────────────────────────────────┐
│  MI FITNESS APP (Android)                                   │
│  • Procesa y almacena datos del reloj                       │
│  • Escribe en Health Connect (configuración única)          │
└───────────────────┬─────────────────────────────────────────┘
                    │ Health Connect API
┌───────────────────▼─────────────────────────────────────────┐
│  ANDROID HEALTH CONNECT (on-device, cifrado)                │
│  StepsRecord · HeartRateRecord · SleepSessionRecord         │
│  ExerciseSessionRecord · WeightRecord · OxygenSaturation    │
└───────────────────┬─────────────────────────────────────────┘
                    │ Capacitor Plugin (Kotlin bridge)
┌───────────────────▼─────────────────────────────────────────┐
│  SEGUNDO CEREBRO APK (Capacitor + React)                    │
│  WorkManager sync cada 30 min en background                 │
│  useHealthConnect() hook en React                           │
└─────┬─────────────┬──────────────────┬──────────────────────┘
      │             │                  │
      ▼             ▼                  ▼
  Supabase    Dashboard Salud    Módulos (GYM,
  (storage)   + Journal          Hábitos, Journal)
```

### 6.3 Tablas de Base de Datos (Supabase)

| Tabla | Descripción | Módulo |
|---|---|---|
| `users` | Perfil sincronizado con Clerk. Configuración personal y metas de salud. | Global |
| `inbox_items` | Bandeja de entrada GTD. Ítems capturados sin procesar. | GTD |
| `tasks` | Tareas procesadas con contexto, área, proyecto, fecha y prioridad. | GTD |
| `projects` | Proyectos PARA con estado, objetivo, fechas y vínculos. | PARA |
| `areas` | Áreas de vida continuas con color identificador. | PARA |
| `resources` | Recursos + Conocimiento unificados con nivel de pirámide. | PARA |
| `habits` | Catálogo de hábitos con tipo, meta y vínculo opcional a métrica HC. | Hábitos |
| `habit_logs` | Registro diario de cumplimiento. Incluye flag `is_auto` (wearable). | Hábitos |
| `daily_journal` | Entradas de journaling diario con preguntas + datos biométricos. | Journal |
| `dreams_goals` | Metas y sueños con horizonte temporal y vínculos a proyectos. | Metas |
| `gym_exercises` | Catálogo de ejercicios con grupo muscular y tipo. | GYM |
| `gym_routines` | Rutinas de entrenamiento vinculando ejercicios. | GYM |
| `gym_sessions` | Log de sesiones: pesos, series, reps, RIR, RPE, FC (desde HC). | GYM |
| `books` | Biblioteca de libros con estado, progreso y calificación. | Biblioteca |
| `media` | Películas, series y anime con progreso y calificación. | Media |
| `finance_transactions` | Transacciones financieras con categoría, cuenta y tipo. | Finanzas |
| `finance_categories` | Categorías de finanzas con presupuesto mensual. | Finanzas |
| `finance_accounts` | Cuentas bancarias y digitales con saldo. | Finanzas |
| `finance_budgets` | Presupuestos mensuales por categoría. | Finanzas |
| `finance_goals` | Metas de ahorro con progreso. | Finanzas |
| `wishlist` | Lista de deseos vinculada a áreas y finanzas. | Finanzas |
| `recipes` | Recetas con ingredientes, preparación y macros. | Recetas |
| `weekly_menu` | Planificación de menú semanal vinculada a recetas. | Recetas |
| `ideal_schedule` | Bloques del cronograma ideal semanal. | Cronograma |
| `daily_health_summary` | Resumen diario de métricas del wearable (pasos, sueño, FC, etc.). | Salud HC |
| `sleep_sessions` | Detalle de sesiones de sueño con fases (HC). | Salud HC |
| `heart_rate_series` | Serie temporal de FC para gráficos de tendencia (HC). | Salud HC |
| `biometric_logs` | Mediciones puntuales: peso, SpO₂, FC reposo, VO₂ máx (HC). | Salud HC |
| `health_sync_logs` | Auditoría de sincronizaciones con Health Connect. | Salud HC |
| `gcal_sync` | Estado de sincronización con Google Calendar. | GTD |

---

## 7. Plan de Desarrollo con Claude Code

### 7.1 Fases de Desarrollo

| Fase | Duración | Entregables principales |
|---|---|---|
| Fase 1 — Fundaciones | 2 semanas | Setup React+Vite+TS+Tailwind+shadcn, Clerk auth, Supabase schema base, AppShell, GTD Bandeja de Entrada CRUD, Deploy Vercel. |
| Fase 2 — GTD Completo + PARA | 2 semanas | Flujo GTD completo, Proyectos, Áreas, Recursos/Conocimiento, Dashboard Home, Vista Calendario básica. |
| Fase 3 — Módulos Específicos | 5 semanas | Hábitos, GYM (manual), Finanzas, Biblioteca, Media, Metas/Sueños, Recetas, Journal. |
| Fase 4 — Health Connect | 2 semanas | Plugin Capacitor Kotlin para HC, WorkManager sync, Dashboard Salud, auto-fill Journal, auto-complete hábitos, GYM con datos HC. |
| Fase 5 — Integraciones | 2 semanas | Google Calendar sync, Export Obsidian, PWA completa (service worker, offline), Búsqueda global Cmd+K. |
| Fase 6 — Mobile + Pulido | 3 semanas | APK Android con Capacitor, widget Android, responsive móvil, migración datos Notion, QA general. |

**Duración total estimada:** 16 semanas (~4 meses) a razón de 2-3 horas/día.

### 7.2 MCPs para Claude Code

| MCP | Instalación | Uso en el proyecto |
|---|---|---|
| Supabase MCP | `npx @supabase/mcp-server-supabase` | Claude crea/modifica tablas, escribe migraciones SQL, consulta datos. |
| Filesystem MCP | `npx @modelcontextprotocol/server-filesystem` | Claude lee y escribe archivos del proyecto localmente. |
| GitHub MCP | `npx @modelcontextprotocol/server-github` | Claude hace commits, push y crea PRs directamente. |
| Context7 | `npx @upstash/context7-mcp` | Docs actualizadas de React, Supabase, Clerk, Capacitor, Health Connect SDK. |
| Puppeteer MCP | `npx @modelcontextprotocol/server-puppeteer` | Claude toma screenshots del UI en desarrollo para revisar visualmente. |

---

## 8. Diseño y Experiencia de Usuario

### 8.1 Principios de Diseño

- **Dark mode por defecto.** La identidad visual del sistema Notion actual es dark — el nuevo sistema la mantiene y mejora.
- **Mobile-first:** todas las vistas diseñadas primero para móvil (360px mínimo), luego adaptadas a desktop.
- **Densidad controlada:** el dashboard es informativo y denso, no minimalista. Mucha información visible de un vistazo.
- **Colores por módulo:** cada módulo tiene su color identificador para orientación rápida.
- **Datos del reloj siempre visibles:** las métricas del smartwatch aparecen como widgets en el Dashboard principal y en el de Salud, no escondidas en submenús.

### 8.2 Colores por Módulo

| Módulo | Color | Hex |
|---|---|---|
| GTD / Bandeja | Azul | `#2E86AB` |
| Salud / Wearable | Teal | `#148F77` |
| GYM | Rojo | `#C0392B` |
| Hábitos | Teal claro | `#17A589` |
| Finanzas | Verde | `#1E8449` |
| Biblioteca / Lectura | Verde claro | `#27AE60` |
| Media | Cian | `#00BCD4` |
| Metas y Sueños | Rosa | `#E91E63` |
| Proyectos | Naranja | `#E67E22` |
| Áreas | Púrpura | `#7D3C98` |
| Recursos / Conocimiento | Amarillo | `#D4AC0D` |
| Recetas | Naranja suave | `#FF7043` |
| Journal / Evaluación | Azul grisáceo | `#607D8B` |

### 8.3 Navegación

- Sidebar izquierdo colapsable en desktop con todos los módulos agrupados por categoría.
- Tab bar inferior en Android (APK) con 5 accesos: Dashboard, GTD, Salud, Hábitos, GYM.
- Drawer lateral en móvil para módulos secundarios.
- FAB (botón flotante) en todas las vistas para captura rápida.
- Búsqueda global Cmd+K que busca en BDs, recursos, tareas y notas.

---

## 9. Migración desde Notion

### 9.1 Inventario de Datos a Migrar

| Módulo Notion | Tabla destino | Prioridad | Fase |
|---|---|---|---|
| Tareas / Bandeja de Entrada (con duplicados) | `inbox_items`, `tasks` | ALTA | Fase 1 |
| Proyectos | `projects` | ALTA | Fase 2 |
| Áreas | `areas` | ALTA | Fase 2 |
| Recursos (+ conocimiento unificado) | `resources` | ALTA | Fase 2 |
| Tracker de Hábitos + Analizador | `habits`, `habit_logs` | ALTA | Fase 3 |
| GYM + Recursos Ejercicios + Rutinas | `gym_exercises`, `gym_routines`, `gym_sessions` | MEDIA | Fase 3 |
| Finanzas (transacciones históricas) | `finance_transactions`, `finance_categories` | ALTA | Fase 3 |
| Biblioteca General (libros) | `books` | MEDIA | Fase 3 |
| Películas / Series / Animes | `media` | BAJA | Fase 3 |
| Recetas y Menú Semanal | `recipes`, `weekly_menu` | BAJA | Fase 3 |
| Metas y Sueños | `dreams_goals` | MEDIA | Fase 3 |
| Cronograma Ideal | `ideal_schedule` | BAJA | Fase 6 |
| Datos históricos Mi Fitness (últimos 90 días) | `daily_health_summary`, `sleep_sessions`, `biometric_logs` | MEDIA | Fase 4 |

### 9.2 Limpieza antes de Migrar

- Eliminar las 8+ entradas duplicadas de "Revisar y arreglar filtros del dashboard de finanzas" — dejar solo 1.
- Revisar tareas sin área ni fecha asignada: ¿son accionables, referencia o basura? Clasificar antes de migrar.
- Los 90 días de datos de Mi Fitness se exportan desde la app Mi Fitness → Perfil → Exportar datos (formato JSON/CSV).

---

## 10. Resumen Ejecutivo

**14 módulos funcionales:** GTD (Bandeja, Tareas, Calendario, Revisión) · PARA (Proyectos, Áreas, Recursos, Archivo) · Salud-Wearable · GYM · Hábitos · Finanzas · Biblioteca · Media · Recetas · Metas · Journal · Cronograma.

**Integración wearable completa:** Redmi Watch 5 Active → Mi Fitness → Health Connect → App → Supabase. Datos: pasos, FC, SpO₂, sueño (fases), peso, ejercicios, estrés, vitalidad. Hábitos auto-completados, Journal pre-llenado, sesiones Mi Fitness importadas al GYM.

**Plataforma:** PWA (desktop + móvil web) + APK Android (Capacitor) + widget Android. Clerk (auth) + Supabase (datos) + Vercel (deploy). Google Calendar sync + Export Obsidian. Dark mode · Mobile-first · Offline básico.
