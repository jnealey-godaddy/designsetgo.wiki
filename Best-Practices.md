# WordPress Block Development Best Practices

Comprehensive guide for developing high-quality WordPress blocks based on official standards, industry patterns, and lessons learned from the DesignSetGo plugin.

**For:** DesignSetGo developers and contributors
**Version:** 1.0 (October 2025)

---

## Quick Start: Critical Rules

### Rule #1: ALWAYS Use useInnerBlocksProps

```javascript
// ❌ WRONG - Breaks layouts
<div className="inner">
  <InnerBlocks />
</div>

// ✅ CORRECT - WordPress pattern
const innerBlocksProps = useInnerBlocksProps({
  className: 'inner',
  style: { display: 'grid' }
});
<div {...innerBlocksProps} />
```

**Why:** Plain `<InnerBlocks />` adds wrapper divs that break CSS Grid/Flexbox and cause editor/frontend mismatch.

**Impact:** Container block layouts failed until we switched to this pattern.

### Rule #2: NEVER Use useEffect for Styling

```javascript
// ❌ WRONG - Race conditions, timing issues
useEffect(() => {
  document.querySelector('.block').style.display = 'grid';
}, []);

// ✅ CORRECT - Declarative, reliable
const blockProps = useBlockProps({
  style: { display: 'grid' }
});
```

**Why:** DOM manipulation is unreliable in WordPress's iframe-based editor, causes timing issues, and breaks declarative architecture.

**Impact:** Styles inconsistently applied or didn't appear in editor at all.

### Rule #3: ALWAYS Match Edit and Save Markup

```javascript
// edit.js
const blockProps = useBlockProps({ className: 'my-block' });
return <div {...blockProps}>Content</div>;

// save.js
const blockProps = useBlockProps.save({ className: 'my-block' });
return <div {...blockProps}>Content</div>;
```

**Why:** Mismatched markup causes "This block contains unexpected or invalid content" validation errors.

**Fix:** Provide deprecations when changing markup.

---

## Quick Decision Trees

### Custom Block vs Extension?

```
Is functionality unique? (tabs, accordion, timeline, counter)
├─ YES → Custom Block
└─ NO → Check complexity
    ├─ Needs video/complex state/DOM restructuring? → Custom Block
    ├─ Needs ≤3 controls + pure CSS? → Extension (maybe)
    └─ When in doubt → Custom Block
```

**Decision Matrix:**

| Criteria | Extension | Custom Block |
|----------|-----------|--------------|
| Complexity | ≤3 controls | Any complexity |
| DOM Changes | None | Any changes |
| State Management | None | Full React state |
| Video/Media | ❌ No | ✅ Yes |
| Interactions | Simple CSS | Tabs, accordion, carousel |
| **Recommendation for DesignSetGo** | Rarely | **Default choice** |

**DesignSetGo Examples:**
- **Custom Blocks**: Container, Tabs, Accordion, Counter, Icon, Progress Bar, Pill
- **Extensions**: Group enhancements (clickable, overlay) - simple additions only

### Inline Styles vs CSS Classes?

```
Is value user-controlled?
├─ YES → Inline styles (backgroundColor, padding, fontSize, gap)
└─ NO → Check purpose
    ├─ Responsive behavior? → CSS classes + media queries
    ├─ Theme variation? → CSS classes
    └─ State indicator? → CSS classes (is-active, has-overlay)
```

**Styling Strategy Matrix:**

| Scenario | Solution | Example |
|----------|----------|---------|
| User-controlled | Inline styles | `backgroundColor`, `fontSize`, `padding` |
| Responsive | CSS classes + media queries | `.block--mobile`, `.block--tablet` |
| Theme variations | CSS classes | `.block--style-card`, `.block--style-minimal` |
| State indicators | CSS classes | `.is-active`, `.has-overlay`, `.is-expanded` |
| Dynamic calculations | CSS custom properties | `--columns: 3; grid-template-columns: repeat(var(--columns), 1fr)` |

### Static vs Dynamic Block?

```
Does content change frequently? (latest posts, user data)
├─ YES → Dynamic (render_callback)
└─ NO → Check needs
    ├─ Need PHP processing? → Dynamic
    ├─ SEO-critical initial HTML? → Dynamic
    └─ User-defined static content? → Static (save function)
```

