---
name: ui-guidelines
description: Guía de UI/UX del Segundo Cerebro v2.0. Usar al construir o revisar cualquier componente visual - dashboards, formularios, listas, navegación, FAB, gráficos. Garantiza dark mode por defecto, mobile-first 360px, colores por módulo, accesibilidad WCAG AA y densidad informativa.
---

# UI Guidelines — Segundo Cerebro v2.0

Principios (requerimientos §8.1): **dark mode por defecto · mobile-first 360px · densidad controlada (informativo, no minimalista) · color identificador por módulo · métricas del reloj siempre visibles**.

## Dark mode (RNF-14)

- Tema dark es el default (`<html class="dark">`); toggle opcional a light.
- Colores vía tokens CSS de shadcn (`background`, `card`, `muted`, `primary`...) — nunca hex hardcodeados en componentes, excepto los colores de módulo (ver abajo) definidos una sola vez.
- Contraste WCAG AA mínimo en dark para todo texto (RNF-22). Texto secundario: `text-muted-foreground`, nunca grises por debajo de 4.5:1 sobre el fondo.

## Colores por módulo (§8.2)

Definir una sola vez en `/src/lib/modules.ts` como registro:

```ts
export const MODULES = {
  gtd:        { label: 'GTD',        color: '#2E86AB', icon: Inbox },
  salud:      { label: 'Salud',      color: '#148F77', icon: HeartPulse },
  gym:        { label: 'GYM',        color: '#C0392B', icon: Dumbbell },
  habitos:    { label: 'Hábitos',    color: '#17A589', icon: CheckCircle2 },
  finanzas:   { label: 'Finanzas',   color: '#1E8449', icon: Wallet },
  biblioteca: { label: 'Biblioteca', color: '#27AE60', icon: BookOpen },
  media:      { label: 'Media',      color: '#00BCD4', icon: Clapperboard },
  metas:      { label: 'Metas',      color: '#E91E63', icon: Target },
  proyectos:  { label: 'Proyectos',  color: '#E67E22', icon: FolderKanban },
  areas:      { label: 'Áreas',      color: '#7D3C98', icon: Layers },
  recursos:   { label: 'Recursos',   color: '#D4AC0D', icon: Library },
  recetas:    { label: 'Recetas',    color: '#FF7043', icon: ChefHat },
  journal:    { label: 'Journal',    color: '#607D8B', icon: NotebookPen },
  cronograma: { label: 'Cronograma', color: '#94A3B8', icon: CalendarClock },
} as const;
```

Uso del color: acento (borde izquierdo de cards, ícono, badge, header del módulo) — no fondos completos que rompan el contraste.

## Mobile-first (RNF-15)

- Diseñar a 360px primero; breakpoints Tailwind hacia arriba (`sm/md/lg`).
- Targets táctiles ≥44px. Listas con swipe/tap, no hover-only.
- Formularios: `Sheet` (bottom sheet) en móvil, `Dialog` en desktop — mismo componente de formulario interno.
- Tablas anchas → cards apiladas en móvil o scroll horizontal contenido.

## Navegación (§8.3)

- **Desktop:** sidebar izquierdo colapsable, módulos agrupados: GTD · PARA · Salud/GYM/Hábitos · Vida (Finanzas, Biblioteca, Media, Recetas, Metas, Journal, Cronograma).
- **Android APK:** tab bar inferior con 5 accesos: Dashboard, GTD, Salud, Hábitos, GYM. Resto en drawer.
- **Móvil web:** drawer lateral para módulos secundarios.
- **FAB global** (RF-01): visible en todas las vistas, abre captura rápida a Bandeja de Entrada; `Ctrl/Cmd+N` en desktop (CA-01e). Contador de Bandeja en la navegación actualizado en tiempo real (CA-02d).
- **Cmd+K**: búsqueda global (Fase 5) sobre tareas, recursos, notas y BDs.

## Componentes y patrones

- Solo **shadcn/ui + Tailwind**; íconos **lucide-react**. No introducir otras librerías de UI sin justificación.
- Gráficos: **Recharts** (tendencias 7/30/90 días, barras apiladas de fases de sueño, progresión GYM). Colores del gráfico = color del módulo + variaciones.
- Barras de progreso con semáforo (CA-05d, CA-10b/c): verde = meta cumplida / dentro de presupuesto · amarillo = >50% de meta o 80-100% de presupuesto · rojo = <50% de meta o presupuesto excedido.
- Estados obligatorios en toda vista: **loading** (Skeleton), **vacío** (mensaje en español + CTA, ej. CA-03f mensaje motivacional), **error** (toast + retry).
- Acciones frecuentes en ≤2 taps desde el dashboard (RNF-16).
- Ítems auto-completados por el wearable llevan ícono de reloj (CA-06c, CA-08c).

## Accesibilidad (RNF-21/22)

- Todo ícono interactivo con `aria-label` en español.
- Radix/shadcn ya da foco y teclado; no romperlo con `div` clickeables — usar `Button`.
- `prefers-reduced-motion` respetado en animaciones.

## Rendimiento visual (RNF-01…04)

- Rutas lazy + `Suspense` con skeleton por módulo.
- Listas largas: paginación 50 ítems; virtualizar solo si se mide necesidad.
- Imágenes/íconos: sin librerías pesadas; bundle inicial mínimo (solo Dashboard + AppShell eager).
