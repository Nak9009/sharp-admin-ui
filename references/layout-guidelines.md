# Layout & Navigation Guidelines

Source of truth:
- `resources/views/layouts/admin/app.blade.php`
- `resources/views/layouts/app/sidebar.blade.php`
- `resources/views/layouts/app/header.blade.php`
- `resources/views/components/partials/admin-menu.blade.php`
- `resources/views/components/settings/layout.blade.php`
- `resources/views/livewire/admin/sidebar/global-search.blade.php`
- `resources/views/livewire/admin/settings/user-menu.blade.php`

## 1. Admin Layout Wrapper

Every admin Livewire SFC declares:
```php
new #[Layout('layouts.admin.app')] class extends Component { ... };
```
`layouts/admin/app.blade.php` dynamically delegates to `layouts/app/sidebar.blade.php` (default) or `layouts/app/header.blade.php` based on `config('app.appearance.app_layout')`.

## 2. Sidebar Shell (`layouts/app/sidebar.blade.php`)

Root `<body>` classes: `fmp-admin-shell min-h-dvh font-sans antialiased bg-base-200 text-base-content` with `style="--sidebar-width: 20rem;"`.

Structure:
1. **Top system banners**: `<x-impersonation-banner />` and `<x-demo-banner />`.
2. **Mobile Topbar** (`<x-nav sticky full-width class="fmp-admin-navbar lg:hidden ...">`):
   - Left (`brand`): Drawer toggle `<label for="main-drawer">` (`o-bars-3`) + `<x-app-logo />` link to `admin.dashboard`.
   - Right (`actions`): `<x-admin-theme-switcher variant="navbar" />`.
   - Hidden on `lg+` (`>= 1024px`) where the full-height sidebar takes over.
3. **Main Shell (`<x-main full-width>`)**:
   - **Sidebar (`drawer="main-drawer"`, `.fmp-ui-sidebar`)**:
     1. Brand header (`.fmp-ui-sidebar-header`, `4rem` default / `3.75rem` sharp) with `<x-app-logo />`.
     2. Global Search (`.fmp-ui-sidebar-header-controls`) rendering `<livewire:admin.sidebar.global-search />` (`⌘+K` / `Ctrl+K`, searches nav pages + Tracks, Artists, Albums, Users).
     3. Scrollable navigation (`<x-partials.admin-menu />`, `.fmp-ui-sidebar-nav`).
     4. Pinned footer (`.fmp-ui-sidebar-footer`) rendering `<livewire:admin.settings.user-menu position="sidebar" />` (opens upward `.fmp-ui-dropdown-panel-up` with Light/Dark/System switcher, Settings link, View Site, Log out).
   - **Content (`<x-slot:content>`)**:
     - `.fmp-admin-content flex-1 flex flex-col items-stretch gap-2 p-4 sm:p-6 lg:p-6`
     - `<x-partials.footer-info class="mx-4 sm:mx-6 mb-4 sm:mb-6" />`
4. **Global Toast**: `<x-toast />` mounted at the bottom of `<body>`.

## 3. Navigation Pattern (`components/partials/admin-menu.blade.php`)

Navigation items are organized into `$groups` arrays:
- **Ungrouped** (`'label' => null`): Dashboard (`admin.dashboard`), Statistics (`admin.statistics.index`)
- **Content Management** (`__('menu.group_content')`): Tracks, YouTube Pipeline, YouTube Channels, Artists, Albums, Genres, Productions, Playlists, Pages, Reports (with badge), Music Requests (with badge), Comments, Likes, Downloads
- **Users & Access** (`__('menu.group_users')`): Roles, Users, Activity Logs, Impersonation Logs
- **Premium** (`__('menu.group_premium')`): Plans, Coupons, Payments
- **App & Settings** (`__('menu.group_settings')`): Notifications, Mobile App Credentials, Mobile App Layout, Languages, Failed Jobs, Settings

### Rules for Adding a Navigation Item
1. Add the entry to the appropriate group in `resources/views/components/partials/admin-menu.blade.php`:
   ```php
   ['title' => __('menu.my_module'), 'icon' => 'o-squares-2x2', 'route' => 'admin.my-module.index', 'permission' => 'view my-module'],
   ```
2. Optional keys: `'badge' => $counts['...']` (cached 60s in `fmp_admin_sidebar_counts`), `'hide_for_demo' => true`.
3. Active state is computed automatically from `routeBase` (strips `.index` and matches `routeIs($routeBase . '.*')`).
4. Group collapse state is persisted in `localStorage` under `fmp_collapsed_groups` via Alpine `x-collapse.duration.200ms`.
5. Also add the route to `$navCandidates` in `resources/views/livewire/admin/sidebar/global-search.blade.php` so admins can jump to it with `⌘+K`.
6. Always include `wire:navigate` on internal admin links.

## 4. Page Content Layouts

### Standard List / CRUD Page
```blade
<section class="w-full">
    <div class="mb-3"><x-breadcrumbs :items="$breadcrumbs" /></div>
    <x-header :title="..." :subtitle="..." separator progress-indicator>
        <x-slot:middle>...</x-slot:middle>
        <x-slot:actions>...</x-slot:actions>
    </x-header>
    <x-table ... />
    {{-- Modals & Filter Drawer --}}
</section>
```

### Standard Create / Edit Page (2:1 Split Grid)
```blade
<section class="w-full space-y-6">
    <x-header :title="..." :subtitle="..." :breadcrumbs="$breadcrumbs">
        <x-slot:actions>
            <x-button icon="o-arrow-left" label="Back" :link="route('...')" class="btn-sm lg:btn-md" />
        </x-slot:actions>
    </x-header>
    <form wire:submit.prevent="save" class="grid grid-cols-1 lg:grid-cols-3 gap-6 items-start">
        <div class="lg:col-span-2 space-y-6">
            <div class="fmp-widget-card">...</div>
        </div>
        <div class="lg:col-span-1 space-y-6 lg:sticky lg:top-6">
            <div class="fmp-widget-card">...</div>
        </div>
    </form>
</section>
```

### Settings Page (`<x-settings.layout>`)
```blade
<section class="w-full">
    @include('partials.settings-heading')
    <x-settings.layout :heading="__('settings.section')" :subheading="__('settings.subheading')">
        <form wire:submit.prevent="save" class="space-y-6">
            ...
        </form>
    </x-settings.layout>
</section>
```
`x-settings.layout` renders `grid-cols-1 lg:grid-cols-[15rem_minmax(0,1fr)] gap-4 items-start` with a sticky `<aside class="fmp-widget-card lg:sticky lg:top-4">` menu and a `.fmp-widget-card` content panel (`max-w-3xl` by default, or full width when `:wide="true"`).
