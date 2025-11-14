# Accordion Block

Create accessible accordion sections with customizable icons and behavior - perfect for FAQs, content organization, and progressive disclosure.

---

## Overview

### What is the Accordion Block?

The Accordion block creates collapsible content panels that users can expand and collapse. It's ideal for organizing information in a space-efficient way while maintaining scanability.

### Key Features

| Feature | Description |
|---------|-------------|
| **Collapsible Panels** | Expand/collapse content on click |
| **Icon Styles** | 4 styles (Chevron, Plus/Minus, Caret, None) |
| **Icon Position** | Left or right side of title |
| **Open Modes** | Single or multiple panels open |
| **Initial State** | None, first, or all panels open |
| **Custom Colors** | Open and hover state colors |
| **Borders** | Between items or gaps |
| **Keyboard Navigation** | Full keyboard support |
| **Accessibility** | ARIA attributes, screen reader support |

### Best Used For

- **FAQs** - Frequently Asked Questions
- **Product Details** - Specifications, features, reviews
- **Documentation** - API references, guides
- **Tutorials** - Step-by-step instructions
- **Terms & Policies** - Privacy, terms of service
- **Troubleshooting** - Common issues and solutions

---

## Getting Started

### Inserting the Block

1. Click **(+)** → Search "accordion"
2. Select **Accordion** under DesignSetGo category
3. Or type `/accordion` in an empty paragraph

### Initial Setup

When you insert an Accordion block, you get:
- 2 accordion items by default
- Chevron icon on the right
- First item open
- Border between items

**First Steps**:
1. **Edit titles**: Click each title to rename
2. **Add content**: Click inside panel to add blocks
3. **Add more items**: Click "+ Add Accordion Item"
4. **Customize behavior**: Use sidebar settings

---

## Accordion Behavior

### Allow Multiple Open

Control whether multiple panels can be open simultaneously.

#### Single Panel Mode (Default)
```
▼ Question 1      ← Open
  Answer...

▶ Question 2      ← Closed

▶ Question 3      ← Closed
```

**Behavior**: Clicking a new panel closes the currently open one.

**Best for**:
- FAQs where users read one at a time
- Mutually exclusive content
- Limited screen space

**To enable**: Settings → **Allow Multiple Open** → Off

#### Multiple Panels Mode
```
▼ Question 1      ← Open
  Answer...

▼ Question 2      ← Open
  Answer...

▶ Question 3      ← Closed
```

**Behavior**: Multiple panels can be open at once.

**Best for**:
- Comparing content across panels
- Reference documentation
- When users need multiple sections

**To enable**: Settings → **Allow Multiple Open** → On

---

## Initial State

Control which panels are open when page loads.

### None Open (Default for some themes)
```
▶ Item 1
▶ Item 2
▶ Item 3
```

**Best for**:
- Clean initial view
- Long lists (10+ items)
- Progressive disclosure

### First Open (Default)
```
▼ Item 1    ← Open
  Content...
▶ Item 2
▶ Item 3
```

**Best for**:
- Guiding users to start
- Most common questions first
- Tutorial sequences

### All Open
```
▼ Item 1
  Content...
▼ Item 2
  Content...
▼ Item 3
  Content...
```

**Best for**:
- Short lists (2-4 items)
- Print-friendly pages
- Overview presentations

**To change**: Settings → **Initially Open** → Select option

---

## Icon Styles

### 1. Chevron (Default)
```
▼ Expanded Item
▶ Collapsed Item
```

**Characteristics**:
- Universal recognition
- Clean, minimal
- Professional appearance

**Best for**: All use cases

### 2. Plus/Minus
```
− Expanded Item
+ Collapsed Item
```

**Characteristics**:
- Clear add/remove metaphor
- Common in design systems
- Good for technical content

**Best for**: Forms, configuration panels, technical docs

### 3. Caret
```
▾ Expanded Item
▸ Collapsed Item
```

**Characteristics**:
- Smaller, subtler
- Less visual weight
- Modern appearance

**Best for**: Nested navigation, sidebar menus

### 4. None (No Icon)
```
Expanded Item
Collapsed Item
```

**Characteristics**:
- Minimalist
- Text-only
- Custom styling

**Best for**: Custom designs, when using custom CSS

**To change**: Settings → **Icon Style** → Select style

