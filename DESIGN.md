# Design Brief — MyHostel

## Visual Direction
Professional, clean admin dashboard for hostel management. Light theme, data-focused, high information density with generous white space. Trustworthy, approachable, minimalist aesthetic. No dark mode.

## Palette

| Token | OKLCH | Hex | Purpose |
|-------|-------|-----|---------|
| Primary | 0.56 0.14 247 | #2563EB | Buttons, links, active states |
| Success | 0.72 0.14 142 | #22C55E | Positive status, paid fees |
| Warning | 0.75 0.18 80 | #F59E0B | Alerts, pending states |
| Danger | 0.55 0.21 29 | #EF4444 | Errors, overdue, urgent |
| Background | 1.0 0 0 | #FFFFFF | Main canvas |
| Card | 1.0 0 0 | #FFFFFF | Component surfaces |
| Border | 0.93 0.01 0 | #E5E7EB | Dividers, subtle edges |
| Text | 0.15 0.02 280 | #1A1A2E | Primary foreground |
| Muted | 0.55 0.01 0 | #6B7280 | Disabled, secondary text |

## Typography
- **Display**: BricolageGrotesque 700 (headings, titles)
- **Body**: DM Sans 400–700 (body copy, labels)
- **Hierarchy**: 32px/28px/24px/20px/18px/16px/14px type scale

## Elevation & Depth

| Element | Shadow |
|---------|--------|
| Card default | 0 2px 12px rgba(37,99,235,0.08) |
| Button hover | 0 1px 2px rgba(0,0,0,0.05) |

## Structural Zones

| Zone | Background | Border | Use |
|------|------------|--------|-----|
| Topbar (64px) | #FFFFFF | #E5E7EB bottom | Page title, search, notifications |
| Sidebar (240px) | #FFFFFF | #E5E7EB right + active blue left | Navigation, logo |
| Main Content | #FFFFFF | none | Data display, forms |
| Card Sections | #FFFFFF | #E5E7EB | Grouped content, 14px radius |
| Footer | #FAFBFC | #E5E7EB top | Legal, copyright |

## Component Patterns
- **Buttons**: Filled primary (blue), outline secondary, danger (red), icon-only
- **Status Badges**: Pill shape, success/warning/danger/info colors + white text
- **Form Inputs**: 8px radius, #F3F4F6 background, blue focus ring
- **Tables**: Alternating row shading (#F9FAFB), sortable headers, action icons right
- **Sidebar Active**: #EFF6FF background + 3px left #2563EB border
- **Modals**: White card, 4px backdrop blur, centered

## Spacing & Rhythm
Grid: 8px base unit. Padding: 16px card interior, 24px section gaps. Margin: 32px between major sections.

## Motion
Smooth transitions: 0.3s cubic-bezier(0.4, 0, 0.2, 1) for interactive elements.

## Constraints
- Light theme only — no dark mode
- Indian rupee (₹) for currency formatting
- No generic animations, no glow effects
- Card corners always 14px (--radius)
- All UI text: DM Sans (body font)

## Signature Detail
Subtle blue accent tint (#EFF6FF) on secondary UI sections (inactive sidebar items, card section backgrounds when needed) creates cohesive visual continuity with primary brand color while maintaining restraint.
