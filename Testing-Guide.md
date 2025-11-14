# Testing Guide

Comprehensive guide to testing the DesignSetGo WordPress plugin, covering unit tests, E2E tests, accessibility testing, and manual QA.

**For:** Developers and contributors
**Test Coverage Target:** >80%

---

## Table of Contents

1. [Overview](#overview)
2. [Unit Testing (Jest)](#unit-testing-jest)
3. [E2E Testing (Playwright)](#e2e-testing-playwright)
4. [Accessibility Testing](#accessibility-testing)
5. [Manual Testing](#manual-testing)
6. [Continuous Integration](#continuous-integration)
7. [Troubleshooting](#troubleshooting)

---

## Overview

### Testing Strategy

DesignSetGo uses a multi-layered testing approach:

| Test Type | Tool | Purpose | Coverage |
|-----------|------|---------|----------|
| **Unit** | Jest | Test pure functions, utilities | 80%+ |
| **Component** | React Testing Library | Test React components | 70%+ |
| **E2E** | Playwright | Test full user workflows | Critical paths |
| **Accessibility** | axe, Pa11y | WCAG 2.1 AA compliance | All blocks |
| **Manual** | Human QA | Visual, UX, edge cases | Before release |

### Test Pyramid

```
      ┌─────────────┐
      │   Manual    │  ← Few tests, high value
      │   (1-2 hrs) │
      ├─────────────┤
      │     E2E     │  ← Critical user paths
      │   (~30min)  │
      ├─────────────┤
      │  Component  │  ← React components
      │   (~10min)  │
      ├─────────────┤
      │    Unit     │  ← Most tests, fast
      │   (~2min)   │
      └─────────────┘
```

### Quick Start

```bash
# Run all tests
npm test

# Run specific type
npm run test:unit          # Unit tests (Jest)
npm run test:e2e           # E2E tests (Playwright)
npm run test:accessibility # Accessibility tests

# Watch mode (development)
npm run test:watch
```

---

## Unit Testing (Jest)

### Overview

**Purpose:** Test pure functions, utilities, and isolated logic.

**Tool:** [Jest](https://jestjs.io/) + [React Testing Library](https://testing-library.com/react)

**Location:** `tests/unit/` or `**/__tests__/`

### Running Unit Tests

```bash
# Run all unit tests
npm test

# Watch mode (auto-rerun on changes)
npm run test:watch

# Coverage report
npm run test:coverage

# Specific file
npm test formatNumber.test.js

# Update snapshots
npm test -- -u
```

### Writing Unit Tests

#### Test Pure Functions

```javascript
// src/blocks/counter/utils/__tests__/formatNumber.test.js

import { formatNumber } from '../formatNumber';

describe('formatNumber', () => {
  it('formats with thousands separator', () => {
    expect(formatNumber(1000)).toBe('1,000');
    expect(formatNumber(1000000)).toBe('1,000,000');
  });

  it('formats with decimals', () => {
    expect(formatNumber(1234.56, { decimals: 2 })).toBe('1,234.56');
    expect(formatNumber(100.5, { decimals: 1 })).toBe('100.5');
  });

  it('adds prefix and suffix', () => {
    expect(formatNumber(100, { prefix: '$' })).toBe('$100');
    expect(formatNumber(95, { suffix: '%' })).toBe('95%');
    expect(formatNumber(5000, { prefix: '$', suffix: 'K' })).toBe('$5,000K');
  });

  it('handles edge cases', () => {
    expect(formatNumber(0)).toBe('0');
    expect(formatNumber(NaN)).toBe('0');
    expect(formatNumber(null)).toBe('0');
  });
});
```

#### Test Style Calculators

```javascript
// src/blocks/container/utils/__tests__/style-calculator.test.js

import { calculateInnerStyles } from '../style-calculator';

describe('calculateInnerStyles', () => {
  it('calculates grid styles', () => {
    const attributes = {
      layoutType: 'grid',
      gridColumns: 3,
      gap: '24px',
    };

    const styles = calculateInnerStyles(attributes);

    expect(styles.display).toBe('grid');
    expect(styles.gridTemplateColumns).toBe('repeat(3, 1fr)');
    expect(styles.gap).toBe('24px');
  });

  it('calculates flex styles', () => {
    const attributes = {
      layoutType: 'flex',
      gap: '16px',
    };

    const styles = calculateInnerStyles(attributes);

    expect(styles.display).toBe('flex');
    expect(styles.flexDirection).toBe('row');
    expect(styles.gap).toBe('16px');
  });

  it('constrains width when enabled', () => {
    const attributes = {
      layoutType: 'stack',
      constrainWidth: true,
      contentWidth: '800px',
    };

    const styles = calculateInnerStyles(attributes);

    expect(styles.maxWidth).toBe('800px');
    expect(styles.marginLeft).toBe('auto');
    expect(styles.marginRight).toBe('auto');
  });
});
```

#### Test React Components

```javascript
// src/blocks/container/components/__tests__/LayoutPanel.test.js

import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { LayoutPanel } from '../LayoutPanel';

describe('LayoutPanel', () => {
  const defaultProps = {
    layoutType: 'stack',
    gap: '24px',
    setAttributes: jest.fn(),
  };

  it('renders layout controls', () => {
    render(<LayoutPanel {...defaultProps} />);

    expect(screen.getByText('Layout')).toBeInTheDocument();
    expect(screen.getByLabelText('Layout Type')).toBeInTheDocument();
    expect(screen.getByDisplayValue('24px')).toBeInTheDocument();
  });

  it('calls setAttributes when layout changes', async () => {
    const user = userEvent.setup();
    const setAttributes = jest.fn();

    render(<LayoutPanel {...defaultProps} setAttributes={setAttributes} />);

    const gridButton = screen.getByRole('button', { name: /grid/i });
    await user.click(gridButton);

    expect(setAttributes).toHaveBeenCalledWith({ layoutType: 'grid' });
  });

  it('shows grid columns when layout is grid', () => {
    render(<LayoutPanel {...defaultProps} layoutType="grid" />);

    expect(screen.getByLabelText('Grid Columns')).toBeInTheDocument();
  });

  it('hides grid columns when layout is not grid', () => {
    render(<LayoutPanel {...defaultProps} layoutType="stack" />);

    expect(screen.queryByLabelText('Grid Columns')).not.toBeInTheDocument();
  });
});
```

### Coverage Requirements

```bash
# Run coverage report
npm run test:coverage

# View HTML report
open coverage/lcov-report/index.html
```

**Targets:**
- **Overall:** >80%
- **Utilities:** >90% (pure functions)
- **Components:** >70% (React components)
- **Complex logic:** 100% (style calculations, formatters)

**What to Test:**
- ✅ Pure utility functions
- ✅ Style calculators
- ✅ Number formatters
- ✅ Attribute validators
- ✅ Component rendering
- ✅ User interactions

**What NOT to Test:**
- ❌ Third-party libraries (CountUp.js, etc.)
- ❌ WordPress core functions
- ❌ CSS styles (use visual regression instead)

---

## E2E Testing (Playwright)

### Overview

**Purpose:** Test complete user workflows in real WordPress environment.

**Tool:** [Playwright](https://playwright.dev/) + [@wordpress/e2e-test-utils-playwright](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-e2e-test-utils-playwright/)

**Location:** `tests/e2e/`

### Setup

```bash
# 1. Install Playwright browsers
npm run test:install

# 2. Start WordPress environment
npm run wp-env:start

# 3. Run E2E tests
npm run test:e2e
```

**WordPress Environment:**
- Frontend: http://localhost:8888
- Admin: http://localhost:8888/wp-admin
- Username: `admin`
- Password: `password`

### Running E2E Tests

```bash
# Run all E2E tests (headless)
npm run test:e2e

# Run with UI mode (interactive, recommended for development)
npm run test:e2e:ui

# Run with browser visible
npm run test:e2e:headed

# Debug mode (step through tests, pause on failures)
npm run test:e2e:debug

# Specific browser
npm run test:e2e:chromium
npm run test:e2e:firefox
npm run test:e2e:webkit

# Mobile devices
npm run test:e2e:mobile

# Specific test file
npx playwright test tests/e2e/container-block.spec.js

# Test matching pattern
npx playwright test --grep "responsive grid"

# View HTML report (after test run)
npm run test:e2e:report
```

### Writing E2E Tests

#### Basic Block Test

```javascript
// tests/e2e/container-block.spec.js

import { test, expect } from '@wordpress/e2e-test-utils-playwright';

test.describe('Container Block', () => {
  test.beforeEach(async ({ admin }) => {
    await admin.createNewPost();
  });

  test('can be inserted', async ({ editor, page }) => {
    // Insert block
    await editor.insertBlock({ name: 'designsetgo/container' });

    // Verify block appears
    const block = page.locator('[data-type="designsetgo/container"]');
    await expect(block).toBeVisible();
  });

  test('can switch layout types', async ({ editor, page }) => {
    await editor.insertBlock({ name: 'designsetgo/container' });

    // Open settings sidebar
    await page.click('[aria-label="Settings"]');

    // Click Grid layout button
    await page.click('button:has-text("Grid")');

    // Verify grid class applied
    const block = page.locator('[data-type="designsetgo/container"]');
    await expect(block).toHaveClass(/dsgo-layout-grid/);
  });

  test('saves and loads correctly', async ({ editor, page }) => {
    // Insert and configure block
    await editor.insertBlock({ name: 'designsetgo/container' });
    await page.click('[aria-label="Settings"]');
    await page.click('button:has-text("Grid")');
    await page.fill('input[aria-label="Grid Columns"]', '4');

    // Save post
    await editor.publishPost();

    // Reload page
    await page.reload();

    // Verify settings persisted
    const block = page.locator('[data-type="designsetgo/container"]');
    await block.click();
    await page.click('[aria-label="Settings"]');
    await expect(page.locator('input[aria-label="Grid Columns"]')).toHaveValue('4');
  });
});
```

#### Frontend Rendering Test

```javascript
test('renders correctly on frontend', async ({ page }) => {
  // Create post with block
  await admin.createNewPost();
  await editor.insertBlock({
    name: 'designsetgo/container',
    attributes: {
      layoutType: 'grid',
      gridColumns: 3,
    },
  });

  // Add inner blocks
  await editor.insertBlock({ name: 'core/paragraph', attributes: { content: 'Column 1' } });
  await editor.insertBlock({ name: 'core/paragraph', attributes: { content: 'Column 2' } });
  await editor.insertBlock({ name: 'core/paragraph', attributes: { content: 'Column 3' } });

  // Publish and get URL
  const postId = await editor.publishPost();
  const postUrl = `http://localhost:8888/?p=${postId}`;

  // Visit frontend
  await page.goto(postUrl);

  // Verify grid layout
  const container = page.locator('.dsgo-container');
  await expect(container).toHaveCSS('display', 'grid');
  await expect(container).toHaveCSS('grid-template-columns', /repeat\(3/);

  // Verify inner content
  await expect(page.locator('text=Column 1')).toBeVisible();
  await expect(page.locator('text=Column 2')).toBeVisible();
  await expect(page.locator('text=Column 3')).toBeVisible();
});
```

#### Responsive Testing

```javascript
test('responsive grid works on mobile', async ({ page, browser }) => {
  // Set mobile viewport
  const mobileContext = await browser.newContext({
    ...devices['iPhone 12'],
  });
  const mobilePage = await mobileContext.newPage();

  // Navigate to post
  await mobilePage.goto(postUrl);

  // Verify mobile columns applied
  const container = mobilePage.locator('.dsgo-container');
  await expect(container).toHaveCSS('grid-template-columns', '1fr');

  await mobileContext.close();
});
```

### E2E Test Checklist

**Critical Paths:**
- [ ] Block can be inserted
- [ ] Settings panel opens
- [ ] All controls work
- [ ] Block saves correctly
- [ ] Block loads without validation errors
- [ ] Frontend matches editor
- [ ] Responsive behavior works

**Edge Cases:**
- [ ] Empty block (no inner blocks)
- [ ] Maximum values (e.g., 12 columns)
- [ ] Invalid input (e.g., negative numbers)
- [ ] Multiple blocks on same page
- [ ] Nested blocks (if applicable)

---

## Accessibility Testing

### Overview

**Purpose:** Ensure WCAG 2.1 AA compliance.

**Tools:**
- [axe-core](https://github.com/dequelabs/axe-core) - Automated accessibility testing
- [Pa11y](https://pa11y.org/) - Command-line accessibility testing
- Screen readers (VoiceOver, NVDA)

### Automated Accessibility Tests

```bash
# Run axe tests
npm run test:accessibility

# Run Pa11y tests
npm run test:pa11y
```

#### axe Tests (Playwright Integration)

```javascript
// tests/e2e/container-block-a11y.spec.js

import { test, expect } from '@wordpress/e2e-test-utils-playwright';
import { injectAxe, checkA11y } from 'axe-playwright';

test.describe('Container Block Accessibility', () => {
  test('passes axe accessibility checks', async ({ page }) => {
    await page.goto('http://localhost:8888/?p=123');

    // Inject axe-core
    await injectAxe(page);

    // Check accessibility (WCAG 2.1 AA)
    await checkA11y(page, '.dsgo-container', {
      detailedReport: true,
      detailedReportOptions: {
        html: true,
      },
    });
  });

  test('keyboard navigation works', async ({ page }) => {
    await page.goto('http://localhost:8888/?p=123');

    // Tab to block
    await page.keyboard.press('Tab');
    await page.keyboard.press('Tab');
    await page.keyboard.press('Tab');

    // Verify focus visible
    const focusedElement = await page.locator(':focus');
    await expect(focusedElement).toBeVisible();

    // Verify focus indicator
    await expect(focusedElement).toHaveCSS('outline', /auto|solid/);
  });
});
```

### Manual Accessibility Checks

**Color Contrast:**
```bash
# Use WebAIM Contrast Checker
# https://webaim.org/resources/contrastchecker/

# Minimum ratios:
# - Text: 4.5:1 (AA) or 7:1 (AAA)
# - UI components: 3:1 (AA)
```

**Screen Reader Testing:**

1. **macOS (VoiceOver):**
   ```bash
   # Enable VoiceOver: Cmd + F5
   # Navigate: Control + Option + Arrow keys
   # Interact: Control + Option + Shift + Down
   ```

2. **Windows (NVDA):**
   ```bash
   # Download: https://www.nvaccess.org/download/
   # Navigate: Arrow keys
   # Read all: Insert + Down
   ```

**Keyboard Navigation Checklist:**
- [ ] All interactive elements reachable via Tab
- [ ] Tab order logical (top-to-bottom, left-to-right)
- [ ] Focus indicators visible
- [ ] Enter/Space activates buttons/links
- [ ] Escape closes modals/panels
- [ ] Arrow keys work in tabs/accordions

**ARIA Labels Checklist:**
- [ ] Buttons have `aria-label` or visible text
- [ ] Icons have text alternatives
- [ ] Form inputs have `aria-label` or `<label>`
- [ ] Tabs have `role="tab"`, `aria-selected`, `aria-controls`
- [ ] Accordions have `aria-expanded`, `aria-controls`

---

## Manual Testing

### Pre-Release Checklist

**Before every release, manually test:**

#### 1. Block Insertion
- [ ] Block appears in inserter
- [ ] Block can be inserted via slash command
- [ ] Block preview shows in pattern library
- [ ] Block icon displays correctly

#### 2. Editor Functionality
- [ ] Settings panel opens
- [ ] All controls functional
- [ ] Changes apply immediately
- [ ] Undo/redo works
- [ ] No console errors/warnings

#### 3. Saving & Loading
- [ ] Block saves without errors
- [ ] Block loads without validation errors
- [ ] Editing existing block works
- [ ] No "This block contains unexpected content" errors

#### 4. Frontend Rendering
- [ ] Frontend matches editor
- [ ] Styles apply correctly
- [ ] JavaScript functionality works
- [ ] No console errors
- [ ] Performance acceptable (no lag)

#### 5. Responsive Behavior
- [ ] Mobile (375px): Single column, readable
- [ ] Tablet (768px): Appropriate columns
- [ ] Desktop (1280px+): Full layout

#### 6. Theme Compatibility
- [ ] Twenty Twenty-Five (FSE theme)
- [ ] Twenty Twenty-Four
- [ ] Popular themes (Astra, GeneratePress)

#### 7. Browser Compatibility
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)

#### 8. Accessibility
- [ ] Keyboard navigation
- [ ] Screen reader announcements
- [ ] Color contrast
- [ ] Focus indicators

### Regression Testing

**After major refactoring, test:**

1. **All existing blocks** still work
2. **Existing posts** load without validation errors
3. **Block patterns** still functional
4. **Performance** hasn't degraded

### User Acceptance Testing (UAT)

**Before 1.0 release:**

1. **Real users** test plugin
2. **Real content** (not Lorem Ipsum)
3. **Real workflows** (not scripted)
4. **Collect feedback** via form/survey

---

## Continuous Integration

### GitHub Actions (Future)

```yaml
# .github/workflows/test.yml

name: Test

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      - run: npm ci
      - run: npm test -- --coverage
      - uses: codecov/codecov-action@v3

  e2e-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run test:install
      - run: npm run wp-env:start
      - run: npm run test:e2e
      - uses: actions/upload-artifact@v3
        if: failure()
        with:
          name: playwright-report
          path: playwright-report/
```

### Pre-Commit Hook

```bash
# .husky/pre-commit

#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npm run lint
npm test -- --bail
```

---

## Troubleshooting

### Unit Tests

**Issue: Tests fail with "Cannot find module"**
```bash
# Clear Jest cache
npm test -- --clearCache

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

**Issue: Snapshot tests fail**
```bash
# Update snapshots
npm test -- -u

# Review changes in __snapshots__/ directory
git diff
```

### E2E Tests

**Issue: WordPress environment not started**
```bash
# Check Docker running
docker ps

# Restart wp-env
npx wp-env stop
npx wp-env clean all
npx wp-env start
```

**Issue: Tests timeout**
```bash
# Increase timeout in playwright.config.js
{
  timeout: 60000, // 60 seconds (default: 30s)
}
```

**Issue: Browser not found**
```bash
# Reinstall browsers
npm run test:install

# Or manually
npx playwright install
```

**Issue: Authentication fails**
```bash
# Check auth.setup.js
# Verify credentials: admin/password
# Check WordPress URL: http://localhost:8888
```

### Accessibility Tests

**Issue: False positives**
```bash
# Disable specific rules
await checkA11y(page, '.block', {
  rules: {
    'color-contrast': { enabled: false }, // Disable if known issue
  },
});
```

**Issue: Screen reader not working**
- VoiceOver: System Preferences → Accessibility → VoiceOver → Enable
- NVDA: Ensure installed and running
- Test with simplified HTML first

---

## Resources

### Internal

- **[Best Practices](Best-Practices)** - Testing section
- **[Development Guide](Development-Guide)** - Setup, commands

### External

- [Jest Documentation](https://jestjs.io/)
- [React Testing Library](https://testing-library.com/react)
- [Playwright Documentation](https://playwright.dev/)
- [WordPress E2E Utils](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-e2e-test-utils-playwright/)
- [axe-core](https://github.com/dequelabs/axe-core)
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)

---

[← Architecture Guide](Architecture-Guide) | [Home](Home) | [Refactoring Guide →](Refactoring-Guide)
