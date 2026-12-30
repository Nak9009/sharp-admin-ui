# Coding & Architectural Conventions

Source of truth:
- `routes/web.php`
- `app/Traits/HasPermissionCheck.php`
- `app/Providers/AppServiceProvider.php`
- `resources/views/livewire/admin/**/*.blade.php`

## 1. Livewire 4 Single-File Components (SFC)

All admin pages are Livewire 4 anonymous-class SFCs located under `resources/views/livewire/admin/<resource>/<action>.blade.php`:
- Standard file names: `index.blade.php`, `create.blade.php`, `edit.blade.php`, `show.blade.php` (plus specialized views like `insights.blade.php`, `access.blade.php`).
- Class header pattern:
  ```php
  <?php

  use App\Traits\HasPermissionCheck;
  use Livewire\Attributes\Computed;
  use Livewire\Attributes\Layout;
  use Livewire\Component;
  use Livewire\WithPagination;
  use Mary\Traits\Toast;

  new #[Layout('layouts.admin.app')] class extends Component
  {
      use HasPermissionCheck;
      use Toast;
      use WithPagination;
      // ...
  }; ?>

  <section class="w-full">
      ...
  </section>
  ```
- Always wrap the Blade template in a single root `<section class="w-full ...">` element.
- Use `#[Computed]` for queries and derived collections (accessed as `$this->items` in Blade) so Livewire does not serialize Eloquent collections into component snapshots.

## 2. Routing & Middleware (`routes/web.php`)

All admin routes live inside:
```php
Route::middleware(['auth', 'active.user', 'admin'])->group(function () {
    Route::prefix('admin')->as('admin.')->group(function (): void {
        Route::livewire('items', 'admin.items.index')
            ->name('items.index')
            ->middleware('can:view items');
        Route::livewire('items/create', 'admin.items.create')
            ->name('items.create')
            ->middleware('can:create items');
        Route::livewire('items/{id}', 'admin.items.show')
            ->name('items.show')
            ->middleware('can:view item details');
        Route::livewire('items/{id}/edit', 'admin.items.edit')
            ->name('items.edit')
            ->middleware('can:edit items');
    });
});
```
Always declare static paths (`create`, `youtube-import`) **before** parameterized `{id}` routes.

## 3. Authorization & Demo Role Safety

- Enforce permissions at **three layers**:
  1. Route middleware: `->middleware('can:view items')`
  2. Livewire PHP methods: `$this->authorizePermission('...')` (from `App\Traits\HasPermissionCheck`) in `mount()` and every mutating/export method (`save*`, `delete*`, `exportCsv`).
  3. Blade UI state: `:disabled="! auth()->user()?->can('edit items')"` or `@can('...')` so unauthorized controls are visually disabled or hidden.
- Respect the `demo` role where appropriate (`auth()->user()?->hasRole('demo')`, `'hide_for_demo' => true` in `admin-menu.blade.php` and `global-search.blade.php`).

## 4. Query, Performance & Security Hygiene

- Avoid N+1 queries: eager-load relations (`with(...)`, `withCount(...)`) in index queries.
- Keep complex business logic or analytics queries in `app/Services/Admin/*` services rather than bloating Livewire SFCs.
- Use `wire:navigate` on internal admin links; omit it on `target="_blank"` or file download links.
- Localize all UI labels, table headers, placeholders, and toast messages with `__('module.key')`.
- Use strict PHP 8.3 typed properties and return types (`: void`, `: array`, `: Builder`, `: LengthAwarePaginator`).
- Format PHP with Laravel Pint (`./vendor/bin/pint`) when modifying PHP files.

## 5. Extending CSS Safely

- Prefix new admin design-system classes with `fmp-` or `fmp-ui-` (never `fi-`, which collides with Filament).
- Put base/default styles in `resources/css/app.css` and isolate Sharp-Compact overrides strictly inside `html:is([data-theme="sharp"], [data-theme="sharp-dark"])` in `resources/css/sharp-theme.css`.
- Never alter existing DaisyUI theme tokens globally when adding a single page—consume the existing CSS variables instead.