**DesignSetGo Uses:**
- **Static blocks**: All our blocks (user-defined layouts, content)
- **When to consider dynamic**: If we add "latest posts grid" or "user statistics" features

---

## Block Architecture

### block.json Structure

**Minimal Required:**

```json
{
  "$schema": "https://schemas.wp.org/trunk/block.json",
  "apiVersion": 3,
  "name": "designsetgo/block-name",
  "version": "1.0.0",
  "title": "Block Title",
  "category": "designsetgo",
  "description": "What this block does",
  "keywords": ["keyword1", "keyword2"],
  "textdomain": "designsetgo",
  "supports": {
    "html": false,
    "inserter": true
  },
  "attributes": {},
  "editorScript": "file:./index.js",
  "editorStyle": "file:./editor.scss",
  "style": "file:./style.scss"
}
```

**Full FSE Support (Recommended):**

```json
{
  "supports": {
    "anchor": true,
    "align": ["wide", "full"],
    "html": false,
    "inserter": true,
    "layout": {
      "allowSwitching": true,
      "allowInheriting": false,
      "allowEditing": true,
      "allowSizingOnChildren": true,
      "default": {
        "type": "flex",
        "orientation": "vertical"
      }
    },
    "spacing": {
      "margin": true,
      "padding": true,
      "blockGap": true,
      "__experimentalDefaultControls": {
        "padding": true,
        "blockGap": true
      }
    },
    "dimensions": {
      "minHeight": true
    },
    "color": {
      "background": true,
      "text": true,
      "gradients": true,
      "link": true,
      "__experimentalDefaultControls": {
        "background": true,
        "text": true
      }
    },
    "typography": {
      "fontSize": true,
      "lineHeight": true,
      "__experimentalDefaultControls": {
        "fontSize": true
      }
    },
    "__experimentalBorder": {
      "color": true,
      "radius": true,
      "style": true,
      "width": true,
      "__experimentalDefaultControls": {
        "radius": true
      }
    }
  }
}
```

**Why FSE Support Matters:**
- Works with Site Editor
- Global styles support
- Theme.json integration
- Pattern library compatibility
- Required for modern WordPress themes (Twenty Twenty-Five, etc.)

### File Structure

**Standard DesignSetGo Block:**

```
src/blocks/{block-name}/
├── index.js (40-60 lines)          # Registration only
├── edit.js (100-150 lines)         # Edit component
├── save.js (50-100 lines)          # Save component
├── block.json                      # Block metadata
├── editor.scss                     # Editor-only styles
├── style.scss                      # Frontend styles
├── components/
│   └── inspector/                   # Inspector panels
│       ├── LayoutPanel.js
│       ├── StylePanel.js
│       └── AdvancedPanel.js
└── utils/                           # Pure utility functions
    ├── style-calculator.js
    └── formatters.js
```

**File Size Limits:**
- **index.js**: 40-60 lines (registration only)
- **edit.js**: 100-150 lines (focused component)
- **save.js**: 50-100 lines (pure save function)
- **Panels**: 60-150 lines each (single responsibility)
- **Utils**: 60-120 lines (pure functions)
- **Hard limit**: No file >300 lines (refactor if exceeded)

**When to Refactor:** See [Refactoring Guide](Refactoring-Guide)

---

## React Patterns in WordPress

### WordPress React Hooks (ALWAYS Use)

```javascript
import {
  useBlockProps,           // Block wrapper props
  useInnerBlocksProps,     // Inner blocks container
  InspectorControls,       // Settings sidebar
  BlockControls,           // Toolbar controls
  RichText                 // Editable text
} from '@wordpress/block-editor';

import {
  useSelect,               // Read from WordPress stores
  useDispatch              // Write to WordPress stores
} from '@wordpress/data';
```

### Standard React Hooks (Use Sparingly)

```javascript
// ✅ GOOD uses
useState()     // For UI state (not block data)
useRef()       // DOM references, animation targets
useCallback()  // Memoize callbacks
useMemo()      // Memoize calculations

// ❌ AVOID
useEffect()    // Only for side effects (API calls), NEVER for styling
```

### Complete Edit Component Pattern

