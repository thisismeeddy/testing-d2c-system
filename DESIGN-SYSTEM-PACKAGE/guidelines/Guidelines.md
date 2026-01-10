# Ken Design System Guidelines

## Overview
The Ken Design System is a token-driven, composition-first design system built on shadcn/ui primitives with a Bold Ken and Alabaster color palette. This guide provides essential rules and constraints for maintaining system integrity.

---

## Core Principles

### 1. Token-Driven Architecture
**MUST use CSS custom properties from `theme.css` for all color, spacing, and typography values.**

✅ **Correct:**
```tsx
className="bg-[var(--alabaster-700)] text-[var(--form-text)]"
```

❌ **Incorrect:**
```tsx
className="bg-[#5F5F5F] text-[#111827]"
```

**Why:** Hardcoded hex values bypass the theming system, break light/dark mode, and create maintenance debt.

---

### 2. Atomic Design Hierarchy
Components follow strict atomic composition:

- **Atoms** (Phase 2): Button, Badge, Separator, Icon, Avatar
- **Molecules** (Phase 3): Input + Label, Card with header/footer
- **Organisms** (Phase 4-8): Navigation menus, Data tables, Complex forms

**Rule:** Never nest organisms inside molecules. Keep composition boundaries clear.

---

### 3. Accessibility Requirements
All interactive components must:
- ✅ Support keyboard navigation (Tab, Enter, Space, Arrow keys)
- ✅ Provide visible focus indicators (2px outline using `--ring` token)
- ✅ Include proper ARIA attributes (`aria-label`, `aria-current`, `aria-invalid`)
- ✅ Meet WCAG AA color contrast (4.5:1 for text, 3:1 for UI components)

---

## Color System

### Alabaster Scale (Neutrals)
Primary neutral palette for UI components:

| Token | Value | Light Mode Usage | Dark Mode Usage |
|-------|-------|------------------|-----------------|
| `--alabaster-25` | #FFFFFF | Pure white backgrounds | — |
| `--alabaster-50` | #FCFCFC | Hover states | — |
| `--alabaster-200` | #E5E5E5 | Slider track | — |
| `--alabaster-300` | #D1D1D1 | Radio button border | — |
| `--alabaster-400` | #B5B5B5 | Switch OFF state | Slider range fill |
| `--alabaster-500` | #9A9A9A | Muted text | Radio indicator (dark) |
| `--alabaster-600` | #7F7F7F | — | Switch OFF state |
| `--alabaster-700` | #5F5F5F | Focus rings, Toggle active | Slider track |
| `--alabaster-800` | #3F3F3F | Slider range fill | Switch ON state |
| `--alabaster-900` | #1F1F1F | Switch ON, Checkbox checked | Background |

### Bold Ken Scale (Brand)
Primary brand color palette:

| Token | Value | Usage |
|-------|-------|-------|
| `--bold-ken-25` | #FFF7F7 | Accent backgrounds (light) |
| `--bold-ken-200` | #FDCBCD | Chart fills |
| `--bold-ken-400` | #F57478 | Primary (dark mode), Chart data |
| `--bold-ken-600` | #D72B31 | CTA gradient end |
| `--bold-ken-700` | #B01F24 | Primary (light mode), CTA gradient start |
| `--bold-ken-800` | #961E22 | Muted accents (dark) |
| `--bold-ken-900` | #440B0D | Dark accent backgrounds |

### Semantic Tokens
Always prefer semantic tokens over direct color references:

| Semantic Token | Light | Dark |
|----------------|-------|------|
| `--primary` | Bold Ken 700 | Bold Ken 400 |
| `--destructive` | Bold Ken 700 | Bold Ken 400 |
| `--accent` | Bold Ken 25 | Bold Ken 900 |
| `--muted-foreground` | #717182 | Alabaster 500 |
| `--border` | rgba(0,0,0,0.1) | Alabaster 800 |

---

## Component-Specific Rules

### Button
**Variants:**
- `default` / `cta` - Dual-layer gradient animation (Bold Ken 700→600, hover 400→A3302E)
- `destructive` - Bold Ken primary for dangerous actions
- `outline` - Transparent with border, hover fills with accent
- `ghost` - No background, hover shows accent
- `link` - Underlined text link

**Usage:**
- ✅ Use `variant="cta"` for primary call-to-action
- ✅ One CTA button per section maximum
- ❌ Don't use multiple destructive buttons side-by-side

