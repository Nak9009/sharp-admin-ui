---
name: sharp-admin-ui
description: >-
  Build, extend, and modify admin panel pages, CRUD tables, forms, modals,
  drawers, settings screens, and analytics dashboards using the Default and
  Sharp-Compact dual-mode admin design system. Primary implementation targets
  Laravel 13 + Livewire 4 SFC + MaryUI + Tailwind CSS v4 + DaisyUI v5, with
  adaptation patterns for React (shadcn/ui) and Vue 3 (shadcn-vue). Activate
  whenever creating or editing admin views, routes, navigation, or admin UI
  components.
---

# Sharp Admin UI — Development Skill

This skill encodes the exact design system, component architecture, layout shell,
and Livewire 4 Single-File Component (SFC) conventions of the existing admin
template. Treat the existing template as the **single source of truth**—extend
it without introducing parallel design systems or duplicate UI primitives.

## When to Activate

Activate this skill whenever a task involves:
- Creating or modifying admin pages under `resources/js/pages/Admin/` (Vue 3 + Inertia + `shadcn-vue`) or `resources/views/livewire/admin/` (Livewire 4 SFC)
- Adding or updating admin routes in `routes/web.php` or navigation items in `resources/js/components/AppSidebar.vue` / `resources/views/components/partials/admin-menu.blade.php`
- Building admin CRUD tables, filter popovers/drawers, confirmation modals, forms, builders, settings pages, or dashboard widgets
- Styling or extending admin themes (`light`, `dark`, `sharp`, `sharp-dark`) in `resources/css/app.css` or `resources/css/sharp-admin.css`

## 1. Mandatory Project Inspection (Before Coding)

First detect the stack (`resources/js/pages/Admin/` = **Vue 3 + Inertia + `shadcn-vue`**; `resources/views/livewire/admin/` = **Livewire 4 + MaryUI**).

### In Vue 3 + Inertia + `shadcn-vue` projects (e.g. `newshub-pro`):
1. `routes/web.php` (admin route group under `prefix('admin')->as('admin.')`).
2. `resources/css/sharp-admin.css` (Sharp OKLCH tokens, `.sharp-card-surface`, `.sharp-filter-fields`, `.sharp-table-toolbar`, `.sharp-table-footer`, `.sharp-status-badge`, `.editorial` isolation).
3. Shared admin primitives: `resources/js/components/shared/DataTable.vue`, `DataTableToolbar.vue`, `resources/js/components/Heading.vue`, `resources/js/components/Admin/StatusBadge.vue`, `resources/js/components/ui/data-table/DataTablePagination.vue`, and `resources/js/composables/useConfirm.ts`.
4. A sibling admin page (e.g., `resources/js/pages/Admin/Comments/Index.vue`, `Advertisements/Index.vue`, `Media/Index.vue`, `Menus/Index.vue`).
5. Read [references/framework-adaptation.md](references/framework-adaptation.md) for the complete Vue 3 / `shadcn-vue` / Reka UI rules and gotchas.

### In Livewire 4 + MaryUI projects:
1. `routes/web.php` (admin route group: `middleware(['auth', 'active.user', 'admin'])`, `prefix('admin')->as('admin.')`).
2. `app/Providers/AppServiceProvider.php` and `app/View/Components/Admin/` to confirm existing MaryUI component overrides.
3. `resources/views/components/` for custom admin components (`table/action-menu`, `table/action-item`, `settings/layout`, `admin-theme-switcher`, `partials/admin-menu`).
4. A sibling module in `resources/views/livewire/admin/` (e.g., `artists/index.blade.php`, `roles/index.blade.php`, `users/create.blade.php`, `dashboard/index.blade.php`) to match existing patterns.

## 2. Mandatory Design Rules

- **Dual-preset compatibility**: Every admin view MUST work cleanly in both **Default** (`light`/`dark`, rounded) and **Sharp-Compact** (`sharp`/`sharp-dark`, `0px` square corners, 1px hairlines, compact density) themes.
- **Semantic tokens only**: Use DaisyUI tokens (`bg-base-100`, `bg-base-200`, `text-base-content`, `border-base-content/10`, `text-primary`, `text-error`) and `.fmp-*` design classes. Never hardcode light-only colors like `bg-white`, `bg-gray-100`, or `text-gray-900`.
- **Card containers**: Use `.fmp-widget-card` with `.fmp-widget-card-header` + `.fmp-widget-card-heading` + `.fmp-widget-card-body` for admin panels, form sections, and chart widgets.
- **Status badges**: Use `<x-badge>` or `.fmp-status-badge` (`fmp-status-badge-amber`, `fmp-status-badge-blue`, `fmp-status-badge-neutral`).
- **Numeric alignment**: Always apply `tabular-nums` to numeric table columns, counts, and KPI values.
- **Icon system**: Use Heroicons outline (`o-*`) via MaryUI `<x-icon name="o-..." />`.
- **No extra UI dependencies**: Do not install Bootstrap, Flowbite JS, Filament, ApexCharts, or external icon packs. Reuse MaryUI, DaisyUI v5, Alpine.js, Chart.js 4.4, Flatpickr, and TinyMCE 7 already wired into `resources/views/partials/head.blade.php`.