```javascript
import { useBlockProps, useInnerBlocksProps, InspectorControls } from '@wordpress/block-editor';
import { PanelBody, TextControl } from '@wordpress/components';

export default function BlockEdit({ attributes, setAttributes }) {
  const { layoutType, gridColumns, gap } = attributes;

  // ========================================
  // 1. Calculate styles DECLARATIVELY
  // ========================================
  const innerStyles = {
    display: layoutType === 'grid' ? 'grid' : 'flex',
    gap: gap,
  };

  if (layoutType === 'grid') {
    innerStyles.gridTemplateColumns = `repeat(${gridColumns}, 1fr)`;
  }

  // ========================================
  // 2. Get block props
  // ========================================
  const blockProps = useBlockProps({
    className: 'my-block',
  });

  // ========================================
  // 3. Get inner blocks props
  // ========================================
  const innerBlocksProps = useInnerBlocksProps(
    {
      className: 'my-block__inner',
      style: innerStyles,
    },
    {
      orientation: layoutType === 'flex' ? 'horizontal' : undefined,
    }
  );

  // ========================================
  // 4. Return JSX
  // ========================================
  return (
    <>
      <InspectorControls>
        <PanelBody title="Layout">
          <TextControl
            label="Gap"
            value={gap}
            onChange={(value) => setAttributes({ gap: value })}
          />
        </PanelBody>
      </InspectorControls>

      <div {...blockProps}>
        <div {...innerBlocksProps} />
      </div>
    </>
  );
}
```

### Complete Save Component Pattern

```javascript
import { useBlockProps, useInnerBlocksProps } from '@wordpress/block-editor';

export default function BlockSave({ attributes }) {
  const { layoutType, gridColumns, gap } = attributes;

  // ========================================
  // 1. Calculate SAME styles as edit.js
  // ========================================
  const innerStyles = {
    display: layoutType === 'grid' ? 'grid' : 'flex',
    gap: gap,
  };

  if (layoutType === 'grid') {
    innerStyles.gridTemplateColumns = `repeat(${gridColumns}, 1fr)`;
  }

  // ========================================
  // 2. Use .save() variants
  // ========================================
  const blockProps = useBlockProps.save({
    className: 'my-block',
  });

  const innerBlocksProps = useInnerBlocksProps.save({
    className: 'my-block__inner',
    style: innerStyles,
  });

  // ========================================
  // 3. Return EXACT same markup as edit.js
  // ========================================
  return (
    <div {...blockProps}>
      <div {...innerBlocksProps} />
    </div>
  );
}
```

**Critical:** Edit and save markup must match exactly to prevent validation errors.

---

## Attribute Design

### Principles

1. **Flat structure** > nested (easier to migrate)
2. **Always provide defaults**
3. **Use specific types** (not generic "object")
4. **Plan for future changes** from day one

### Good Attributes

```json
{
  "attributes": {
    "layoutType": {
      "type": "string",
      "default": "stack",
      "enum": ["stack", "grid", "flex"]
    },
    "gridColumns": {
      "type": "number",
      "default": 3,
      "minimum": 1,
      "maximum": 12
    },
    "gap": {
      "type": "string",
      "default": "24px"
    },
    "enableFeature": {
      "type": "boolean",
      "default": false
    },
    "backgroundColor": {
      "type": "string",
      "default": ""
    }
  }
}
```

### Bad Attributes (Avoid)

```json
{
  "attributes": {
    // ❌ No default
    "color": {
      "type": "string"
    },

    // ❌ Nested object (hard to migrate)
    "settings": {
      "type": "object",
      "default": {}
    },

    // ❌ No type specified
    "value": {
      "default": ""
    },

    // ❌ Generic object with no structure
    "config": {
      "type": "object",
      "default": {
        "foo": "bar"
      }
    }
  }
}
```

### Type Reference

| Type | Use For | Example |
|------|---------|---------|
| `string` | Text, IDs, CSS values | `"24px"`, `"primary"`, `"grid"` |
| `number` | Counts, quantities | `3`, `100`, `75` |
| `boolean` | Toggles, flags | `true`, `false` |
| `array` | Lists, multiple values | `["item1", "item2"]` |
| `object` | Structured data (avoid if possible) | `{ x: 10, y: 20 }` |

### Attribute Migrations

When changing attributes, provide deprecations:

