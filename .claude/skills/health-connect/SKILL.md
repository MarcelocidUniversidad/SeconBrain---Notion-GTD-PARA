---
name: health-connect
description: Integración wearable del Segundo Cerebro v2.0 - Redmi Watch 5 Active via Mi Fitness y Android Health Connect. Usar en toda tarea de la Fase 4 y siempre que se toque el plugin Kotlin (HealthConnectPlugin.kt), WorkManager (HealthSyncWorker.kt), el hook useHealthConnect(), el Dashboard de Salud, el auto-completado de hábitos, el auto-llenado del Journal o la importación de entrenamientos al GYM.
---

# Health Connect — Integración Wearable

Arquitectura completa en `docs/requerimientos_v2.md` §2. Flujo: **Reloj → BLE → Mi Fitness → Health Connect (on-device) → Plugin Capacitor Kotlin → React → Supabase**. No existe API privada de Xiaomi: todo pasa por Health Connect.

## Componentes y ubicación

| Componente | Ruta | Lenguaje |
|---|---|---|
| Plugin Capacitor | `/android/app/src/main/java/<pkg>/HealthConnectPlugin.kt` | Kotlin |
| Worker de sync | `/android/app/src/main/java/<pkg>/HealthSyncWorker.kt` | Kotlin |
| Hook React | `/src/hooks/useHealthConnect.ts` | TS |
| Service de salud | `/src/services/healthService.ts` | TS |
| Lógica de negocio post-sync | `/src/services/healthSyncProcessor.ts` (auto-hábitos, journal, gym) | TS |

Regla dura (CLAUDE.md #6/#8): la lectura de HC y el scheduling viven en Kotlin; React solo consume datos ya sincronizados o invoca el bridge.

## Setup Android

- Dependencia: `androidx.health.connect:connect-client:1.1.0-stable` (o superior estable).
- Compatibilidad: Android 9+ (API 28) — RNF-23.
- Permisos en `AndroidManifest.xml`: `READ_STEPS`, `READ_HEART_RATE`, `READ_SLEEP`, `READ_EXERCISE`, `READ_TOTAL_CALORIES_BURNED`, `READ_WEIGHT`, `READ_OXYGEN_SATURATION`, `READ_DISTANCE`, `READ_RESTING_HEART_RATE`, `READ_VO2_MAX` + `health_permissions` intent filter y actividad de rationale.

## Mapeo Record Type → Supabase → Módulo

| Record HC | Tabla destino | Módulo consumidor |
|---|---|---|
| `StepsRecord` | `daily_health_summary.steps` | Dashboard + Hábitos (auto) |
| `TotalCaloriesBurnedRecord` | `daily_health_summary.calories` | Dashboard + GYM |
| `DistanceRecord` | `daily_health_summary.distance_km` / sesión | GYM |
| `HeartRateRecord` | `heart_rate_series` (solo durante sesiones) + `daily_health_summary.avg_hr` | Salud + GYM + Journal |
| `RestingHeartRateRecord` | `daily_health_summary.resting_hr` + `biometric_logs` | Salud |
| `OxygenSaturationRecord` | `daily_health_summary.spo2_pct` + `biometric_logs` | Salud |
| `SleepSessionRecord`+`SleepStageRecord` | `sleep_sessions` (fases) + `daily_health_summary.sleep_hours/score` | Salud + Journal |
| `WeightRecord` | `biometric_logs.weight_kg` + `daily_health_summary.weight_kg` | Salud + GYM |
| `ExerciseSessionRecord` | `gym_sessions` (source='health_connect') | GYM |
| `ExerciseSessionRecord` (PAUSE) | `habit_logs` (pausas activas, `is_auto=true`) | Hábitos |
| `Vo2MaxRecord` | `biometric_logs.vo2max` | GYM |
| Estrés Xiaomi | **No disponible en HC** — último valor de Mi Fitness o ingreso manual | Salud + Journal |
| Vitalidad / carga entrenamiento | Calculados en app desde los datos anteriores | Dashboard / GYM |

RNF-10: guardar **resúmenes**, no series crudas — excepto FC durante sesiones de entrenamiento (`heart_rate_series`).

## Patrones de implementación

### Sync incremental con change tokens
Guardar un change token por Record Type (en `SharedPreferences` o tabla local). En cada sync: `getChanges(token)` → procesar deltas → guardar nuevo token. Solo la sincronización inicial usa rango de tiempo (últimos 7 días — CA-04b). Registrar cada sync en `health_sync_logs` (tipos leídos, insertados, errores).

### WorkManager (RF-12, RNF-05)
`PeriodicWorkRequest` de 30 min con constraints: `NetworkType.CONNECTED` y `setRequiresBatteryNotLow(true)`. `ExistingPeriodicWorkPolicy.KEEP`. El worker: lee HC → upsert en Supabase (REST con JWT persistido) → ejecuta post-procesos → log.

### Bridge del plugin (métodos mínimos)
`isAvailable()`, `requestPermissions()`, `getGrantedPermissions()`, `syncNow()`, `getLastSyncStatus()`. El hook `useHealthConnect()` los envuelve y expone `{ available, permissions, lastSync, syncNow, isSyncing }`.

### Post-procesos tras cada sync (orden)
1. **Upsert `daily_health_summary`** del día (una fila por fecha).
2. **Auto-completar hábitos** (RF-18, HU-08): para cada hábito con `hc_metric` vinculada, si valor ≥ meta → upsert `habit_logs` con `is_auto=true`. Nunca sobreescribir un log manual del usuario; el usuario puede desmarcar (CA-08d) y la racha cuenta días auto (CA-08e).
3. **Importar entrenamientos al GYM** (RF-16, HU-06): `ExerciseSessionRecord` → `gym_sessions` con `source='health_connect'`, dedup por `hc_record_id`. Fusionar FC con sesiones manuales solapadas en tiempo (CA-11e). Diferenciar visualmente con ícono de reloj (CA-06c).
4. **Pre-llenar Journal** (RF-19, HU-07): al abrir el Journal del día, el frontend lee `daily_health_summary` y pre-llena sueño/FC/SpO₂/estrés/pasos en la sección "Biométricos del día" — editable, con placeholder "No hay datos del reloj" si faltan (CA-07c).

## Modo degradado (RF-20, RNF-12, CA-04f)

- **Plataforma web** (`Capacitor.getPlatform() !== 'android'`): sin bridge; mostrar últimos datos de Supabase + formulario de ingreso manual (que escribe en las mismas tablas con `source='manual'`).
- **Permisos revocados**: sin errores; volver a modo manual y ofrecer re-solicitar permisos.
- **Sin datos del día** (reloj descargado/sin BT): mostrar último valor conocido con su timestamp (CA-04e).
- Indicador global "Último sync: hace X min" en el Dashboard (CA-04d).

## Verificación de tareas de esta skill

- Emulador/dispositivo Android con Mi Fitness + HC configurados, o datos seed en HC de prueba.
- Confirmar CA-04a…f, y los CA de HU-05/06/07/08 según la tarea.
- La sesión de ciclismo del 24/06 (22.58 km, 4h 3min, 514 kcal) debe aparecer en el log GYM tras el primer sync (CA-06e).