## 3. Component Reuse Rules

Never recreate components that already exist in `app/View/Components/Admin/` or `resources/views/components/`:

| Need | Use Existing Component | Notes |
| --- | --- | --- |
| Page header + actions | `<x-header>` (`MaryHeader`) | Automatically absorbs `<x-breadcrumbs>` placed before it or accepts `:breadcrumbs="[...]"` |
| Breadcrumbs | `<x-breadcrumbs>` (`MaryBreadcrumbs`) | Shares items into `<x-header>`; pass `standalone` only when no `<x-header>` follows |
| Buttons | `<x-button>` (`MaryButton`) | Supports `icon`, `label`, `spinner`, `responsive`, `tooltip`, `:link` (auto `wire:navigate`) |
| Data tables | `<x-table>` (`MaryTable`) | Auto-generates unified toolbar (search, filters, active filter pills, bulk delete, CSV export, reorder) from Livewire properties/methods |
| Row action dropdown | `<x-table.action-menu>` + `<x-table.action-item>` | Teleported to `body`, auto-flips near viewport bottom, supports `href`, `icon`, `danger`, `divider`, `disabled` |
| Pagination | `<x-pagination>` / `<x-mary-pagination>` (`MaryPagination`) | Responsive mobile Prev/Next + desktop numbered pager + fused Per-page selector |
| Modals & confirm dialogs | `<x-modal>` (`MaryModal`) | Use `variant="danger"` or `variant="warning"` for centered confirmation dialogs |
| Filter / detail drawers | `<x-drawer right separator>` (`MaryDrawer`) | Slideover panel (`w-[min(24rem,92vw)]` default) with sticky header and footer |
| Searchable selects | `<x-choices>` / `<x-choices-offline>` | Custom admin overrides in `app/View/Components/Admin/` |
| Settings pages | `<x-settings.layout>` | 2-column sticky settings nav + `.fmp-widget-card` body |
| Notifications | `Mary\Traits\Toast` | `$this->success(...)` / `$this->error(...)` rendered by `<x-toast />` |

## 4. Page Development Workflow

1. **Route**: Register `Route::livewire(...)` in `routes/web.php` inside the `admin.` group with `->middleware('can:<permission>')`.
2. **SFC File**: Create `resources/views/livewire/admin/<resource>/<action>.blade.php` using `new #[Layout('layouts.admin.app')] class extends Component`.
3. **Authorization**: Use `App\Traits\HasPermissionCheck` and call `$this->authorizePermission('...')` in `mount()` and every mutating action (`save*`, `delete*`, `exportCsv`).
4. **Header & Breadcrumbs**: Render `<x-header>` with breadcrumbs, title, optional middle search slot, and permission-gated action buttons.
5. **Content**:
   - **Index pages**: Use `<x-table>` with standard Livewire property/method names (`$search`, `$sortBy`, `$perPage`, `$selectedIds`, `$showFilterModal`, `filter*`, `resetFilters()`, `confirmBulkDelete()`, `exportCsv()`) so `MaryTable` activates its unified toolbar automatically.
   - **Create/Edit pages**: Use the 3-column responsive grid (`grid-cols-1 lg:grid-cols-3 gap-6 items-start`) with `lg:col-span-2` main `.fmp-widget-card` sections and `lg:col-span-1 lg:sticky lg:top-6` sidebar card.
   - **Dashboard/Analytics**: Use `.fmp-dash-filters-card`, `.fmp-wi-stats-overview-stat` + `window.drawSplineArea`, and `.fmp-widget-card` + `window.mountFmpWidgetChart`.
6. **Navigation**: Add menu item in `resources/views/components/partials/admin-menu.blade.php` (with `permission` and optional `badge` / `hide_for_demo`) and optionally in `resources/views/livewire/admin/sidebar/global-search.blade.php`.
7. **Localization**: Use translation helpers `__('module.key')` for all user-facing strings.