```javascript
const deprecated = [
  {
    attributes: {
      oldAttribute: {
        type: 'string'
      }
    },
    migrate(attributes) {
      return {
        newAttribute: attributes.oldAttribute || ''
      };
    },
    save(props) {
      // Old save function
    }
  }
];

export default {
  ...metadata,
  deprecated,
  edit,
  save,
};
```

---

## Styling Best Practices

### When to Use Each Approach

**Inline Styles:**
```javascript
// ✅ User-controlled values
style={{
  backgroundColor: attributes.backgroundColor,
  padding: attributes.padding,
  fontSize: attributes.fontSize,
}}
```

**CSS Classes:**
```javascript
// ✅ Responsive, states, variations
className={classnames(
  'my-block',
  `my-block--${attributes.variation}`,
  {
    'is-active': attributes.isActive,
    'has-overlay': attributes.hasOverlay,
  }
)}
```

**CSS Custom Properties:**
```javascript
// ✅ Dynamic calculations, theme tokens
style={{
  '--columns': attributes.columns,
  '--gap': attributes.gap,
}}

// In CSS:
// grid-template-columns: repeat(var(--columns), 1fr);
// gap: var(--gap);
```

### Theme Spacing Tokens

**ALWAYS use WordPress spacing presets:**

```javascript
// ❌ BAD - Hardcoded
style={{
  paddingTop: '80px',
  paddingBottom: '80px'
}}

// ✅ GOOD - Theme tokens
style={{
  paddingTop: 'var(--wp--preset--spacing--xl)',
  paddingBottom: 'var(--wp--preset--spacing--xl)'
}}
```

**Available tokens:**
- `var(--wp--preset--spacing--20)` through `--80`
- `var(--wp--preset--color--{name})`
- `var(--wp--preset--font-size--{size})`

### Responsive Styles

```scss
// DesignSetGo breakpoints
$breakpoint-mobile: 768px;
$breakpoint-tablet: 1024px;

.my-block {
  // Desktop default
  grid-template-columns: repeat(4, 1fr);

  @media (max-width: $breakpoint-tablet) {
    // Tablet
    grid-template-columns: repeat(2, 1fr);
  }

  @media (max-width: $breakpoint-mobile) {
    // Mobile
    grid-template-columns: 1fr;
  }
}
```

---

## Accessibility (a11y)

### Non-Negotiables

**Every block MUST have:**
- [ ] WCAG 2.1 AA compliance (4.5:1 text contrast, 3:1 UI contrast)
- [ ] Full keyboard navigation (Tab, Enter, Escape, Arrows)
- [ ] ARIA labels for all custom controls
- [ ] Screen reader announcements for state changes
- [ ] Visible focus indicators
- [ ] Semantic HTML (proper heading hierarchy)
- [ ] Required alt text for images
- [ ] Color NOT the only visual indicator

### Color Contrast

```javascript
// Test with WebAIM Contrast Checker
// https://webaim.org/resources/contrastchecker/

// ✅ GOOD
Background: #2563eb (blue)
Text: #ffffff (white)
Ratio: 8.59:1 (AAA)

// ❌ BAD
Background: #93c5fd (light blue)
Text: #dbeafe (lighter blue)
Ratio: 1.89:1 (FAIL)
```

### Keyboard Navigation

**Interactive elements:**

```javascript
// Tabs block example
<button
  role="tab"
  aria-selected={isActive}
  aria-controls={`panel-${index}`}
  tabIndex={isActive ? 0 : -1}
  onClick={() => setActiveTab(index)}
  onKeyDown={handleKeyDown}
>
  {title}
</button>
```

**Keyboard shortcuts:**
- `Tab` / `Shift+Tab`: Navigate between elements
- `Enter` / `Space`: Activate button/link
- `Escape`: Close modal/panel
- `Arrow keys`: Navigate tabs/accordion

### ARIA Labels

```javascript
// Icon block example
<button
  aria-label={__('Select icon', 'designsetgo')}
  aria-expanded={isOpen}
  aria-controls="icon-picker-panel"
>
  <Icon icon={selectedIcon} />
</button>
```

### Screen Reader Announcements

```javascript
import { speak } from '@wordpress/a11y';

// After state change
setAttributes({ isActive: true });
speak(__('Feature activated', 'designsetgo'), 'polite');
```

