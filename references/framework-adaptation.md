# Framework Adaptation Guide (React + shadcn/ui & Vue + shadcn-vue)

The primary reference implementation in this skill is **Laravel 13 + Livewire 4 SFC + MaryUI + DaisyUI v5**. However, the **Default** (`light`/`dark`) and **Sharp-Compact** (`sharp`/`sharp-dark`) design system, OKLCH palette, layout geometry, and UX patterns port directly to **React (`shadcn/ui`)** and **Vue 3 (`shadcn-vue`)**.

When applying this skill in a React or Vue project, inspect the target repository's existing component library (`components/ui/*`), router, and state layer first, then map the design system and patterns below without introducing DaisyUI or MaryUI.

---

## 1. 1:1 Component Mapping

| Admin Template (MaryUI / Blade) | React (`shadcn/ui`) | Vue 3 (`shadcn-vue`) | Notes |
| --- | --- | --- | --- |
| `<x-header>` + `<x-breadcrumbs>` | Custom `PageHeader` + `Breadcrumb` | Custom `PageHeader` + `Breadcrumb` | Slash `/` separator in Sharp mode |
| `<x-button>` | `Button` | `Button` | Add `disabled={isPending}` + `Loader2` spinner |
| `<x-table>` + `MaryTable` toolbar | `Table` + `@tanstack/react-table` | `Table` + `@tanstack/vue-table` | Unified toolbar: search, filter trigger, active chips, bulk delete, export |
| `<x-table.action-menu>` | `DropdownMenu` | `DropdownMenu` | Uses Portal automatically (never clipped by `overflow-x-auto`) |
| `<x-pagination>` | `Pagination` + `Select` (per page) | `Pagination` + `Select` (per page) | Mobile Prev/Next + desktop numbered pages |
| `<x-modal>` (standard) | `Dialog` | `Dialog` | Form/detail modals |
| `<x-modal variant="danger">` | `AlertDialog` | `AlertDialog` | Centered destructive confirmation with icon box + corner marks in Sharp |
| `<x-drawer right>` | `Sheet` (`side="right"`) | `Sheet` (`side="right"`) | Default `w-[min(24rem,92vw)]`, sticky header/footer |
| `<x-choices>` / `<x-choices-offline>` | `Popover` + `Command` (Combobox) | `Combobox` / `Popover` + `Command` | Searchable single/multi select |
| `<x-input>`, `<x-textarea>`, `<x-select>` | `Input`, `Textarea`, `Select` | `Input`, `Textarea`, `Select` | Pair with `react-hook-form` + `zod` (React) or `vee-validate` + `zod` (Vue) |
| `<x-toggle>` | `Switch` | `Switch` | Visibility / feature toggles |
| `<x-badge>` / `.fmp-status-badge` | `Badge` | `Badge` | Uppercase `10px` `tracking-[0.08em]` in Sharp |
| `<x-toast />` (`Mary\Traits\Toast`) | `Sonner` (`toast.success` / `toast.error`) | `vue-sonner` | Top-right (`top-right`), 3–4s timeout |
| `<livewire:admin.sidebar.global-search />` | `CommandDialog` (`⌘+K` / `Ctrl+K`) | `CommandDialog` (`⌘+K` / `Ctrl+K`) | Grouped results (Pages + Entities) |
| `<x-icon name="o-..." />` | `lucide-react` (or `@heroicons/react/24/outline`) | `lucide-vue-next` (or `@heroicons/vue/24/outline`) | Prefer existing icon package in target repo |
| Chart.js (`mountFmpWidgetChart`) | `recharts` / `chart.js` (`react-chartjs-2`) | `unovis` / `chart.js` (`vue-chartjs`) | In Sharp mode: `tension: 0`, `borderRadius: 0`, `borderWidth: 1.25` |

---

## 2. Drop-In Tailwind CSS v4 + shadcn OKLCH Theme Tokens

Add these 4 theme blocks to `globals.css` (React/Next.js) or `assets/main.css` (Vue/Nuxt) to reproduce the exact **Default** (`light`/`dark`) and **Sharp-Compact** (`sharp`/`sharp-dark`) palettes:

