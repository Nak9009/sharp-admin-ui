# Sharp Mary Admin (`sharp-mary-admin`)

A reusable **Agent Skill** for building, extending, and maintaining admin panels built with **Laravel 13**, **Livewire 4 Single-File Components (SFCs)**, **MaryUI**, **Tailwind CSS v4**, and **DaisyUI v5** — supporting both **Default** (`light` / `dark`) and **Sharp-Compact** (`sharp` / `sharp-dark`) dual-mode themes.

---

## Requirements / Target Stack

This skill is designed for projects using:
- **PHP `^8.3`** & **Laravel `^13.0`** (or Laravel 12+ with Livewire 4 SFCs)
- **Livewire `^4.0`** (Single-File Components in `resources/views/livewire/admin/`)
- **MaryUI** (`robsontenorio/mary`, zero prefix) + custom `app/View/Components/Admin/Mary*.php` overrides
- **Tailwind CSS `^4.2`** & **DaisyUI `^5.5`** (`light`, `dark`, `sharp`, `sharp-dark` themes)
- **Spatie Laravel Permission** (`can:` middleware + `HasPermissionCheck` trait)
- **Chart.js 4.4** for dashboard sparklines and analytics widgets

---

## Installation

### 1. Skills CLI (Recommended — works across Antigravity, Claude Code, Cursor, Codex)
```bash
npx skills add Nak9009/sharp-mary-admin
```

### 2. Workspace-Level Install (shared with your team via Git)
```bash
git clone https://github.com/Nak9009/sharp-mary-admin.git .agents/skills/sharp-mary-admin
```

### 3. Global Install (reusable across all your local projects)
```bash
# Antigravity
git clone https://github.com/Nak9009/sharp-mary-admin.git ~/.gemini/config/skills/sharp-mary-admin

# Universal Agent Skills directory
git clone https://github.com/Nak9009/sharp-mary-admin.git ~/.agents/skills/sharp-mary-admin
```

---

## How to Use

### Automatic Activation
Once installed, AI coding agents read the `name` and `description` in `SKILL.md` and automatically activate `sharp-mary-admin` whenever you ask to build or modify admin pages, CRUD tables, forms, modals, drawers, settings screens, or dashboards.

### Explicit Invocation
If you want to force the agent to follow the skill strictly, mention it by name in your prompt:

> *"Using the `sharp-mary-admin` skill, create a new Admin CRUD module for Podcasts..."*

### Ready-to-Use Prompt Examples

**1. Build a Full CRUD Index Page**
> Using `sharp-mary-admin`, build an admin CRUD index page for `Podcasts` at `resources/views/livewire/admin/podcasts/index.blade.php` with search, status/date filter drawer, bulk delete, CSV export, row action menu, and danger confirmation modal. Register the route and add it to the sidebar menu.

**2. Build a Create / Edit Form Page**
> Using `sharp-mary-admin`, create `admin/podcasts/create.blade.php` using the 2:1 split `.fmp-widget-card` layout with a sticky right sidebar for cover image upload (`FileHelper`), visibility toggle, validation, toast feedback, and `spinner` submit state.

**3. Add a Dashboard Analytics Widget**
> Using `sharp-mary-admin`, add a new KPI sparkline card and a `comparison-area` Chart.js widget to the admin dashboard that reacts to the date range filter and switches cleanly between `light`, `dark`, `sharp`, and `sharp-dark` themes.

**4. Add a Settings Screen**
> Using `sharp-mary-admin`, add a new `Webhooks` settings page using `<x-settings.layout>` with permission checks and toast notifications.

**5. Audit or Refactor an Existing Admin Page**
> Using `sharp-mary-admin`, audit `resources/views/livewire/admin/genres/index.blade.php` for Sharp-Compact theme compatibility, dark mode tokens, responsive mobile columns, and `MaryTable` toolbar conventions.

---

## How It Works (Progressive Disclosure)

AI agents load `SKILL.md` first for concise, mandatory rules, and then read only the specific reference, example, or template needed for your task:

```text
sharp-mary-admin/
├── SKILL.md                          # Core rules, reuse matrix & workflow (loaded first)
├── references/
│   ├── design-system.md              # OKLCH color tokens, typography, spacing, states
│   ├── layout-guidelines.md          # Sidebar/header shells, navigation, settings layout
│   ├── component-guidelines.md       # 9 MaryUI overrides, action menus, modals, drawers
│   ├── form-guidelines.md            # 2:1 form layouts, validation, uploads, spinners
│   ├── table-guidelines.md           # MaryTable auto-introspection, filters, bulk, CSV
│   ├── dashboard-guidelines.md       # KPI sparklines & Chart.js widgets
│   ├── responsive-guidelines.md      # Breakpoints & mobile adaptation
│   └── coding-conventions.md         # Livewire 4 SFCs, routing, permissions, CSS prefixing
├── examples/
│   ├── dashboard-example.md          # Complete dashboard SFC example
│   ├── crud-page-example.md          # Complete CRUD index SFC example
│   └── form-page-example.md          # Complete 2:1 form SFC example
└── templates/
    ├── page-template.md              # Starter CRUD SFC template
    └── component-template.md         # Starter Blade widget component template
```

---

## License

MIT — see [LICENSE](LICENSE).
