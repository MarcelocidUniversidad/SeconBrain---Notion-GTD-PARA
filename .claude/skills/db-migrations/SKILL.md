---
name: db-migrations
description: Crear o modificar tablas de Supabase en el Segundo Cerebro v2.0. Usar siempre que una tarea requiera cambios de schema - nuevas tablas, columnas, índices, RLS o vistas - y para generar las interfaces TypeScript espejo en /src/types/. Cubre el catálogo completo de ~30 tablas del sistema.
---

# Migraciones Supabase + Tipos TS

Toda modificación del schema de Supabase pasa por este flujo. **Nunca** cambiar el schema directamente sin dejar migración versionada (RNF-19).

## Flujo

1. Crear archivo en `/supabase/migrations/` con nombre `YYYYMMDDHHMMSS_descripcion_corta.sql` (timestamp UTC actual).
2. Escribir el SQL con la plantilla de abajo: tabla + RLS + políticas + índices + trigger `updated_at`.
3. Crear/actualizar la interfaz TypeScript en `/src/types/<dominio>.ts` (espejo exacto de la tabla).
4. Si hay Supabase MCP o CLI disponible, aplicar la migración; si no, indicar al usuario que ejecute `supabase db push` o la aplique en el SQL Editor.
5. Registrar la tabla nueva en el catálogo de `docs/requerimientos_v2.md` §6.3 si no existía.

## Plantilla de migración (obligatoria)

```sql
-- Migración: <descripcion>
-- Cubre: RF-XX / tarea T#.#

create table if not exists public.nombre_tabla (
  id uuid primary key default gen_random_uuid(),
  user_id text not null,               -- Clerk user id (JWT sub)
  -- ... campos del dominio ...
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

-- RLS: el usuario solo accede a sus propios datos (RNF-08)
alter table public.nombre_tabla enable row level security;

create policy "select_own" on public.nombre_tabla
  for select using (user_id = auth.jwt() ->> 'sub');
create policy "insert_own" on public.nombre_tabla
  for insert with check (user_id = auth.jwt() ->> 'sub');
create policy "update_own" on public.nombre_tabla
  for update using (user_id = auth.jwt() ->> 'sub');
create policy "delete_own" on public.nombre_tabla
  for delete using (user_id = auth.jwt() ->> 'sub');

-- Índices: siempre por user_id + campos de filtrado frecuente
create index if not exists idx_nombre_tabla_user on public.nombre_tabla (user_id);
-- ej: create index idx_tasks_user_date on public.tasks (user_id, due_date);

-- Trigger updated_at (la función set_updated_at se crea en la migración base)
create trigger trg_nombre_tabla_updated
  before update on public.nombre_tabla
  for each row execute function public.set_updated_at();
```

Notas:
- Auth con Clerk: `user_id` es `text` (ID de Clerk, ej `user_2abc...`), comparado contra `auth.jwt() ->> 'sub'`. Supabase debe estar configurado como third-party auth con Clerk.
- Enums del dominio: usar `check` constraints o tipos `enum` de Postgres (preferir `check` para flexibilidad).
- Fechas de dominio (día del hábito, fecha de transacción): `date`. Timestamps de eventos: `timestamptz`.

## Interfaz TypeScript espejo

En `/src/types/<dominio>.ts`:

```ts
// Espejo de public.nombre_tabla — mantener sincronizado con la migración
export interface NombreTabla {
  id: string;
  user_id: string;
  // ... campos ...
  created_at: string;
  updated_at: string;
}

export type NombreTablaInsert = Omit<NombreTabla, 'id' | 'created_at' | 'updated_at'>;
export type NombreTablaUpdate = Partial<NombreTablaInsert>;
```

Convención de mapeo SQL→TS: `uuid`/`text` → `string` · `numeric`/`int` → `number` · `boolean` → `boolean` · `date`/`timestamptz` → `string` (ISO) · arrays → `T[]` · `jsonb` → interfaz específica, nunca `any`.

## Catálogo de tablas del sistema

Referencia completa en `docs/requerimientos_v2.md` §6.3 (30 tablas) y §2.4 (tablas de salud con campos detallados). Resumen por módulo:

- **Global:** `users` (perfil Clerk + metas de salud: steps_goal, sleep_goal, calories_goal, resting_hr_range, weight_goal)
- **GTD:** `inbox_items`, `tasks`, `gcal_sync`
- **PARA:** `projects`, `areas`, `resources`
- **Hábitos:** `habits` (con `hc_metric` opcional: steps/calories/active_pauses), `habit_logs` (con flag `is_auto`)
- **Journal/Metas:** `daily_journal`, `dreams_goals`
- **GYM:** `gym_exercises`, `gym_routines`, `gym_sessions` (con campos HC: avg_hr, max_hr, source)
- **Biblioteca/Media:** `books`, `media`
- **Finanzas:** `finance_transactions`, `finance_categories`, `finance_accounts`, `finance_budgets`, `finance_goals`, `wishlist`
- **Recetas/Cronograma:** `recipes`, `weekly_menu`, `ideal_schedule`
- **Salud HC:** `daily_health_summary`, `sleep_sessions`, `heart_rate_series`, `biometric_logs`, `health_sync_logs`

## Reglas

- RNF-10: de Health Connect se guardan **resúmenes diarios**, no series crudas completas — excepto `heart_rate_series` para FC durante sesiones de entrenamiento.
- Toda FK entre tablas del mismo usuario: `references` + `on delete` explícito (`cascade` para hijos, `set null` para vínculos opcionales).
- Nunca `service_role` key en frontend. El cliente usa la `anon` key + JWT de Clerk.