## 5. Responsive Design Requirements

- Mobile-first breakpoints: `sm` (640px), `md` (768px), `lg` (1024px — sidebar switches from drawer to permanent), `xl` (1280px).
- Hide secondary table columns progressively (`hidden sm:table-cell`, `hidden md:table-cell`, `hidden lg:table-cell`) and surface key mobile metadata stacked inside the primary cell (`md:hidden`).
- Add `responsive` prop to header `<x-button>` controls so labels collapse cleanly on small screens.
- Keep charts inside fixed-height containers (e.g. `h-72`) with `responsive: true, maintainAspectRatio: false`.

## 6. Common Mistakes to Avoid

- **Do not** use `bg-white`, `text-black`, or hardcoded grays (`zinc-*` / `gray-*`)—always use semantic classes (`bg-card`, `bg-background`, `text-foreground`, `text-muted-foreground`, `border-border` in `shadcn-vue`; `bg-base-100`, `text-base-content` in DaisyUI).
- **Do not** hand-roll drawers (`fixed inset-0 ...`) or delete confirmation modals—use `<Sheet>` / `<Dialog>` + `useConfirm()` (Vue 3) or `<x-drawer>` / `<x-modal variant="danger">` (Livewire). Reserve confirmation modals strictly for destructive actions (delete/remove), not routine saves or approvals.
- **Do not** render page subtitles under `<Heading>` or `<StatsHeader>` cards above CRUD tables in Vue 3 admin pages—keep page headers clean (`<Heading title="..." />`) and place filters inside `<DataTableToolbar>`'s Filter Popover with labeled full-width `<NativeSelect>` (`for`/`id`) controls.
- **Do not** let right-aligned header badges collide with `<DialogContent>` / `<SheetContent>`'s built-in close (`×`) button—always use `pr-12` on `<DialogHeader>` / `<SheetHeader>`.
- **Do not** use `p-0.5` + `h-7` for segmented List/Grid toggles next to `<DataTableToolbar>`'s `size-9` Filter button—use flush `h-9` + `w-9` segments with `border-input` and `size-4` icons.
- **Do not** scope Sharp CSS table button resets (`thead th button`) to Reka UI checkboxes—always use `button:not([role='checkbox'])` and reset legacy `-ml-3` offsets.
- **Do not** mix `@lucide/vue` and `lucide-vue-next` in the same Vue repo—standardize on `@lucide/vue` (`stroke-width: 1.75` in Sharp mode).
- **Do not** leak admin Sharp styles into public `.editorial` layouts—scope admin overrides away from `.editorial`.
- **Do not** build custom table search bars or filter pill bars outside `<x-table>` (Livewire) or `<DataTable>` + `<DataTableToolbar>` (Vue 3).
- **Do not** render Chart.js canvases without `wire:ignore` and a reactive `wire:key` seed (Livewire), or forget `$this->resetPage()` / clearing row selection on filter/page changes.
- **Do not** skip permission checks inside Livewire/controller mutating actions.

## 7. Supporting Documentation

Read the relevant reference file when working on a specific area:
- **Design tokens, themes & states**: [references/design-system.md](references/design-system.md)
- **Admin shell, sidebar, topbar & settings layout**: [references/layout-guidelines.md](references/layout-guidelines.md)
- **MaryUI overrides & custom Blade components**: [references/component-guidelines.md](references/component-guidelines.md)
- **Forms, file uploads, validation & feedback**: [references/form-guidelines.md](references/form-guidelines.md)
- **Data tables, filters, bulk actions, export & sorting**: [references/table-guidelines.md](references/table-guidelines.md)
- **KPI cards, sparklines & Chart.js widgets**: [references/dashboard-guidelines.md](references/dashboard-guidelines.md)
- **Breakpoints & mobile adaptation**: [references/responsive-guidelines.md](references/responsive-guidelines.md)
- **Livewire 4 SFC, routing, permissions & coding style**: [references/coding-conventions.md](references/coding-conventions.md)
- **React (`shadcn/ui`) & Vue 3 (`shadcn-vue`) adaptation**: [references/framework-adaptation.md](references/framework-adaptation.md)

**Implementation Examples & Starter Templates**:
- [examples/dashboard-example.md](examples/dashboard-example.md)
- [examples/crud-page-example.md](examples/crud-page-example.md)
- [examples/form-page-example.md](examples/form-page-example.md)
- [templates/page-template.md](templates/page-template.md)
- [templates/component-template.md](templates/component-template.md)