### Forms (Input, Textarea, Select)
**All form components use unified token system:**
- `--form-background`: Input/textarea background (#f9fafb light, #1f2937 dark)
- `--form-border`: Default border color (#e5e7eb light, #374151 dark)
- `--form-border-hover`: Hover state (#9ca3af light, #4b5563 dark)
- `--form-border-focus`: Focus state (#d1d5db light, #4b5563 dark)
- `--form-text`: Text color
- `--form-placeholder`: Placeholder text color

**Focus Ring:** Always 1px solid ring using `--checkbox-focus-ring` (Alabaster 700)

### Switch
- **OFF state:** `--switch-unchecked` (Alabaster 400 light, 600 dark)
- **ON state:** `--switch-checked` (Alabaster 900 light, 800 dark)
- **Thumb:** Always white (`--switch-thumb`)

### Checkbox
- **Unchecked:** `--checkbox-background` with `--checkbox-border`
- **Checked:** `--checkbox-checked-bg` (Alabaster 900 light, 600 dark)
- **Focus:** Ring using `--checkbox-focus-ring` (Alabaster 700)

### Radio Group
- **Border:** `--radio-border` (Alabaster 300 light, #4b5563 dark)
- **Hover:** `--radio-border-hover` (Alabaster 400)
- **Indicator:** `--radio-indicator` (Alabaster 900 light, 500 dark)

### Slider
- **Track:** `--slider-track` (Alabaster 200 light, 700 dark)
- **Range:** `--slider-range` (Alabaster 800 light, 400 dark)
- **Thumb Border:** `--slider-thumb-border` (Alabaster 800 light, 500 dark)
- **Focus Ring:** `--slider-thumb-ring` (Alabaster 700 light, 500 dark)

### Toggle / Toggle Group
- **Active State:** `--toggle-active-bg` (Alabaster 700) with `--toggle-active-text` (white)
- Use for mutually exclusive options (view modes, filters)

---

## Typography

### Font Families
- **Headings:** Noto Serif (serif)
- **Body/UI:** DM Sans (sans-serif)

### Scale
Do not override typography with Tailwind classes unless specifically requested:
- `h1`: 2xl, medium weight, 1.5 line-height
- `h2`: xl, medium weight, 1.5 line-height
- `h3`: lg, medium weight, 1.5 line-height
- `label`: base, medium weight, 1.5 line-height
- `button`: base, medium weight, 1.5 line-height
- `input`: base, normal weight, 1.5 line-height

---

## Spacing & Layout

### 8px Base Grid
All spacing uses multiples of 8px:
- `xs`: 4px (0.25rem)
- `sm`: 8px (0.5rem)
- `md`: 16px (1rem)
- `lg`: 24px (1.5rem)
- `xl`: 32px (2rem)
- `2xl`: 48px (3rem)

### Border Radius
- `radius-sm`: 5px (forms)
- `radius-md`: 8px (cards)
- `radius-lg`: 10px (default)
- `radius-xl`: 14px (large containers)

---

## Common Mistakes to Avoid

### ❌ Don't Hardcode Colors
```tsx
// WRONG
className="bg-[#B01F24] border-[#5F5F5F]"

// CORRECT
className="bg-primary border-alabaster-700"
```

### ❌ Don't Mix Semantic and Direct Tokens
```tsx
// WRONG (mixing semantic 'primary' with direct '#D72B31')
background: "linear-gradient(to right, var(--primary), #D72B31)"

// CORRECT (use dedicated gradient tokens)
background: "linear-gradient(to right, var(--gradient-brand-start), var(--gradient-brand-end))"
```

### ❌ Don't Override Typography Without Reason
```tsx
// WRONG (unnecessary font-size override)
<h2 className="text-sm">Section Title</h2>

// CORRECT (use semantic HTML)
<h2>Section Title</h2>
```

### ❌ Don't Create Inaccessible Focus States
```tsx
// WRONG (no visible focus indicator)
className="outline-none focus:ring-0"

// CORRECT
className="focus-visible:ring-2 focus-visible:ring-ring"
```

---

## Responsive Design

### Breakpoints
- `sm`: 640px
- `md`: 768px
- `lg`: 1024px
- `xl`: 1280px
- `2xl`: 1536px

### Sidebar Layouts
Use responsive grid columns:
```tsx
className="grid grid-cols-1 md:grid-cols-[240px_1fr] lg:grid-cols-[280px_1fr]"
```

**Avoid fixed-width sidebars** on tablet sizes (768px-1024px) that cause horizontal overflow.

---

## Do's and Don'ts Summary

### ✅ DO
- Use CSS custom properties from `theme.css`
- Follow atomic design composition rules
- Provide keyboard navigation for all interactive elements
- Use semantic HTML elements
- Test in both light and dark modes
- Maintain WCAG AA contrast ratios
- Document component usage patterns

### ❌ DON'T
- Hardcode hex color values
- Override typography without specific need
- Nest organisms inside molecules
- Remove focus indicators
- Use more than one CTA button per section
- Create custom color values outside the palette
- Skip accessibility attributes

---

## Component Composition Examples

### Good Composition (Molecule)
```tsx
// Input Field (Molecule: Label + Input + Error Message)
<div className="space-y-2">
  <Label htmlFor="email">Email</Label>
  <Input 
    id="email" 
    type="email"
    aria-invalid={hasError}
    aria-describedby={hasError ? "email-error" : undefined}
  />
  {hasError && (
    <p id="email-error" className="text-sm text-destructive">
      Invalid email address
    </p>
  )}
</div>
```

### Bad Composition (Mixing Levels)
```tsx
// DON'T: Form organism nested inside Card molecule
<Card>
  <CardHeader>
    <Form>...</Form> {/* ❌ Wrong atomic level */}
  </CardHeader>
</Card>

// DO: Proper composition
<Form>
  <Card>
    <CardHeader>...</CardHeader>
  </Card>
</Form>
```

---

## Version History
- **v1.0** (Jan 2026): Initial guidelines with Bold Ken + Alabaster palette
- Token infrastructure complete with CSS custom properties
- All form components migrated to token system

---

## Questions?
Refer to `/ken-design-system-manifest.json` for complete component documentation and usage rules.
