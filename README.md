# Admin Template Skill

A reusable AI Development Skill for building, extending, and maintaining admin panels built with **Laravel 13**, **Livewire 4 Single-File Components (SFCs)**, **MaryUI**, **Tailwind CSS v4**, and **DaisyUI v5** — supporting both **Default** (`light`/`dark`) and **Sharp-Compact** (`sharp`/`sharp-dark`) dual-mode themes.

## What's Included

```text
admin-template-skill/
├── SKILL.md                          # Main skill entrypoint & mandatory rules
├── references/
│   ├── design-system.md              # OKLCH color tokens, typography, spacing, states
│   ├── layout-guidelines.md          # Sidebar/header shells, navigation, settings layout
│   ├── component-guidelines.md       # MaryUI overrides, action menus, modals, drawers
│   ├── form-guidelines.md            # Form layouts, validation, uploads, spinners
│   ├── table-guidelines.md           # MaryTable introspection, filters, bulk actions, CSV
│   ├── dashboard-guidelines.md       # KPI sparklines & Chart.js widgets
│   ├── responsive-guidelines.md      # Breakpoints & mobile adaptation
│   └── coding-conventions.md         # Livewire 4 SFCs, routing, permissions, CSS prefixing
├── examples/
│   ├── dashboard-example.md
│   ├── crud-page-example.md
│   └── form-page-example.md
└── templates/
    ├── page-template.md
    └── component-template.md
```

## Installation

### Option 1: Install via `skills` CLI
```bash
npx skills add Nak9009/admin-template-skill
```

### Option 2: Workspace-level (Antigravity / Agent Skills)
```bash
git clone https://github.com/Nak9009/admin-template-skill.git .agents/skills/admin-template-skill
```

### Option 3: Global (all projects)
```bash
git clone https://github.com/Nak9009/admin-template-skill.git ~/.gemini/config/skills/admin-template-skill
```

## Usage

Once installed, AI coding agents automatically activate this skill when you ask them to:
- Build new admin CRUD pages, filter drawers, or confirmation modals
- Create multi-section admin forms or settings screens
- Add KPI sparkline cards or Chart.js analytics widgets
- Extend the Default or Sharp-Compact admin themes

## License

MIT
