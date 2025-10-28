# Pill Block

Display text with a rounded background that wraps tightly around content.

---

## Overview

### What is the Pill Block?

The Pill block creates a compact badge or tag with text inside a rounded background. Unlike regular text blocks that span the full width, pills wrap tightly around their content, creating eye-catching inline labels.

### Key Features

- **Tight Wrapping** - Background hugs the text (no extra space)
- **Inline-Block** - Can be positioned left, center, right
- **Rounded Corners** - Pill-shaped by default
- **Customizable Colors** - Background, text, borders
- **Typography Control** - Font size, weight, family
- **Gradients** - Gradient backgrounds supported
- **Lightweight** - Minimal markup, fast rendering

---

## Getting Started

### Inserting the Block

1. Click **(+)** → Search "pill"
2. Select **Pill** under DesignSetGo category
3. Or type `/pill`

### Quick Setup

1. **Type Your Text**: Enter label text
2. **Choose Colors**: Background and text color
3. **Adjust Alignment**: Left, center, or right

**Result**: Rounded pill badge

**Default appearance**:
```
┌─────────┐
│  Pill   │  ← Rounded background wraps text
└─────────┘
```

---

## Basic Settings

### Content

The text displayed inside the pill:

**Examples**:
- "New"
- "Featured"
- "Premium"
- "Sale"
- "Beta"
- "Hot"

**To edit**: Click pill and type directly (inline editing)

**Character limits**:
- **Recommended**: 1-15 characters (short labels)
- **Maximum**: No limit, but pills are designed for brevity

### Alignment

Position the pill horizontally:

**Options**:
- **None** (default): Inherits parent alignment
- **Left**: Aligned to left edge
- **Center**: Centered
- **Right**: Aligned to right edge

**Visual Guide**:
```
Left:
┌─────┐
│ New │
└─────┘

Center:
       ┌─────┐
       │ New │
       └─────┘

Right:
              ┌─────┐
              │ New │
              └─────┘
```

**To change**: Toolbar → Alignment buttons

---

## Color Settings

### Background Color

The pill background:

**Presets**:
- Theme colors (primary, secondary, accent)
- Custom hex/RGB
- Gradients

**Recommendations**:
- **Bright colors**: For attention (red, blue, green)
- **Muted colors**: For subtle labels (gray, beige)
- **Brand colors**: For consistency

### Text Color

The text inside the pill:

**Default**: White (for dark backgrounds)

**High Contrast Rules**:
- Dark background → Light text
- Light background → Dark text
- Minimum 4.5:1 contrast ratio (WCAG AA)

**Color Picker**: Settings → Text → Choose color

### Gradients

Create gradient backgrounds:

**How to enable**:
1. Settings → Background → Gradient tab
2. Choose preset or create custom
3. Adjust angle and color stops

**Popular gradients**:
- Blue to purple (modern)
- Orange to pink (vibrant)
- Dark to light (depth)

---

## Typography Settings

### Font Size

Control text size inside pill:

**Presets**:
- **Small** (default): Compact, subtle
- **Medium**: Standard, balanced
- **Large**: Prominent, featured
- **Custom**: Enter pixel/rem value

**To change**: Settings → Typography → Font Size

**Visual Guide**:
```
Small:  ┌────┐
        │New │  (12-14px)
        └────┘

Medium: ┌─────┐
        │ New │  (16-18px)
        └─────┘

Large:  ┌───────┐
        │  New  │  (20-24px)
        └───────┘
```

### Font Weight

Make text bold or light:

**Options**:
- **300** - Light
- **400** - Normal (default)
- **500** - Medium
- **600** - Semi-bold
- **700** - Bold
- **800** - Extra bold

**Recommendation**: Bold (600-700) for emphasis

### Text Transform

Change text casing:

**Options**:
- **None** (default): As typed
- **Uppercase**: ALL CAPS
- **Lowercase**: all lowercase
- **Capitalize**: First Letter Caps

**Common use**:
- Uppercase for badges ("NEW", "SALE")
- Capitalize for labels ("Featured", "Premium")

**To change**: Settings → Typography → Text Transform

### Letter Spacing

Adjust space between letters:

**Use cases**:
- **Tight (-0.5px)**: Compact pills
- **Normal (0px)**: Default
- **Wide (1-2px)**: Uppercase labels

---

## Spacing Settings

### Padding

Space between text and pill background:

**Default**: 8px horizontal, 4px vertical

**Presets**:
- **Tight**: 6px × 3px (compact)
- **Normal**: 8px × 4px (default)
- **Comfortable**: 12px × 6px (spacious)
- **Custom**: Set each side independently

