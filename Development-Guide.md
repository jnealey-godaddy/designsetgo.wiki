# Development Guide

Complete guide for developing and contributing to the DesignSetGo WordPress plugin.

**For:** Plugin developers and contributors
**Prerequisites:** Node.js 18+, Docker (for wp-env), Git

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Project Structure](#project-structure)
3. [Development Workflow](#development-workflow)
4. [Build Process](#build-process)
5. [Development Commands](#development-commands)
6. [Plugin-Specific Patterns](#plugin-specific-patterns)
7. [Debugging](#debugging)
8. [Testing](#testing)
9. [Contributing](#contributing)

---

## Getting Started

### Prerequisites

**Required:**
- Node.js 18+ and npm
- Docker Desktop (for local WordPress environment)
- Git

**Recommended:**
- VS Code with extensions:
  - ESLint
  - Stylelint
  - PHP Intelephense
  - EditorConfig

### Initial Setup

```bash
# 1. Clone repository
git clone https://github.com/jnealey88/designsetgo.git
cd designsetgo

# 2. Install dependencies
npm install

# 3. Build plugin
npm run build

# 4. Start local WordPress environment
npx wp-env start

# 5. Access WordPress
# URL: http://localhost:8888
# Username: admin
# Password: password
```

### First Build

```bash
# Build all assets
npm run build

# Verify build output
ls -la build/
# Should see:
# - index.js (editor JavaScript)
# - index.css (editor styles)
# - style-index.css (frontend styles)
# - blocks/ (individual block assets)
```

### Verify Installation

1. Log into WordPress: http://localhost:8888/wp-admin
2. Navigate to Plugins → Installed Plugins
3. Activate "DesignSetGo"
4. Create new post
5. Insert DesignSetGo block (e.g., Container)
6. If blocks appear → ✅ Setup complete!

---

## Project Structure

### Root Structure

```
designsetgo/
├── .claude/                    # Claude Code configuration
│   └── CLAUDE.md              # Development learnings (living doc)
├── .github/                   # GitHub configuration
│   ├── CONTRIBUTING.md
│   └── SECURITY.md
├── build/                     # Compiled assets (git-ignored)
│   ├── index.js              # Editor JavaScript bundle
│   ├── index.css             # Editor styles bundle
│   ├── style-index.css       # Frontend styles bundle
│   └── blocks/               # Individual block builds
├── docs/                      # Technical documentation
├── includes/                  # PHP classes
│   ├── class-plugin.php      # Main plugin class
│   ├── admin/                # Admin functionality
│   ├── assets/               # Asset loading
│   ├── blocks/               # Block registration (PHP)
│   └── patterns/             # Block patterns (PHP)
├── languages/                 # Translation files
├── patterns/                  # Block pattern PHP files
├── src/                       # Source files (JavaScript, SCSS)
│   ├── index.js              # Main entry point
│   ├── blocks/               # Custom blocks
│   │   ├── accordion/
│   │   ├── container/
│   │   ├── counter/
│   │   ├── icon/
│   │   ├── pill/
│   │   ├── progress-bar/
│   │   └── tabs/
│   ├── extensions/           # Block extensions (filters)
│   │   └── group-enhancements/
│   ├── styles/               # Global styles
│   │   ├── editor.scss       # Editor-only styles
│   │   └── style.scss        # Frontend styles
│   └── utils/                # Shared utilities
├── designsetgo.php           # Main plugin file
├── package.json              # npm dependencies & scripts
├── readme.txt                # WordPress.org readme
└── webpack.config.js         # Build configuration
```

### Block Structure

**Standard DesignSetGo block:**

```
src/blocks/container/
├── index.js (40-60 lines)         # Registration
├── edit.js (100-150 lines)        # Edit component
├── save.js (50-100 lines)         # Save component
├── block.json                     # Block metadata & attributes
├── editor.scss                    # Editor-only styles
├── style.scss                     # Frontend & editor styles
├── frontend.js                    # Frontend interactivity (optional)
├── components/
│   └── inspector/                 # Settings panels
│       ├── LayoutPanel.js
│       ├── StylePanel.js
│       └── AdvancedPanel.js
└── utils/                         # Pure utility functions
    ├── style-calculator.js
    └── formatters.js
```

**File size limits:**
- index.js: 40-60 lines (registration only)
- edit.js: 100-150 lines (focused component)
- Panels: 60-150 lines each
- Utils: 60-120 lines (pure functions)
- **Hard limit**: No file >300 lines → refactor if exceeded

**See:** [Refactoring Guide](Refactoring-Guide) for refactoring patterns.

---

## Development Workflow

### Daily Workflow

```bash
# 1. Start local environment
npx wp-env start

# 2. Start watch mode (auto-rebuild on changes)
npm start

# 3. Make changes to src/ files
# - Edit JavaScript/SCSS
# - Changes auto-rebuild
# - Browser auto-refreshes

# 4. Lint code
npm run lint

# 5. Run tests
npm test

# 6. Build for production
npm run build

# 7. Stop environment (when done)
npx wp-env stop
```

### Development Mode vs Production

**Development (`npm start`):**
- Source maps enabled
- Unminified code
- Fast rebuilds
- Auto-refresh
- Helpful error messages

**Production (`npm run build`):**
- Minified bundles
- No source maps
- Optimized for performance
- Tree-shaking
- Smaller file sizes

### File Watching

```bash
# Start watch mode
npm start

# Now edit any file in src/
# - Webpack detects changes
# - Rebuilds affected files
# - Browser auto-refreshes (if DevTools open)

# Example workflow:
# 1. Edit src/blocks/container/edit.js
# 2. Save file
# 3. Webpack rebuilds build/blocks/container/index.js
# 4. Refresh WordPress editor to see changes
```

**Tip:** Keep `npm start` running in terminal while developing.

---

## Build Process

### How It Works

**Input:** `src/` files (JS, SCSS)
**Process:** Webpack + @wordpress/scripts
**Output:** `build/` files (compiled, bundled)

**Webpack Process:**

```
src/index.js
  ├─ imports blocks/*/index.js
  ├─ imports styles/editor.scss
  └─ imports styles/style.scss
        ↓
     Webpack
        ↓
build/
  ├─ index.js (all blocks + editor JS)
  ├─ index.css (editor styles)
  └─ style-index.css (frontend styles)
```

### Build Configuration

**Location:** `webpack.config.js`

**Custom configurations:**
- Entry points (src/index.js)
- Output paths (build/)
- Loaders (Babel, SASS, file-loader)
- Externals (WordPress packages)

**WordPress defaults (@wordpress/scripts):**
- React/JSX transformation
- SCSS compilation
- Asset generation
- Source maps
- Code splitting

### Build Output

```bash
npm run build

# Outputs:
build/
├── index.js                        # 150-200 KB (all blocks, editor)
├── index.asset.php                 # Dependency array for WordPress
├── index.css                       # 8-12 KB (editor styles)
├── style-index.css                 # 5-8 KB (frontend styles)
└── blocks/
    ├── container/
    │   ├── index.js               # Container block code
    │   ├── index.asset.php        # Dependencies
    │   ├── frontend.js            # Frontend interactivity
    │   └── style-index.css        # Block-specific styles
    └── tabs/
        └── ...
```

**Verify build:**
```bash
# Check file sizes
ls -lh build/*.js build/*.css

# Check for errors
npm run build 2>&1 | grep -i error

# Test in WordPress
npx wp-env start
# Navigate to http://localhost:8888/wp-admin
# Create post, insert block
```

---

## Development Commands

### Build Commands

```bash
# Development build (watch mode)
npm start

# Production build (minified)
npm run build

# Clean build directory
rm -rf build/
npm run build
```

### Linting Commands

```bash
# Lint JavaScript
npm run lint:js

# Fix JavaScript issues
npm run lint:js:fix

# Lint CSS
npm run lint:css

# Fix CSS issues
npm run lint:css:fix

# Lint PHP
npm run lint:php

# Lint everything
npm run lint
```

### Testing Commands

```bash
# Run all tests
npm test

# Run tests in watch mode
npm test:watch

# Run tests with coverage
npm test:coverage

# Run E2E tests (requires wp-env running)
npm run test:e2e
```

### WordPress Environment Commands

```bash
# Start WordPress environment
npx wp-env start

# Stop environment
npx wp-env stop

# Restart environment
npx wp-env clean all
npx wp-env start

# View logs
npx wp-env logs

# Access WordPress container
npx wp-env run cli bash

# Run WP-CLI commands
npx wp-env run cli wp plugin list
npx wp-env run cli wp option get blogname
```

### Utility Commands

```bash
# Check for outdated dependencies
npm outdated

# Update dependencies
npm update

# Install new dependency
npm install package-name --save-dev

# Generate .pot file (translations)
npx wp-scripts plugin-zip --ignore=/build
```

---

## Plugin-Specific Patterns

### Core Principle: Leverage WordPress Defaults

**Philosophy:** Always use what WordPress gives you for free before building custom solutions.

**Why:**
- Less code
- Better integration with themes/plugins
- Future-proof
- Fewer bugs

**Rule of Thumb:** Before implementing ANY feature, ask: "Does WordPress already provide this?"

### Essential WordPress Hooks

**Block Props (ALWAYS use these):**

```javascript
import {
  useBlockProps,          // Main block wrapper
  useInnerBlocksProps,    // Inner blocks container
} from '@wordpress/block-editor';

// Edit component
const blockProps = useBlockProps({
  className: 'my-block',
  style: { padding: '20px' }
});

const innerBlocksProps = useInnerBlocksProps({
  className: 'my-block__inner',
  style: { display: 'grid' }
});

// Save component
const blockProps = useBlockProps.save({ className: 'my-block' });
const innerBlocksProps = useInnerBlocksProps.save({ className: 'my-block__inner' });
```

**Settings (Get theme defaults):**

```javascript
import { useSettings } from '@wordpress/block-editor';

// WordPress 6.5+
const [colorPalette] = useSettings('color.palette');
const [contentSize, spacingUnits] = useSettings('layout.contentSize', 'spacing.units');
```

### Custom Blocks vs Extensions

**Use Custom Blocks for:**
- Unique functionality (Tabs, Accordion, Counter, Timeline)
- Complex state management
- Video backgrounds, advanced layouts
- Parent-child relationships

**Use Extensions for:**
- Simple enhancements (≤3 controls)
- Pure CSS additions
- No DOM restructuring
- Enhancing core blocks

**DesignSetGo uses primarily custom blocks** because our features are unique and complex.

### PHP Filters for Block Modification

**Pattern:** Use PHP to disable WordPress controls when replacing them with custom interface.

```php
// includes/blocks/class-loader.php

public function __construct() {
    add_filter( 'register_block_type_args', array( $this, 'modify_block_supports' ), 10, 2 );
}

public function modify_block_supports( $args, $name ) {
    if ( 'designsetgo/container' !== $name ) {
        return $args;
    }

    // Disable WordPress's layout editing UI (we provide custom responsive grid)
    if ( isset( $args['supports']['layout'] ) ) {
        $args['supports']['layout']['allowEditing'] = false;
    }

    return $args;
}
```

**Why:** Prevents duplicate controls, ensures our custom interface is the single source of truth.

### Frontend Asset Loading

**Critical:** Frontend styles MUST be explicitly imported in `src/styles/style.scss`.

```scss
// src/styles/style.scss
@import '../blocks/container/style';
@import '../blocks/tabs/style';
@import '../extensions/group-enhancements/styles';
```

**Verification:**
```bash
# Check if styles compiled
grep -i "my-class-name" build/style-index.css

# If empty → styles not imported
# Add import to src/styles/style.scss
# Run npm run build
# Check again
```

### FSE (Full Site Editing) Compatibility

**All DesignSetGo blocks support FSE:**

```json
{
  "supports": {
    "anchor": true,
    "align": ["wide", "full"],
    "spacing": { "margin": true, "padding": true },
    "color": { "background": true, "text": true },
    "typography": { "fontSize": true }
  }
}
```

**Why:** Modern themes (Twenty Twenty-Five) require FSE support.

**Testing:** Create block in Site Editor (Appearance → Editor).

---

## Debugging

### Browser DevTools

**Essential tools:**

1. **Console:**
   - Check for JavaScript errors
   - Log attribute values: `console.log('Attributes:', attributes)`
   - Inspect WordPress stores: `wp.data.select('core/block-editor').getBlocks()`

2. **Elements:**
   - Inspect block markup
   - Verify classes applied
   - Check inline styles

3. **Network:**
   - Verify assets loading (index.js, style-index.css)
   - Check for 404 errors

4. **React DevTools:**
   - Install React DevTools extension
   - Inspect component props
   - View component tree

### WordPress Debug Mode

**Enable in wp-config.php:**

```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );
define( 'SCRIPT_DEBUG', true );
```

**View logs:**
```bash
# wp-env
npx wp-env logs

# Or tail debug.log
tail -f wp-content/debug.log
```

### Common Issues

**Issue: Block not appearing in inserter**

```javascript
// Check block.json
{
  "inserter": true  // Must be true
}

// Verify registration
wp.blocks.getBlockType('designsetgo/container')
// Should return block object, not undefined
```

**Issue: Styles not applying**

```bash
# 1. Check build output
cat build/style-index.css | grep "my-class"

# 2. Check import
cat src/styles/style.scss | grep "import"

# 3. Rebuild
npm run build

# 4. Hard refresh browser (Cmd+Shift+R / Ctrl+Shift+F5)
```

**Issue: Block validation error**

```javascript
// Edit and save markup must match EXACTLY

// edit.js
<div {...blockProps}>
  <div {...innerBlocksProps} />
</div>

// save.js (must be identical)
<div {...blockProps.save()}>
  <div {...innerBlocksProps.save()} />
</div>
```

### Debugging Checklist

- [ ] Check browser console for errors
- [ ] Verify build/ files exist and are recent
- [ ] Check Network tab for 404s
- [ ] Inspect element to verify classes/styles
- [ ] Check WP_DEBUG logs
- [ ] Try hard refresh (clear cache)
- [ ] Deactivate other plugins (test conflicts)
- [ ] Switch to default theme (test theme conflicts)

---

## Testing

**See:** [Testing Guide](Testing-Guide) for comprehensive testing documentation.

### Quick Testing

```bash
# Unit tests
npm test

# E2E tests (wp-env must be running)
npm run test:e2e

# Specific test file
npm test -- formatNumber.test.js

# Watch mode
npm test:watch
```

### Manual Testing Checklist

**Before committing:**
- [ ] Block inserts without errors
- [ ] Settings panel works
- [ ] Changes save correctly
- [ ] Frontend matches editor
- [ ] Responsive behavior works
- [ ] No console errors/warnings
- [ ] Keyboard navigation works
- [ ] Screen reader announces changes

---

## Contributing

### Contribution Workflow

```bash
# 1. Create feature branch
git checkout -b feature/my-feature

# 2. Make changes, commit frequently
git add src/blocks/my-block/
git commit -m "feat: Add new block feature"

# 3. Lint and test
npm run lint
npm test

# 4. Build
npm run build

# 5. Push branch
git push origin feature/my-feature

# 6. Create pull request on GitHub
```

### Commit Message Format

```
type: description

Types:
- feat: New feature
- fix: Bug fix
- refactor: Code restructure (no behavior change)
- style: CSS/formatting changes
- docs: Documentation only
- test: Add/update tests
- chore: Build, dependencies, tooling

Examples:
feat: Add Progress Bar block with animated fills
fix: Container grid not applying on mobile
refactor: Extract Counter utilities to separate file
docs: Add Tabs block user guide to wiki
```

### Code Review Process

1. **Self-review:**
   - Test thoroughly
   - Check for console errors
   - Verify linting passes
   - Update documentation

2. **Submit PR:**
   - Clear title and description
   - Link to related issues
   - Add screenshots (if UI changes)
   - Request review from maintainer

3. **Address feedback:**
   - Make requested changes
   - Push updates to same branch
   - Re-request review

4. **Merge:**
   - Maintainer merges after approval
   - Delete feature branch

**See:** [Contributing Guide](https://github.com/jnealey88/designsetgo/blob/main/.github/CONTRIBUTING.md)

---

## Plugin-Specific Learnings

### What Makes DesignSetGo Different

**Design Philosophy:**
1. **WordPress-native** - Use core patterns, not custom solutions
2. **FSE-first** - Full Site Editing support on all blocks
3. **Progressive enhancement** - Works without JavaScript
4. **Accessibility-focused** - WCAG 2.1 AA minimum
5. **Performance-conscious** - Strict bundle size budgets

### Key Architectural Decisions

**Custom blocks over extensions:**
- More stable (don't break with WordPress updates)
- Full control over rendering
- Better for complex features

**No jQuery:**
- Smaller bundles
- Modern vanilla JavaScript
- Better performance

**Declarative styling:**
- No useEffect for styles
- Calculate styles from attributes
- Apply via useBlockProps/useInnerBlocksProps

**Refactoring at 300 lines:**
- Hard limit on file sizes
- Extract panels and utilities
- Maintain code health

### Common Gotchas

**1. Plain `<InnerBlocks />` breaks layouts:**
```javascript
// ❌ WRONG
<div className="inner">
  <InnerBlocks />
</div>

// ✅ CORRECT
const innerBlocksProps = useInnerBlocksProps({ className: 'inner' });
<div {...innerBlocksProps} />
```

**2. Edit/save markup must match exactly:**
```javascript
// Same structure, same classNames, same attributes
// Otherwise: "This block contains unexpected content"
```

**3. Frontend styles need explicit import:**
```scss
// src/styles/style.scss MUST import all frontend styles
@import '../blocks/container/style';
```

**4. Attributes need defaults:**
```json
{
  "columns": {
    "type": "number",
    "default": 3  // ← REQUIRED
  }
}
```

---

## Resources

### Internal Documentation

- **[Best Practices](Best-Practices)** - WordPress block development standards
- **[Architecture Guide](Architecture-Guide)** - Plugin structure and patterns
- **[Testing Guide](Testing-Guide)** - Unit, E2E, accessibility testing
- **[Refactoring Guide](Refactoring-Guide)** - Code maintainability
- **[CLAUDE.md](https://github.com/jnealey88/designsetgo/blob/main/.claude/CLAUDE.md)** - Living development reference

### External Resources

- [WordPress Block Editor Handbook](https://developer.wordpress.org/block-editor/)
- [@wordpress/scripts](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-scripts/)
- [wp-env](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/)
- [Jest Testing](https://jestjs.io/docs/getting-started)

### Getting Help

- **Issues:** [GitHub Issues](https://github.com/jnealey88/designsetgo/issues)
- **Discussions:** [GitHub Discussions](https://github.com/jnealey88/designsetgo/discussions)
- **Email:** support@designsetgo.com

---

[← Quick Start](Quick-Start) | [Home](Home) | [Best Practices →](Best-Practices)
