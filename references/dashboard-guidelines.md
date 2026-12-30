# Dashboard & Analytics Guidelines

Source of truth:
- `resources/views/livewire/admin/dashboard/index.blade.php`
- `resources/views/livewire/admin/statistics/index.blade.php`
- `resources/js/admin-charts.js`
- `resources/views/partials/head.blade.php` (Chart.js 4.4.0 theme sync)

## 1. Dashboard Page Structure

Follow the 6-band vertical cadence (`<section class="w-full space-y-4">`):
1. **Header**: `<x-header :title="__('dashboard.dashboard_title')" />`
2. **Filter Bar**: `.fmp-dash-filters-card` containing a `grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4` of `.fmp-dash-filter-field` controls (`label.fmp-dash-filter-label` + `.input` / `.select` bound with `wire:model.live`).
3. **KPI Overview Grid**: `grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4` (or `xl:grid-cols-3` when 3 KPIs).
4. **Primary Chart Row**: `grid grid-cols-1 lg:grid-cols-2 gap-4` of `.fmp-widget-card` charts.
5. **Embedded Summary Table**: `.fmp-ui-ta-ctn.fmp-dash-table-card` with toolbar search, responsive `table.fmp-ui-ta-table`, and `<x-mary-pagination>`.
6. **Secondary Chart Row**: `grid grid-cols-1 lg:grid-cols-2 gap-4` (e.g., horizontal bar + doughnut).

## 2. KPI Stat Card with Sparkline (`.fmp-wi-stats-overview-stat`)

Compute a deterministic `$chartSeed = md5(json_encode([$startDate, $endDate, ...]))` so Livewire cleanly remounts canvases when filters change without breaking `wire:ignore`:

```blade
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
```
- `window.drawSplineArea(canvas, values, 'rgb(r,g,b)')` automatically draws crisp linear polylines in `sharp`/`sharp-dark` and smooth Bezier curves in `light`/`dark`, and redraws on `fmp-theme-updated`.

## 3. Chart.js Widget Cards (`window.mountFmpWidgetChart`)

Always wrap Chart.js canvases in `.fmp-widget-card`, give the outer card a reactive `wire:key`, put `wire:ignore` on the fixed-height `.fmp-widget-card-body h-72` container, and add `data-fmp-widget-chart` to `<canvas>` so theme switching re-renders it automatically:

```blade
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
```

### Supported `mountFmpWidgetChart` Kinds (`resources/js/admin-charts.js`)
| Kind | Payload Shape | Use Case |
| --- | --- | --- |
| `comparison-area` | `{ labels, current, prior, currentLabel, priorLabel }` | Period-over-period trend with dashed prior series |
| `single-area` | `{ labels, values, seriesLabel }` | Single green growth area chart |
| `multi-area` | `{ labels, series: [{ label, data, color }] }` | Multi-series comparison |
| `column` | `{ labels, values, seriesLabel, color }` | Vertical bar chart |
| `horizontal-bar` | `{ labels, values, seriesLabel }` | Top-N rankings (e.g., Top Artists) |
| `doughnut` (default) | `{ labels, values }` | Segment distribution (graceful empty-state ring when sum is 0) |

## 4. Computed Caching & Performance

- Keep heavy aggregation inside a dedicated service (e.g. `App\Services\Admin\DashboardMetricsService`).
- Expose dashboard data via `#[Computed]` properties and invalidate them with `unset($this->dashboardData)` inside `updatedStartDate()`, `updatedEndDate()`, etc.
- Always handle empty states gracefully (`@empty` row in embedded tables, zero-sum fallback in doughnut charts).