---

## Icon Position

### Right Position (Default)
```
Question Title                    ▼
Answer content here...
```

**Best for**:
- Left-to-right reading
- Standard UI patterns
- Most use cases

### Left Position
```
▼ Question Title
Answer content here...
```

**Best for**:
- Right-to-left languages
- Nested structures
- File/folder metaphors

**To change**: Settings → **Icon Position** → Left or Right

---

## Visual Styling

### Border Between Items

#### With Borders (Default)
```
┌─────────────────┐
│ Item 1          │
├─────────────────┤
│ Item 2          │
├─────────────────┤
│ Item 3          │
└─────────────────┘
```

**Best for**: Separating items clearly

#### Without Borders (Gaps)
```
┌─────────────────┐
│ Item 1          │
└─────────────────┘

┌─────────────────┐
│ Item 2          │
└─────────────────┘
```

**Best for**: Card-style layouts, modern designs

**To toggle**: Settings → **Border Between** → On/Off

### Item Gap

Control space between accordion items.

- **0**: Items touch (with borders)
- **0.5rem** (default): Small gap
- **1rem**: Medium gap
- **2rem**: Large gap
- **Custom**: Any CSS value

**To change**: Settings → **Item Gap** → Enter value

---

## Color Customization

### Open State Colors

Colors applied when panel is expanded.

- **Open Background Color**: Background of expanded panel
- **Open Text Color**: Text color of expanded title

**Example**: Green background when open to show active state.

### Hover State Colors

Colors on mouse hover over title.

- **Hover Background Color**: Background on hover
- **Hover Text Color**: Text color on hover

**Example**: Light blue background on hover for feedback.

### Default State

Uses WordPress theme colors or custom colors from Color panel.

**To customize**:
Settings → **Colors** panel → Pick colors

---

## Adding & Managing Items

### Add New Item

1. Select Accordion block (click outline)
2. Click **"+ Add Accordion Item"** button
3. Or use Block Toolbar → **Add Item**

### Reorder Items

**Method 1: Drag & Drop**
1. Click item title bar
2. Drag to new position
3. Drop in place

**Method 2: Move Buttons**
1. Select item (List View)
2. Use ↑ ↓ buttons in toolbar

### Remove Item

1. Click item to select
2. Press **Delete** key
3. Or use **(⋮)** menu → **Remove Accordion Item**

**Warning**: Deletes all content inside. Cannot be undone.

### Edit Item Title

1. Click item title text
2. Type new title
3. Press Enter or click outside

---

## Individual Item Settings

Each Accordion Item has its own settings:

### Title
- Text displayed in collapsed state
- Click to edit inline
- Supports basic formatting

### Initial Open State
- Override parent's "Initially Open" setting
- Useful for highlighting specific items

### Custom Icon
- Different icon for specific item
- Overrides parent icon style

### Content
- Any WordPress blocks inside
- Paragraphs, images, lists, buttons, etc.
- Supports nested blocks

---

## Common Use Cases

### Use Case 1: FAQ Section

**Goal**: Frequently Asked Questions with single-open behavior.

**Setup**:
1. Insert Accordion block
2. **Settings**:
   - Allow Multiple Open: Off
   - Initially Open: First
   - Icon Style: Plus/Minus
   - Border Between: On
3. **Add items** for each question:
   - Title: The question
   - Content: The answer (paragraphs, lists, images)
4. **Customize colors**:
   - Open Background: Light blue
   - Hover Background: Very light blue

**Result**: Professional FAQ section where clicking a question closes others.

---

### Use Case 2: Product Specifications

**Goal**: Multiple expandable spec sections.

**Setup**:
1. Insert Accordion block
2. **Settings**:
   - Allow Multiple Open: On (users can compare)
   - Initially Open: None
   - Icon Style: Chevron
   - Border Between: Off
   - Item Gap: 1rem
3. **Create sections**:
   - "Technical Specifications"
   - "Dimensions & Weight"
   - "What's in the Box"
   - "Warranty Information"
4. Add detailed content in each

**Result**: Clean product page with organized specs.

---

### Use Case 3: Step-by-Step Tutorial

**Goal**: Sequential instructions users follow.

**Setup**:
1. Insert Accordion block
2. **Settings**:
   - Allow Multiple Open: On (see all steps)
   - Initially Open: First (guide users)
   - Icon Style: Caret
   - Border Between: On
