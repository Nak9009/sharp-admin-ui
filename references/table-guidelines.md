# Data Table & CRUD Guidelines

Source of truth:
- `app/View/Components/Admin/MaryTable.php`
- `app/View/Components/Admin/MaryPagination.php`
- `resources/views/components/table/action-menu.blade.php`
- `resources/views/components/table/action-item.blade.php`
- `resources/js/table-sortable.js`
- `resources/views/livewire/admin/artists/index.blade.php`
- `resources/views/livewire/admin/roles/index.blade.php`

## 1. `MaryTable` Auto-Introspection Contract

`MaryTable` inspects the host Livewire component and automatically renders the unified `.fmp-ui-ta-header-toolbar` and `.fmp-ui-ta-filter-indicators` when you follow these exact property and method names:

| Feature | Required Livewire Property / Method | Resulting Table UI |
| --- | --- | --- |
| Live search | `public string $search = '';` | Integrated search box in table toolbar |
| Filter drawer trigger | `public bool $showFilterModal = false;` or `openFilterModal()` | Filter button with active-count badge |
| Active filter pills | Any of: `filterStatus`, `filterDateStart`, `filterDateEnd`, `filterArtist`, `filterAlbum`, `filterType`, `filterProduction`, `filterRole`, `filterSource`, `filterPlan`, `filterGateway`, `filterReason`, `filterState`, `filterAction`, `filterModel`, `filterChannel` | Removable filter indicator chips above table |
| Clear all filters | `public function resetFilters(): void` | "Reset filters" button in indicator bar |
| Bulk delete | `selectable wire:model.live="selectedIds"` + `confirmBulkDelete()` or `bulkDeleteSelected()` | Bulk delete button showing selected count |
| CSV export | `public function exportCsv()` | Export CSV button in toolbar |
| Row drag-reorder | `public bool $isReordering = false;` + `saveWidgetOrder()` / `reorderRecords()` / `updateOrder()` | Reorder toggle + drag handles powered by `table-sortable.js` |

> **Important**: In Sharp theme, `<x-header>` with `<x-slot:middle>` automatically hides duplicate header filter/export/bulk-delete buttons because `MaryTable` relocates them into the unified table toolbar. Keep standard `<x-header>` slots so Default theme displays them and Sharp theme relocates them cleanly.

## 2. Standard Livewire Index Properties & Lifecycle

```php
public string $search = '';
public array $sortBy = ['column' => 'id', 'direction' => 'desc'];
public int $perPage = 10;
public array $selectedIds = [];
public bool $showFilterModal = false;
public bool $showBulkDeleteModal = false;
public $deleteId = null;

public function updatedSearch(): void
{
    $this->selectedIds = [];
    $this->resetPage();
}

public function updatedPerPage(): void
{
    $this->selectedIds = [];
    $this->resetPage();
}
```
Always clear `$this->selectedIds = []` and call `$this->resetPage()` on search, per-page, sort, applyFilters, and resetFilters changes.

## 3. Headers & Responsive Column Visibility

Define headers via a `#[Computed] public function headers(): array` method or inline array:
```php
[
    ['label' => __('module.id'), 'key' => 'id', 'sortable' => true, 'sortBy' => 'id', 'class' => 'hidden sm:table-cell'],
    ['label' => __('module.name'), 'key' => 'name', 'sortable' => true, 'sortBy' => 'name'],
    ['label' => __('module.count'), 'key' => 'items_count', 'sortable' => true, 'sortBy' => 'items_count', 'class' => 'hidden md:table-cell'],
    ['label' => __('module.status'), 'key' => 'is_public', 'sortable' => true, 'sortBy' => 'is_public', 'class' => 'hidden sm:table-cell'],
    ['label' => __('module.actions'), 'key' => 'actions', 'sortable' => false, 'disableLink' => true],
]
```
- Always set `'disableLink' => true` on the `actions` column when `<x-table :link="...">` is used so clicking actions does not trigger row navigation.
- Render secondary metadata inside the primary cell under `md:hidden` so mobile users still see status/counts.

## 4. Row Actions, Empty State & Pagination

- **Row actions**: Prefer `<x-table.action-menu>` + `<x-table.action-item>` for 3+ actions (or compact `btn-soft btn-sm btn-circle` / `btn-error btn-sm btn-circle` for 2 simple edit/delete buttons).
- **Empty state**: Always provide `<x-slot:empty>`:
  ```blade
  <x-slot:empty>
      <x-icon name="o-inbox" :label="__('module.no_records')" />
  </x-slot:empty>
  ```
- **Pagination**: Pass `with-pagination :per-page-values="[10, 25, 50, 100]" per-page="perPage"` to `<x-table>`. For custom embedded tables (like Dashboard Top Tracks), render `<x-mary-pagination :rows="$this->rows" :per-page-values="[5, 10, 25]" wire:model.live="perPage" />` directly.

## 5. CSV Export Pattern

Stream exports in chunks (never load full tables into memory) and check export permission first:
```php
public function exportCsv()
{
    $this->authorizePermission('export items');
    return response()->streamDownload(function () {
        $handle = fopen('php://output', 'w');
        fputcsv($handle, ['ID', 'Name', 'Created At']);
        $this->getQuery()->chunk(100, function ($rows) use ($handle) {
            foreach ($rows as $row) {
                fputcsv($handle, [$row->id, $row->name, $row->created_at->toDateTimeString()]);
            }
        });
        fclose($handle);
    }, 'items_' . now()->format('Y-m-d_H-i-s') . '.csv');
}
```