```css
/* Default Light */
:root,
[data-theme="light"] {
    --radius: 0.5rem;
    --background: oklch(0.985 0.001 247);       /* base-200 canvas */
    --foreground: oklch(0.145 0.004 286);       /* base-content */
    --card: oklch(1 0 0);                       /* base-100 surface */
    --card-foreground: oklch(0.145 0.004 286);
    --popover: oklch(1 0 0);
    --popover-foreground: oklch(0.145 0.004 286);
    --primary: oklch(0.55 0.18 155);            /* Emerald primary */
    --primary-foreground: oklch(0.98 0 0);
    --secondary: oklch(0.967 0.001 247);
    --secondary-foreground: oklch(0.145 0.004 286);
    --muted: oklch(0.967 0.001 247);
    --muted-foreground: oklch(0.442 0.017 285.786);
    --accent: oklch(0.967 0.001 247);
    --accent-foreground: oklch(0.145 0.004 286);
    --destructive: oklch(0.586 0.253 17.585);
    --destructive-foreground: oklch(1 0 0);
    --border: oklch(0.92 0.004 286.32);
    --input: oklch(0.871 0.006 286.286);
    --ring: oklch(0.55 0.18 155);
}

/* Default Dark */
.dark,
[data-theme="dark"] {
    --radius: 0.5rem;
    --background: oklch(0.145 0.014 286);
    --foreground: oklch(0.985 0.001 247);
    --card: oklch(0.205 0.015 286);
    --card-foreground: oklch(0.985 0.001 247);
    --popover: oklch(0.205 0.015 286);
    --popover-foreground: oklch(0.985 0.001 247);
    --primary: oklch(0.65 0.2 155);
    --primary-foreground: oklch(0.13 0 0);
    --secondary: oklch(0.269 0.015 286);
    --secondary-foreground: oklch(0.985 0.001 247);
    --muted: oklch(0.269 0.015 286);
    --muted-foreground: oklch(0.705 0.015 286.067);
    --accent: oklch(0.269 0.015 286);
    --accent-foreground: oklch(0.985 0.001 247);
    --destructive: oklch(0.645 0.246 16.439);
    --destructive-foreground: oklch(1 0 0);
    --border: oklch(1 0 0 / 12%);
    --input: oklch(1 0 0 / 16%);
    --ring: oklch(0.65 0.2 155);
}

/* Sharp-Compact Light */
[data-theme="sharp"] {
    --radius: 0rem;
    --background: oklch(0.967 0.001 286.375);   /* Zinc 100 canvas */
    --foreground: oklch(0.141 0.005 285.823);   /* Zinc 950 */
    --card: #ffffff;
    --card-foreground: oklch(0.141 0.005 285.823);
    --popover: #ffffff;
    --popover-foreground: oklch(0.141 0.005 285.823);
    --primary: oklch(0.424 0.199 265.638);      /* Blue 800 */
    --primary-foreground: oklch(1 0 0);
    --secondary: oklch(0.967 0.001 286.375);
    --secondary-foreground: oklch(0.141 0.005 285.823);
    --muted: oklch(0.985 0 0);
    --muted-foreground: oklch(0.442 0.017 285.786);
    --accent: oklch(0.97 0.014 254.604);        /* Blue 50 active nav tint */
    --accent-foreground: oklch(0.546 0.245 262.881);
    --destructive: oklch(0.586 0.253 17.585);
    --destructive-foreground: oklch(1 0 0);
    --border: oklch(0.92 0.004 286.32);         /* 1px hairline */
    --input: oklch(0.141 0.005 285.823 / 12%);
    --ring: oklch(0.546 0.245 262.881);
}

/* Sharp-Compact Dark */
[data-theme="sharp-dark"] {
    --radius: 0rem;
    --background: oklch(0.141 0.005 285.823);   /* Zinc 950 canvas */
    --foreground: oklch(0.985 0 0);
    --card: oklch(0.21 0.006 285.885);          /* Zinc 900 surface */
    --card-foreground: oklch(0.985 0 0);
    --popover: oklch(0.21 0.006 285.885);
    --popover-foreground: oklch(0.985 0 0);
    --primary: oklch(0.488 0.243 264.376);      /* Blue 700 */
    --primary-foreground: oklch(1 0 0);
    --secondary: oklch(0.274 0.006 286.033);
    --secondary-foreground: oklch(0.985 0 0);
    --muted: oklch(0.178 0.006 285.85);
    --muted-foreground: oklch(0.705 0.015 286.067);
    --accent: oklch(1 0 0 / 5%);
    --accent-foreground: oklch(0.707 0.165 254.624);
    --destructive: oklch(0.645 0.246 16.439);
    --destructive-foreground: oklch(1 0 0);
    --border: #ffffff1a;
    --input: #ffffff29;
    --ring: oklch(0.623 0.214 259.815);
}

/* Sharp-Compact Structural Rules (zero shadows, vertical table gridlines) */
html[data-theme^="sharp"] [data-slot="card"] {
    box-shadow: none;
    border-radius: 0;
}
html[data-theme^="sharp"] table td + td,
html[data-theme^="sharp"] table th + th {
    border-inline-start: 1px solid var(--border);
}
```

