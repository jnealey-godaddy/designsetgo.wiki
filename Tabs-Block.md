# Tabs Block

Create tabbed interfaces with icons, deep linking, and responsive accordion mode for mobile devices.

---

## Overview

### What is the Tabs Block?

The Tabs block creates interactive tabbed content that allows users to switch between different content panels. It's perfect for organizing related information in a compact, user-friendly format.

### Key Features

| Feature | Description |
|---------|-------------|
| **Icons** | Add icons to tab labels for visual interest |
| **Deep Linking** | Link directly to specific tabs via URL (#tab-name) |
| **Mobile Modes** | Accordion, dropdown, or tabs on mobile devices |
| **4 Tab Styles** | Default, Pills, Underline, Minimal |
| **Vertical Tabs** | Display tabs vertically instead of horizontally |
| **Keyboard Navigation** | Full keyboard support (Arrow keys, Tab, Enter) |
| **Accessibility** | ARIA labels, roles, and screen reader support |
| **Customizable Colors** | Control tab colors, active state, borders |

### Best Used For

- **Product Features**: Different features in separate tabs
- **FAQ Sections**: Questions grouped by category
- **Pricing Tiers**: Different pricing plans
- **Documentation**: API references, guides, tutorials
- **Team Bios**: Individual team member profiles
- **Service Offerings**: Different service categories

---

## Getting Started

### Inserting the Block

1. Click **(+)** → Search "tabs"
2. Select **Tabs** under DesignSetGo category
3. Or type `/tabs` in an empty paragraph

### Initial Setup

When you insert a Tabs block, you get:
- 2 default tabs ("Tab 1", "Tab 2")
- Horizontal orientation
- Default tab style
- Empty content panels

**First Steps**:
1. **Rename tabs**: Click tab label to edit
2. **Add content**: Click inside each tab panel to add blocks
3. **Add more tabs**: Click "+ Add Tab" button
4. **Customize appearance**: Use sidebar settings

---

## Tab Orientation

### Horizontal Tabs (Default)

Tabs appear across the top, content below.

```
┌───────┬───────┬───────┐
│ Tab 1 │ Tab 2 │ Tab 3 │ ← Tabs
├───────┴───────┴───────┤
│                       │
│    Content Panel      │ ← Active tab content
│                       │
└───────────────────────┘
```

**Best for**:
- Most use cases
- Desktop-first designs
- When you have 2-6 tabs

### Vertical Tabs

Tabs appear on the left, content on the right.

```
┌────────┬──────────────────┐
│ Tab 1  │                  │
├────────┤                  │
│ Tab 2  │  Content Panel   │ ← Active tab content
├────────┤                  │
│ Tab 3  │                  │
└────────┴──────────────────┘
     ↑
   Tabs
```

**Best for**:
- Long tab labels
- Many tabs (7+)
- Sidebar navigation style
- Documentation layouts

**To enable**:
Settings → **Orientation** → Vertical

---

## Tab Styles

### 1. Default
Classic tabs with borders and background colors.

```
┌───────┬───────┬───────┐
│ Active│  Tab  │  Tab  │
└───────┴───────┴───────┘
```

**Characteristics**:
- Border around active tab
- Background color for active tab
- Traditional appearance
- Good for professional sites

### 2. Pills
Rounded tabs that look like buttons.

```
╭───────╮ ╭──────╮ ╭──────╮
│ Active│ │ Tab  │ │ Tab  │
╰───────╯ ╰──────╯ ╰──────╯
```

**Characteristics**:
- Rounded corners
- Button-like appearance
- Modern, friendly look
- Good for casual sites

### 3. Underline
Minimal tabs with underline for active tab.

```
  Active     Tab      Tab
  ─────
```

**Characteristics**:
- Minimalist design
- Underline on active tab only
- Clean, modern look
- Good for content-focused sites

### 4. Minimal
Text-only tabs with subtle active state.

```
  Active     Tab      Tab
    •
```

**Characteristics**:
- No borders or backgrounds
- Subtle dot or color change for active tab
- Ultra-minimal design
- Good for elegant sites

**To change style**:
Settings → **Tab Style** → Select style

---

## Adding Tabs

### Add New Tab

1. Select the Tabs block (click outline)
2. Click **"+ Add Tab"** button at the bottom
3. Or use Block Toolbar → **Add Tab** button

### Reorder Tabs

**Method 1: Drag & Drop**
1. Click and hold tab label
2. Drag to new position
3. Drop in place

**Method 2: Move Buttons**
1. Select tab (click outline in List View)
2. Use ↑ ↓ buttons in toolbar

### Remove Tab

1. Click tab to select it
2. Press **Delete** key
3. Or use **(⋮)** menu → **Remove Tab**

**Warning**: Deleting a tab deletes all content inside it. This cannot be undone.

---

## Tab Icons

### Adding Icons

1. Select a Tab (not the Tabs parent)
2. In sidebar, find **Icon** setting
3. Click **Select Icon** button
4. Choose from 500+ icons
5. Icon appears before tab label

### Icon Position

- **Before Label** (default): Icon | Tab Label
- **After Label**: Tab Label | Icon
- **Icon Only**: Just the icon (no label text)

**To change**:
Tab settings → **Icon Position** → Select position

### Icon Customization

- **Size**: Small, Medium, Large, Custom (px)
- **Color**: Inherits tab color by default, or set custom
- **Remove**: Click **Remove Icon** button

**Use cases**:
- Feature tabs (🎨 Design, 💻 Development, 📊 Marketing)
- Step-by-step processes (1️⃣, 2️⃣, 3️⃣)
- Category indicators (📁 Documents, 🖼️ Images, 🎵 Audio)

---

## Deep Linking

Deep linking allows users to link directly to a specific tab using URL hashes.

### How It Works

When enabled:
1. Each tab gets a unique URL hash: `#tab-name`
2. Clicking a tab updates the URL
3. Visiting URL with hash automatically opens that tab
4. Great for sharing specific content

### Enabling Deep Linking

Settings → **Enable Deep Linking** → Toggle On

### URL Format

```
https://yoursite.com/page#tab-label-name

Examples:
https://yoursite.com/pricing#enterprise
https://yoursite.com/docs#api-reference
https://yoursite.com/team#leadership
```

### Tab Slugs

Tab slugs are automatically generated from tab labels:
- **Label**: "API Reference"
- **Slug**: `#api-reference`

**Rules**:
- Lowercase
- Spaces become hyphens
- Special characters removed
- Unique per page

### Use Cases

- **Documentation**: Link to specific API methods
- **FAQ**: Link to specific question categories
- **Support**: Link users to relevant help sections
- **Marketing**: Track which tabs users visit most

---

## Mobile Responsiveness

### Mobile Modes

Choose how tabs display on mobile devices:

#### 1. Accordion (Default)

Tabs convert to accordion on mobile:

```
┌──────────────────┐
│ ▼ Tab 1          │
├──────────────────┤
│ Content here...  │
├──────────────────┤
│ ▶ Tab 2          │
├──────────────────┤
│ ▶ Tab 3          │
└──────────────────┘
```

**Best for**:
- Long content in each tab
- Touch-friendly interaction
- Most use cases

#### 2. Dropdown

Tabs become a dropdown selector:

```
┌──────────────────┐
│ Select Tab ▼     │ ← Dropdown
├──────────────────┤
│ Content here...  │
└──────────────────┘
```

**Best for**:
- Many tabs (10+)
- Short content sections
- When screen space is limited

#### 3. Tabs

Keep tabs as tabs on mobile:

```
┌──┬──┬──┬──┐
│T1│T2│T3│T4│ ← Scrollable tabs
├──┴──┴──┴──┤
│  Content  │
└───────────┘
```

**Best for**:
- Few tabs (2-4)
- Short tab labels
- Horizontal scrolling is acceptable

**To change**:
Settings → **Mobile Mode** → Select mode

### Mobile Breakpoint

Customize when mobile mode activates:

- **768px** (default): Tablets and below
- **1024px**: Tablets and smaller desktops
- **600px**: Small tablets and phones only
- **Custom**: Any pixel value

Settings → **Mobile Breakpoint** → Enter value

---

## Tab Alignment

Control how tabs are aligned horizontally:

### Left (Default)
```
┌───┬───┬───┐
│ 1 │ 2 │ 3 │
└───┴───┴───┴──────────────────┘
```

### Center
```
      ┌───┬───┬───┐
      │ 1 │ 2 │ 3 │
──────┴───┴───┴───┴────────────┘
```

### Right
```
                   ┌───┬───┬───┐
                   │ 1 │ 2 │ 3 │
──────────────────┴───┴───┴───┴─┘
```

### Justified (Full Width)
```
┌──────┬──────┬──────┐
│  1   │  2   │  3   │
└──────┴──────┴──────┴───────────┘
```

**To change**:
Settings → **Alignment** → Select option

---

## Color Customization

### Tab Colors (Inactive State)

- **Tab Text Color**: Color of tab label text
- **Tab Background Color**: Background color of tab
- **Tab Border Color**: Border color (for Default style)

### Active Tab Colors

- **Active Tab Text Color**: Color when tab is selected
- **Active Tab Background Color**: Background when selected

### Content Panel

- **Content Background**: Background of tab content area
- **Content Border**: Border around content area

**To customize**:
Settings → **Colors** panel → Pick colors

**Color Tips**:
- Ensure sufficient contrast (WCAG AA: 4.5:1 minimum)
- Use theme colors for consistency
- Active state should be visually distinct
- Test with color blindness simulators

---

## Settings Reference

### Tabs Block Settings

| Setting | Options | Default | Description |
|---------|---------|---------|-------------|
| **Orientation** | Horizontal, Vertical | Horizontal | Tab layout direction |
| **Alignment** | Left, Center, Right, Justified | Left | Tab horizontal alignment |
| **Tab Style** | Default, Pills, Underline, Minimal | Default | Visual style of tabs |
| **Gap** | CSS value | 8px | Space between tabs |
| **Mobile Mode** | Accordion, Dropdown, Tabs | Accordion | Mobile display mode |
| **Mobile Breakpoint** | Number (px) | 768 | When mobile mode activates |
| **Enable Deep Linking** | Boolean | Off | URL hash navigation |

### Individual Tab Settings

| Setting | Type | Description |
|---------|------|-------------|
| **Tab Label** | Text | Displayed tab name |
| **Icon** | Icon picker | Optional icon |
| **Icon Position** | Before, After, Only | Icon placement |
| **Icon Size** | Small, Medium, Large, Custom | Icon dimensions |
| **Anchor ID** | Text | Custom URL hash (advanced) |

---

## Common Use Cases

### Use Case 1: Product Feature Tabs

**Goal**: Show product features in organized tabs.

**Setup**:
1. Insert Tabs block
2. Create tabs for each feature:
   - "Overview" (🏠 icon)
   - "Features" (⚡ icon)
   - "Pricing" (💰 icon)
   - "Support" (🛟 icon)
3. **Tab Style**: Pills
4. **Alignment**: Center
5. Add content in each tab panel

**Result**: Clean, icon-based product navigation.

---

### Use Case 2: FAQ with Deep Linking

**Goal**: Categorized FAQs with shareable links.

**Setup**:
1. Insert Tabs block
2. **Enable Deep Linking**: On
3. Create category tabs:
   - "Getting Started"
   - "Billing"
   - "Technical"
   - "Account"
4. **Tab Style**: Underline
5. Add FAQ accordions inside each tab

**Result**: Users can share links like `/faq#billing`.

---

### Use Case 3: Vertical Documentation Sidebar

**Goal**: Documentation with sidebar navigation.

**Setup**:
1. Insert Tabs block
2. **Orientation**: Vertical
3. **Tab Style**: Minimal
4. Create section tabs:
   - "Introduction"
   - "Installation"
   - "Configuration"
   - "API Reference"
   - "Troubleshooting"
5. Add documentation content in each tab

**Result**: Sidebar-style documentation navigation.

---

### Use Case 4: Responsive Team Profiles

**Goal**: Team member bios that work on all devices.

**Setup**:
1. Insert Tabs block
2. **Mobile Mode**: Accordion
3. **Mobile Breakpoint**: 768px
4. Create tabs for each team member
5. Add photo, bio, contact info in each tab

**Result**: Tabs on desktop, accordion on mobile.

---

## Keyboard Navigation

Full keyboard support for accessibility:

| Key | Action |
|-----|--------|
| **Tab** | Move focus to tabs |
| **→ / ←** | Navigate between tabs |
| **↓ / ↑** | Navigate tabs (vertical orientation) |
| **Enter / Space** | Activate focused tab |
| **Home** | First tab |
| **End** | Last tab |

---

## Accessibility

### ARIA Attributes

The Tabs block includes proper ARIA markup:

```html
<div role="tablist">
  <button role="tab" aria-selected="true" aria-controls="panel-1">
    Tab 1
  </button>
  <button role="tab" aria-selected="false" aria-controls="panel-2">
    Tab 2
  </button>
</div>

<div role="tabpanel" id="panel-1" aria-labelledby="tab-1">
  Tab 1 content
</div>
```

### Screen Reader Support

- Tab labels announced correctly
- Active state communicated
- Content panels associated with tabs
- Keyboard navigation instructions

### Best Practices

✅ **Do**:
- Use clear, descriptive tab labels
- Ensure sufficient color contrast
- Test with keyboard only
- Test with screen reader
- Keep tab labels concise (1-3 words)

❌ **Don't**:
- Use color as the only indicator
- Create too many tabs (>10)
- Use tiny click targets on mobile
- Nest tabs inside tabs
- Use confusing or vague labels

---

## Troubleshooting

### Tabs Not Switching

**Problem**: Clicking tabs doesn't change content.

**Solutions**:
1. **Check JavaScript**: View browser console for errors
2. **Clear cache**: Hard refresh (Ctrl+Shift+R)
3. **Check for conflicts**: Disable other plugins temporarily
4. **Rebuild** (dev): `npm run build`

### Deep Linking Not Working

**Problem**: URL hash doesn't open correct tab.

**Solutions**:
1. **Enable Deep Linking**: Check toggle in settings
2. **Check URL format**: Should be `#tab-label-slug`
3. **Verify unique IDs**: Each tab needs unique slug
4. **Test in new tab**: Open link in incognito/private window

### Icons Not Showing

**Problem**: Icons not visible after selection.

**Solutions**:
1. **Check icon library loaded**: View Network tab in DevTools
2. **Verify icon name**: Ensure icon exists in library
3. **Clear cache**: Browser and WordPress cache
4. **Check CSS**: Ensure styles not overridden

### Mobile Mode Not Activating

**Problem**: Tabs stay same on mobile.

**Solutions**:
1. **Check breakpoint**: Verify Mobile Breakpoint value
2. **Test real device**: Emulation may not be accurate
3. **Check viewport meta tag**: Ensure responsive design enabled
4. **Inspect CSS**: Check media queries in DevTools

---

## Advanced Techniques

### Custom Tab Slugs

Override auto-generated slugs:

1. Select individual Tab
2. Settings → **Advanced** → **Anchor**
3. Enter custom slug (no #)
4. URL becomes: `#your-custom-slug`

**Use case**: SEO-friendly slugs, consistent URLs.

### Nested Tabs

You can nest Tabs blocks (use sparingly):

```
Parent Tabs (Categories)
├─ Category 1
│  └─ Child Tabs (Subcategories)
├─ Category 2
│  └─ Child Tabs
└─ Category 3
```

**Warning**: Can confuse users. Consider alternatives.

### Tabs in Patterns

Save tab configurations as patterns:

1. Design your tabs
2. **(⋮)** menu → **Create Pattern**
3. Name it (e.g., "FAQ Tabs Template")
4. Reuse via Pattern inserter

---

## Tips & Best Practices

### Content Organization

✅ **Do**:
- Group related content
- Keep tabs balanced (similar content length)
- Use logical order (chronological, alphabetical, importance)
- Limit to 2-8 tabs for best UX

❌ **Don't**:
- Mix unrelated topics
- Create one giant tab and several tiny ones
- Use random order
- Create 15+ tabs (overwhelming)

### Performance

✅ **Do**:
- Lazy load tab content (built-in)
- Optimize images in tab panels
- Keep tab content concise
- Use efficient layouts

❌ **Don't**:
- Load all content at once
- Use auto-playing videos in tabs
- Create deeply nested tab structures
- Embed heavy iframes in every tab

### Mobile Design

✅ **Do**:
- Test on real mobile devices
- Use Accordion mode for most cases
- Ensure tap targets are 44px minimum
- Test with touch gestures

❌ **Don't**:
- Assume desktop layout works on mobile
- Use tiny fonts in tab labels
- Create horizontal scrolling tabs (unless intentional)
- Hide essential content in tabs

---

## Related Blocks

- **[Accordion Block](Accordion-Block)** - Collapsible panels
- **[Container Block](Container-Block)** - Layout container
- **Toggle** (future) - Simple show/hide content

**Tabs vs Accordion**:
- Use **Tabs** when: Users need to compare content across sections
- Use **Accordion** when: Content is independent, users read sequentially

---

## Support

### Need Help?
- **[Troubleshooting Guide](Troubleshooting)** - Common issues
- **[FAQ](FAQ)** - Frequently asked questions
- **[GitHub Issues](https://github.com/jnealey88/designsetgo/issues)** - Report bugs

### Further Reading
- **[Quick Start](Quick-Start)** - Getting started
- **[Accordion Block](Accordion-Block)** - Related block
- **[Best Practices](Best-Practices)** - Development patterns

---

[← Container Block](Container-Block) | [Home](Home) | [Accordion Block →](Accordion-Block)
