# Responsive Design Guidelines

Source of truth:
- `resources/views/layouts/app/sidebar.blade.php`
- `resources/css/sharp-theme.css`
- `app/View/Components/Admin/MaryPagination.php`
- `resources/views/components/settings/layout.blade.php`

## 1. Breakpoints (Tailwind CSS v4)

| Prefix | Min Width | Admin Behavior |
| --- | --- | --- |
| Default | `< 640px` | Single-column grids, mobile topbar (`fmp-admin-navbar`), slide-out `#main-drawer` sidebar, simple Prev/Next pagination, stacked mobile metadata inside primary table cell |
| `sm:` | `40rem` (`640px`) | 2-column form/KPI grids, `sm:table-cell` columns appear, page heading scales to `1.625rem` |
| `md:` | `48rem` (`768px`) | Medium content padding (`1.25rem 1rem` in Sharp), `md:table-cell` columns appear, inline mobile table metadata hides (`md:hidden`) |
| `lg:` | `64rem` (`1024px`) | Permanent full-height `20rem` sidebar (`100dvh`), mobile topbar hides (`lg:hidden`), 2-column charts (`lg:grid-cols-2`), 2:1 form split (`lg:grid-cols-3`), 2-column settings (`lg:grid-cols-[15rem_minmax(0,1fr)]`), header button labels expand (`responsive`), `lg:table-cell` columns appear |
| `xl:` | `80rem` (`1280px`) | 4-column dashboard filter bars and KPI grids (`xl:grid-cols-4`) |

## 2. Mobile Shell & Drawer Behavior

- Below `lg`, the sidebar lives inside DaisyUI's `#main-drawer` drawer.
- Clicking any sidebar link or global search result automatically closes the mobile drawer (`const d = document.getElementById('main-drawer'); if (d) d.checked = false;`).
- Slideover `<x-drawer>` panels default to `w-[min(24rem,92vw)]` so they never overflow narrow viewports.
- `<x-table.action-menu>` teleports to `body` and clamps `top` / `left` within `8px` of viewport edges, flipping upward if near the bottom.

## 3. Responsive Data Tables

- Wrap custom tables in `overflow-x-auto fmp-ui-ta-content-ctn` (already built into `<x-table>`).
- Progressively hide less critical columns:
  - Always visible: primary entity cell (with avatar/title) + `actions` column
  - `hidden sm:table-cell`: ID, status badge, counts
  - `hidden md:table-cell`: secondary metrics (e.g., monthly listeners, user count)
  - `hidden lg:table-cell`: country, city, timestamps
- Mirror critical hidden metadata inside the primary cell using `md:hidden` so mobile rows remain self-sufficient.
- `MaryPagination` automatically switches from numbered desktop buttons to simple mobile `Previous` / `Next` buttons with a centered per-page selector.

## 4. Responsive Buttons & Modals

- Header buttons use `class="btn-sm lg:btn-md"` and `responsive` prop so icons stay tappable on mobile while labels appear on `lg+`.
- Multi-button header action bars use `flex flex-wrap items-center gap-2`.
- Keep modal forms scrollable and single-column on mobile; avoid wide fixed-pixel widths.
