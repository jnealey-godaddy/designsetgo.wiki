# Architecture Guide

Complete overview of DesignSetGo plugin architecture, design decisions, and implementation patterns.

**For:** Developers and contributors
**Version:** 1.0 (Current Architecture)

---

## Table of Contents

1. [Overview](#overview)
2. [Architectural Decisions](#architectural-decisions)
3. [Plugin Structure](#plugin-structure)
4. [Block Architecture](#block-architecture)
5. [Asset Loading](#asset-loading)
6. [Block Patterns](#block-patterns)
7. [PHP Architecture](#php-architecture)
8. [Data Flow](#data-flow)

---

## Overview

### Design Philosophy

DesignSetGo follows these core principles:

1. **WordPress-Native** - Use core patterns, not custom solutions
2. **Custom Blocks First** - For unique, complex functionality
3. **FSE-Compatible** - Full Site Editing support on all blocks
4. **Progressive Enhancement** - Works without JavaScript where possible
5. **Performance-Conscious** - Strict bundle size budgets
6. **Accessibility-First** - WCAG 2.1 AA minimum

### High-Level Architecture

```
Plugin Entry (designsetgo.php)
        ↓
Main Plugin Class (includes/class-plugin.php)
        ↓
├── Assets Loader (includes/assets/class-loader.php)
│   ├── Editor Assets (build/index.js, build/index.css)
│   └── Frontend Assets (build/style-index.css, block frontends)
│
├── Blocks Loader (includes/blocks/class-loader.php)
│   ├── Register blocks via block.json
│   └── Modify block supports (PHP filters)
│
├── Patterns Loader (includes/patterns/class-loader.php)
│   └── Register block patterns
│
└── Admin (includes/admin/)
    └── Global styles, settings
```

---

## Architectural Decisions

### Custom Blocks vs Extensions

**Decision:** Use **custom blocks** for DesignSetGo's unique functionality.

**Why Custom Blocks:**

| Reason | Impact |
|--------|--------|
| **Unique Functionality** | Tabs, Accordion, Counter, Timeline - no core equivalents |
| **Complex State** | React state management, parent-child communication |
| **Rendering Control** | Video backgrounds, animations, dynamic layouts |
| **Stability** | Won't break with WordPress core updates |
| **User Experience** | Clear, purpose-built interfaces |

**When We Use Extensions:**

**Only for simple enhancements** to core blocks (≤3 controls, pure CSS):
- Group block enhancements (clickable, overlay)
- Future: Button hover effects, Image lightbox

**Decision Matrix:**

```
Need unique functionality? (tabs, accordion, stats)
├─ YES → Custom Block
└─ NO → Check complexity
    ├─ Needs >3 controls? → Custom Block
    ├─ Needs video/complex state? → Custom Block
    ├─ Needs ≤3 controls + pure CSS? → Extension
    └─ When in doubt → Custom Block
```

**Historical Note:** Earlier in development, we attempted an extension-focused approach (EXTENSION-VS-CUSTOM-BLOCKS.md, BLOCK-EXTENSION-STRATEGY.md). We found that DesignSetGo's features were too unique and complex for extensions. Custom blocks provide better UX, stability, and maintainability for our use case.

### Current Block Inventory

**Custom Blocks (7):**
1. **Container** - Advanced layouts (stack, grid, flex), video backgrounds
2. **Tabs** - Horizontal/vertical tabs, deep linking, mobile modes
3. **Accordion** - Collapsible panels, single/multiple open modes
4. **Counter** - Animated statistics with CountUp.js
5. **Icon** - 500+ icon library, scalable SVGs
6. **Progress Bar** - Animated horizontal bars, scroll triggers
7. **Pill** - Inline badges/tags with tight wrapping

**Extensions (1):**
1. **Group Enhancements** - Clickable groups, dark overlays

### No jQuery

**Decision:** Use vanilla JavaScript only.

**Why:**
- jQuery = 90 KB (uncompressed)
- Modern browsers support all needed APIs
- Better performance
- Smaller bundles

**Pattern:**
```javascript
// ❌ NO jQuery
jQuery('.block').addClass('active');

// ✅ Vanilla JS
document.querySelector('.block').classList.add('active');
```

### Declarative Styling (No useEffect)

**Decision:** Calculate styles declaratively, never with DOM manipulation.

**Why:**
- Reliable (no race conditions, timing issues)
- WordPress-native (matches core patterns)
- Better performance (no DOM queries)
- Editor/frontend parity

**Pattern:**
```javascript
// ❌ WRONG
useEffect(() => {
  document.querySelector('.block').style.display = 'grid';
}, []);

// ✅ CORRECT
const blockProps = useBlockProps({
  style: { display: 'grid' }
});
```

**Impact:** Container block refactoring achieved:
- 47% file size reduction
- 8.5% bundle size reduction
- Instant style application (no delays)
- Perfect editor/frontend matching

### FSE (Full Site Editing) Support

**Decision:** All blocks support FSE.

**Why:**
- Required for modern themes (Twenty Twenty-Five)
- Global styles customization
- Pattern library integration
- Site Editor compatibility

**Implementation:**
```json
{
  "supports": {
    "anchor": true,
    "align": ["wide", "full"],
    "spacing": { "margin": true, "padding": true },
    "color": { "background": true, "text": true },
    "typography": { "fontSize": true },
    "__experimentalBorder": { "radius": true }
  }
}
```

---

## Plugin Structure

### Directory Organization

```
designsetgo/
│
├── PHP (Server-side)
│   ├── designsetgo.php                # Plugin entry point
│   └── includes/
│       ├── class-plugin.php           # Main orchestrator
│       ├── assets/class-loader.php    # Asset enqueuing
│       ├── blocks/class-loader.php    # Block registration
│       ├── patterns/class-loader.php  # Pattern registration
│       └── admin/                     # Admin functionality
│
├── JavaScript (Client-side)
│   └── src/
│       ├── index.js                   # Main entry, imports all blocks
│       ├── blocks/                    # Custom blocks
│       │   ├── container/
│       │   ├── tabs/
│       │   ├── accordion/
│       │   ├── counter/
│       │   ├── icon/
│       │   ├── progress-bar/
│       │   └── pill/
│       ├── extensions/                # Block extensions (filters)
│       │   └── group-enhancements/
│       ├── styles/                    # Global styles
│       │   ├── editor.scss           # Editor-only
│       │   └── style.scss            # Frontend + editor
│       └── utils/                     # Shared utilities
│
├── Compiled Output
│   └── build/
│       ├── index.js                   # All blocks (editor)
│       ├── index.css                  # Editor styles
│       ├── style-index.css            # Frontend styles
│       └── blocks/                    # Individual block assets
│
└── Patterns
    └── patterns/                      # Block pattern PHP files
        ├── hero/
        ├── features/
        └── cta/
```

### File Naming Conventions

**PHP:**
- `class-*.php` - PHP classes
- `*.php` - Template files, pattern files

**JavaScript:**
- `index.js` - Block registration, main entry
- `edit.js` - Edit component
- `save.js` - Save component
- `frontend.js` - Frontend interactivity
- `*.Panel.js` - Inspector panels (LayoutPanel, StylePanel)

**Styles:**
- `style.scss` - Frontend + editor styles
- `editor.scss` - Editor-only styles
- `_variables.scss` - SCSS variables (partials)

---

## Block Architecture

### Standard Block Structure

```
src/blocks/{block-name}/
│
├── index.js (40-60 lines)
│   ├── Import edit, save, metadata
│   ├── Import styles
│   └── registerBlockType() call
│
├── edit.js (100-150 lines)
│   ├── Component imports
│   ├── Attribute destructuring
│   ├── Calculate styles (declarative)
│   ├── useBlockProps + useInnerBlocksProps
│   ├── InspectorControls (settings sidebar)
│   ├── BlockControls (toolbar)
│   └── Return JSX
│
├── save.js (50-100 lines)
│   ├── Calculate SAME styles as edit.js
│   ├── useBlockProps.save() + useInnerBlocksProps.save()
│   └── Return EXACT same markup as edit.js
│
├── block.json
│   ├── Block metadata (name, title, description)
│   ├── Attributes (typed, with defaults)
│   ├── Supports (FSE, spacing, color, etc.)
│   ├── Example (for pattern library)
│   └── Scripts/styles paths
│
├── components/
│   └── inspector/
│       ├── LayoutPanel.js (60-150 lines)
│       ├── StylePanel.js (60-150 lines)
│       └── AdvancedPanel.js (60-150 lines)
│
├── utils/
│   ├── style-calculator.js (pure functions)
│   └── formatters.js (pure functions)
│
├── editor.scss
│   └── Editor-only styles (.is-selected, indicators)
│
├── style.scss
│   └── Frontend + editor styles
│
└── frontend.js (optional)
    └── Frontend interactivity (animations, events)
```

### File Size Limits

| File | Target | Maximum | Action if Exceeded |
|------|--------|---------|-------------------|
| index.js | 40-60 lines | 80 lines | Split registration logic |
| edit.js | 100-150 lines | 200 lines | Extract panels/utils |
| save.js | 50-100 lines | 150 lines | Extract utilities |
| Panels | 60-150 lines | 200 lines | Split into smaller panels |
| Utils | 60-120 lines | 200 lines | Split by responsibility |
| **ANY file** | **<300 lines** | **300 lines** | **REFACTOR** |

**See:** [Refactoring Guide](Refactoring-Guide) for refactoring patterns.

### Block Registration Pattern

```javascript
// src/blocks/container/index.js

import { registerBlockType } from '@wordpress/blocks';

// Import components
import edit from './edit';
import save from './save';
import metadata from './block.json';

// Import styles (webpack handles compilation)
import './editor.scss';
import './style.scss';

// Import frontend JS (if needed)
import './frontend';

// Register block
registerBlockType(metadata.name, {
  ...metadata,
  icon: {
    src: (/* SVG */),
    foreground: '#2563eb',
  },
  edit,
  save,
});
```

### Edit Component Pattern

```javascript
// src/blocks/container/edit.js

import { useBlockProps, useInnerBlocksProps, InspectorControls } from '@wordpress/block-editor';
import { LayoutPanel } from './components/inspector/LayoutPanel';
import { calculateInnerStyles } from './utils/style-calculator';

export default function ContainerEdit({ attributes, setAttributes }) {
  const { layoutType, gridColumns, gap } = attributes;

  // ========================================
  // 1. Calculate styles DECLARATIVELY
  // ========================================
  const innerStyles = calculateInnerStyles(attributes);

  // ========================================
  // 2. Get block props
  // ========================================
  const blockProps = useBlockProps({
    className: 'dsgo-container',
  });

  const innerBlocksProps = useInnerBlocksProps(
    {
      className: 'dsgo-container__inner',
      style: innerStyles,
    },
    {
      orientation: layoutType === 'flex' ? 'horizontal' : undefined,
    }
  );

  // ========================================
  // 3. Return JSX
  // ========================================
  return (
    <>
      <InspectorControls>
        <LayoutPanel
          layoutType={layoutType}
          gridColumns={gridColumns}
          gap={gap}
          setAttributes={setAttributes}
        />
      </InspectorControls>

      <div {...blockProps}>
        <div {...innerBlocksProps} />
      </div>
    </>
  );
}
```

### Save Component Pattern

```javascript
// src/blocks/container/save.js

import { useBlockProps, useInnerBlocksProps } from '@wordpress/block-editor';
import { calculateInnerStyles } from './utils/style-calculator';

export default function ContainerSave({ attributes }) {
  // ========================================
  // 1. Calculate SAME styles as edit.js
  // ========================================
  const innerStyles = calculateInnerStyles(attributes);

  // ========================================
  // 2. Use .save() variants
  // ========================================
  const blockProps = useBlockProps.save({
    className: 'dsgo-container',
  });

  const innerBlocksProps = useInnerBlocksProps.save({
    className: 'dsgo-container__inner',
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

### Parent-Child Blocks

**Pattern:** Use Block Context for parent-child communication.

```javascript
// Parent: Counter Group block.json
{
  "providesContext": {
    "designsetgo/columns": "columns",
    "designsetgo/animationDuration": "animationDuration"
  }
}

// Child: Counter block.json
{
  "parent": ["designsetgo/counter-group"],
  "usesContext": [
    "designsetgo/columns",
    "designsetgo/animationDuration"
  ]
}

// Child: Counter edit.js
export default function CounterEdit({ context }) {
  const parentColumns = context['designsetgo/columns'];
  const parentDuration = context['designsetgo/animationDuration'];

  // Use parent values to adjust child behavior
}
```

**Examples in DesignSetGo:**
- Counter Group → Counter
- Accordion → Accordion Item
- Tabs → Tab Panel

---

## Asset Loading

### Asset Loading Flow

```
1. User loads editor/frontend
        ↓
2. WordPress fires hooks (enqueue_block_assets, enqueue_block_editor_assets)
        ↓
3. includes/assets/class-loader.php
        ↓
4. Loads build/index.asset.php (generated by @wordpress/scripts)
        ↓
5. Enqueues assets with correct dependencies
        ↓
6. Browser loads:
   - Editor: build/index.js + build/index.css
   - Frontend: build/style-index.css + block-specific frontends
```

### PHP Asset Loader

```php
// includes/assets/class-loader.php

class Loader {
  public function __construct() {
    add_action( 'enqueue_block_assets', array( $this, 'enqueue_frontend_assets' ) );
    add_action( 'enqueue_block_editor_assets', array( $this, 'enqueue_editor_assets' ) );
  }

  public function enqueue_editor_assets() {
    $asset_file = include plugin_dir_path( __DIR__ ) . '../build/index.asset.php';

    wp_enqueue_script(
      'designsetgo-editor',
      plugins_url( 'build/index.js', dirname( __DIR__ ) ),
      $asset_file['dependencies'], // Auto-generated WordPress dependencies
      $asset_file['version'],
      true
    );

    wp_enqueue_style(
      'designsetgo-editor',
      plugins_url( 'build/index.css', dirname( __DIR__ ) ),
      array(),
      $asset_file['version']
    );
  }

  public function enqueue_frontend_assets() {
    wp_enqueue_style(
      'designsetgo-frontend',
      plugins_url( 'build/style-index.css', dirname( __DIR__ ) ),
      array(),
      DESIGNSETGO_VERSION
    );
  }
}
```

### Generated Asset File

```php
// build/index.asset.php (auto-generated by webpack)

return array(
  'dependencies' => array(
    'wp-block-editor',
    'wp-blocks',
    'wp-components',
    'wp-data',
    'wp-element',
    'wp-i18n',
  ),
  'version' => '1a2b3c4d5e6f',
);
```

**Benefit:** WordPress automatically handles dependency management.

### Frontend JavaScript Loading

**Pattern:** Load frontend JS only for blocks that need it.

```php
// includes/blocks/class-loader.php

public function register_blocks() {
  // Container block with frontend JS
  register_block_type(
    plugin_dir_path( __DIR__ ) . '../build/blocks/container',
    array(
      'render_callback' => null, // Static block
    )
  );
}
```

**Webpack automatically:**
- Detects frontend.js files
- Compiles to build/blocks/{name}/frontend.js
- WordPress loads via block.json `viewScript` property

---

## Block Patterns

### Pattern Structure

```php
// patterns/hero/container-hero.php

<?php
/**
 * Title: Hero Section with Container
 * Slug: designsetgo/hero/container-hero
 * Categories: dsgo-hero
 * Description: Full-width hero section with video background
 * Keywords: hero, header, banner, video
 */

return array(
  'title'      => __( 'Hero Section with Container', 'designsetgo' ),
  'categories' => array( 'dsgo-hero' ),
  'keywords'   => array( 'hero', 'header', 'banner' ),
  'content'    => '<!-- wp:designsetgo/container {"layoutType":"stack",...} -->
    <div class="wp-block-designsetgo-container">
      <!-- Inner blocks -->
    </div>
  <!-- /wp:designsetgo/container -->',
);
```

### Pattern Registration

```php
// includes/patterns/class-loader.php

class Loader {
  public function __construct() {
    add_action( 'init', array( $this, 'register_pattern_categories' ) );
    add_action( 'init', array( $this, 'register_patterns' ) );
  }

  public function register_pattern_categories() {
    register_block_pattern_category(
      'dsgo-hero',
      array( 'label' => __( 'DesignSetGo - Hero', 'designsetgo' ) )
    );
  }

  public function register_patterns() {
    $patterns = glob( plugin_dir_path( __DIR__ ) . '../patterns/**/*.php' );

    foreach ( $patterns as $pattern_file ) {
      $pattern = include $pattern_file;
      register_block_pattern( $pattern['slug'], $pattern );
    }
  }
}
```

**Pattern Directory:**
```
patterns/
├── hero/
│   ├── container-hero.php
│   └── tabs-hero.php
├── features/
│   └── three-column-grid.php
└── cta/
    └── centered-cta.php
```

---

## PHP Architecture

### Class Structure

```
includes/
├── class-plugin.php              # Main orchestrator
├── assets/
│   └── class-loader.php          # Asset enqueuing
├── blocks/
│   └── class-loader.php          # Block registration
├── patterns/
│   └── class-loader.php          # Pattern registration
└── admin/
    └── class-global-styles.php   # Global styles, settings
```

### Main Plugin Class

```php
// includes/class-plugin.php

namespace DesignSetGo;

class Plugin {
  private static $instance = null;

  public static function instance() {
    if ( null === self::$instance ) {
      self::$instance = new self();
    }
    return self::$instance;
  }

  private function __construct() {
    $this->load_dependencies();
    $this->init_hooks();
  }

  private function load_dependencies() {
    require_once plugin_dir_path( __FILE__ ) . 'assets/class-loader.php';
    require_once plugin_dir_path( __FILE__ ) . 'blocks/class-loader.php';
    require_once plugin_dir_path( __FILE__ ) . 'patterns/class-loader.php';
  }

  private function init_hooks() {
    add_action( 'init', array( $this, 'init' ) );
  }

  public function init() {
    // Load text domain
    load_plugin_textdomain( 'designsetgo', false, dirname( plugin_basename( __FILE__ ) ) . '/languages' );

    // Initialize loaders
    new Assets\Loader();
    new Blocks\Loader();
    new Patterns\Loader();
  }
}
```

### Autoloading

**Pattern:** Use WordPress naming conventions (no PSR-4).

```php
// Class file: includes/blocks/class-loader.php
// Class name: DesignSetGo\Blocks\Loader

namespace DesignSetGo\Blocks;

class Loader {
  // Implementation
}
```

**Require manually:**
```php
require_once plugin_dir_path( __FILE__ ) . 'blocks/class-loader.php';
```

---

## Data Flow

### Editor Data Flow

```
1. User opens editor
        ↓
2. WordPress loads block editor
        ↓
3. enqueue_block_editor_assets hook fires
        ↓
4. includes/assets/class-loader.php enqueues build/index.js
        ↓
5. build/index.js loads all blocks via src/index.js
        ↓
6. Each block registers via registerBlockType()
        ↓
7. User inserts block
        ↓
8. WordPress calls Edit component (edit.js)
        ↓
9. Edit component renders with useBlockProps + useInnerBlocksProps
        ↓
10. User changes settings
        ↓
11. setAttributes() updates block attributes
        ↓
12. React re-renders component with new attributes
        ↓
13. User saves post
        ↓
14. WordPress calls Save component (save.js)
        ↓
15. Save component returns HTML (saved to database)
```

### Frontend Data Flow

```
1. User visits frontend
        ↓
2. WordPress renders post content
        ↓
3. Block HTML loaded from database
        ↓
4. enqueue_block_assets hook fires
        ↓
5. includes/assets/class-loader.php enqueues build/style-index.css
        ↓
6. If block has frontend.js:
        ↓
7. WordPress enqueues build/blocks/{name}/frontend.js
        ↓
8. Frontend JS initializes (animations, interactivity)
        ↓
9. Page renders with styled, interactive blocks
```

---

## Performance Considerations

### Bundle Sizes

**Current (as of v1.0):**
- Editor JS: ~180 KB (all 7 blocks)
- Editor CSS: ~12 KB
- Frontend CSS: ~8 KB
- Per-block frontend JS: 3-5 KB

**Budgets:**
- Editor JS: <200 KB
- Frontend CSS: <10 KB
- Per-block frontend JS: <10 KB

### Optimization Strategies

**Code Splitting:**
```javascript
// Load heavy library only when needed
import(/* webpackChunkName: "countup" */ 'countup.js').then(({ CountUp }) => {
  // Use CountUp
});
```

**Tree Shaking:**
```javascript
// ✅ GOOD - Only imports needed components
import { PanelBody, TextControl } from '@wordpress/components';

// ❌ BAD - Imports entire library
import * as components from '@wordpress/components';
```

**Lazy Loading:**
```javascript
// Load animations only when block scrolls into view
const observer = new IntersectionObserver((entries) => {
  if (entries[0].isIntersecting) {
    startAnimation();
    observer.disconnect();
  }
});
```

---

## Security

### Input Validation

```javascript
// Always validate user input before saving
<URLInput
  value={url}
  onChange={(value) => {
    if (value.match(/^https?:\/\//)) {
      setAttributes({ url: value });
    }
  }}
/>
```

### Output Escaping

```php
// Always escape output in render callbacks
<h2><?php echo esc_html( $attributes['title'] ); ?></h2>
<a href="<?php echo esc_url( $attributes['url'] ); ?>">
  <?php echo esc_html( $attributes['text'] ); ?>
</a>
<div><?php echo wp_kses_post( $attributes['content'] ); ?></div>
```

**See:** [Security section in Best Practices](Best-Practices#security)

---

## Resources

### Internal Documentation

- **[Best Practices](Best-Practices)** - WordPress block development standards
- **[Development Guide](Development-Guide)** - Setup, workflows, commands
- **[Testing Guide](Testing-Guide)** - Unit, E2E, accessibility testing
- **[Refactoring Guide](Refactoring-Guide)** - Code maintainability patterns

### External Resources

- [WordPress Block Editor Handbook](https://developer.wordpress.org/block-editor/)
- [Block API Reference](https://developer.wordpress.org/block-editor/reference-guides/block-api/)
- [@wordpress/scripts](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-scripts/)

---

[← Best Practices](Best-Practices) | [Home](Home) | [Testing Guide →](Testing-Guide)
