# DesignSetGo Documentation

Complete reference documentation for developing blocks in the DesignSetGo WordPress plugin.

## 🚀 Quick Start

### For New Contributors
**Never contributed before?** Start with these guides in order:

1. **[GETTING-STARTED.md](Getting-Started)** ⭐ **Start here!**
   - Complete setup walkthrough
   - Prerequisites and installation
   - Making your first change
   - Common workflows

2. **[ARCHITECTURE.md](Architecture)** - Understand the codebase
   - Project structure
   - How blocks work
   - Build system
   - Data flow

3. **[../CONTRIBUTING.md](https://github.com/jnealey-godaddy/designsetgo/blob/main/CONTRIBUTING.md)** - Contribution workflow
   - Code standards
   - Testing requirements
   - Pull request process

### For Experienced WordPress Developers
1. Read [BEST-PRACTICES-SUMMARY.md](Guides-Best-Practices-Summary) for quick patterns
2. Review [BLOCK-DEVELOPMENT-BEST-PRACTICES-COMPREHENSIVE.md](Guides-Block-Development-Best-Practices-Comprehensive) for deep understanding
3. Check [WordPress Block Editor Best Practices](Guides-Wordpress-Block-Editor-Best-Practices) when creating new blocks

### For AI-Assisted Development
**This plugin was built 100% with AI assistance!**

1. **[AI-ASSISTED-DEVELOPMENT.md](Guides-Ai-Assisted-Development)** ⭐ **Complete AI development guide!**
   - How this plugin was built with Claude Code
   - Available slash commands (/add-block, /lint, /test, etc.)
   - Best practices for AI-assisted development
   - Common workflows and examples
   - Tips, tricks, and limitations

2. **[../.claude/CLAUDE.md](https://github.com/jnealey-godaddy/designsetgo/blob/main/.claude/CLAUDE.md)** - Development patterns and context
   - Critical patterns AI follows
   - WordPress best practices
   - Project-specific conventions

3. **[BEST-PRACTICES-SUMMARY.md](Guides-Best-Practices-Summary)** - Quick reference
4. **[BLOCK-TEMPLATE-EDIT.js](https://github.com/jnealey-godaddy/designsetgo/blob/main/docs/templates/BLOCK-TEMPLATE-EDIT.js)** - Block template to copy

## 📁 Folder Organization

The documentation is organized into the following categories:

### Core Documentation (Root Level)
- **[README.md](Home)** - This file, your navigation hub
- **[GETTING-STARTED.md](Getting-Started)** - Complete setup and onboarding guide
- **[ARCHITECTURE.md](Architecture)** - Deep dive into project architecture

### Categorized Documentation

#### [api/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/api/)
API references and technical documentation:
- [ABILITIES-API-GUIDE.md](Api-Abilities-Api-Guide) - WordPress Abilities API integration guide
- [ABILITIES-API.md](Api-Abilities-Api) - Core Abilities API reference
- [BLOCK-BINDINGS.md](Api-Block-Bindings) - Block Bindings API reference
- [DRAFT-MODE-API.md](Api-Draft-Mode-Api) - Draft Mode API reference
- [INTERACTIVE-BLOCKS.md](Api-Interactive-Blocks) - Interactive block patterns
- [REST-API-REFERENCE.md](Api-Rest-Api-Reference) - REST API reference

#### [audits/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/audits/)
Block audits and analysis documents:
- [CARD-BLOCK-AUDIT.md](Audits-Card-Block-Audit) - Card block audit and improvements
- [scroll-accordion-stacking-notes.md](Audits-Scroll-Accordion-Stacking-Notes) - Scroll accordion analysis

#### [blocks/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/blocks/)
User-facing documentation for blocks:

**Container Blocks (3):**
- [GRID.md](Blocks-Grid) - Responsive CSS Grid layouts
- [ROW.md](Blocks-Row) - Horizontal flexbox containers
- [SECTION.md](Blocks-Section) - Vertical stacking sections

**Interactive Blocks (15):**
- [ACCORDION.md](Blocks-Accordion) - Collapsible content panels
- [TABS.md](Blocks-Tabs) - Tabbed interface with deep linking
- [SLIDER.md](Blocks-Slider) - Image/content carousel
- [FLIP-CARD.md](Blocks-Flip-Card) - Two-sided flip cards
- [REVEAL.md](Blocks-Reveal) - Hover-triggered content reveal
- [IMAGE-ACCORDION.md](Blocks-Image-Accordion) - Expandable image panels
- [SCROLL-ACCORDION.md](Blocks-Scroll-Accordion) - Scroll-triggered sticky cards
- [SCROLL-GALLERY.md](Blocks-Scroll-Gallery) - Scroll-based marquee gallery
- [SCROLL-SLIDES.md](Blocks-Scroll-Slides) - Scroll-pinned slideshow
- [STICKY-SECTIONS.md](Blocks-Sticky-Sections) - Card-stacking scroll effect
- [COMPARISON-TABLE.md](Blocks-Comparison-Table) - Feature comparison tables
- [TIMELINE.md](Blocks-Timeline) - Chronological event timelines
- [COUNTER-GROUP.md](Blocks-Counter-Group) - Animated statistics
- [PROGRESS-BAR.md](Blocks-Progress-Bar) - Animated progress indicators
- [SCROLL-MARQUEE.md](Blocks-Scroll-Marquee) - Horizontal scrolling marquee

**Dynamic Query (6):**
- [QUERY.md](Blocks-Query) - Dynamic Query container block
- [QUERY-PAGINATION.md](Blocks-Query-Pagination) - Numbered/load-more/infinite-scroll pagination
- [QUERY-FILTER.md](Blocks-Query-Filter) - Faceted filter variations
- [QUERY-RESULTS.md](Blocks-Query-Results) - Query results renderer
- [QUERY-GROUP-HEADER.md](Blocks-Query-Group-Header) - Group-by header block
- [QUERY-NO-RESULTS.md](Blocks-Query-No-Results) - Zero-result state block

**Typography & Navigation:**
- [ADVANCED-HEADING.md](Blocks-Advanced-Heading) - Multi-segment headings with independent typography
- [BREADCRUMBS.md](Blocks-Breadcrumbs) - Navigation breadcrumbs with Schema.org
- [TABLE-OF-CONTENTS.md](Blocks-Table-Of-Contents) - Auto-generated TOC from headings

**Icon Blocks (3):**
- [ICON.md](Blocks-Icon) - SVG icon display
- [ICON-BUTTON.md](Blocks-Icon-Button) - Buttons with icons
- [ICON-LIST.md](Blocks-Icon-List) - Lists with custom icons

**Visual Blocks (9):**
- [CARD.md](Blocks-Card) - Content cards with layouts
- [PILL.md](Blocks-Pill) - Inline badges and tags
- [DIVIDER.md](Blocks-Divider) - Content separators
- [COUNTDOWN-TIMER.md](Blocks-Countdown-Timer) - Live countdowns
- [BLOBS.md](Blocks-Blobs) - Organic animated shapes
- [DYNAMIC-IMAGE.md](Blocks-Dynamic-Image) - Dynamic image with binding support

**Media & Location:**
- [FIFTY-FIFTY.md](Blocks-Fifty-Fifty) - 50/50 split layout with edge-to-edge media
- [MAP.md](Blocks-Map) - Interactive maps (OSM/Google)

**Modals:**
- [MODAL.md](Blocks-Modal) - Modal dialogs and popups
- [MODAL-TRIGGER.md](Blocks-Modal-Trigger) - Modal trigger buttons

**WooCommerce:**
- [PRODUCT-CATEGORIES-GRID.md](Blocks-Product-Categories-Grid) - WooCommerce product categories grid
- [PRODUCT-SHOWCASE-HERO.md](Blocks-Product-Showcase-Hero) - WooCommerce product showcase hero

**Forms (1):**
- [FORM-BUILDER.md](Blocks-Form-Builder) - Complete form system (11 field types)

#### [extensions/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/extensions/)
Documentation for all 16 block extensions that enhance any WordPress block:

**Animation & Effects:**
- [BLOCK-ANIMATIONS.md](Extensions-Block-Animations) - Entrance/exit animations
- [ANIMATION.md](Extensions-Animation) - Animation framework (advanced)
- [REVEAL-CONTROL.md](Extensions-Reveal-Control) - Hover reveal effects
- [HOVER-EFFECTS.md](Extensions-Hover-Effects) - Animated hover interactions

**Scroll Effects:**
- [SCROLL-PARALLAX.md](Extensions-Scroll-Parallax) - Vertical/horizontal parallax
- [TEXT-REVEAL.md](Extensions-Text-Reveal) - Scroll-triggered text reveal
- [EXPANDING-BACKGROUND.md](Extensions-Expanding-Background) - Scroll-driven expanding backgrounds

**Layout & Positioning:**
- [STICKY-HEADER.md](Extensions-Sticky-Header) - Sticky header behavior
- [MAX-WIDTH.md](Extensions-Max-Width) - Content width constraints
- [GRID-SPAN.md](Extensions-Grid-Span) - Grid column spanning
- [GRID-MOBILE-ORDER.md](Extensions-Grid-Mobile-Order) - Mobile grid item reordering

**Interaction:**
- [CLICKABLE-GROUP.md](Extensions-Clickable-Group) - Clickable containers
- [BACKGROUND-VIDEO.md](Extensions-Background-Video) - Video backgrounds

**Responsive & Styling:**
- [RESPONSIVE-VISIBILITY.md](Extensions-Responsive-Visibility) - Device-based visibility
- [CONDITIONAL-VISIBILITY.md](Extensions-Conditional-Visibility) - Conditional block visibility (meta, taxonomy, auth, index)
- [CUSTOM-CSS.md](Extensions-Custom-Css) - Custom CSS per block
- [STYLE-BINDING.md](Extensions-Style-Binding) - CSS property bindings to dynamic data
- [SVG-PATTERNS.md](Extensions-Svg-Patterns) - 31 SVG background patterns
- [TEXT-ALIGNMENT-INHERITANCE.md](Extensions-Text-Alignment-Inheritance) - Alignment inheritance
- [DYNAMIC-TAGS.md](Extensions-Dynamic-Tags) - Bind block text/links/images to live data
- [DRAFT-MODE.md](Extensions-Draft-Mode) - Draft content visibility control

#### [compliance/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/compliance/)
Accessibility and compliance documentation:
- [ACCESSIBILITY-COLOR-CONTRAST-GUIDE.md](Compliance-Accessibility-Color-Contrast-Guide) - Color contrast standards
- [GDPR-COMPLIANCE.md](Compliance-Gdpr-Compliance) - GDPR compliance guide

#### [guides/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/guides/)
Development guides and best practices:
- [AI-ASSISTED-DEVELOPMENT.md](Guides-Ai-Assisted-Development) - AI-assisted development guide
- [BEST-PRACTICES-SUMMARY.md](Guides-Best-Practices-Summary) - Quick reference guide
- [BLOCK-DEVELOPMENT-BEST-PRACTICES-COMPREHENSIVE.md](Guides-Block-Development-Best-Practices-Comprehensive) - Comprehensive guide
- [BLOCK-CONTROLS-ORGANIZATION.md](Guides-Block-Controls-Organization) - Inspector controls patterns
- [CONTROL-REORGANIZATION.md](Guides-Control-Reorganization) - Control reorganization strategies
- [DESIGN-SYSTEM.md](Guides-Design-System) - Design system and tokens

#### [patterns/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/patterns/)
Design patterns and architectural strategies:
- [COLOR-CONTROLS-PATTERN.md](Patterns-Color-Controls-Pattern) - Color control patterns
- [CUSTOM-CSS-FILTERS.md](Patterns-Custom-Css-Filters) - CSS filter patterns
- [PERFORMANCE-CSS-STRATEGY.md](Patterns-Performance-Css-Strategy) - CSS performance optimization
- [WIDTH-CSS-STRATEGY-IMPLEMENTATION.md](Patterns-Width-Css-Strategy-Implementation) - Width strategy implementation
- [WIDTH-LAYOUT-PATTERNS.md](Patterns-Width-Layout-Patterns) - Layout width patterns

#### [planning/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/planning/)
Roadmaps, strategy, and future planning:
- [BLOCK-EXTENSION-STRATEGY.md](Planning-Block-Extension-Strategy) - Extension strategy
- [BLOCKS-FUTURE-IDEAS.md](Planning-Blocks-Future-Ideas) - Future block ideas
- [BLOCKS-ROADMAP.md](Planning-Blocks-Roadmap) - Blocks roadmap
- [EXTENSION-VS-CUSTOM-BLOCKS.md](Planning-Extension-Vs-Custom-Blocks) - Strategic decisions
- [JTBD.md](Planning-Jtbd) - Jobs to be Done framework
- [ROADMAP.md](Planning-Roadmap) - Overall project roadmap

#### [templates/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/templates/)
Code templates and boilerplate:
- [BLOCK-TEMPLATE-EDIT.js](https://github.com/jnealey-godaddy/designsetgo/blob/main/docs/templates/BLOCK-TEMPLATE-EDIT.js) - Block edit.js template

#### [testing/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/testing/)
Testing documentation and strategies:
- [TESTING-ABILITIES-API.md](Testing-Testing-Abilities-Api) - Abilities API testing
- [TESTING.md](Testing-Testing) - General testing guide

#### [troubleshooting/](https://github.com/jnealey-godaddy/designsetgo/tree/main/docs/troubleshooting/)
Debugging and problem-solving guides:
- [HANDLING-LINT-ERRORS.md](Troubleshooting-Handling-Lint-Errors) - Lint error solutions
- [TROUBLESHOOTING.md](Troubleshooting-Troubleshooting) - General troubleshooting

## 📚 Documentation Structure

### Getting Started (New Contributors)

#### [GETTING-STARTED.md](Getting-Started)
Complete step-by-step guide for new contributors:
- **Software prerequisites**: Node.js, Git, Docker Desktop
- **Understanding the stack**: What technologies we use and why
- **Step-by-step setup**: From fork to first contribution
- **Your first change**: Hands-on example walking through a real code change
- **Development tools**: npm scripts, VS Code integration, browser DevTools
- **Common workflows**: Daily development, updating fork, fixing issues
- **Troubleshooting**: Solutions to common setup problems
- **Next steps**: Learning resources and finding issues to work on

**When to use**: First time setting up the project or helping someone else get started.

#### [ARCHITECTURE.md](Architecture)
Deep dive into project architecture and code organization:
- **High-level overview**: Technology stack and core components
- **Complete directory structure**: Every folder explained with purpose
- **Block architecture**: Anatomy of a block, file-by-file breakdown
- **Build system**: Webpack, asset compilation, dependency management
- **Data flow**: How data moves from editor to database to frontend
- **Extension system**: How extensions modify existing blocks
- **PHP backend**: Server-side architecture and registration
- **Testing infrastructure**: E2E and unit test setup
- **AI integration**: WordPress Abilities API architecture

**When to use**: Understanding how the codebase works, onboarding to the project, or making architectural decisions.

#### [../CONTRIBUTING.md](https://github.com/jnealey-godaddy/designsetgo/blob/main/CONTRIBUTING.md)
Complete contribution guide and workflow:
- **Development setup**: Prerequisites and step-by-step installation
- **Project architecture**: Quick overview with links to detailed docs
- **Development workflow**: Creating branches, making changes, testing
- **Code standards**: WordPress patterns, project-specific rules
- **Testing requirements**: What to test before submitting
- **Submitting changes**: Pull request process and checklist
- **Getting help**: Where to ask questions and report issues

**When to use**: Ready to contribute code or submitting a pull request.

#### [AI-ASSISTED-DEVELOPMENT.md](Guides-Ai-Assisted-Development)
Complete guide to AI-assisted development (how this plugin was built):
- **Why AI-assisted development**: Benefits and use cases
- **Getting started with Claude Code**: Installation and setup
- **Available slash commands**: /add-block, /lint, /test, /deploy, and more
- **Best practices**: Effective prompts, iteration, validation
- **Common workflows**: Creating blocks, debugging, refactoring with AI
- **Using other AI tools**: ChatGPT, GitHub Copilot, Abilities API
- **Tips and tricks**: Context management, learning patterns
- **Limitations and validation**: When AI makes mistakes, validation checklist

**When to use**: Using AI tools (Claude Code, ChatGPT, Copilot) to contribute, or curious about how this entire plugin was built with AI.

---

## 🎯 Quick Reference Links

### Critical Patterns (Read First!)

#### Color Controls - MOST IMPORTANT ⚠️
**Location**: [../.claude/CLAUDE.md](https://github.com/jnealey-godaddy/designsetgo/blob/main/.claude/CLAUDE.md#color-controls---critical-pattern)

**Rule**: ALWAYS use `ColorGradientSettingsDropdown`, NEVER use `PanelColorSettings`

```javascript
// CORRECT - Modern WordPress pattern
import {
  __experimentalColorGradientSettingsDropdown as ColorGradientSettingsDropdown,
  __experimentalUseMultipleOriginColorsAndGradients as useMultipleOriginColorsAndGradients,
} from '@wordpress/block-editor';

export default function Edit({ attributes, setAttributes, clientId }) {
  const colorGradientSettings = useMultipleOriginColorsAndGradients();

  return (
    <InspectorControls group="color">
      <ColorGradientSettingsDropdown
        panelId={clientId}
        title={__('Colors', 'designsetgo')}
        settings={[
          {
            label: __('Text Color', 'designsetgo'),
            colorValue: textColor,
            onColorChange: (color) =>
              setAttributes({ textColor: color || '' }),
            clearable: true,
          },
        ]}
        {...colorGradientSettings}
      />
    </InspectorControls>
  );
}
```

**Why This Matters**:
- All 13 existing blocks use this pattern (migrated 2025-11-08)
- PanelColorSettings is deprecated and will be removed
- Places controls in Styles tab (better UX, WordPress standard)

### Reference Documents

#### [BEST-PRACTICES-SUMMARY.md](Guides-Best-Practices-Summary)
- **Use for**: Quick reference during development
- **Contains**: Critical rules, decision trees, copy-paste patterns
- **Read time**: 5-10 minutes

#### [BLOCK-DEVELOPMENT-BEST-PRACTICES-COMPREHENSIVE.md](Guides-Block-Development-Best-Practices-Comprehensive)
- **Use for**: Deep understanding of patterns and rationale
- **Contains**: 15 major topics with real-world examples
- **Read time**: 30-45 minutes

#### [BLOCK-TEMPLATE-EDIT.js](https://github.com/jnealey-godaddy/designsetgo/blob/main/docs/templates/BLOCK-TEMPLATE-EDIT.js)
- **Use for**: Starting point for new blocks
- **Contains**: Fully commented template with all critical patterns
- **Copy this file** when creating new blocks

### Specialized Guides

#### [WORDPRESS-BLOCK-EDITOR-BEST-PRACTICES.md](Guides-Wordpress-Block-Editor-Best-Practices)
WordPress block editor and FSE compatibility:
- Block.json configuration
- Supports properties
- Testing checklist
- Pattern creation

#### [BLOCK-CONTROLS-ORGANIZATION.md](Guides-Block-Controls-Organization)
Inspector controls organization:
- Settings tab vs Styles tab
- Block Supports usage
- Panel structure

## 🎯 Common Tasks

### Creating a New Block
1. Copy [BLOCK-TEMPLATE-EDIT.js](https://github.com/jnealey-godaddy/designsetgo/blob/main/docs/templates/BLOCK-TEMPLATE-EDIT.js) to `src/blocks/{block-name}/edit.js`
2. Update block.json with proper supports (see [WordPress Block Editor Best Practices](Guides-Wordpress-Block-Editor-Best-Practices))
3. Implement save.js matching edit.js structure
4. Add color controls using ColorGradientSettingsDropdown pattern
5. Test in editor and frontend

### Adding Color Controls to Existing Block
1. Add imports:
   ```javascript
   import {
     __experimentalColorGradientSettingsDropdown as ColorGradientSettingsDropdown,
     __experimentalUseMultipleOriginColorsAndGradients as useMultipleOriginColorsAndGradients,
   } from '@wordpress/block-editor';
   ```
2. Add `clientId` to function signature
3. Add `useMultipleOriginColorsAndGradients()` hook
4. Replace PanelColorSettings with ColorGradientSettingsDropdown in Styles tab

See [BLOCK-TEMPLATE-EDIT.js](https://github.com/jnealey-godaddy/designsetgo/blob/main/docs/templates/BLOCK-TEMPLATE-EDIT.js) for complete example.

### Refactoring Large Files
1. Check file line count: `wc -l src/blocks/{block-name}/edit.js`
2. If >300 lines, extract components and utilities
3. Extract components into `components/` directory
4. Extract utilities into `utils/` directory
5. Keep index.js focused on registration only

## 📊 Project Statistics

### Block Count
- **Total blocks**: 53 (across 8+ categories)
- **Layout blocks**: 3 (Row, Section, Grid)
- **Form blocks**: 13 (Form Builder + 11 field types)
- **Interactive blocks**: 15 (Tabs, Accordion, Modal, Modal Trigger, Flip Card, Slider, Scroll Slides, Sticky Sections, Scroll Marquee, Scroll Accordion, Image Accordion, Counter Group, Progress Bar, Comparison Table, Timeline)
- **Dynamic Query blocks**: 6 (Query, Pagination, Filter, Results, Group Header, No Results)
- **Typography & Navigation**: 3 (Advanced Heading, Breadcrumbs, Table of Contents)
- **Visual blocks**: 9 (160+ Icons, Icon Button, Icon List, Pills, Cards, Dividers, Countdown, Blobs, Dynamic Image)
- **Media & Location**: 2 (Fifty Fifty, Map)
- **WooCommerce blocks**: 2 (Product Categories Grid, Product Showcase Hero)
- **Extensions**: 16

### Code Quality
- **Color controls**: 100% modern (all blocks using ColorGradientSettingsDropdown)
- **Zero PanelColorSettings instances** remaining in codebase
- **File size target**: < 300 lines per file

## 🔍 Finding Information

### "How do I add color controls?"
→ [../.claude/CLAUDE.md](https://github.com/jnealey-godaddy/designsetgo/blob/main/.claude/CLAUDE.md#color-controls---critical-pattern) or [BLOCK-TEMPLATE-EDIT.js](https://github.com/jnealey-godaddy/designsetgo/blob/main/docs/templates/BLOCK-TEMPLATE-EDIT.js)

### "What's the proper block structure?"
→ [BEST-PRACTICES-SUMMARY.md](Guides-Best-Practices-Summary) or [BLOCK-DEVELOPMENT-BEST-PRACTICES-COMPREHENSIVE.md](Guides-Block-Development-Best-Practices-Comprehensive)

### "How do I make my block FSE-compatible?"
→ [WordPress Block Editor Best Practices](Guides-Wordpress-Block-Editor-Best-Practices)

### "My file is too large, how do I refactor?"
→ [Best Practices Summary](Guides-Best-Practices-Summary) (see file size and extraction patterns)

### "Should I use Block Supports or custom controls?"
→ [BLOCK-CONTROLS-ORGANIZATION.md](Guides-Block-Controls-Organization)

## 🎓 Learning Path

### Beginner
1. Read [BEST-PRACTICES-SUMMARY.md](Guides-Best-Practices-Summary) - Critical rules
2. Copy [BLOCK-TEMPLATE-EDIT.js](https://github.com/jnealey-godaddy/designsetgo/blob/main/docs/templates/BLOCK-TEMPLATE-EDIT.js) - Build first block
3. Read [WordPress Block Editor Best Practices](Guides-Wordpress-Block-Editor-Best-Practices) - Make it compatible

### Intermediate
1. Read [BLOCK-DEVELOPMENT-BEST-PRACTICES-COMPREHENSIVE.md](Guides-Block-Development-Best-Practices-Comprehensive) - Deep understanding
2. Review [BLOCK-CONTROLS-ORGANIZATION.md](Guides-Block-Controls-Organization) - Better UX patterns
3. Study [Design System](Guides-Design-System) - Proper styling

### Advanced
1. Review [Block Extension Strategy](Planning-Block-Extension-Strategy) - Extension architecture
2. Study [Color Controls Pattern](Patterns-Color-Controls-Pattern) - Advanced patterns
3. Contribute patterns back to [../.claude/CLAUDE.md](https://github.com/jnealey-godaddy/designsetgo/blob/main/.claude/CLAUDE.md)

## 📝 Contributing to Documentation

When you discover new patterns or best practices:

1. **Critical patterns** → Add to [../.claude/CLAUDE.md](https://github.com/jnealey-godaddy/designsetgo/blob/main/.claude/CLAUDE.md)
2. **Quick reference** → Add to [BEST-PRACTICES-SUMMARY.md](Guides-Best-Practices-Summary)
3. **Deep explanations** → Add to [BLOCK-DEVELOPMENT-BEST-PRACTICES-COMPREHENSIVE.md](Guides-Block-Development-Best-Practices-Comprehensive)
4. **Specialized topics** → Create new guide or update existing specialized guide in appropriate folder

---

**Last Updated**: 2026-04-26
**Plugin Version**: 2.1.0
**WordPress Compatibility**: 6.7+

---

> *Auto-generated from [`docs/README.md`](https://github.com/jnealey-godaddy/designsetgo/blob/main/docs/README.md). To update, edit the source file and changes will sync on next push to main.*