**Politeness levels:**
- `assertive`: Urgent, interrupts
- `polite`: Wait for pause (default, use this)

---

## Performance

### Performance Budgets

| Metric | Target | Maximum | Action if Exceeded |
|--------|--------|---------|-------------------|
| Bundle size per block | < 10 KB | 15 KB | Lazy load |
| Editor JS (all blocks) | < 150 KB | 200 KB | Code split |
| Frontend JS (per block) | < 5 KB | 10 KB | Optimize or remove feature |
| CSS (per block) | < 3 KB | 5 KB | Remove unused styles |

### Optimization Techniques

**Code Splitting:**
```javascript
// Load heavy libraries only when needed
import(/* webpackChunkName: "countup" */ 'countup.js').then(({ CountUp }) => {
  // Use CountUp
});
```

**Tree Shaking:**
```javascript
// ✅ GOOD - Import only what you need
import { PanelBody, TextControl } from '@wordpress/components';

// ❌ BAD - Imports entire library
import * as components from '@wordpress/components';
```

**Lazy Loading:**
```javascript
// Load animations only on scroll
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      startAnimation();
      observer.disconnect();
    }
  });
});
```

### No jQuery

**DesignSetGo uses vanilla JavaScript only:**

```javascript
// ❌ NO jQuery (saves 90 KB)
jQuery('.block').addClass('active');

// ✅ Vanilla JS
document.querySelector('.block').classList.add('active');
```

---

## InnerBlocks Patterns

### Parent-Child Communication

**Use Block Context (Official Pattern):**

```javascript
// Parent block.json
{
  "providesContext": {
    "designsetgo/layoutType": "layoutType",
    "designsetgo/gap": "gap"
  }
}

// Child block.json
{
  "usesContext": [
    "designsetgo/layoutType",
    "designsetgo/gap"
  ]
}

// Child edit.js
export default function Edit({ context }) {
  const parentLayout = context['designsetgo/layoutType'];
  const parentGap = context['designsetgo/gap'];

  // Adjust child behavior based on parent
}
```

**Why Block Context:**
- No prop drilling
- Works across nesting levels
- Automatic reactivity
- Official WordPress pattern

### InnerBlocks Templates

```javascript
// Accordion block - auto-create 3 accordion items
const TEMPLATE = [
  ['designsetgo/accordion-item', { title: 'Item 1' }],
  ['designsetgo/accordion-item', { title: 'Item 2' }],
  ['designsetgo/accordion-item', { title: 'Item 3' }],
];

const innerBlocksProps = useInnerBlocksProps(
  { className: 'accordion' },
  {
    template: TEMPLATE,
    allowedBlocks: ['designsetgo/accordion-item'],
  }
);
```

### Template Lock

```javascript
// Lock template (no add/remove/reorder)
templateLock="all"

// Lock structure (no add/remove, but can reorder)
templateLock="insert"

// No lock (default)
templateLock={false}
```

---

## Anti-Patterns to Avoid

### ❌ Anti-Pattern: DOM Manipulation

```javascript
// ❌ NEVER DO THIS
useEffect(() => {
  const el = document.querySelector('.my-block');
  el.style.display = 'grid';
}, []);

// ✅ DO THIS
const blockProps = useBlockProps({
  style: { display: 'grid' }
});
```

### ❌ Anti-Pattern: Plain InnerBlocks

```javascript
// ❌ BREAKS LAYOUTS
<div className="inner">
  <InnerBlocks />
</div>

// ✅ CORRECT
const innerBlocksProps = useInnerBlocksProps({
  className: 'inner'
});
<div {...innerBlocksProps} />
```

### ❌ Anti-Pattern: Attributes for UI State

```javascript
// ❌ DON'T SAVE UI STATE
{
  "isPanelOpen": {
    "type": "boolean",
    "default": false
  }
}

// ✅ USE REACT STATE
const [isPanelOpen, setIsPanelOpen] = useState(false);
```

### ❌ Anti-Pattern: Edit/Save Mismatch

```javascript
// ❌ DIFFERENT MARKUP
// edit.js
<div className="wrapper">
  <div {...blockProps}>Content</div>
</div>

// save.js
<div {...blockProps}>Content</div>

// ✅ IDENTICAL MARKUP
// Both files must return EXACT same structure
```

