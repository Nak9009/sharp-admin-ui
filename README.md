# Sharp Admin UI (`sharp-admin-ui`)

A reusable **Agent Skill** for building, extending, and maintaining admin panels with the **Default** (`light` / `dark`) and **Sharp-Compact** (`sharp` / `sharp-dark`) dual-mode admin design system.

- **Primary reference stack**: Laravel 13 + Livewire 4 Single-File Components (SFCs) + MaryUI + Tailwind CSS v4 + DaisyUI v5
- **Cross-framework support**: Includes drop-in OKLCH tokens, 1:1 component mappings, and starter patterns for **React (`shadcn/ui`)** and **Vue 3 (`shadcn-vue`)** in `references/framework-adaptation.md`.

---

## Supported Stacks

| Stack | Support Level | Entrypoint |
| --- | --- | --- |
| **Laravel 13 + Livewire 4 SFC + MaryUI + DaisyUI v5** | Native / Primary | `SKILL.md` + all `references/`, `examples/`, `templates/` |
| **React / Next.js + Tailwind CSS v4 + `shadcn/ui`** | Full Design System & Component Mapping | `references/framework-adaptation.md` + `references/design-system.md` |
| **Vue 3 / Nuxt + Tailwind CSS v4 + `shadcn-vue`** | Full Design System & Component Mapping | `references/framework-adaptation.md` + `references/design-system.md` |

---

## Installation

### 1. Skills CLI (Recommended — works across Antigravity, Claude Code, Cursor, Codex)
```bash
npx skills add Nak9009/sharp-admin-ui
```

### 2. Workspace-Level Install (shared with your team via Git)
```bash
git clone https://github.com/Nak9009/sharp-admin-ui.git .agents/skills/sharp-admin-ui
```

### 3. Global Install (reusable across all your local projects)
```bash
# Antigravity
git clone https://github.com/Nak9009/sharp-admin-ui.git ~/.gemini/config/skills/sharp-admin-ui

# Universal Agent Skills directory
git clone https://github.com/Nak9009/sharp-admin-ui.git ~/.agents/skills/sharp-admin-ui
```

---

## How to Use

### Automatic Activation
Once installed, AI coding agents read `SKILL.md` frontmatter and automatically activate `sharp-admin-ui` when you ask to build or modify admin pages, CRUD tables, forms, modals, drawers, settings screens, or dashboards.

### Explicit Invocation
Mention `sharp-admin-ui` directly in your prompt to enforce the design system strictly:

### Ready-to-Use Prompt Examples

**Laravel + Livewire 4 + MaryUI (CRUD Page)**
> Using `sharp-admin-ui`, build an admin CRUD index page for `Podcasts` at `resources/views/livewire/admin/podcasts/index.blade.php` with search, status/date filter drawer, bulk delete, CSV export, row action menu, and danger confirmation modal. Register the route and add it to the sidebar menu.

**Laravel + Livewire 4 + MaryUI (Create / Edit Form)**
> Using `sharp-admin-ui`, create `admin/podcasts/create.blade.php` using the 2:1 split `.fmp-widget-card` layout with a sticky right sidebar for cover upload, visibility toggle, validation, toast feedback, and `spinner` submit state.

**React + `shadcn/ui`**
> Using `sharp-admin-ui` (`references/framework-adaptation.md`), add the `light`, `dark`, `sharp`, and `sharp-dark` OKLCH themes to `globals.css` and build a Users CRUD page using TanStack Table, `Sheet` filter drawer, `DropdownMenu` row actions, and centered danger `AlertDialog`.

**Vue 3 + `shadcn-vue`**
> Using `sharp-admin-ui` (`references/framework-adaptation.md`), build a 2:1 split Create Product form page in Vue 3 + `shadcn-vue` matching the Sharp-Compact design system with sticky sidebar actions and `vue-sonner` toast feedback.

**Dashboard Analytics**
> Using `sharp-admin-ui`, add a 4-column KPI sparkline row and a `comparison-area` chart widget that reacts to the date range filter and switches cleanly across `light`, `dark`, `sharp`, and `sharp-dark`.

---

## Structure (Progressive Disclosure)

```text
sharp-admin-ui/
├── SKILL.md                          # Core rules, reuse matrix & workflow (loaded first)
├── references/
│   ├── design-system.md              # OKLCH color tokens, typography, spacing, states
│   ├── layout-guidelines.md          # Sidebar/header shells, navigation, settings layout
│   ├── component-guidelines.md       # 9 MaryUI overrides, action menus, modals, drawers
│   ├── form-guidelines.md            # 2:1 form layouts, validation, uploads, spinners
│   ├── table-guidelines.md           # MaryTable auto-introspection, filters, bulk, CSV
│   ├── dashboard-guidelines.md       # KPI sparklines & Chart.js widgets
│   ├── responsive-guidelines.md      # Breakpoints & mobile adaptation
│   ├── coding-conventions.md         # Livewire 4 SFCs, routing, permissions, CSS prefixing
│   └── framework-adaptation.md       # React (shadcn/ui) & Vue 3 (shadcn-vue) adaptation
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
