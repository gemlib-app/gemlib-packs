---
name: Editorial Emerald
category: Developer Tool & Desktop Utility
mode: light
license: CC0-1.0
---

# Editorial Emerald Design System

Calm, high-legibility visual system designed for local-first developer tools and creative desktop workspaces.

## Color Palette

| Token | Hex | Role |
| --- | --- | --- |
| `--color-bg` | `#FAFAFC` | Primary warm-neutral canvas |
| `--color-surface` | `#FFFFFF` | Elevated card & panel surface |
| `--color-ink` | `#0F172A` | Primary body & heading ink (17.4:1 on bg) |
| `--color-muted` | `#475569` | Secondary labels & metadata (7.5:1 on bg) |
| `--color-accent` | `#0E9E84` | Primary emerald action & active states |
| `--color-border` | `#E2E8F0` | Subtle 1px structural dividers |

## Typography

| Role | Family | Size / Line Height | Weight |
| --- | --- | --- | --- |
| Display | Inter, SF Pro Display, sans-serif | `40px / 1.1` | 800 |
| Heading | Inter, SF Pro Display, sans-serif | `24px / 1.25` | 700 |
| Body | Inter, system-ui, sans-serif | `16px / 1.6` | 400 |
| Code / Tokens | JetBrains Mono, SF Mono, monospace | `14px / 1.5` | 500 |

## Layout & Component Guardrails

- Maintain minimum `4.5:1` WCAG 2.1 AA contrast for all text and status pills in both light and dark modes.
- Keep primary buttons pill-rounded (`999px`) or crisp `12px` radius with subtle elevation, avoiding harsh drop shadows.
- Reserve semantic color strictly for status indicators (success emerald, warning amber, destructive crimson).
