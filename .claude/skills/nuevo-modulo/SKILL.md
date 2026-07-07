---
name: nuevo-modulo
description: Scaffold estándar para crear un módulo nuevo del Segundo Cerebro v2.0 (GTD, Hábitos, GYM, Finanzas, Biblioteca, Media, Recetas, Metas, Journal, Cronograma, Salud, etc.). Usar cuando una tarea pida crear un módulo, su página principal, su CRUD, su service o integrarlo a la navegación. Garantiza que todos los módulos sigan la misma estructura y sean independientes.
---

# Nuevo Módulo — Scaffold Estándar

Todos los módulos del sistema siguen exactamente la misma estructura para cumplir RNF-18 (módulos independientes). Antes de crear uno, revisa un módulo existente y replica su patrón.

## Estructura de carpetas por módulo

```
src/
  pages/<modulo>/
    index.tsx                 # Página principal (export default, lazy-loaded)
    components/               # Componentes exclusivos del módulo
      <Modulo>List.tsx
      <Modulo>Form.tsx        # Formulario en Sheet (móvil) / Dialog (desktop)
      <Modulo>Card.tsx
    hooks/
      use<Modulo>.ts          # TanStack Query: queries + mutations
  services/<modulo>Service.ts # Acceso a Supabase (única capa que toca supabase-js)
  types/<modulo>.ts           # Interfaces espejo de las tablas (via skill db-migrations)
```

## Checklist de creación de módulo

1. **Tablas**: si el módulo necesita tablas nuevas → usar skill `db-migrations` primero.
2. **Service** (`/src/services/<modulo>Service.ts`): funciones puras async sobre `supabase` client — `list` (con paginación máx. 50, RNF-04), `getById`, `create`, `update`, `remove`. Sin lógica de UI.
3. **Hooks** (`use<Modulo>.ts`): `useQuery` con key `['<modulo>', filtros]`, mutations con `invalidateQueries` optimista donde aplique.
4. **Página** (`index.tsx`): layout mobile-first, header con título + color del módulo, contenido, estados de carga (skeleton) y vacío (mensaje + CTA).
5. **Ruta lazy** en el router:
   ```tsx
   const HabitosPage = lazy(() => import('@/pages/habitos'));
   // <Route path="/habitos" element={<HabitosPage />} />
   ```
6. **Navegación**: agregar entrada en el sidebar (desktop) con ícono lucide + color del módulo (ver tabla en `CLAUDE.md`). Si es uno de los 5 módulos principales (Dashboard, GTD, Salud, Hábitos, GYM), también en el tab bar inferior Android.
7. **Formularios**: react-hook-form + zod. En móvil `Sheet` (bottom sheet), en desktop `Dialog`. Campos mínimos primero, opcionales colapsados (patrón HU-01/HU-09: guardar con lo mínimo).
8. **UI**: aplicar skill `ui-guidelines` (dark mode, 360px, accesibilidad, color del módulo).

## Patrones obligatorios

- **Independencia:** un módulo importa de `@/components` (compartido), `@/services`, `@/types`, `@/hooks` globales — **nunca** de `@/pages/<otro-modulo>/`. Si dos módulos comparten algo, se sube a `/src/components/` o `/src/lib/`.
- **Server state solo con TanStack Query.** Zustand únicamente para estado de UI (sidebar abierto, filtros activos, modal abierto).
- **Acciones frecuentes en ≤2 taps** desde el dashboard (RNF-16): el módulo expone su acción rápida (nueva tarea, tick hábito, nueva transacción) como componente reutilizable para el Dashboard Home y el FAB.
- **Paginación** en toda lista potencialmente larga: 50 registros por página (RNF-04), con `useInfiniteQuery` o paginado clásico.
- **Errores:** toast (sonner) con mensaje en español + estado de reintento; nunca fallar silenciosamente.

## Definición de "módulo terminado"

- CRUD completo funcionando contra Supabase con RLS.
- Vista lista + formulario + detalle (si aplica) usables a 360px y en desktop.
- Entrada en navegación con color e ícono correctos.
- Sin errores de `tsc --noEmit` ni del build.
- CA de las HU del módulo verificados (ver tarea en `docs/PLAN_DESARROLLO.md`).
