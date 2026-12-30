# CRUD Index Page Example

Derived from `resources/views/livewire/admin/artists/index.blade.php` and `resources/views/livewire/admin/roles/index.blade.php`.

## Pattern Highlights
- Uses `MaryTable` introspection properties (`$search`, `$sortBy`, `$perPage`, `$selectedIds`, `$showFilterModal`, `$filterStatus`, `$filterDateStart`, `$filterDateEnd`, `resetFilters()`, `confirmBulkDelete()`, `exportCsv()`).
- Uses `<x-table.action-menu>` + `<x-table.action-item>` for row actions.
- Uses `<x-modal variant="danger">` for single and bulk delete confirmations.
- Uses `<x-drawer right separator>` for the filter panel.

## Complete Example

```blade
<?php

use App\Models\Artist;
use App\Traits\HasPermissionCheck;
use Illuminate\Database\Eloquent\Builder;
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

    public string $search = '';
    public array $sortBy = ['column' => 'id', 'direction' => 'desc'];
    public int $perPage = 10;
    public string $filterStatus = '';
    public ?string $filterDateStart = null;
    public ?string $filterDateEnd = null;
    public array $selectedIds = [];
    public bool $showFilterModal = false;
    public bool $showBulkDeleteModal = false;
    public ?int $deleteId = null;
    public array $filterStatusOptions = [];

    public function mount(): void
    {
        $this->authorizePermission('view artists');
        $this->filterStatusOptions = [
            ['label' => __('artists.all'), 'value' => ''],
            ['label' => __('artists.public'), 'value' => '1'],
            ['label' => __('artists.private'), 'value' => '0'],
        ];
    }

    public function updatedSearch(): void { $this->selectedIds = []; $this->resetPage(); }
    public function updatedPerPage(): void { $this->selectedIds = []; $this->resetPage(); }
    public function openFilterModal(): void { $this->showFilterModal = true; }

    public function applyFilters(): void
    {
        if ($this->filterDateStart && $this->filterDateEnd && $this->filterDateStart > $this->filterDateEnd) {
            $this->error(title: __('artists.error'), description: __('artists.date_order_error'), position: 'toast-top toast-end', icon: 'o-x-circle', css: 'alert-error', timeout: 3000);
            return;
        }
        $this->selectedIds = [];
        $this->showFilterModal = false;
        $this->resetPage();
    }

    public function resetFilters(): void
    {
        $this->reset(['filterStatus', 'filterDateStart', 'filterDateEnd']);
        $this->selectedIds = [];
        $this->showFilterModal = false;
        $this->resetPage();
    }

    public function confirmDelete(int $id): void { $this->deleteId = $id; }

    public function deleteRecord(): void
    {
        $this->authorizePermission('delete artists');
        Artist::findOrFail($this->deleteId)->delete();
        $this->deleteId = null;
        $this->success(title: __('artists.success'), description: __('artists.delete_success'), position: 'toast-top toast-end', icon: 'o-check-circle', css: 'alert-success', timeout: 3000);
    }

    public function confirmBulkDelete(): void
    {
        if (! empty($this->selectedIds)) {
            $this->showBulkDeleteModal = true;
        }
    }

    public function deleteSelected(): void
    {
        $this->authorizePermission('delete artists');
        Artist::whereIn('id', $this->selectedIds)->delete();
        $this->selectedIds = [];
        $this->showBulkDeleteModal = false;
        $this->success(title: __('artists.success'), description: __('artists.delete_success'), position: 'toast-top toast-end', icon: 'o-check-circle', css: 'alert-success', timeout: 3000);
    }

    private function getQuery(): Builder
    {
        return Artist::query()
            ->when($this->search !== '', fn (Builder $q) => $q->where('first_name', 'like', "%{$this->search}%"))
            ->when($this->filterStatus !== '', fn (Builder $q) => $q->where('is_public', $this->filterStatus))
            ->when($this->filterDateStart, fn (Builder $q) => $q->whereDate('created_at', '>=', $this->filterDateStart))
            ->when($this->filterDateEnd, fn (Builder $q) => $q->whereDate('created_at', '<=', $this->filterDateEnd))
            ->orderBy($this->sortBy['column'], $this->sortBy['direction']);
    }

    #[Computed]
    public function records()
    {
        return $this->getQuery()->paginate($this->perPage);
    }

    #[Computed]
    public function headers(): array
    {
        return [
            ['label' => __('artists.id'), 'key' => 'id', 'sortable' => true, 'sortBy' => 'id', 'class' => 'hidden sm:table-cell'],
            ['label' => __('artists.name'), 'key' => 'name', 'sortable' => true, 'sortBy' => 'first_name'],
            ['label' => __('artists.is_public'), 'key' => 'is_public', 'sortable' => true, 'sortBy' => 'is_public', 'class' => 'hidden sm:table-cell'],
            ['label' => __('artists.actions'), 'key' => 'actions', 'sortable' => false, 'disableLink' => true],
        ];
    }
}; ?>

<section class="w-full">
    <div class="mb-3">
        <x-breadcrumbs :items="[
            ['label' => __('dashboard.dashboard_title'), 'link' => route('admin.dashboard'), 'icon' => 'o-home'],
            ['label' => __('artists.header')],
        ]" />
    </div>

    <x-header :title="__('artists.header')" :subtitle="__('artists.subheading')" separator progress-indicator>
        <x-slot:middle class="!justify-end !w-full md:!w-auto">
            <x-input icon="o-magnifying-glass" placeholder="{{ __('artists.search_placeholder') }}"
                wire:model.live.debounce.300ms="search" clearable class="w-full" />
        </x-slot:middle>
        <x-slot:actions>
            <div class="flex flex-wrap items-center gap-2">
                @if (count($selectedIds) > 0)
                    <x-button icon="o-trash" :label="(string) count($selectedIds)" class="btn-error btn-sm lg:btn-md"
                        @click="$wire.confirmBulkDelete()" :disabled="! auth()->user()?->can('delete artists')" responsive />
                @endif
                <x-button icon="o-funnel" @click="$wire.openFilterModal()"
                    class="btn-sm lg:btn-md {{ ($filterStatus !== '' || $filterDateStart || $filterDateEnd) ? 'btn-primary' : '' }}" responsive />
                <x-button icon="o-plus" :label="__('artists.add_artist')" class="btn-primary btn-sm lg:btn-md"
                    :link="route('admin.artists')" :disabled="! auth()->user()?->can('create artists')" responsive />
            </div>
        </x-slot:actions>
    </x-header>

    <x-table :headers="$this->headers" :rows="$this->records" :sort-by="$sortBy" with-pagination
        :per-page-values="[10, 25, 50, 100]" per-page="perPage" selectable wire:model.live="selectedIds">
        <x-slot:empty>
            <x-icon name="o-user" :label="__('artists.no_artists_available')" />
        </x-slot:empty>

        @scope('cell_id', $record)
            <span class="tabular-nums text-base-content/70">{{ $record->id }}</span>
        @endscope

        @scope('cell_name', $record)
            <div class="flex items-center gap-3">
                <x-avatar :image="$record->avatar_url" class="!w-10 !h-10 rounded-lg shrink-0" />
                <div class="flex flex-col min-w-0">
                    <span class="font-semibold text-sm truncate">{{ $record->full_name }}</span>
                    <span class="text-xs text-base-content/60 sm:hidden">
                        {{ $record->is_public ? __('artists.public') : __('artists.private') }}
                    </span>
                </div>
            </div>
        @endscope

        @scope('cell_is_public', $record)
            <x-badge :value="$record->is_public ? __('artists.public') : __('artists.private')"
                :class="$record->is_public ? 'badge-primary' : 'badge-error'" />
        @endscope

        @scope('cell_actions', $record)
            <x-table.action-menu :label="__('artists.actions')">
                <x-table.action-item icon="o-eye" :label="__('roles.view')" :href="route('admin.artists.show', $record->id)" />
                <x-table.action-item icon="o-trash" :label="__('artists.delete')"
                    @click="$wire.confirmDelete({{ $record->id }})"
                    :disabled="! auth()->user()?->can('delete artists')" danger divider />
            </x-table.action-menu>
        @endscope
    </x-table>

    <x-modal variant="danger" wire:model="deleteId" :title="__('artists.delete_artist')"
        :description="__('artists.delete_confirmation')" :cancel-label="__('artists.cancel')"
        :confirm-label="__('artists.delete')" cancel-action="$wire.deleteId = null" confirm-action="$wire.deleteRecord()" />

    <x-modal variant="danger" wire:model="showBulkDeleteModal" :title="__('artists.bulk_delete')"
        :description="__('artists.bulk_delete_confirmation', ['count' => count($selectedIds)])"
        :cancel-label="__('artists.cancel')" :confirm-label="__('artists.delete')"
        cancel-action="$wire.showBulkDeleteModal = false" confirm-action="$wire.deleteSelected()" />

    <x-drawer wire:model="showFilterModal" :title="__('artists.filter_artists')" right separator>
        <form wire:submit.prevent="applyFilters" class="space-y-6">
            <x-select :label="__('artists.status')" wire:model="filterStatus" :options="$filterStatusOptions"
                option-label="label" option-value="value" />
            <x-input :label="__('artists.start_date')" wire:model="filterDateStart" type="date" />
            <x-input :label="__('artists.end_date')" wire:model="filterDateEnd" type="date" />
            <div class="flex justify-end space-x-2">
                <x-button type="button" :label="__('artists.reset')" @click="$wire.resetFilters()" />
                <x-button type="submit" :label="__('artists.apply_filters')" class="btn-primary" />
            </div>
        </form>
    </x-drawer>
</section>
```
