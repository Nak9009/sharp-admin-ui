# Design System Reference

Source of truth:
- `resources/css/app.css`
- `resources/css/sharp-theme.css`
- `app/Support/Appearance.php`
- `resources/views/components/theme-init.blade.php`

## 1. Theme Architecture (4 DaisyUI v5 Themes)

The admin panel supports **2 UI presets** (`default` and `sharp`) × **2 color modes** (`light` and `dark`), resolved via `window.FmpTheme` in `resources/views/components/theme-init.blade.php` and persisted in `localStorage` (`fmp-theme-preset`, `fmp-color-mode`, `mary-theme`, `mary-class`):

| Preset | Light `data-theme` | Dark `data-theme` | Visual Identity |
| --- | --- | --- | --- |
| `default` | `light` | `dark` | Rounded (`rounded-lg`/`rounded-xl`), soft shadow/ring cards, Emerald primary |
| `sharp` | `sharp` | `sharp-dark` | Pure `0px` square corners, compact density, 1px hairlines, vertical table gridlines, zero card drop shadows, Blue primary |

HTML root attributes kept synchronized by `theme-init.blade.php`:
- `data-theme`: `light` | `dark` | `sharp` | `sharp-dark`
- `data-ui-theme`: `default` | `sharp`
- `data-radius`: `auto` | `none` | `sm` | `md` | `lg`
- `.dark` / `.light` class on `<html>` (matched by Tailwind v4 `@custom-variant dark (&:where(.dark, .dark *, [data-theme*="dark"], [data-theme*="dark"] *))`)

## 2. Color Tokens (OKLCH)

### Default Preset (`light` / `dark`)
| Token | Light (`light`) | Dark (`dark`) | Usage |
| --- | --- | --- | --- |
| `--color-primary` | `oklch(0.55 0.18 155)` | `oklch(0.65 0.2 155)` | Primary actions, active nav, focus rings |
| `--color-primary-content` | `oklch(0.98 0 0)` | `oklch(0.13 0 0)` | Text/icons on primary |
| `--color-base-100` | `oklch(1 0 0)` | `oklch(0.205 0.015 286)` | Card/sidebar/input surface |
| `--color-base-200` | `oklch(0.985 0.001 247)` | `oklch(0.145 0.014 286)` | Page canvas (`body.fmp-admin-shell`) |
| `--color-base-300` | `oklch(0.967 0.001 247)` | `oklch(0.269 0.015 286)` | Subtle borders, avatar fallback bg |
| `--color-base-content` | `oklch(0.145 0.004 286)` | `oklch(0.985 0.001 247)` | Primary body copy |
| `--color-neutral` | `oklch(0.37 0.013 286)` | `oklch(0.37 0.013 286)` | Neutral accents |

### Sharp-Compact Preset (`sharp` / `sharp-dark`)
| Token | Light (`sharp`) | Dark (`sharp-dark`) |
| --- | --- | --- |
| `--color-primary` | `oklch(0.424 0.199 265.638)` (Blue 800) | `oklch(0.488 0.243 264.376)` (Blue 700) |
| `--color-secondary` | `oklch(0.446 0.043 257.281)` | `oklch(0.552 0.016 285.938)` |
| `--color-accent` | `oklch(0.546 0.245 262.881)` | `oklch(0.623 0.214 259.815)` |
| `--color-base-100` | `oklch(1 0 0)` | `oklch(0.21 0.006 285.885)` |
| `--color-base-200` | `oklch(0.967 0.001 286.375)` | `oklch(0.141 0.005 285.823)` |
| `--color-base-300` | `oklch(0.92 0.004 286.32)` | `oklch(0.274 0.006 286.033)` |
| `--color-info` | `oklch(0.609 0.126 221.723)` | `oklch(0.715 0.143 215.221)` |
| `--color-success` | `oklch(0.596 0.145 163.225)` | `oklch(0.696 0.17 162.48)` |
| `--color-warning` | `oklch(0.666 0.179 58.318)` | `oklch(0.769 0.188 70.08)` |
| `--color-error` | `oklch(0.586 0.253 17.585)` | `oklch(0.645 0.246 16.439)` |

### Sharp Semantic CSS Variables (`sharp-theme.css`)
- Canvas & surfaces: `--sharp-canvas`, `--sharp-surface`, `--sharp-surface-subtle`, `--sharp-surface-hover`, `--sharp-sidebar-active-bg`
- Hairlines & borders: `--sharp-theme-rule`, `--sharp-border`, `--sharp-input-border`, `--sharp-input-border-hover`, `--sharp-theme-table-vertical-lines`, `--sharp-theme-corner-mark`
- Text: `--sharp-text-muted`, `--sharp-text-subtle`, `--sharp-primary-text`
- Controls: `--sharp-primary-btn-bg`, `--sharp-primary-btn-hover`, `--sharp-focus-ring`, `--sharp-theme-selection`
- Dynamic brand override: `App\Support\Appearance::brandCss()` overrides `--color-primary`, `--color-primary-content`, and the `--sharp-primary-50..900` scale inline in `<style id="fmp-brand-css">`.