---

## Security

### Input Validation (JavaScript)

```javascript
// ✅ Validate ALL user input
<URLInput
  value={url}
  onChange={(value) => {
    // Validate before saving
    if (value.match(/^https?:\/\//)) {
      setAttributes({ url: value });
    } else {
      // Show error or sanitize
      setAttributes({ url: '' });
    }
  }}
/>
```

### Output Escaping (PHP)

```php
// render.php (if using dynamic blocks)

// Text
<h2><?php echo esc_html( $attributes['title'] ); ?></h2>

// URL
<a href="<?php echo esc_url( $attributes['url'] ); ?>">
  <?php echo esc_html( $attributes['text'] ); ?>
</a>

// HTML (from RichText)
<div><?php echo wp_kses_post( $attributes['content'] ); ?></div>

// Attribute
<div data-id="<?php echo esc_attr( $attributes['id'] ); ?>">

// JavaScript
<script>
  const config = <?php echo wp_json_encode( $attributes['config'] ); ?>;
</script>
```

### Nonce Verification (AJAX)

```php
// If adding AJAX endpoints
add_action( 'wp_ajax_my_action', 'my_ajax_handler' );

function my_ajax_handler() {
  // Verify nonce
  check_ajax_referer( 'my_nonce_action', 'nonce' );

  // Verify capability
  if ( ! current_user_can( 'edit_posts' ) ) {
    wp_send_json_error( 'Unauthorized' );
  }

  // Process request
  wp_send_json_success( $data );
}
```

---

## Internationalization (i18n)

### Every User-Facing String

```javascript
import { __ } from '@wordpress/i18n';

// Simple translation
__( 'Click here', 'designsetgo' )

// With placeholder
sprintf( __( 'You have %d items', 'designsetgo' ), count )

// Plural
_n( '%d item', '%d items', count, 'designsetgo' )

// Context (same word, different meaning)
_x( 'Post', 'noun', 'designsetgo' )
_x( 'Post', 'verb', 'designsetgo' )
```

### Text Domain

**ALWAYS use `'designsetgo'`:**

```javascript
// ✅ CORRECT
__( 'Hello', 'designsetgo' )

// ❌ WRONG - Different text domain
__( 'Hello', 'my-plugin' )

// ❌ WRONG - No text domain
__( 'Hello' )
```

### Translator Comments

```javascript
/* translators: %s: user name */
sprintf( __( 'Welcome back, %s!', 'designsetgo' ), userName )
```

---

## Testing

### Unit Tests (Utilities)

```javascript
// utils/__tests__/formatNumber.test.js
import { formatNumber } from '../formatNumber';

describe( 'formatNumber', () => {
  it( 'formats with thousands separator', () => {
    expect( formatNumber( 1000 ) ).toBe( '1,000' );
  } );

  it( 'formats with decimals', () => {
    expect( formatNumber( 1234.56, { decimals: 2 } ) ).toBe( '1,234.56' );
  } );

  it( 'adds prefix', () => {
    expect( formatNumber( 100, { prefix: '$' } ) ).toBe( '$100' );
  } );
} );
```

### Component Tests

```javascript
// components/__tests__/LayoutPanel.test.js
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { LayoutPanel } from '../LayoutPanel';

describe( 'LayoutPanel', () => {
  it( 'renders layout controls', () => {
    render(
      <LayoutPanel
        layoutType="grid"
        gap="24px"
        setAttributes={jest.fn()}
      />
    );

    expect( screen.getByText( 'Layout' ) ).toBeInTheDocument();
    expect( screen.getByDisplayValue( '24px' ) ).toBeInTheDocument();
  } );

  it( 'calls setAttributes on change', async () => {
    const setAttributes = jest.fn();
    render(
      <LayoutPanel
        layoutType="grid"
        gap="24px"
        setAttributes={setAttributes}
      />
    );

    const input = screen.getByDisplayValue( '24px' );
    await userEvent.clear( input );
    await userEvent.type( input, '32px' );

    expect( setAttributes ).toHaveBeenCalledWith( { gap: '32px' } );
  } );
} );
```

### E2E Tests (Block Functionality)

