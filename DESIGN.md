---
version: "1.0"
name: "TaskFlow Bento Pill"
description: "Modern Bento Minimalist & High-Contrast Pill UI for TaskFlow. Crisp monochrome surfaces, tactile pill buttons, and focused accent tokens (Electric Lime, Vermilion Orange, Soft Ice Blue)."
colors:
  canvas: "#F4F4F5"
  surface: "#FFFFFF"
  surface-tinted: "#E0F2FE"
  primary: "#18181B"
  accent-lime: "#C8F93C"
  accent-orange: "#EA580C"
  text-primary: "#18181B"
  text-muted: "#52525B"
  border-subtle: "#E4E4E7"
typography:
  display: "System UI / Inter, sans-serif"
  mono: "JetBrains Mono, monospace"
---

# TaskFlow Design System

## 1. Overview & Aesthetic Direction

- **Style:** Modern Bento Minimalist + High-Contrast Pill UI
- **Vibe:** Crisp, tactile, calm, and high-clarity (inspired by modern telemetry & productivity dashboards)
- **Theme Mode:** Light Mode first (`ui.colorMode: false` in `nuxt.config.ts`)
- **Density:** 6/10 — Structured bento cards with generous breathing room
- **Motion:** 150–200ms for micro-interactions (hover/press), 300ms for modals/drawers

---

## 2. Color System & Nuxt UI Mapping

### Core Palette

| Token              | Hex / Tailwind           | Usage                                                                                           |
| :----------------- | :----------------------- | :---------------------------------------------------------------------------------------------- |
| **Canvas**         | `#F4F4F5` (`zinc-100`)   | Outer app background                                                                            |
| **Surface**        | `#FFFFFF` (`white`)      | Bento cards, header pills, floating sidebar rail                                                |
| **Surface Subtle** | `#F4F4F5` / `#FAFAFA`    | Nested pill containers, inactive icon buttons                                                   |
| **Surface Tinted** | `#E0F2FE` (`sky-100`)    | Highlight summary card (_Today's Focus_ / _Active Sprint_)                                      |
| **Primary CTA**    | `#18181B` (`zinc-900`)   | Primary pill buttons (`+ New Task`), active sidebar icon                                        |
| **Accent Lime**    | `#C8F93C`                | Active filter pill tab, positive progress badges (`+12%`) — **always pair with `#18181B` text** |
| **Accent Orange**  | `#EA580C` (`orange-600`) | Urgent/Overdue task indicators, active chart bars                                               |
| **Text Primary**   | `#18181B` (`zinc-900`)   | Headings, KPI numbers, primary labels                                                           |
| **Text Muted**     | `#52525B` (`zinc-600`)   | Captions, metadata, secondary descriptions                                                      |
| **Border Subtle**  | `#E4E4E7` (`zinc-200`)   | Card dividers, input borders, pill outlines                                                     |

### Semantic Status Colors

- **Success (`Done`):** `emerald` (`#059669`)
- **Warning (`In Progress` / `Medium`):** `amber` (`#D97706`)
- **Error (`Overdue` / `Urgent`):** `red` (`#DC2626`)
- **Info (`Review` / `Note`):** `sky` (`#0284C7`)

### Nuxt UI `app/app.config.ts` Mapping

```ts
export default defineAppConfig({
  ui: {
    colors: {
      primary: "zinc",
      neutral: "zinc",
      success: "emerald",
      warning: "amber",
      error: "red",
      info: "sky",
    },
  },
});
```

---

## 3. Typography

- **Primary Font:** System UI stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`)
- **Monospace:** `JetBrains Mono` (for task IDs like `TF-104`, timestamps, and metadata)
- **Numbers:** Always use `tabular-nums` on KPI counts, percentages, and dates.

| Role                  | Size                   | Weight    | Notes                                 |
| :-------------------- | :--------------------- | :-------- | :------------------------------------ |
| **KPI / Hero Metric** | `2rem – 2.5rem`        | `700`     | Tight tracking, `tabular-nums`        |
| **Page Title (H1)**   | `1.875rem` (`30px`)    | `600–700` | Clean hierarchy above bento grid      |
| **Card Title (H2)**   | `1rem – 1.125rem`      | `600`     | Paired with subtle icon or badge      |
| **Body**              | `0.875rem – 1rem`      | `400`     | Line-height `1.5–1.6`                 |
| **UI Label / Badge**  | `0.75rem` (`12px` min) | `500–600` | Never go below `12px` for readability |

---

## 4. Layout & Shell Architecture

- **Viewport:** Use `min-h-[100dvh]` (never `h-screen`), zero horizontal overflow.
- **Container:** Max width `1440px` centered with `1rem – 1.5rem` outer padding.
- **Shell Structure (`app/layouts/default.vue`):**
  1. **Top Header:**
     - Left: Workspace & Profile Switcher pill (`TaskFlow / Workspace`)
     - Center: Quick Action circular icon pills (e.g., Search, Quick Add, Board/List toggle)
     - Right: Notification pill + Date pill + User/Menu circle button
  2. **Floating Pill Rail Sidebar (Left):**
     - Vertical pill container (`rounded-full`, `#FFFFFF`) with circular navigation icons (`40px–44px` touch targets).
     - Active route uses `#18181B` fill with `#FFFFFF` icon.
     - Utility icons (Settings, Theme/Help) pinned at bottom of rail.
     - Collapses cleanly on mobile (`< 768px`) into a compact bottom bar or slide-over menu.
- **z-index Contract:** `base (0)` / `sticky-nav (100)` / `overlay (200)` / `modal (300)` / `toast (500)`

---

## 5. Components & Patterns

- **Primary Pill Button:** `rounded-full`, `#18181B` fill, `#FFFFFF` text, optional trailing white circle icon (`→` / `+`). Tactile press: `active:translate-y-px transition-transform duration-150`.
- **Secondary / Outline Pill:** `rounded-full`, `#FFFFFF` fill, `1px solid #E4E4E7`, `#18181B` text. Hover: `#F4F4F5`.
- **Filter Pill Tabs:** Container `rounded-full` (`#FFFFFF` or `#F4F4F5` p-1). Active tab uses `#C8F93C` with `#18181B` font-semibold text.
- **Bento Cards:** `rounded-2xl` (`16px–24px`), `#FFFFFF` background, subtle `1px solid #E4E4E7` or soft shadow (`0 2px 12px rgba(0, 0, 0, 0.04)`).
- **Inputs & Forms:** Visible label above input, `1px` border, clear focus ring, inline error message below in semantic red. No floating labels.
- **Skeletons & Empty States:** Shimmer skeletons matching card layout; empty states with Lucide icon + short helpful message + primary pill CTA.

---

## 6. Do's and Don'ts

- **Do** use Lucide icons (`i-lucide-*`) consistently across sidebar, header, and task cards.
- **Do** ensure WCAG AA contrast (`>= 4.5:1`) — especially `#18181B` text on `#C8F93C` lime badges.
- **Do** animate only `transform` and `opacity` (respect `prefers-reduced-motion`).
- **Don't** use emojis as UI icons.
- **Don't** use pure `#000000` — use `#18181B` charcoal instead.
- **Don't** put white text on `#C8F93C` lime backgrounds.
- **Don't** use generic AI cliché copywriting ("Elevate", "Unleash", "Next-Gen").
