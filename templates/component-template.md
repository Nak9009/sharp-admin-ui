# Starter Template: Reusable Admin Blade Component

Place anonymous Blade components under `resources/views/components/<domain>/<name>.blade.php`. Follow dual-preset (`default` + `sharp`) token conventions and Alpine.js interactivity patterns.

```blade
@props([
    'heading',
    'subheading' => null,
    'badge' => null,
])

<div {{ $attributes->class(['fmp-widget-card']) }}>
    <div class="fmp-widget-card-header flex items-center justify-between gap-3">
        <div class="min-w-0">
            <h2 class="fmp-widget-card-heading truncate">{{ $heading }}</h2>
            @if ($subheading)
                <p class="text-xs text-base-content/60 mt-0.5">{{ $subheading }}</p>
            @endif
        </div>

        <div class="flex items-center gap-2 shrink-0">
            @if ($badge)
                <span class="fmp-status-badge fmp-status-badge-blue">{{ $badge }}</span>
            @endif
            @isset($actions)
                {{ $actions }}
            @endisset
        </div>
    </div>

    <div class="fmp-widget-card-body">
        {{ $slot }}
    </div>
</div>
```

## Checklist Before Adding a New Component
1. Verify no equivalent already exists in `app/View/Components/Admin/` or `resources/views/components/`.
2. Use only semantic tokens (`bg-base-100`, `text-base-content`, `border-base-content/10`, `.fmp-widget-card`, `.fmp-status-badge`).
3. Verify the component in all 4 themes: `light`, `dark`, `sharp`, and `sharp-dark`.
4. Ensure keyboard accessibility (`type="button"`, `aria-label`, Escape dismissal for popovers).
