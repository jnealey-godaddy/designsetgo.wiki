# Design System

DesignSetGo's design system integrates with WordPress Full Site Editing (FSE), providing consistent design tokens across all blocks.

**For:** Designers and developers
**Integration:** WordPress Twenty Twenty-Five (TT5) semantic colors

---

## Table of Contents

1. [Overview](#overview)
2. [FSE Integration](#fse-integration)
3. [Color System](#color-system)
4. [Spacing Scale](#spacing-scale)
5. [Typography](#typography)
6. [Gradients](#gradients)
7. [Usage Patterns](#usage-patterns)

---

## Overview

### What is a Design System?

A **design system** is a collection of reusable design tokens (colors, spacing, typography) and components that ensure consistency across your entire WordPress site.

**DesignSetGo's design system:**
- ✅ **FSE-compatible** - Works with Site Editor global styles
- ✅ **TT5-aligned** - Integrates with Twenty Twenty-Five theme
- ✅ **CSS Custom Properties** - Native WordPress tokens
- ✅ **Semantic naming** - Clear, purposeful names (base, contrast, accent)
- ✅ **Backwards compatible** - Legacy DSG colors still work

### Benefits

| Benefit | Impact |
|---------|--------|
| **Consistency** | Same colors/spacing across all blocks |
| **Maintainability** | Change tokens once, updates everywhere |
| **Accessibility** | Pre-tested contrast ratios (WCAG 2.1 AA) |
| **Performance** | CSS variables = faster rendering |
| **Theme compatibility** | Works with any FSE theme |

---

## FSE Integration

### How It Works

Your blocks appear in the **Site Editor** under:

```
Appearance → Editor → Styles → Blocks → [Block Name]
```

**Users can customize:**
- Colors (background, text, borders)
- Typography (fonts, sizes)
- Spacing (padding, margin, gap)
- Layout (default presets)
- Style Variations (pre-designed styles)

### Global Styles

**Site-wide customization:**

```json
{
  "styles": {
    "blocks": {
      "designsetgo/container": {
        "spacing": {
          "padding": {
            "top": "var(--wp--preset--spacing--xl)",
            "bottom": "var(--wp--preset--spacing--xl)"
          }
        },
        "color": {
          "background": "var(--wp--preset--color--accent-1)"
        },
        "border": {
          "radius": "8px"
        }
      }
    }
  }
}
```

**Impact:** Change once in Site Editor → applies to all Container blocks site-wide.

---

## Color System

### TT5 Semantic Colors

**Philosophy:** Use semantic names (base, contrast, accent) instead of specific colors (blue, red).

**Why:** Themes can redefine colors without breaking your design.

#### Primary Colors

| Color | Default | Purpose | Usage | Contrast |
|-------|---------|---------|-------|----------|
| **Base** | `#ffffff` (White) | Default background | Page, cards, sections | Must contrast with Contrast |
| **Contrast** | `#000000` (Black) | Text color | Body text, headings | Must contrast with Base |

**CSS:**
```css
background: var(--wp--preset--color--base);
color: var(--wp--preset--color--contrast);
```

**Block attributes:**
```javascript
style: {
  color: {
    background: 'var:preset|color|base',
    text: 'var:preset|color|contrast'
  }
}
```

#### Accent Colors

| Color | Default | Purpose | Typical Usage |
|-------|---------|---------|---------------|
| **Accent 1** | `#f5f5f5` (Light Gray) | Light background | Subtle sections, cards |
| **Accent 2** | `#2563eb` (Blue) | Primary brand/action | Buttons, links, CTAs |
| **Accent 3** | `#1e293b` (Dark Slate) | Dark background | Dark headers, footers |
| **Accent 4** | `#334155` (Slate) | Dark variant | Alternative dark sections |
| **Accent 5** | `#94a3b8` (Gray) | Neutral variant | Dividers, muted text |
| **Accent 6** | `rgba(37,99,235,0.1)` | Transparent overlay | Subtle overlays, gradients |

**CSS:**
```css
/* Primary action button */
background: var(--wp--preset--color--accent-2);
color: var(--wp--preset--color--base);

/* Dark section */
background: var(--wp--preset--color--accent-3);
color: var(--wp--preset--color--base);
```

#### Utility Colors (Backwards Compatible)

For semantic states:

| Color | Hex | Purpose |
|-------|-----|---------|
| **Success** | `#10b981` | Success states, confirmations |
| **Warning** | `#f59e0b` | Warnings, cautions |
| **Error** | `#ef4444` | Errors, destructive actions |

**CSS:**
```css
border-color: var(--wp--preset--color--success);
```

#### Legacy DSG Colors

**Still supported** for backwards compatibility:

- `--wp--preset--color--dsgo-primary` (#2563eb - Blue)
- `--wp--preset--color--dsgo-secondary` (#7c3aed - Purple)
- `--wp--preset--color--dsgo-accent` (#f59e0b - Orange)

**Recommendation:** Use TT5 semantic colors for new blocks.

### Contrast Requirements

**WCAG 2.1 AA compliance:**

| Use Case | Minimum Ratio | Example |
|----------|---------------|---------|
| Normal text (18px) | 4.5:1 | Contrast on Base: 21:1 ✅ |
| Large text (24px+) | 3:1 | Accent 2 on Base: 8.6:1 ✅ |
| UI components | 3:1 | Accent 5 on Base: 4.2:1 ✅ |

**Test with:**
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- Browser DevTools
- axe DevTools extension

---

## Spacing Scale

### Expanded 12-Point Scale

**Philosophy:** Consistent spacing creates visual rhythm and hierarchy.

| Token | Size | Pixels | Usage |
|-------|------|--------|-------|
| `xxs` | 0.25rem | 4px | Micro spacing, borders, fine adjustments |
| `xs` | 0.5rem | 8px | Tight spacing, compact layouts |
| `sm` | 0.75rem | 12px | Small gaps between related elements |
| `md` | 1rem | 16px | Default spacing (base unit) |
| `lg` | 1.5rem | 24px | Medium sections, comfortable spacing |
| `xl` | 2rem | 32px | Large sections, visual separation |
| `xxl` | 3rem | 48px | Very large sections, major divisions |
| `xxxl` | 4rem | 64px | Hero spacing, dramatic sections |
| `xxxxl` | 5rem | 80px | Extra large gaps |
| `xxxxxl` | 6rem | 96px | Massive spacing, full-screen sections |
| `jumbo` | 8rem | 128px | Jumbo sections, homepage features |
| `mega` | 10rem | 160px | Mega sections, extreme spacing |

### Usage Examples

**Padding:**
```css
/* Compact card */
padding: var(--wp--preset--spacing--md);

/* Comfortable section */
padding-block: var(--wp--preset--spacing--xxl);
padding-inline: var(--wp--preset--spacing--lg);

/* Hero section */
padding-block: var(--wp--preset--spacing--jumbo);
```

**Margin:**
```css
/* Section spacing */
margin-bottom: var(--wp--preset--spacing--xl);

/* Hero to content */
margin-bottom: var(--wp--preset--spacing--xxxl);
```

**Gap (Grid/Flex):**
```css
/* Tight grid */
gap: var(--wp--preset--spacing--sm);

/* Standard grid */
gap: var(--wp--preset--spacing--lg);

/* Spacious layout */
gap: var(--wp--preset--spacing--xxl);
```

### Responsive Spacing

**Pattern:** Use larger spacing on desktop, smaller on mobile.

```css
.hero {
  padding-block: var(--wp--preset--spacing--xxxl);
}

@media (max-width: 768px) {
  .hero {
    padding-block: var(--wp--preset--spacing--xl);
  }
}
```

**Or use clamp():**
```css
padding-block: clamp(
  var(--wp--preset--spacing--xl),
  8vw,
  var(--wp--preset--spacing--jumbo)
);
```

---

## Typography

### Font Families

| Family | Usage |
|--------|-------|
| **Base** | Body text, paragraphs |
| **Heading** | Headings (H1-H6) |
| **Monospace** | Code, pre-formatted text |

**CSS:**
```css
font-family: var(--wp--preset--font-family--base);
font-family: var(--wp--preset--font-family--heading);
```

### Font Sizes

| Token | Default | Usage |
|-------|---------|-------|
| `xs` | 0.75rem (12px) | Fine print, captions |
| `sm` | 0.875rem (14px) | Small text, metadata |
| `md` | 1rem (16px) | Body text (default) |
| `lg` | 1.125rem (18px) | Large body text |
| `xl` | 1.25rem (20px) | Subheadings, lead paragraphs |
| `xxl` | 1.5rem (24px) | H4-H6 |
| `xxxl` | 2rem (32px) | H3 |
| `xxxxl` | 2.5rem (40px) | H2 |
| `xxxxxl` | 3rem (48px) | H1 |
| `jumbo` | 4rem (64px) | Hero headings |

**CSS:**
```css
font-size: var(--wp--preset--font-size--md);
font-size: var(--wp--preset--font-size--jumbo);
```

### Line Heights

| Token | Value | Usage |
|-------|-------|-------|
| `tight` | 1.2 | Headings, tight layouts |
| `normal` | 1.5 | Body text (default) |
| `relaxed` | 1.75 | Comfortable reading |
| `loose` | 2.0 | Very spacious, emphasis |

**CSS:**
```css
line-height: var(--wp--preset--line-height--normal);
```

### Font Weights

| Token | Value | Usage |
|-------|-------|-------|
| `light` | 300 | Light text, subtle emphasis |
| `normal` | 400 | Body text (default) |
| `medium` | 500 | Slight emphasis |
| `semibold` | 600 | Subheadings, buttons |
| `bold` | 700 | Headings, strong emphasis |
| `extrabold` | 800 | Display text, hero headings |

---

## Gradients

### TT5 Gradients

| Gradient | Definition | Usage |
|----------|------------|-------|
| **Primary Gradient** | Accent 2 → Accent 4 | Hero sections, CTAs, primary actions |
| **Dark Overlay** | Transparent → Accent 3 | Image overlays, video backgrounds |
| **Subtle Light** | Base → Accent 1 | Soft backgrounds, gentle transitions |

**CSS:**
```css
background: var(--wp--preset--gradient--primary-gradient);
```

**Full definition:**
```css
--wp--preset--gradient--primary-gradient: linear-gradient(
  135deg,
  var(--wp--preset--color--accent-2) 0%,
  var(--wp--preset--color--accent-4) 100%
);
```

### Custom Gradients

**Create your own:**

```css
background: linear-gradient(
  135deg,
  var(--wp--preset--color--accent-2) 0%,
  var(--wp--preset--color--accent-3) 100%
);
```

### Gradient Overlays

**Pattern:** Gradient overlay on images/videos.

```css
.overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    transparent 0%,
    var(--wp--preset--color--accent-3) 100%
  );
  opacity: 0.75;
}
```

---

## Usage Patterns

### Pattern 1: Semantic Color Usage

**Good:**
```css
/* ✅ Semantic - theme can redefine colors */
background: var(--wp--preset--color--accent-2);
color: var(--wp--preset--color--base);
```

**Bad:**
```css
/* ❌ Hardcoded - breaks in different themes */
background: #2563eb;
color: #ffffff;
```

### Pattern 2: Consistent Spacing

**Good:**
```css
/* ✅ Consistent rhythm */
.section {
  padding-block: var(--wp--preset--spacing--xxl);
  margin-bottom: var(--wp--preset--spacing--xl);
}

.section > * + * {
  margin-top: var(--wp--preset--spacing--lg);
}
```

**Bad:**
```css
/* ❌ Random values */
.section {
  padding-top: 47px;
  padding-bottom: 53px;
  margin-bottom: 29px;
}
```

### Pattern 3: Responsive Typography

**Good:**
```css
/* ✅ Scales with viewport */
h1 {
  font-size: clamp(
    var(--wp--preset--font-size--xxxxl),
    6vw,
    var(--wp--preset--font-size--jumbo)
  );
}
```

**Bad:**
```css
/* ❌ Fixed size on all devices */
h1 {
  font-size: 64px;
}
```

### Pattern 4: Block-Specific Overrides

**Allow users to override design tokens:**

```javascript
// In block.json
"supports": {
  "color": {
    "background": true,
    "text": true
  },
  "spacing": {
    "padding": true,
    "margin": true
  },
  "typography": {
    "fontSize": true,
    "lineHeight": true
  }
}
```

**Result:** Users can customize individual blocks while maintaining design system defaults.

---

## Design System in Practice

### Container Block Example

```javascript
// Default styles using design tokens
const containerStyles = {
  backgroundColor: 'var(--wp--preset--color--base)',
  color: 'var(--wp--preset--color--contrast)',
  padding: 'var(--wp--preset--spacing--xxl)',
  gap: 'var(--wp--preset--spacing--lg)',
};
```

**User customizes in Site Editor:**
- Changes background to Accent 2 (blue)
- Increases padding to Jumbo (128px)
- Adds border radius

**Result:** Block uses custom values while other Container blocks use defaults.

### Tabs Block Example

```scss
.dsgo-tabs {
  // Default colors from design system
  --tabs-background: var(--wp--preset--color--base);
  --tabs-text: var(--wp--preset--color--contrast);
  --tabs-active: var(--wp--preset--color--accent-2);

  // Default spacing
  gap: var(--wp--preset--spacing--md);
  padding: var(--wp--preset--spacing--lg);
}
```

---

## Customizing the Design System

### Via Site Editor

1. Navigate to **Appearance → Editor → Styles**
2. Click **Colors** or **Typography** or **Layout**
3. Modify values
4. Changes apply site-wide

### Via theme.json

```json
{
  "version": 2,
  "settings": {
    "color": {
      "palette": [
        {
          "slug": "accent-2",
          "color": "#e11d48",
          "name": "Accent 2"
        }
      ]
    },
    "spacing": {
      "spacingSizes": [
        {
          "slug": "xxl",
          "size": "5rem",
          "name": "XXL"
        }
      ]
    }
  }
}
```

**Impact:** Overrides DesignSetGo defaults with your custom values.

### Via CSS

```css
:root {
  /* Override specific token */
  --wp--preset--color--accent-2: #e11d48;
  --wp--preset--spacing--xxl: 5rem;
}
```

---

## Migration Guide

### From Legacy DSG Colors

**Old:**
```css
background: var(--wp--preset--color--dsgo-primary);
```

**New:**
```css
background: var(--wp--preset--color--accent-2);
```

**Migration table:**

| Legacy | TT5 Semantic |
|--------|--------------|
| `dsgo-primary` | `accent-2` |
| `dsgo-secondary` | `accent-3` |
| `dsgo-accent` | `accent-4` |
| `dsgo-success` | `success` |
| `dsgo-warning` | `warning` |
| `dsgo-error` | `error` |

**Note:** Legacy colors still work (backwards compatible), but TT5 semantic colors are recommended for new development.

---

## Resources

### Internal

- **[Best Practices](Best-Practices)** - Styling best practices
- **[Development Guide](Development-Guide)** - Using design tokens in code
- **[Architecture Guide](Architecture-Guide)** - FSE integration

### External

- [WordPress Theme.json Documentation](https://developer.wordpress.org/themes/global-settings-and-styles/settings/)
- [Twenty Twenty-Five Design System](https://make.wordpress.org/design/handbook/design-guide/twenty-twenty-five/)
- [CSS Custom Properties (MDN)](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [WCAG 2.1 Contrast Requirements](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html)

---

[← Refactoring Guide](Refactoring-Guide) | [Home](Home)
