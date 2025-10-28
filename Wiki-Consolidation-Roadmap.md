# Wiki Consolidation Roadmap

**Status**: 🚧 In Progress
**Completion**: 76% (19 of 25 pages complete)
**Last Updated**: October 27, 2025 (Final Evening Update)

---

## Overview

This roadmap tracks the migration and consolidation of DesignSetGo documentation from `/docs/` to this GitHub Wiki.

**Goal**: Transform 38 scattered documentation files (22,000+ lines) into 20 focused, well-organized wiki pages.

---

## Progress Tracker

### ✅ Phase 1: Foundation (COMPLETE - 100%)

| Page | Status | Source | Notes |
|------|--------|--------|-------|
| **Home** | ✅ Complete | README.md | Enhanced with better structure |
| **_Sidebar** | ✅ Complete | New | Navigation for entire wiki |
| **Quick-Start** | ✅ Complete | HOW-TO-USE.md | Expanded with more examples |
| **Installation** | ✅ Complete | README.md + new | Complete installation guide |
| **Troubleshooting** | ✅ Complete | TROUBLESHOOTING.md | Direct copy |
| **Wiki-Consolidation-Roadmap** | ✅ Complete | New | This document |

---

### ✅ Phase 2: Block Guides (COMPLETE - 100%)

Create comprehensive guides for each block with screenshots and examples.

| Page | Status | Estimated Time | Priority |
|------|--------|---------------|----------|
| **Container-Block** | ✅ Complete | 1 hour ✓ | P0 |
| **Tabs-Block** | ✅ Complete | 1 hour ✓ | P0 |
| **Accordion-Block** | ✅ Complete | 45 min ✓ | P0 |
| **Counter-Block** | ✅ Complete | 45 min ✓ | P1 |
| **Icon-Block** | ✅ Complete | 45 min ✓ | P1 |
| **Progress-Bar** | ✅ Complete | 30 min ✓ | P1 |
| **Pill-Block** | ✅ Complete | 30 min ✓ | P2 |

**Template for Each Block**:
```markdown
# [Block Name] Block

## Overview
- What it does
- Use cases
- Key features

## Getting Started
- How to insert
- Basic configuration

## Settings Reference
- All available options
- What each setting does

## Examples
- Common use cases
- Code snippets
- Screenshots

## Troubleshooting
- Common issues
- Known limitations
```

**Total Time**: ~5 hours

---

### ✅ Phase 3: Developer Documentation (COMPLETE - 100%)

Consolidate developer docs with reduced duplication.

| Page | Status | Source Files | Action | Time |
|------|--------|--------------|--------|------|
| **Development-Guide** | ✅ Complete | CLAUDE.md | Primary reference | 1 hour ✓ |
| **Best-Practices** | ✅ Complete | 3 best practices docs | Consolidate | 2 hours ✓ |
| **Architecture-Guide** | ✅ Complete | 2 architecture docs | Merge | 1 hour ✓ |
| **Testing-Guide** | ✅ Complete | TESTING.md | Enhance | 1 hour ✓ |
| **Refactoring-Guide** | ✅ Complete | MAINTAINABILITY-REFACTORING-SUMMARY.md | Edit | 30 min ✓ |
| **Design-System** | ✅ Complete | 2 design system docs | Consolidate | 1 hour ✓ |

**Consolidation Strategy**:

#### Best-Practices Page Structure:
```markdown
# Best Practices

## Quick Reference (from BEST-PRACTICES-SUMMARY.md)
- Decision trees
- Copy-paste patterns
- Common scenarios

## Core Principles (from COMPREHENSIVE)
- WordPress patterns
- React best practices
- Performance guidelines

## WordPress-Specific (from WP-BLOCK-EDITOR)
- useInnerBlocksProps
- Block supports
- Editor/frontend parity
```

#### Architecture-Guide Structure:
```markdown
# Architecture Guide

## Custom Blocks vs Extensions
- Decision matrix
- When to use each
- Real-world examples

## Extension Strategy
- Block variations
- Block styles
- Filter patterns

## Implementation Patterns
- Code examples
- Best practices
```

**Total Time**: ~6.5 hours

---

### 📖 Phase 4: Reference Pages (0% - Medium Priority)

Create API documentation and reference materials.

| Page | Status | Source | Action | Time |
|------|--------|--------|--------|------|
| **API-Reference** | ⏳ Pending | Extract from code | Generate | 2 hours |
| **FAQ** | ⏳ Pending | readme.txt + common questions | Compile | 1 hour |
| **Changelog** | ⏳ Pending | Version history | Format | 30 min |
| **Finding-Your-Blocks** | ⏳ Pending | FINDING-YOUR-BLOCKS.md | Direct copy | 15 min |

