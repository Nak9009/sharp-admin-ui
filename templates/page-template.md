# Starter Template: Admin Livewire SFC Page

Copy into `resources/views/livewire/admin/<resource>/index.blade.php` and register in `routes/web.php` inside the `admin.` middleware group.

```blade
<?php

use App\Models\__Model__;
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
    public array $selectedIds = [];
    public bool $showFilterModal = false;
    public bool $showBulkDeleteModal = false;
    public ?int $deleteId = null;

    public function mount(): void
    {
        $this->authorizePermission('view __resource__');
    }

    public function updatedSearch(): void { $this->selectedIds = []; $this->resetPage(); }
    public function updatedPerPage(): void { $this->selectedIds = []; $this->resetPage(); }
    public function openFilterModal(): void { $this->showFilterModal = true; }

    public function resetFilters(): void
    {
        $this->selectedIds = [];
        $this->showFilterModal = false;
        $this->resetPage();
    }

    public function confirmDelete(int $id): void { $this->deleteId = $id; }

    public function deleteRecord(): void
    {
        $this->authorizePermission('delete __resource__');
        __Model__::findOrFail($this->deleteId)->delete();
        $this->deleteId = null;
        $this->success(title: 'Success', description: 'Record deleted.', position: 'toast-top toast-end', icon: 'o-check-circle', css: 'alert-success', timeout: 3000);
    }

    public function confirmBulkDelete(): void
    {
        if (! empty($this->selectedIds)) {
            $this->showBulkDeleteModal = true;
        }
    }

    private function getQuery(): Builder
    {
        return __Model__::query()
            ->when($this->search !== '', fn (Builder $q) => $q->where('name', 'like', "%{$this->search}%"))
            ->orderBy($this->sortBy['column'], $this->sortBy['direction']);
    }

    #[Computed]
    public function rows()
    {
        return $this->getQuery()->paginate($this->perPage);
    }

    #[Computed]
    public function headers(): array
    {
        return [
            ['label' => 'ID', 'key' => 'id', 'sortable' => true, 'sortBy' => 'id', 'class' => 'hidden sm:table-cell'],
            ['label' => 'Name', 'key' => 'name', 'sortable' => true, 'sortBy' => 'name'],
            ['label' => 'Actions', 'key' => 'actions', 'sortable' => false, 'disableLink' => true],
        ];
    }
}; ?>

<section class="w-full">
    <div class="mb-3">
        <x-breadcrumbs :items="[
            ['label' => __('dashboard.dashboard_title'), 'link' => route('admin.dashboard'), 'icon' => 'o-home'],
            ['label' => __('__resource__.header')],
        ]" />
    </div>

    <x-header :title="__('__resource__.header')" :subtitle="__('__resource__.subheading')" separator progress-indicator>
        <x-slot:middle class="!justify-end !w-full md:!w-auto">
            <x-input icon="o-magnifying-glass" placeholder="Search..." wire:model.live.debounce.300ms="search" clearable class="w-full" />
        </x-slot:middle>
        <x-slot:actions>
            <div class="flex flex-wrap items-center gap-2">
                @if (count($selectedIds) > 0)
                    <x-button icon="o-trash" :label="(string) count($selectedIds)" class="btn-error btn-sm lg:btn-md"
                        @click="$wire.confirmBulkDelete()" :disabled="! auth()->user()?->can('delete __resource__')" responsive />
                @endif
                <x-button icon="o-plus" label="Create" class="btn-primary btn-sm lg:btn-md"
                    :link="route('admin.__resource__.create')" :disabled="! auth()->user()?->can('create __resource__')" responsive />
            </div>
        </x-slot:actions>
    </x-header>

    <x-table :headers="$this->headers" :rows="$this->rows" :sort-by="$sortBy" with-pagination
        :per-page-values="[10, 25, 50, 100]" per-page="perPage" selectable wire:model.live="selectedIds">
        <x-slot:empty>
            <x-icon name="o-inbox" label="No records found." />
        </x-slot:empty>

        @scope('cell_id', $row)
            <span class="tabular-nums text-base-content/70">{{ $row->id }}</span>
        @endscope

        @scope('cell_actions', $row)
            <x-table.action-menu label="Actions">
                <x-table.action-item icon="o-pencil" label="Edit" :href="route('admin.__resource__.edit', $row->id)"
                    :disabled="! auth()->user()?->can('edit __resource__')" />
                <x-table.action-item icon="o-trash" label="Delete" @click="$wire.confirmDelete({{ $row->id }})"
                    :disabled="! auth()->user()?->can('delete __resource__')" danger divider />
            </x-table.action-menu>
        @endscope
    </x-table>

    <x-modal variant="danger" wire:model="deleteId" title="Delete record"
        description="This action cannot be undone." cancel-label="Cancel" confirm-label="Delete"
        cancel-action="$wire.deleteId = null" confirm-action="$wire.deleteRecord()" />
</section>
```
