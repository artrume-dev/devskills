---
name: design-system
description: >
  Establishes or audits a project's design system BEFORE development begins. Use this skill when starting
  a new project, building the first UI component, or when visual inconsistency is creeping into the codebase.
  Trigger on: "set up design system", "what tokens should I use", "create a component library", "design guidelines",
  "what's our colour palette", "UI consistency", "set up Tailwind theme", or any time UI development is about to
  start without agreed-upon foundations. Outputs a design system spec and implementation scaffold that all future
  components must conform to. Works with any CSS framework (Tailwind, CSS Modules, styled-components, vanilla CSS)
  and any frontend stack (React, Vue, Svelte, plain HTML).
---

# Skill: design-system

## Purpose
Define the visual and component foundations of a project before any feature UI is built. This prevents
inconsistency, duplication, and costly retrofits. The output becomes the "contract" that Claude Code
must follow when generating any UI code.

---

## Phase 1: Design Token Spec

Produce a `design-system.md` document covering:

### Colour Palette
```
Primary:    #hex  (main actions, links)
Secondary:  #hex  (supporting actions)
Accent:     #hex  (highlights, badges)
Neutral:    scale of 50–900
Semantic:
  Success:  #hex
  Warning:  #hex
  Error:    #hex
  Info:     #hex
Background: light / dark variants
```

### Typography
```
Font families: heading / body / mono
Scale: xs / sm / base / lg / xl / 2xl / 3xl / 4xl
Line heights, letter spacing per scale step
Font weights used: 400 / 500 / 600 / 700
```

### Spacing Scale
Base unit (e.g. 4px or 8px) and named steps: 1, 2, 3, 4, 6, 8, 10, 12, 16, 20, 24...

### Border Radius
none / sm / md / lg / xl / full

### Shadows
none / sm / md / lg / xl

### Breakpoints
xs / sm / md / lg / xl / 2xl with pixel values

### Z-Index Scale
Named layers: base / dropdown / sticky / overlay / modal / toast

---

## Phase 2: Component Inventory

List the atomic components the project will need, categorised:

**Atoms** (no dependencies): Button, Input, Label, Badge, Icon, Avatar, Spinner, Divider
**Molecules** (compose atoms): FormField, SearchBar, Card, Alert, Toast, Modal, Dropdown
**Organisms** (compose molecules): Navbar, Sidebar, DataTable, Form, PageHeader
**Layouts**: Container, Grid, Stack, Flex wrappers

For each component, define:
- Props interface (technology-agnostic, just names + types)
- Variants (e.g. Button: primary | secondary | ghost | danger, sizes: sm | md | lg)
- States (default, hover, focus, disabled, loading, error)
- Accessibility requirements (ARIA roles, keyboard navigation)

---

## Phase 3: Implementation Scaffold

Based on the user's stack, output a starter file:

### If Tailwind CSS:
```js
// tailwind.config.js — extend with design tokens
module.exports = {
  theme: {
    extend: {
      colors: { /* token map */ },
      fontFamily: { /* ... */ },
      spacing: { /* ... */ },
      borderRadius: { /* ... */ },
    }
  }
}
```

### If CSS Custom Properties:
```css
/* design-tokens.css */
:root {
  --color-primary: ...;
  --space-1: ...;
  /* etc */
}
```

### If styled-components / Emotion:
```ts
// theme.ts — typed theme object
export const theme = { colors: {}, space: {}, ... }
```

---

## Phase 4: Design System Rules (save as `DESIGN_SYSTEM_RULES.md`)

Claude Code must follow these rules when generating any UI:

1. **Never hardcode colours** — always use tokens/CSS vars/Tailwind classes
2. **Never hardcode spacing** — use scale steps only
3. **All interactive elements must have focus styles**
4. **All form inputs must have associated labels**
5. **All images must have alt text**
6. **Use semantic HTML elements** (button not div, nav not div, etc.)
7. **Components must support dark mode** if the system uses it
8. **No inline styles** except for dynamic values impossible to express with tokens

---

## Instructions

1. Ask the user: what stack/CSS framework? Is there an existing brand palette or starting from scratch?
2. If they have a Figma/design file, ask them to paste the hex values or share key specs.
3. If starting from scratch, generate a tasteful, professional default palette and ask for approval.
4. Always output: `design-system.md` + `DESIGN_SYSTEM_RULES.md` + the implementation scaffold file.
5. Remind the user: **no feature UI should be built until these files are in the repo**.

## Global Usage Note
Stack-agnostic. Works for React, Vue, Svelte, plain HTML, React Native (with adaptation). Save outputs to `docs/design-system/` in the project root.