3. **Number steps in titles**:
   - "Step 1: Install WordPress"
   - "Step 2: Install DesignSetGo"
   - "Step 3: Configure Settings"
4. Add detailed instructions + screenshots in each

**Result**: Easy-to-follow tutorial.

---

### Use Case 4: Troubleshooting Guide

**Goal**: Common issues and solutions.

**Setup**:
1. Insert Accordion block
2. **Settings**:
   - Allow Multiple Open: Off (focus one issue)
   - Initially Open: None (scan issues first)
   - Icon Style: Plus/Minus
   - Border Between: On
3. **Title format**: "Problem: [description]"
   - "Problem: Blocks not appearing"
   - "Problem: Styles not loading"
   - "Problem: JavaScript errors"
4. **Content**: Solutions with code examples

**Result**: Scannable troubleshooting guide.

---

## Keyboard Navigation

Full keyboard support for accessibility:

| Key | Action |
|-----|--------|
| **Tab** | Focus next accordion title |
| **Shift + Tab** | Focus previous title |
| **Enter / Space** | Toggle focused panel |
| **Home** | Focus first title |
| **End** | Focus last title |
| **↓** | Focus next title |
| **↑** | Focus previous title |

---

## Accessibility

### ARIA Attributes

The Accordion block includes proper ARIA markup:

```html
<div class="dsgo-accordion">
  <button
    aria-expanded="true"
    aria-controls="panel-1"
    id="button-1"
  >
    Accordion Title
  </button>
  <div
    id="panel-1"
    role="region"
    aria-labelledby="button-1"
    hidden
  >
    Content...
  </div>
</div>
```

### Screen Reader Support

- Titles announced as buttons
- Expanded/collapsed state communicated
- Content associated with titles
- Keyboard navigation instructions

### Best Practices

✅ **Do**:
- Use clear, descriptive titles
- Keep titles concise (1-2 lines)
- Ensure sufficient color contrast
- Test with keyboard only
- Test with screen reader
- Provide meaningful content

❌ **Don't**:
- Use vague titles ("Click here", "More info")
- Nest accordions deeply (max 1 level)
- Use color as only indicator
- Create 50+ items in one accordion
- Hide critical content in collapsed state

---

## Settings Reference

### Accordion Block Settings

| Setting | Options | Default | Description |
|---------|---------|---------|-------------|
| **Allow Multiple Open** | Boolean | Off | Multiple panels open simultaneously |
| **Initially Open** | None, First, All | First | Which panels open on page load |
| **Icon Style** | Chevron, Plus/Minus, Caret, None | Chevron | Icon type for expand/collapse |
| **Icon Position** | Left, Right | Right | Where icon appears |
| **Border Between** | Boolean | On | Borders or gaps between items |
| **Item Gap** | CSS value | 0.5rem | Space between items |

### Color Settings

| Setting | Type | Description |
|---------|------|-------------|
| **Open Background Color** | Color | Background when expanded |
| **Open Text Color** | Color | Text color when expanded |
| **Hover Background Color** | Color | Background on hover |
| **Hover Text Color** | Color | Text color on hover |

### WordPress Native Controls

- **Spacing**: Margin, padding
- **Typography**: Font size, line height, weight
- **Border**: Color, radius, style, width
- **Background**: Color, gradient

---

## Troubleshooting

### Panels Won't Open/Close

**Problem**: Clicking accordion doesn't toggle.

**Solutions**:
1. **Check JavaScript**: View browser console for errors
2. **Clear cache**: Hard refresh (Ctrl+Shift+R)
3. **Check conflicts**: Disable other plugins temporarily
4. **Rebuild** (dev): `npm run build`

### Icons Not Showing

**Problem**: Chevron/plus icons missing.

**Solutions**:
1. **Check Icon Style**: Settings → Icon Style (not "None")
2. **Verify CSS loaded**: Check Network tab in DevTools
3. **Check theme conflicts**: Try Twenty Twenty-Five theme
4. **Clear cache**: Browser and WordPress cache

### Multiple Open Not Working

**Problem**: Opening one panel doesn't close others.

**Solutions**:
1. **Check setting**: Settings → Allow Multiple Open → On/Off
2. **Test in preview**: Editor behavior differs from frontend
3. **Clear JavaScript cache**: Hard refresh browser

