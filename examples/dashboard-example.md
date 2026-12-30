# Dashboard Page Example

Derived from `resources/views/livewire/admin/dashboard/index.blade.php` and `resources/js/admin-charts.js`.

## Pattern Highlights
- Service-backed `#[Computed]` properties (`DashboardMetricsService`) invalidated on filter changes via `unset($this->dashboardData)`.
- Deterministic `$chartSeed = md5(json_encode([...]))` + `wire:key` + `wire:ignore` so Chart.js and sparkline canvases cleanly remount when filters change without breaking Livewire DOM morphing.
- Full-width embedded summary table with `.fmp-ui-ta-ctn.fmp-dash-table-card` and `<x-mary-pagination>`.

## Complete Example

```blade
<?php

namespace App\Livewire;

use App\Services\Admin\DashboardMetricsService;
use App\Traits\HasPermissionCheck;
use Carbon\Carbon;
use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Livewire\Attributes\Computed;
use Livewire\Attributes\Layout;
use Livewire\Component;
use Livewire\WithPagination;

new #[Layout('layouts.admin.app')] class extends Component
{
    use HasPermissionCheck;
    use WithPagination;

    public string $startDate = '';
    public string $endDate = '';
    public string $tierFilter = '';
    public string $trackSearch = '';
    public int $tracksPerPage = 5;

    public function mount(): void
    {
        $this->authorizePermission('view dashboard');
        $this->startDate = Carbon::now()->subDays(6)->format('Y-m-d');
        $this->endDate = Carbon::now()->format('Y-m-d');
    }

    public function updatedStartDate(): void { unset($this->dashboardData); }
    public function updatedEndDate(): void { unset($this->dashboardData); }
    public function updatedTierFilter(): void { unset($this->dashboardData); $this->resetPage('tracksPage'); }
    public function updatedTrackSearch(): void { $this->resetPage('tracksPage'); }
    public function updatedTracksPerPage(): void { $this->resetPage('tracksPage'); }

    #[Computed]
    public function dashboardData(): array
    {
        $service = app(DashboardMetricsService::class);
        [$start, $end] = $service->resolveBounds($this->startDate, $this->endDate);
        return $service->overview($start, $end, $this->tierFilter, '', auth()->user()?->hasRole('demo') ?? false);
    }

    #[Computed]
    public function topTracks(): LengthAwarePaginator
    {
        return app(DashboardMetricsService::class)->topTracksTable(
            $this->tierFilter, '', $this->trackSearch, $this->tracksPerPage, auth()->user()?->hasRole('demo') ?? false
        );
    }
}; ?>

<section class="w-full space-y-4">
    @php
        $data = $this->dashboardData;
        $chartSeed = md5(json_encode([$startDate, $endDate, $tierFilter]));
    @endphp

    <x-header :title="__('dashboard.dashboard_title')" />

    {{-- Filter Surface --}}
    <div class="fmp-dash-filters-card">
        <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-4">
            <div class="fmp-dash-filter-field">
                <label for="dash-start-date" class="fmp-dash-filter-label">{{ __('dashboard.start_date') }}</label>
                <input id="dash-start-date" type="date" wire:model.live="startDate" class="input w-full" />
            </div>
            <div class="fmp-dash-filter-field">
                <label for="dash-end-date" class="fmp-dash-filter-label">{{ __('dashboard.end_date') }}</label>
                <input id="dash-end-date" type="date" wire:model.live="endDate" class="input w-full" />
            </div>
            <div class="fmp-dash-filter-field">
                <label for="dash-tier-filter" class="fmp-dash-filter-label">{{ __('dashboard.catalog_tier') }}</label>
                <select id="dash-tier-filter" wire:model.live="tierFilter" class="select w-full">
                    <option value="">{{ __('dashboard.all_tiers') }}</option>
                    <option value="public">{{ __('dashboard.public_free') }}</option>
                    <option value="private">{{ __('dashboard.private_draft') }}</option>
                </select>
            </div>
        </div>
    </div>

    {{-- KPI Stat Cards with Sparklines --}}
    <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
        @foreach ($data['kpis'] as $idx => $kpi)
            <div class="fmp-wi-stats-overview-stat" data-color="{{ $kpi['color'] }}">
                <div class="fmp-wi-stats-overview-stat-content">
                    <div class="fmp-wi-stats-overview-stat-label-ctn">
                        <span class="fmp-wi-stats-overview-stat-label">{{ $kpi['label'] }}</span>
                    </div>
                    <div class="fmp-wi-stats-overview-stat-value">{{ $kpi['value'] }}</div>
                    <div class="fmp-wi-stats-overview-stat-description {{ ! $kpi['up'] ? '!text-error' : '' }}">
                        <span>{{ $kpi['badge'] }}</span>
                        <x-icon :name="$kpi['icon'] ?? ($kpi['up'] ? 'o-arrow-trending-up' : 'o-arrow-trending-down')" class="w-3.5 h-3.5 shrink-0" />
                    </div>
                </div>
                <div
                    wire:key="spark-{{ $idx }}-{{ $chartSeed }}"
                    wire:ignore
                    class="fmp-wi-stats-overview-stat-chart"
                    x-data="{ init() { window.drawSplineArea && window.drawSplineArea(this.$refs.canvas, @js($kpi['spark']), @js($kpi['rgb'])); } }"
                >
                    <canvas x-ref="canvas" class="w-full"></canvas>
                </div>
            </div>
        @endforeach
    </div>

    {{-- Analytical Charts --}}
    <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
        <div class="fmp-widget-card" wire:key="chart-engagement-{{ $chartSeed }}">
            <div class="fmp-widget-card-header">
                <h2 class="fmp-widget-card-heading">{{ __('dashboard.engagement_trend') }}</h2>
            </div>
            <div
                wire:ignore
                class="fmp-widget-card-body h-72"
                x-data="{ init() { this.$nextTick(() => window.mountFmpWidgetChart(this.$refs.canvas, 'comparison-area', @js($data['engagement_chart']))); } }"
            >
                <canvas x-ref="canvas" data-fmp-widget-chart></canvas>
            </div>
        </div>

        <div class="fmp-widget-card" wire:key="chart-segments-{{ $chartSeed }}">
            <div class="fmp-widget-card-header">
                <h2 class="fmp-widget-card-heading">{{ __('dashboard.catalog_tier') }}</h2>
            </div>
            <div
                wire:ignore
                class="fmp-widget-card-body h-72"
                x-data="{ init() { this.$nextTick(() => window.mountFmpWidgetChart(this.$refs.canvas, 'doughnut', @js($data['segments_chart']))); } }"
            >
                <canvas x-ref="canvas" data-fmp-widget-chart></canvas>
            </div>
        </div>
    </div>
</section>
```