**Visual Guide**:
```
Tight:     ┌────┐
           │New │  ← Less padding
           └────┘

Comfortable: ┌────────┐
             │  New  │  ← More padding
             └────────┘
```

**To change**: Settings → Spacing → Padding

### Margin

Space around the pill (top and bottom only):

**Use cases**:
- Add vertical spacing when stacked
- Separate from adjacent content

**To change**: Settings → Spacing → Margin

---

## Border Settings

### Border Radius

Roundness of pill corners:

**Presets**:
- **4px**: Slightly rounded
- **8px**: Rounded
- **16px**: Very rounded
- **50px** (default): Pill-shaped (fully rounded)
- **Custom**: Any pixel value

**Visual Guide**:
```
4px:   ┌────────┐
       │  Pill  │
       └────────┘

50px:  ╭────────╮
       │  Pill  │
       ╰────────╯
```

**To change**: Settings → Border → Radius

### Border Width & Color

Add outline to pill:

**Settings**:
- **Width**: 1px, 2px, 3px, or custom
- **Color**: Theme or custom color
- **Style**: Solid, dashed, dotted

**Use case**: Outline pills on light backgrounds

---

## Common Use Cases

### Use Case 1: Post Meta Labels

```
"New", "Featured", "Popular" badges on posts
```

**Setup**:
1. Above post title, insert **Pill**
2. Type: "New"
3. **Settings**:
   - Background: Primary color (e.g., blue)
   - Text: White
   - Font Size: Small
   - Text Transform: Uppercase
   - Padding: 8px × 4px
   - Border Radius: 50px (pill-shaped)
   - Alignment: Left

**Result**: Clean post badge

### Use Case 2: Product Tags

```
"Sale", "20% Off", "Limited" on product cards
```