### Styling Not Applying

**Problem**: Custom colors not showing.

**Solutions**:
1. **Check specificity**: Theme CSS may override
2. **Use !important**: In custom CSS if needed
3. **Inspect element**: Check which styles are applied
4. **Test without theme**: Try default WordPress theme

---

## Advanced Techniques

### Nested Accordions

You can nest accordions (use sparingly):

```
▼ Category 1
  ├─ ▶ Subcategory 1.1
  ├─ ▶ Subcategory 1.2
  └─ ▶ Subcategory 1.3
▶ Category 2
```

**How**:
1. Add Accordion inside an Accordion Item's content
2. Customize child accordion differently
3. Limit to 2 levels max

**Warning**: Can confuse users. Consider alternatives.

### FAQ Schema Markup

Add structured data for better SEO:

```html
<!-- Add via custom HTML block or theme -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [{
    "@type": "Question",
    "name": "What is an accordion?",
    "acceptedAnswer": {
      "@type": "Answer",
      "text": "An accordion is a..."
    }
  }]
}
</script>
```

### Smooth Scroll to Opened Panel

Add custom CSS for better UX:

```css
.dsgo-accordion-item[aria-expanded="true"] {
  scroll-margin-top: 100px; /* Offset for fixed header */
}
```

### Custom Animation Duration

```css
.dsgo-accordion-panel {
  transition-duration: 500ms; /* Slower animation */
}
```

---

## Tips & Best Practices

### Content Organization

✅ **Do**:
- Group related items
- Use logical order (alphabetical, priority, chronological)
- Keep titles scannable
- Balance content length across items
- Limit to 5-15 items per accordion

❌ **Don't**:
- Mix unrelated topics
- Use random order
- Create 50+ items
- Hide essential information
- Bury critical content

### Title Writing

✅ **Do**:
- Start with keywords
- Keep to 1-2 lines
- Use questions for FAQs
- Be specific and clear
- Match user's language

❌ **Don't**:
- Use vague titles ("More", "Details")
- Write paragraphs in titles
- Use jargon without explanation
- Create duplicate titles
- Use ALL CAPS

### Performance

✅ **Do**:
- Lazy load content in panels (built-in)
- Optimize images inside panels
- Keep content concise
- Use efficient layouts

❌ **Don't**:
- Embed heavy iframes in every panel
- Add auto-playing videos
- Create deeply nested structures
- Load all content at once (if custom coding)

### Mobile Considerations

✅ **Do**:
- Test on real devices
- Ensure tap targets are 44px minimum
- Use readable font sizes (16px+)
- Consider "All Open" for short lists

❌ **Don't**:
- Use tiny fonts in titles
- Create complex nested accordions
- Assume desktop layout works
- Hide essential content on mobile

---

## Design Patterns

### Minimal FAQ
- Icon Style: None
- Border Between: Off
- Item Gap: 1.5rem
- Subtle hover color

### Bold FAQ
- Icon Style: Plus/Minus
- Border Between: On
- Strong open background color
- Clear visual hierarchy

### Card Style
- Border Between: Off
- Item Gap: 1rem
- Border radius on items
- Shadow on hover

### Sidebar Navigation
- Icon Style: Caret
- Icon Position: Left
- Nested accordions
- No borders

---

## Related Blocks

- **[Tabs Block](Tabs-Block)** - Horizontal tabbed content
- **[Container Block](Container-Block)** - Layout container
- **Toggle** (future) - Simple show/hide

**Accordion vs Tabs**:
- Use **Accordion** when: Content is read sequentially, vertical space available
- Use **Tabs** when: Users compare content, horizontal space available

---

## Support

### Need Help?
- **[Troubleshooting Guide](Troubleshooting)** - Common issues
- **[FAQ](FAQ)** - Frequently asked questions
- **[GitHub Issues](https://github.com/jnealey88/designsetgo/issues)** - Report bugs

### Further Reading
- **[Quick Start](Quick-Start)** - Getting started
- **[Tabs Block](Tabs-Block)** - Related block
- **[Best Practices](Best-Practices)** - Development patterns

---

[← Tabs Block](Tabs-Block) | [Home](Home) | [Counter Block →](Counter-Block)