## 3. Typography Scale & Font Weights

Font stack (`@theme` in `resources/css/app.css`):
```css
--font-sans: "Inter", ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji",
             "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji", "Noto Sans Khmer";
```
Google Fonts loaded: `Inter` (`300..800`) and `Noto Sans Khmer` (`100..900`).

| Role | Size / Line-Height | Weight | Tracking / Notes |
| --- | --- | --- | --- |
| Page Heading (`.fmp-ui-header-heading`) | `1.5rem / 1.875rem` (`sm+`: `1.625rem / 2rem`) | `700` (`font-bold`) | `-0.025em` |
| Page Subheading (`.fmp-ui-header-subheading`) | `0.875rem / 1.25rem` | `400` | Muted (`--sharp-text-muted`) |
| Card / Widget Heading (`.fmp-widget-card-heading`) | `0.875rem` (Sharp) / `1rem` (Default) | `600` (`font-semibold`) | `leading-6` / `1.35` |
| Sidebar Item Label | `0.9375rem / 1.375rem` | `500` (`600` when active) | Truncated |
| Sidebar Group Label | `0.875rem` (Default) / `0.75rem` uppercase `0.08em` (Sharp) | `600` | Muted |
| Form / Filter Label | `0.8125rem` | `500` | `text-base-content` |
| Table Cell / Body | `0.875rem` (`text-sm`) | `400`–`500` | Add `tabular-nums` for numbers |
| Micro-label (Sharp) | `0.6875rem` (`--sharp-theme-microlabel-size`) | `500`–`600` | `uppercase`, `0.1em` tracking |
| Status Micro-badge (`.fmp-status-badge`) | `0.625rem` (Sharp) | `600` | `uppercase`, `0.08em` tracking |

## 4. Border Radius, Shadows & Spacing

### Border Radius
- **Default preset**: Cards `rounded-xl` (`0.75rem`), inputs/buttons/menu items `rounded-lg` (`0.5rem`), dropdowns `0.625rem`, badges `0.375rem`, avatars/circle buttons `9999px`.
- **Sharp preset**: `--sharp-theme-radius: 0px` (`--radius-selector: 0rem`, `--radius-field: 0rem`, `--radius-box: 0rem`). `.fmp-admin-shell` forces `.rounded` through `.rounded-3xl` to `0px` (circular avatars keep `9999px`).

### Shadows & Elevation
- **Default preset**: Cards use `shadow-sm ring-1 ring-base-content/5 dark:ring-white/10`. Dropdowns use `0 10px 15px -3px rgb(0 0 0 / 0.12), 0 4px 6px -4px rgb(0 0 0 / 0.08)`.
- **Sharp preset**: Cards have **zero drop shadow** (`box-shadow: none`, `border: 1px solid var(--sharp-theme-rule)`). Floating surfaces only use `--sharp-shadow-dropdown` and `--sharp-shadow-modal`. Modals render 12px L-shaped corner marks via `.fmp-ui-modal-corners`.

### Density & Spacing Tokens (Sharp)
- `--compact-theme-topbar-h: 3.5rem` (56px)
- `--compact-theme-card-p: 1rem` (16px)
- `--compact-theme-card-header-py: 0.75rem` (12px)
- `--compact-theme-cell-py: 0.5rem`, `--compact-theme-cell-px: 0.625rem`
- `--compact-theme-control-py: 0.375rem`
- `--compact-theme-gap-fields: 0.375rem`, `--compact-theme-gap-sections: 0.75rem`
- Sidebar width: `--sidebar-width: 20rem` (320px)

## 5. Interaction States

- **Hover**: Subtle `color-mix(in oklab, var(--color-base-content) 6%, transparent)` (Default) or `var(--sharp-surface-hover)` (Sharp). Primary button darkens/lightens by one step (`primary-800 → primary-700` light, `primary-600 → primary-500` dark).
- **Focus**: Inputs use `border-primary ring-2 ring-primary/20` (Default) or `1px solid var(--sharp-focus-ring)` with `outline-offset: -1px` (Sharp). Interactive controls use `focus-visible` outlines.
- **Active navigation**: `.fmp-ui-sidebar-item.fmp-ui-active` uses tinted primary background (`color-mix(..., 10%)` / `--sharp-sidebar-active-bg`), primary text/icon, `font-weight: 600`, and a `2px` leading indicator bar in Sharp mode.
- **Disabled**: Native `disabled` / `:disabled` attribute; buttons with `spinner` automatically receive `wire:loading.attr="disabled"`.
- **Loading**: `<x-header separator progress-indicator>` shows top linear `<progress>`, `<x-button spinner="method">` swaps icon for `loading loading-spinner`, global search swaps magnifier for `loading-xs`, and `<x-shimmer-rows>` provides mobile skeleton loading.
