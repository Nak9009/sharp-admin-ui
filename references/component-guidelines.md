# Component Guidelines

All MaryUI components have zero prefix (`config('mary.prefix') === ''`), and 9 core components are overridden in `app/View/Components/Admin/` (registered in `app/Providers/AppServiceProvider.php`). Always reuse these components instead of writing raw DaisyUI markup.

## 1. Custom MaryUI Overrides (`app/View/Components/Admin/`)

### `<x-header>` (`MaryHeader`) & `<x-breadcrumbs>` (`MaryBreadcrumbs`)
- Breadcrumbs placed before `<x-header>` are automatically captured via `$__env->share('__fmp_pending_breadcrumbs', ...)` and rendered inside `<header class="fmp-ui-header">` (using chevron separators in Default, `/` slash separators in Sharp).
- You can also pass `:breadcrumbs="[ ['label' => 'Dashboard', 'link' => route('admin.dashboard')], ['label' => 'Current'] ]"` directly to `<x-header>`.
- Use `standalone` on `<x-breadcrumbs standalone :items="$breadcrumbs" />` only when there is no `<x-header>` on the page.
- Adding `<x-slot:middle>` marks the page as table-toolbar-eligible (`__fmp_table_toolbar_eligible`) so Sharp mode relocates search/filter/export/bulk-delete into the unified `<x-table>` toolbar.

### `<x-button>` (`MaryButton`)
- Automatically adds `.fmp-ui-ac-btn-action .fmp-ui-btn .fmp-ui-size-md` and `.fmp-ui-color-primary` when `btn-primary` is in `class`.
- Props: `icon="o-..."`, `icon-right="o-..."`, `label="..."`, `:link="route(...)"` (auto-adds `wire:navigate`; add `external` for `target="_blank"`), `spinner="methodName"` (disables button + swaps icon for spinner during Livewire call), `responsive` (hides label below `lg`), `tooltip="..."`, `badge="..."`.

### `<x-modal>` (`MaryModal`)
Two distinct modes:
1. **Standard Form/Content Modal**:
   ```blade
   <x-modal title="Edit Item" wire:model="showModal" separator>
       <x-form wire:submit.prevent="save">...</x-form>
   </x-modal>
   ```
2. **Centered Confirmation Modal (`variant="danger"` or `variant="warning"`)**:
   ```blade
   <x-modal
       variant="danger"
       wire:model="deleteId"
       :title="__('module.delete_title')"
       :description="__('module.delete_confirmation')"
       :cancel-label="__('module.cancel')"
       :confirm-label="__('module.delete')"
       cancel-action="$wire.deleteId = null"
       confirm-action="$wire.deleteItem()"
       :confirm-disabled="! auth()->user()?->can('delete items')"
   />
   ```
   - Default icons: `o-trash` for `danger`, `o-exclamation-triangle` for `warning` (overridable via `icon="o-..."`).
   - Renders `.fmp-ui-modal-corners` automatically (12px architectural corner marks in Sharp preset).
   - Auto-closes on `Escape` and backdrop click unless `persistent` is set.

### `<x-drawer>` (`MaryDrawer`)
Slideover panel used for table filters and detail previews:
```blade
<x-drawer wire:model="showFilterModal" title="Filter Records" right separator>
    <form wire:submit.prevent="applyFilters" class="space-y-6">
        ...
        <div class="flex justify-end space-x-2">
            <x-button type="button" label="Reset" @click="$wire.resetFilters()" />
            <x-button type="submit" label="Apply" class="btn-primary" />
        </div>
    </form>
</x-drawer>
```
- Default width: `w-[min(24rem,92vw)]` (override with any Tailwind `w-*` / `max-w-*` class).
- Supports optional `<x-slot:actions>` sticky footer.

### `<x-choices>` & `<x-choices-offline>` (`MaryChoices`, `MaryChoicesOffline`)
Use `<x-choices-offline>` for static/preloaded option arrays (e.g., timezones, roles, genres) and `<x-choices>` for async server-searchable relations (e.g., artists, albums, users).

## 2. Custom Admin Blade Components (`resources/views/components/`)

### Row Action Dropdown (`<x-table.action-menu>` & `<x-table.action-item>`)
Preferred over multiple inline icon buttons when a row has 3+ actions (see `roles/index.blade.php`, `payments/index.blade.php`, `genres/index.blade.php`):
```blade
@scope('cell_actions', $item)
    <x-table.action-menu :label="__('module.actions')">
        <x-table.action-item icon="o-eye" label="View" :href="route('admin.items.show', $item->id)" />
        <x-table.action-item icon="o-pencil" label="Edit" @click="$wire.openEditModal({{ $item->id }})" :disabled="! auth()->user()?->can('edit items')" />
        <x-table.action-item icon="o-trash" label="Delete" @click="$wire.confirmDelete({{ $item->id }})" :disabled="! auth()->user()?->can('delete items')" danger divider />
    </x-table.action-menu>
@endscope
```
- Teleports menu to `<body>` (`x-teleport="body"`) so it is never clipped by `overflow-x-auto` table wrappers.
- Automatically flips upward near the bottom of the viewport and closes on Escape, scroll, resize, or outside click.

### Widget Card Pattern (CSS Component)
Used across forms, dashboards, settings, and detail pages:
```blade
<div class="fmp-widget-card">
    <div class="fmp-widget-card-header">
        <h2 class="fmp-widget-card-heading">Section Title</h2>
    </div>
    <div class="fmp-widget-card-body space-y-4">
        {{-- Content --}}
    </div>
</div>
```

### Status Badges
- Inline table badges: `<x-badge :value="$label" :class="$active ? 'badge-primary' : 'badge-error'" />`
- Sharp-styled pill/square micro-badges:
  ```blade
  <span class="fmp-status-badge fmp-status-badge-amber">VIP PREMIUM</span>
  <span class="fmp-status-badge fmp-status-badge-blue">PUBLIC</span>
  <span class="fmp-status-badge fmp-status-badge-neutral">PRIVATE</span>
  ```

### Theme Switcher (`<x-admin-theme-switcher>`)
- `variant="navbar"` — compact sun/moon toggle button for mobile topbar / horizontal header.
- `variant="menu"` — 3-button segmented control (Light / Dark / System) inside the user menu dropdown.

### Toast Notifications (`Mary\Traits\Toast`)
Always include `use Toast;` in Livewire SFCs that mutate data:
```php
$this->success(
    title: __('module.success'),
    description: __('module.saved'),
    position: 'toast-top toast-end',
    icon: 'o-check-circle',
    css: 'alert-success',
    timeout: 3000,
);

// Or with redirect after create:
$this->success(
    title: __('users.create_success'),
    redirectTo: route('admin.users.index'),
);
```