```javascript
// e2e/container-block.spec.js
import { test, expect } from '@wordpress/e2e-test-utils-playwright';

test.describe( 'Container Block', () => {
  test( 'can be inserted', async ( { editor, page } ) => {
    await editor.insertBlock( { name: 'designsetgo/container' } );

    const block = page.locator( '[data-type="designsetgo/container"]' );
    await expect( block ).toBeVisible();
  } );

  test( 'can switch layout types', async ( { editor, page } ) => {
    await editor.insertBlock( { name: 'designsetgo/container' } );

    // Open settings
    await page.click( '[aria-label="Settings"]' );

    // Switch to grid
    await page.click( 'text=Grid' );

    // Verify grid is active
    await expect( page.locator( '.dsgo-container--grid' ) ).toBeVisible();
  } );
} );
```

---

## WordPress Coding Standards

### JavaScript (ESLint)

**DesignSetGo uses `@wordpress/eslint-plugin`:**

```json
// .eslintrc.json
{
  "extends": "@wordpress/eslint-plugin/recommended",
  "rules": {
    "no-console": "warn",
    "react-hooks/exhaustive-deps": "error"
  }
}
```

**Run linting:**
```bash
npm run lint:js
npm run lint:js:fix
```

### PHP (PHP_CodeSniffer)

**DesignSetGo uses WordPress Coding Standards:**

```bash
npx wp-scripts lint-php
```

### CSS (Stylelint)

```bash
npm run lint:css
npm run lint:css:fix
```

---

## Real-World Examples from DesignSetGo

### Container Block: The Right Way

**Before (Anti-patterns):**
- ❌ Used `useEffect` for styling (658 lines, monolithic)
- ❌ Plain `<InnerBlocks />` breaking layouts
- ❌ DOM manipulation with `querySelector`
- ❌ Styles inconsistent between editor/frontend

**After (Best practices):**
- ✅ Declarative styles with `useInnerBlocksProps` (349 lines)
- ✅ Refactored into 9 focused files
- ✅ Editor matches frontend exactly
- ✅ 8.5% bundle size reduction (-2 KB)
- ✅ No JavaScript needed for layouts

**Impact:**
- 47% reduction in main file size
- Instant style application (no race conditions)
- Better maintainability
- Progressive enhancement (works without JS)

### Counter Block: Refactoring Success

**Before:**
- 357 lines (monolithic, hard to test)

**After:**
- 54 lines index.js (registration)
- 154 lines edit.js (focused)
- 4 inspector panels (60-100 lines each)
- 2 utilities (pure functions)

**Impact:**
- 85% reduction in main file
- 100% testable utilities
- 33 hours/year saved (maintenance)

---

## Checklists

### Pre-Commit Checklist

- [ ] All user-facing strings wrapped in `__()`
- [ ] Edit/save markup identical
- [ ] No `useEffect` for styling
- [ ] Using `useInnerBlocksProps` (not plain InnerBlocks)
- [ ] No hardcoded breakpoints (use CSS variables)
- [ ] Accessibility tested (keyboard + screen reader)
- [ ] Linting passes (`npm run lint`)
- [ ] Build succeeds (`npm run build`)

### Block Launch Checklist

- [ ] Block example provided in block.json
- [ ] Keyboard navigation works
- [ ] WCAG AA contrast (4.5:1 text, 3:1 UI)
- [ ] FSE compatibility (works in Site Editor)
- [ ] Pattern created for block inserter
- [ ] Documentation written (wiki)
- [ ] E2E tests added
- [ ] No console errors/warnings

---

## Resources

### Official WordPress

- [Block Editor Handbook](https://developer.wordpress.org/block-editor/)
- [useBlockProps](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-block-editor/#useblockprops)
- [useInnerBlocksProps](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-block-editor/#useinnerblocksprops)
- [Block Supports](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-supports/)

### Community

- [WordPress StackExchange](https://wordpress.stackexchange.com/)
- [Gutenberg GitHub](https://github.com/WordPress/gutenberg)

### DesignSetGo

- [Development Guide](Development-Guide) - Setup, workflows
- [Architecture Guide](Architecture-Guide) - Plugin structure
- [Testing Guide](Testing-Guide) - Unit, E2E tests
- [Refactoring Guide](Refactoring-Guide) - Code maintainability

---

[← Development Guide](Development-Guide) | [Home](Home) | [Architecture Guide →](Architecture-Guide)