---

## 3. React (`shadcn/ui`) Starter Patterns

### Widget Card (matches `.fmp-widget-card`)
```tsx
export function WidgetCard({ heading, subheading, actions, children }: {
  heading: string;
  subheading?: string;
  actions?: React.ReactNode;
  children: React.ReactNode;
}) {
  return (
    <section data-slot="card" className="bg-card text-card-foreground border border-border rounded-[var(--radius)]">
      <header className="flex items-center justify-between gap-3 px-4 py-3 border-b border-border">
        <div className="min-w-0">
          <h2 className="text-sm font-semibold leading-snug truncate">{heading}</h2>
          {subheading && <p className="text-xs text-muted-foreground mt-0.5">{subheading}</p>}
        </div>
        {actions && <div className="flex items-center gap-2 shrink-0">{actions}</div>}
      </header>
      <div className="p-4">{children}</div>
    </section>
  );
}
```

### 2:1 Create/Edit Form Split
```tsx
<form onSubmit={form.handleSubmit(onSubmit)} className="grid grid-cols-1 lg:grid-cols-3 gap-6 items-start">
  <div className="lg:col-span-2 space-y-6">
    <WidgetCard heading="Details">{/* 2-col sm:grid-cols-2 inputs */}</WidgetCard>
  </div>
  <div className="lg:col-span-1 space-y-6 lg:sticky lg:top-6">
    <WidgetCard heading="Publish">
      <div className="pt-3 border-t border-border flex flex-col gap-2">
        <Button type="submit" disabled={isSubmitting} className="w-full">Save</Button>
        <Button type="button" variant="ghost" className="w-full" onClick={onCancel}>Cancel</Button>
      </div>
    </WidgetCard>
  </div>
</form>
```

---

## 4. Vue 3 (`shadcn-vue`) Starter Patterns

### Widget Card (`WidgetCard.vue`)
```vue
<script setup lang="ts">
defineProps<{ heading: string; subheading?: string }>()
</script>

<template>
  <section data-slot="card" class="bg-card text-card-foreground border border-border rounded-[var(--radius)]">
    <header class="flex items-center justify-between gap-3 px-4 py-3 border-b border-border">
      <div class="min-w-0">
        <h2 class="text-sm font-semibold leading-snug truncate">{{ heading }}</h2>
        <p v-if="subheading" class="text-xs text-muted-foreground mt-0.5">{{ subheading }}</p>
      </div>
      <div v-if="$slots.actions" class="flex items-center gap-2 shrink-0">
        <slot name="actions" />
      </div>
    </header>
    <div class="p-4">
      <slot />
    </div>
  </section>
</template>
```

### Centered Danger Confirmation (`AlertDialog`)
```vue
<AlertDialog v-model:open="isDeleteOpen">
  <AlertDialogContent class="max-w-md text-center rounded-[var(--radius)]">
    <AlertDialogHeader class="items-center">
      <div class="flex size-12 items-center justify-center bg-destructive/10 text-destructive mb-2">
        <Trash2 class="size-5" />
      </div>
      <AlertDialogTitle>Delete record</AlertDialogTitle>
      <AlertDialogDescription>This action cannot be undone.</AlertDialogDescription>
    </AlertDialogHeader>
    <AlertDialogFooter class="sm:justify-center gap-2">
      <AlertDialogCancel>Cancel</AlertDialogCancel>
      <AlertDialogAction class="bg-destructive text-destructive-foreground" @click="confirmDelete">
        Delete
      </AlertDialogAction>
    </AlertDialogFooter>
  </AlertDialogContent>
</AlertDialog>
```

---

## 5. Adaptation Rules for React / Vue Projects

1. Keep the **same responsive breakpoints** (`sm` 640px, `md` 768px, `lg` 1024px sidebar dock, `xl` 1280px 4-col KPI/filter grid) from `references/responsive-guidelines.md`.
2. Keep the **same density and visual hierarchy** from `references/design-system.md` (use `tabular-nums` on numbers, `0px` radius + 1px hairlines in Sharp, zero card shadows in Sharp).
3. Sync theme changes via `document.documentElement.setAttribute('data-theme', theme)` (`light` | `dark` | `sharp` | `sharp-dark`) plus `.dark` class toggling for Tailwind v4 dark utilities.