**Setup**:
1. Insert **Pill** in product card corner
2. Type: "Sale"
3. **Settings**:
   - Background: Red (#ef4444)
   - Text: White
   - Font Size: Small
   - Font Weight: Bold (700)
   - Text Transform: Uppercase
   - Border Radius: 4px (slight round)
   - Alignment: Right

**Result**: Attention-grabbing sale tag

### Use Case 3: Category Pills

```
Multiple category tags below article
```

**Setup**:
1. Insert **Container** block (Flex, horizontal)
2. Gap: 8px
3. Inside, add **Pill** blocks for each category:
   - "WordPress"
   - "Tutorials"
   - "Beginner"
4. **Settings for all**:
   - Background: Light gray (#e5e7eb)
   - Text: Dark gray (#374151)
   - Font Size: Small
   - Border Radius: 50px
   - Padding: 10px × 5px

**Result**: Tag cloud-style categories

### Use Case 4: Status Indicators

```
"Active", "Pending", "Completed" project status
```

**Setup**:
1. Insert **Pill** next to project name
2. Type status (e.g., "Active")
3. **Settings by status**:
   - Active: Green background (#10b981), white text
   - Pending: Yellow background (#f59e0b), dark text
   - Completed: Gray background (#6b7280), white text
4. Font Size: Small
5. Border Radius: 50px

**Result**: Color-coded status pills

### Use Case 5: Notification Counts

```
"3" unread messages badge
```

**Setup**:
1. Insert **Pill**
2. Type: "3"
3. **Settings**:
   - Background: Red (#ef4444)
   - Text: White
   - Font Size: Extra Small (12px)
   - Font Weight: Bold (700)
   - Padding: 6px × 6px (equal for circle)
   - Border Radius: 50%
   - Alignment: Center

**Result**: Circular notification badge

### Use Case 6: Feature Highlights

```
"Beta", "Premium", "Pro" feature labels
```

**Setup**:
1. Insert **Pill** next to feature name
2. Type: "Premium"
3. **Settings**:
   - Background: Gradient (gold to orange)
   - Text: White
   - Font Size: Small
   - Font Weight: Semi-bold (600)
   - Text Transform: Uppercase
   - Letter Spacing: 0.5px
   - Border Radius: 50px

**Result**: Premium badge with gradient

---

## Styling Tips

### Color Combinations

**High Contrast (Attention)**:
- Red + White: Sale, urgent
- Blue + White: Info, new
- Green + White: Success, available

**Subtle (Context)**:
- Light gray + Dark gray: Neutral labels
- Beige + Brown: Warm, organic
- Light blue + Dark blue: Cool, tech

### Size Guidelines

**Small Pills (12-14px)**:
- Inline with text
- Metadata labels
- Subtle indicators

**Medium Pills (16-18px)**:
- Standalone badges
- Category tags
- General purpose

**Large Pills (20-24px)**:
- Hero section
- Featured badges
- Call-to-action

### Multiple Pills

When showing multiple pills:

**Use Container block**:
- Layout: Flex (horizontal)
- Flex Wrap: Wrap
- Gap: 8-12px

**Consistent styling**:
- Same font size for all
- Same padding for all
- Same border radius for all
- Colors can vary by category

---

## Accessibility

### Color Contrast

Pills must meet WCAG 2.1 AA standards:

- **Text vs Background**: 4.5:1 minimum
- **Pill vs Page Background**: 3:1 minimum (for borders)

**Test with**:
- WebAIM Contrast Checker
- Browser DevTools
- axe DevTools extension

### Semantic Meaning

**Don't rely on color alone**:
- ❌ Red pill with no text
- ✅ Red pill with "Error" text

**Use text labels**:
- Every pill needs descriptive text
- Color reinforces meaning, doesn't replace it

### Screen Readers

Pills are read as regular text:
- Screen reader announces: "New" (the pill content)
- No special ARIA needed for simple labels

**For interactive pills** (if using links):
```html
<a href="#" aria-label="View new articles">New</a>
```

---

## Troubleshooting

### Pill Taking Full Width

**Symptom**: Pill stretches across entire container

**Solutions**:
1. Check Alignment is set (not "None")
2. Parent container should NOT have `display: flex` with `flex-grow`
3. Use Container block with proper layout settings

### Text Truncating

**Symptom**: Text cut off with "..."

**Solutions**:
1. Increase pill width (parent container width)
2. Reduce font size
3. Shorten text content
4. Check for `max-width` CSS constraints

### Colors Not Showing

**Solutions**:
1. Check Background Color is set (Settings → Color → Background)
2. Verify Text Color contrasts with background
3. Clear browser cache
4. Check theme CSS isn't overriding

### Pill Not Rounded

**Solutions**:
1. Check Border Radius setting (Settings → Border → Radius)
2. Set to 50px for full pill shape
3. Verify theme CSS isn't overriding with `border-radius: 0`

---

## Best Practices

### Content Guidelines

**Keep it short**:
- ✅ "New", "Sale", "Featured"
- ❌ "This is a new feature released today"

**Use conventional labels**:
- Status: "Active", "Pending", "Draft"
- Importance: "Hot", "Featured", "Popular"
- Pricing: "Sale", "Free", "Premium"

### Design Consistency

**Across your site**:
- Use same colors for same meanings (e.g., red = sale)
- Consistent font sizes
- Same border radius
- Same padding

**With your brand**:
- Use brand colors
- Match other badge/tag styles
- Align with design system

### Performance

**Lightweight**:
- Pills have minimal markup
- No JavaScript required
- CSS-only rendering
- Hundreds of pills = no performance issue

### Don't Overuse

**When NOT to use pills**:
- Long text (use paragraph block)
- Interactive elements (use button block)
- Navigation (use navigation block)
- Full-width content (use other blocks)

**When to use pills**:
- Short labels (1-10 words)
- Metadata/categories
- Status indicators
- Notification counts
- Feature badges

---

## Advanced Techniques

### Clickable Pills

Pills are display-only. For clickable pills:

**Workaround**:
1. Insert **Button** block instead
2. Style to look like pill:
   - Border Radius: 50px
   - Padding: 8px × 4px
   - Remove fill (outline style)

### Icon + Pill

Add icon before pill text:

**Workaround**:
1. Use **Container** block (Flex, horizontal)
2. Gap: 4px
3. Add **Icon** block (small, 16px)
4. Add **Pill** block
5. Align items center

### Pill with Count

Combine text and number:

**Method 1** (Single pill):
- Content: "Messages (3)"

**Method 2** (Two pills):
1. Container block (Flex, horizontal, gap 8px)
2. Pill 1: "Messages"
3. Pill 2: "3" (circular, different color)

---

## Related Blocks

- **[Icon Block](Icon-Block)** - Icons for visual labels
- **[Container Block](Container-Block)** - Layout wrapper for multiple pills
- **Core/Button** - For clickable pill-like elements

---

## Support

- **[Troubleshooting](Troubleshooting)** - Common issues
- **[FAQ](FAQ)** - Questions
- **[GitHub Issues](https://github.com/jnealey88/designsetgo/issues)** - Bugs

---

[← Progress Bar](Progress-Bar) | [Home](Home) | [Development Guide →](Development-Guide)
