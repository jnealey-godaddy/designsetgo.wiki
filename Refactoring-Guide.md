# Refactoring Guide

Practical guide to maintaining code health by refactoring large files into focused, testable components.

**For:** Developers
**Rule:** No file >300 lines

---

## Table of Contents

1. [Why Refactor?](#why-refactor)
2. [The 300-Line Rule](#the-300-line-rule)
3. [Refactoring Process](#refactoring-process)
4. [Standard Block Structure](#standard-block-structure)
5. [Extraction Patterns](#extraction-patterns)
6. [Real-World Examples](#real-world-examples)
7. [Refactoring Checklist](#refactoring-checklist)

---

## Why Refactor?

### The Problem

**Large files (>300 lines) cause:**
- Hard to navigate (excessive scrolling)
- Difficult to test (many dependencies)
- Slow code reviews (>20 minutes)
- High cognitive load (context switching)
- Merge conflicts (many developers editing same file)

### The Solution

**Refactor into focused files:**
- Easy to understand (<200 lines)
- Simple to test (pure functions, focused components)
- Fast code reviews (<10 minutes)
- Low cognitive load (single responsibility)
- Fewer merge conflicts (isolated changes)

### ROI (Return on Investment)

**From DesignSetGo refactoring:**

| Block | Time Invested | Annual Time Saved | ROI |
|-------|---------------|-------------------|-----|
| Container | 2 hours | 76 hours/year | **3,700%** |
| Counter | 1.5 hours | 33 hours/year | **2,100%** |
| Icon | 1.5 hours | 31 hours/year | **2,000%** |
| **Total** | **5 hours** | **140 hours/year** | **2,700%** |

**Translation:** 5 hours invested = 140 hours/year saved = **$7,000+ value** (at $50/hr).

---

## The 300-Line Rule

### Hard Limit

**No single file should exceed 300 lines** (excluding pure data files like icon libraries).

**When a file hits 300 lines:**
1. **STOP adding features**
2. **Refactor immediately**
3. **Don't defer** ("we'll refactor later" = never)

### File Size Targets

| File Type | Target | Maximum | Action if Exceeded |
|-----------|--------|---------|-------------------|
| `index.js` (registration) | 40-60 lines | 80 lines | Split logic |
| `edit.js` (edit component) | 100-150 lines | 200 lines | Extract panels/utils |
| `save.js` (save component) | 50-100 lines | 150 lines | Extract utilities |
| Inspector panels | 60-150 lines | 200 lines | Split into smaller panels |
| Utilities | 60-120 lines | 200 lines | Split by responsibility |
| **ANY FILE** | **<250 lines** | **300 lines** | **REFACTOR NOW** |

### Monitoring File Sizes

```bash
# Find large files
find src/blocks -name "*.js" -exec wc -l {} + | sort -rn | head -10

# Check specific block
wc -l src/blocks/container/*.js

# Alert if any file >300 lines
find src/blocks -name "*.js" | while read file; do
  lines=$(wc -l < "$file")
  if [ $lines -gt 300 ]; then
    echo "⚠️  $file: $lines lines (REFACTOR NOW)"
  fi
done
```

---

## Refactoring Process

### Step-by-Step Guide

#### Step 1: Analyze and Backup

```bash
# 1. Check file size
wc -l src/blocks/container/edit.js
# Output: 658 src/blocks/container/edit.js

# 2. Create backup
cp src/blocks/container/edit.js src/blocks/container/edit.js.backup

# 3. Analyze structure
# - Count imports
# - Identify PanelBody components
# - Find pure functions
# - Note complex logic
```

#### Step 2: Extract Pure Utilities First

**Why first:** Pure functions are easiest to extract and test.

```javascript
// BEFORE: Inline in edit.js
const innerStyles = {
  position: 'relative',
  zIndex: 2,
};

if (layoutType === 'grid') {
  innerStyles.display = 'grid';
  innerStyles.gridTemplateColumns = `repeat(${gridColumns}, 1fr)`;
  innerStyles.gap = gap;
} else if (layoutType === 'flex') {
  innerStyles.display = 'flex';
  innerStyles.flexDirection = 'row';
  innerStyles.gap = gap;
}

if (constrainWidth) {
  innerStyles.maxWidth = contentWidth;
  innerStyles.marginLeft = 'auto';
  innerStyles.marginRight = 'auto';
}
```

```javascript
// AFTER: Extract to utils/style-calculator.js

/**
 * Calculate container inner styles
 * Pure function - 100% testable
 *
 * @param {Object} attributes - Block attributes
 * @return {Object} Inline styles object
 */
export const calculateInnerStyles = (attributes) => {
  const { layoutType, constrainWidth, contentWidth, gridColumns, gap } = attributes;

  const styles = {
    position: 'relative',
    zIndex: 2,
  };

  if (layoutType === 'grid') {
    styles.display = 'grid';
    styles.gridTemplateColumns = `repeat(${gridColumns}, 1fr)`;
    styles.gap = gap;
  } else if (layoutType === 'flex') {
    styles.display = 'flex';
    styles.flexDirection = 'row';
    styles.flexWrap = 'wrap';
    styles.gap = gap;
  } else {
    // Stack
    styles.display = 'flex';
    styles.flexDirection = 'column';
    styles.gap = gap;
  }

  if (constrainWidth) {
    styles.maxWidth = contentWidth;
    styles.marginLeft = 'auto';
    styles.marginRight = 'auto';
  }

  return styles;
};
```

**Create directory:**
```bash
mkdir -p src/blocks/container/utils
touch src/blocks/container/utils/style-calculator.js
```

#### Step 3: Extract Inspector Panels

**Create one file per PanelBody component.**

```javascript
// BEFORE: Inline PanelBody in edit.js (100+ lines)
<PanelBody title={__('Layout', 'designsetgo')} initialOpen={true}>
  <ToggleGroupControl
    label={__('Layout Type', 'designsetgo')}
    value={layoutType}
    onChange={(value) => setAttributes({ layoutType: value })}
    isBlock
  >
    <ToggleGroupControlOption value="stack" label="Stack" />
    <ToggleGroupControlOption value="grid" label="Grid" />
    <ToggleGroupControlOption value="flex" label="Flex" />
  </ToggleGroupControl>

  <TextControl
    label={__('Gap', 'designsetgo')}
    value={gap}
    onChange={(value) => setAttributes({ gap: value })}
    help={__('Space between items (e.g., 24px, 1.5rem)', 'designsetgo')}
  />
</PanelBody>
```

```javascript
// AFTER: Extract to components/inspector/LayoutPanel.js

import { __ } from '@wordpress/i18n';
import { PanelBody, ToggleGroupControl, ToggleGroupControlOption, TextControl } from '@wordpress/components';

/**
 * Layout Panel - Controls for layout type and gap
 *
 * @param {Object} props - Component props
 * @param {string} props.layoutType - Current layout type
 * @param {string} props.gap - Gap between items
 * @param {Function} props.setAttributes - Function to update attributes
 */
export const LayoutPanel = ({ layoutType, gap, setAttributes }) => {
  return (
    <PanelBody title={__('Layout', 'designsetgo')} initialOpen={true}>
      <ToggleGroupControl
        label={__('Layout Type', 'designsetgo')}
        value={layoutType}
        onChange={(value) => setAttributes({ layoutType: value })}
        isBlock
      >
        <ToggleGroupControlOption value="stack" label={__('Stack', 'designsetgo')} />
        <ToggleGroupControlOption value="grid" label={__('Grid', 'designsetgo')} />
        <ToggleGroupControlOption value="flex" label={__('Flex', 'designsetgo')} />
      </ToggleGroupControl>

      <TextControl
        label={__('Gap', 'designsetgo')}
        value={gap}
        onChange={(value) => setAttributes({ gap: value })}
        help={__('Space between items (e.g., 24px, 1.5rem)', 'designsetgo')}
      />
    </PanelBody>
  );
};
```

**Create directory:**
```bash
mkdir -p src/blocks/container/components/inspector
touch src/blocks/container/components/inspector/LayoutPanel.js
```

#### Step 4: Create Focused edit.js

**Move edit logic from index.js to new edit.js file.**

```javascript
// src/blocks/container/edit.js (AFTER refactoring)

import { useBlockProps, useInnerBlocksProps, InspectorControls } from '@wordpress/block-editor';

// Import extracted panels
import { LayoutPanel } from './components/inspector/LayoutPanel';
import { GridPanel } from './components/inspector/GridPanel';
import { ContentWidthPanel } from './components/inspector/ContentWidthPanel';

// Import extracted utilities
import { calculateInnerStyles } from './utils/style-calculator';

export default function ContainerEdit({ attributes, setAttributes }) {
  const {
    layoutType,
    gridColumns,
    desktopColumns,
    tabletColumns,
    mobileColumns,
    gap,
    constrainWidth,
    contentWidth,
  } = attributes;

  // ========================================
  // Calculate styles using extracted utility
  // ========================================
  const innerStyles = calculateInnerStyles(attributes);

  // ========================================
  // Get block props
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
  // Render
  // ========================================
  return (
    <>
      <InspectorControls>
        <LayoutPanel
          layoutType={layoutType}
          gap={gap}
          setAttributes={setAttributes}
        />

        {layoutType === 'grid' && (
          <GridPanel
            desktopColumns={desktopColumns}
            tabletColumns={tabletColumns}
            mobileColumns={mobileColumns}
            setAttributes={setAttributes}
          />
        )}

        <ContentWidthPanel
          constrainWidth={constrainWidth}
          contentWidth={contentWidth}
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

**Result:** 349 lines → Clean, focused, testable.

#### Step 5: Update index.js to Registration-Only

```javascript
// src/blocks/container/index.js (AFTER refactoring)

import { registerBlockType } from '@wordpress/blocks';

// Import components
import edit from './edit';
import save from './save';
import metadata from './block.json';

// Import styles
import './editor.scss';
import './style.scss';

// Import frontend JS
import './frontend';

/**
 * Register Container Block
 */
registerBlockType(metadata.name, {
  ...metadata,
  icon: {
    src: (/* SVG icon */),
    foreground: '#2563eb',
  },
  edit,
  save,
});
```

**Result:** 40-60 lines, registration only.

#### Step 6: Build and Test

```bash
# 1. Build
npm run build

# 2. Check bundle sizes
ls -lh build/index.js build/style-index.css

# 3. Test in wp-env
npx wp-env start

# 4. Verify:
# - Block loads without errors
# - All controls work
# - Styles apply correctly
# - Frontend matches editor
# - No validation errors
# - Bundle size increase <5%
```

#### Step 7: Cleanup and Commit

```bash
# Remove backup if successful
rm src/blocks/container/edit.js.backup

# Commit
git add src/blocks/container/
git commit -m "refactor: Extract Container block panels and utilities

- edit.js: 658 → 349 lines (-47%)
- Created 7 inspector panel components
- Created 1 utility (style-calculator.js)
- 100% backward compatible, no breaking changes
- Bundle size: +2 KB (+1.7% - acceptable)"
```

---

## Standard Block Structure

### Before Refactoring (Monolithic)

```
src/blocks/container/
├── index.js (680 lines) ← EVERYTHING in one file!
│   ├── Imports
│   ├── Style calculations
│   ├── 11 PanelBody components
│   ├── Toolbar controls
│   ├── Render JSX
│   └── registerBlockType()
└── save.js (128 lines)
```

**Problems:**
- Hard to navigate (excessive scrolling)
- Difficult to test (no separation)
- Slow code reviews
- High merge conflict risk

### After Refactoring (Modular)

```
src/blocks/container/
├── index.js (40-60 lines)          # Registration only
├── edit.js (100-150 lines)         # Focused edit component
├── save.js (50-100 lines)          # Save component
├── block.json                      # Block metadata
├── editor.scss                     # Editor-only styles
├── style.scss                      # Frontend styles
├── frontend.js                     # Frontend interactivity
├── components/
│   └── inspector/                   # One file per panel
│       ├── LayoutPanel.js (60-150 lines)
│       ├── GridPanel.js (60-150 lines)
│       ├── StylePanel.js (60-150 lines)
│       └── AdvancedPanel.js (60-150 lines)
└── utils/                           # Pure utility functions
    ├── style-calculator.js (60-120 lines)
    └── formatters.js (60-100 lines)
```

**Benefits:**
- Easy to navigate (find file by name)
- Simple to test (isolated functions)
- Fast code reviews (review one panel at a time)
- Low merge conflict risk (changes isolated)

---

## Extraction Patterns

### Pattern 1: Pure Utility Functions

**Extract when:** Logic doesn't depend on React/WordPress.

```javascript
// ✅ Pure function - Easy to extract
export const formatNumber = (value, options = {}) => {
  const {
    decimals = 0,
    separator = ',',
    prefix = '',
    suffix = '',
  } = options;

  const number = parseFloat(value) || 0;
  const parts = number.toFixed(decimals).split('.');
  parts[0] = parts[0].replace(/\B(?=(\d{3})+(?!\d))/g, separator);

  return `${prefix}${parts.join('.')}${suffix}`;
};
```

**Test easily:**
```javascript
expect(formatNumber(1000)).toBe('1,000');
expect(formatNumber(100.5, { decimals: 1 })).toBe('100.5');
```

### Pattern 2: Inspector Panel Components

**Extract when:** PanelBody component > 50 lines.

```javascript
// ✅ Panel component - Focused responsibility
export const GridPanel = ({ desktopColumns, tabletColumns, mobileColumns, setAttributes }) => {
  return (
    <PanelBody title={__('Grid', 'designsetgo')}>
      <RangeControl
        label={__('Desktop Columns', 'designsetgo')}
        value={desktopColumns}
        onChange={(value) => setAttributes({ desktopColumns: value })}
        min={1}
        max={12}
      />
      {/* More controls */}
    </PanelBody>
  );
};
```

### Pattern 3: Custom Hooks

**Extract when:** useState/useEffect logic > 20 lines.

```javascript
// ✅ Custom hook - Reusable state logic
export const useVideoBackground = (videoUrl) => {
  const [isPlaying, setIsPlaying] = useState(false);
  const videoRef = useRef(null);

  useEffect(() => {
    if (videoRef.current && isPlaying) {
      videoRef.current.play();
    }
  }, [isPlaying]);

  return {
    videoRef,
    isPlaying,
    play: () => setIsPlaying(true),
    pause: () => setIsPlaying(false),
  };
};
```

---

## Real-World Examples

### Container Block Refactoring

**Before:**
- 658 lines (monolithic)
- No tests (too complex)
- 2 hours to onboard new developer

**After:**
- 349 lines edit.js + 7 panels + 1 utility
- 100% testable utilities
- 30 minutes to onboard new developer

**Impact:**
- 47% file size reduction
- 76 hours/year saved (maintenance)
- 3,700% ROI

**See:** [MAINTAINABILITY-REFACTORING-SUMMARY.md](https://github.com/jnealey88/designsetgo/blob/main/docs/MAINTAINABILITY-REFACTORING-SUMMARY.md)

### Counter Block Refactoring

**Before:**
- 357 lines (monolithic)
- Hard to test (mixed concerns)

**After:**
- 54 lines index.js
- 154 lines edit.js
- 4 inspector panels (60-100 lines each)
- 2 utilities (formatNumber, calculateStartValue)

**Impact:**
- 85% main file reduction
- 33 hours/year saved
- 2,100% ROI

### Icon Block Refactoring

**Before:**
- 350 lines (monolithic)
- Icon library mixed with component

**After:**
- 41 lines index.js
- 102 lines edit.js
- 3 inspector panels
- 2 utilities (icon-library.js - 500+ icons, icon-search.js)

**Impact:**
- 88% main file reduction
- 31 hours/year saved
- 2,000% ROI

---

## Refactoring Checklist

### Planning Phase

- [ ] File exceeds 300 lines
- [ ] Identified pure utilities to extract
- [ ] Identified panels to extract (one per PanelBody)
- [ ] Estimated time (1.5-2 hours per block)
- [ ] Created backup file (`.backup` extension)

### Extraction Phase

- [ ] Created `utils/` directory
- [ ] Extracted pure functions with JSDoc comments
- [ ] Created `components/inspector/` directory
- [ ] Extracted panels with JSDoc comments (one per PanelBody)
- [ ] Created focused `edit.js` (composition only)
- [ ] Updated `index.js` to registration-only

### Testing Phase

- [ ] Build succeeds (`npm run build`)
- [ ] No console errors in editor
- [ ] Block works in editor (all controls functional)
- [ ] Block works on frontend (matches editor)
- [ ] No block validation errors
- [ ] Bundle size increase <5%

### Documentation Phase

- [ ] JSDoc on all exported functions
- [ ] File header comments added
- [ ] Updated CLAUDE.md if patterns changed
- [ ] Committed with descriptive message (mention % reduction)

### Common Mistakes to Avoid

**❌ Don't:**
1. Extract panels but keep them in index.js
2. Create utilities that import WordPress hooks (not pure)
3. Split files arbitrarily without clear purpose
4. Refactor without testing first
5. Change functionality while refactoring
6. Mix registration and edit logic in index.js

**✅ Do:**
1. Extract pure functions first (easiest to test)
2. One panel component per PanelBody
3. Keep edit.js focused (composition only)
4. Maintain exact same functionality
5. Test before and after refactoring
6. Write JSDoc comments as you extract

---

## Naming Conventions

### Files

- `edit.js` - Edit component (not `ContainerEdit.js`)
- `{Feature}Panel.js` - Inspector panels (e.g., `LayoutPanel.js`)
- `{purpose}-{type}.js` - Utilities (e.g., `style-calculator.js`, `number-formatter.js`)

### Exports

- Named exports for panels: `export const LayoutPanel = ...`
- Default export for edit/save: `export default function BlockEdit() {...}`
- Named exports for utilities: `export const calculateStyle = ...`

### Directories

- `components/inspector/` - Inspector panel components
- `utils/` - Pure utility functions
- `hooks/` - Custom React hooks (if needed)

---

## Metrics and Success Criteria

### Before Refactoring

- File size >300 lines ❌
- Mixed concerns (registration + edit + panels + utilities) ❌
- Hard to test ❌
- Hard to navigate ❌

### After Refactoring

- Main file: 40-60 lines (registration only) ✅
- Edit file: 100-150 lines (focused component) ✅
- Each panel: 60-150 lines (single responsibility) ✅
- Pure utilities: 60-120 lines (100% testable) ✅
- Total files: 6-10 focused files ✅
- **Code health improvement: +5-10 points** ✅

---

## Resources

### Internal

- **[Best Practices](Best-Practices)** - Coding standards
- **[Development Guide](Development-Guide)** - Workflow, commands
- **[Architecture Guide](Architecture-Guide)** - Plugin structure
- **[CLAUDE.md](https://github.com/jnealey88/designsetgo/blob/main/.claude/CLAUDE.md)** - Refactoring patterns section

### External

- [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single-responsibility_principle)
- [Clean Code by Robert C. Martin](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [Refactoring by Martin Fowler](https://refactoring.com/)

---

[← Testing Guide](Testing-Guide) | [Home](Home) | [Design System →](Design-System)