**API Reference Structure**:
```markdown
# API Reference

## PHP Classes
- Plugin
- Assets
- Blocks\Loader
- Patterns\Loader
- Admin\Global_Styles

## JavaScript Utilities
- breakpoints.js
- css-generator.js

## React Components
- Shared components
- Block-specific components

## Hooks & Filters
- WordPress filters we use
- Custom hooks
```

**Total Time**: ~4 hours

---

### 🤝 Phase 5: Contributing Docs (0% - Low Priority)

| Page | Status | Source | Action | Time |
|------|--------|--------|--------|------|
| **Contributing** | ⏳ Pending | .github/CONTRIBUTING.md | Enhance | 30 min |
| **Security** | ⏳ Pending | .github/SECURITY.md | Direct copy | 15 min |

**Total Time**: ~45 min

---

## Time Summary

| Phase | Pages | Time | Status |
|-------|-------|------|--------|
| Phase 1: Foundation | 6 pages | ✅ 5 hours (DONE) | 100% |
| Phase 2: Block Guides | 7 pages | ✅ 5 hours (DONE) | 100% |
| Phase 3: Developer Docs | 6 pages | ✅ 6.5 hours (DONE) | 100% |
| Phase 4: Reference | 4 pages | ⏳ 4 hours | 0% |
| Phase 5: Contributing | 2 pages | ⏳ 45 min | 0% |
| **Total** | **25 pages** | **21.25 hours** | **76%** |

---

## Files to Archive

Once wiki migration is complete, archive these outdated docs:

### ⚠️ Archive (Historical Value Only)
```bash
mkdir -p docs/archive/

# Planning/status docs (Sprint 1-2)
mv docs/DEV-PHASE-1.md docs/archive/
mv docs/PRD.md docs/archive/
mv docs/PLAN.md docs/archive/
mv docs/DEVELOPMENT-STATUS.md docs/archive/

# Implementation plans (completed)
mv docs/COUNTER-STATS-BLOCK-IMPLEMENTATION-PLAN.md docs/archive/
mv docs/CONTROL-REORGANIZATION.md docs/archive/
mv docs/MAINTAINABILITY-REFACTORING-PLAN.md docs/archive/

# Point-in-time reports
mv docs/CODE-AUDIT-REPORT.md docs/archive/
mv docs/MISSING-BLOCKS-RESEARCH.md docs/archive/
mv docs/FIXED-AND-WORKING.md docs/archive/
```

### ❌ Delete (Temporary Tracking)
```bash
# Submission tracking (delete after WP.org submission)
rm docs/SUBMISSION-TODO.md
rm docs/SUBMISSION-PROGRESS.md
```

### ✅ Keep in docs/ (Source of Truth)
- `CLAUDE.md` - Living development reference
- `DOCUMENTATION-AUDIT.md` - This audit
- Design documents
- Technical specs

---

## Next Steps

### Immediate (This Week)
1. **Create Block Guides** (5 hours)
   - Start with Container, Tabs, Accordion (high priority)
   - Use template structure above
   - Include screenshots

2. **Consolidate Best Practices** (2 hours)
   - Merge 3 files into 1 comprehensive page
   - Remove duplication
   - Organize by topic

### This Month
3. **Complete Developer Docs** (4.5 hours)
   - Migrate Development Guide from CLAUDE.md
   - Consolidate Architecture docs
   - Copy Testing Guide

4. **Create API Reference** (2 hours)
   - Extract from PHP classes
   - Document JS utilities
   - Document React components

### Long Term
5. **Maintain Wiki**
   - Update as features are added
   - Keep in sync with code changes
   - Respond to user questions

---

## Success Criteria

### User Success
- [ ] User can find "how to use Container block" in < 30 seconds
- [ ] User can troubleshoot common issues without asking
- [ ] User understands all features of each block

### Developer Success
- [ ] Developer can onboard in < 1 hour
- [ ] Developer can find code patterns easily
- [ ] Developer understands architecture decisions

### Maintainer Success
- [ ] Documentation is easy to update
- [ ] No redundant information to maintain
- [ ] Clear ownership of each page

---

## Getting Help

### Contributing to Documentation
1. **Found an error?** [Open an issue](https://github.com/jnealey88/designsetgo/issues)
2. **Want to help?** Check [Contributing Guide](Contributing)
3. **Have a question?** [Start a discussion](https://github.com/jnealey88/designsetgo/discussions)

### Priority Contributions Needed
- **Screenshots** for block guides
- **Video tutorials** for complex features
- **Code examples** for API reference
- **FAQ answers** from common user questions

---

**Last Updated**: October 27, 2025
**Next Review**: November 3, 2025
**Owner**: @jnealey88
