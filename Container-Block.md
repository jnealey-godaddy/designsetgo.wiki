# Container Block

The Container block is DesignSetGo's most versatile layout block, providing advanced grid systems, video backgrounds, and responsive controls.

---

## Overview

### What is the Container Block?

The Container block is an advanced layout container that gives you precise control over how content is arranged on your page. It's perfect for:

- **Hero sections** with video backgrounds
- **Feature grids** with responsive columns
- **Card layouts** with clickable containers
- **Centered content** with width constraints
- **Flexible layouts** with custom spacing

### Key Features

| Feature | Description |
|---------|-------------|
| **Responsive Grids** | Set different column counts for Desktop, Tablet, and Mobile |
| **Layout Types** | Stack (vertical), Grid (columns), or Flex (horizontal) |
| **Video Backgrounds** | Full-screen video backgrounds with poster images |
| **Width Constraints** | Constrain content to specific widths (default 800px) |
| **Overlays** | Dark overlay for better text readability |
| **Clickable Containers** | Turn entire container into a clickable card |
| **Responsive Visibility** | Hide on specific devices |
| **FSE Compatible** | Full Site Editing support with theme.json integration |

---

## Getting Started

### Inserting the Block

**Method 1: Block Inserter**
1. Click the **(+)** button
2. Type "container"
3. Select **Container** under DesignSetGo category

**Method 2: Slash Command**
1. Type `/container` in an empty paragraph
2. Press Enter

**Method 3: Browse All**
1. Click **(+)** → **Browse all**
2. Find **DesignSetGo** category
3. Click **Container**

### First Steps

1. **Add content inside**: Click inside the container and add blocks (Headings, Paragraphs, Images, etc.)
2. **Choose a layout**: Select Layout Type in the sidebar (Stack, Grid, or Flex)
3. **Adjust spacing**: Set Gap between items
4. **Customize appearance**: Use WordPress's native spacing, color, and border controls

---

## Layout Types

### Stack (Vertical)

**Best for**: Hero sections, centered content, vertical layouts

**How it works**: Items stack vertically, one on top of the other.

```
┌─────────────┐
│   Heading   │
├─────────────┤
│  Paragraph  │
├─────────────┤
│   Buttons   │
└─────────────┘
```

**Settings**:
- **Gap**: Space between stacked items
- **Text Align**: Left, center, right
- **Content Width**: Constrain width (default 800px)

**Example Use Case**:
```
Hero Section:
- Heading: "Welcome to Our Site"
- Paragraph: Description
- Buttons: CTA buttons
```

### Grid (Columns)

**Best for**: Feature cards, product grids, team members

**How it works**: Items arranged in columns, automatically wrapping to next row.

```
Desktop (3 columns):
┌────┐ ┌────┐ ┌────┐
│ 1  │ │ 2  │ │ 3  │
└────┘ └────┘ └────┘
┌────┐ ┌────┐ ┌────┐
│ 4  │ │ 5  │ │ 6  │
└────┘ └────┘ └────┘

Tablet (2 columns):
┌────┐ ┌────┐
│ 1  │ │ 2  │
└────┘ └────┘

Mobile (1 column):
┌────┐
│ 1  │
├────┤
│ 2  │
└────┘
```

**Settings**:
- **Grid Columns (Desktop)**: 1-12 columns (default: 3)
- **Grid Columns (Tablet)**: 1-12 columns (default: 2)
- **Grid Columns (Mobile)**: 1-12 columns (default: 1)
- **Gap**: Space between columns and rows

**Example Use Case**:
```
Feature Grid:
- Desktop: 3 columns
- Tablet: 2 columns
- Mobile: 1 column
- Gap: 24px

Add 6 Group blocks inside, each with:
- Icon
- Heading
- Paragraph
```

### Flex (Horizontal)

**Best for**: Side-by-side content, image + text layouts

**How it works**: Items arranged horizontally in a row.

```
┌──────────┬──────────┬──────────┐
│  Image   │   Text   │  Button  │
└──────────┴──────────┴──────────┘
```

**Settings**:
- **Gap**: Space between items
- **Flex Wrap**: Items wrap to next line if needed

**Example Use Case**:
```
Side-by-Side:
- Image block (50% width)
- Group block with:
  - Heading
  - Paragraph
  - Buttons
```

---

## Settings Reference

### Layout Panel

#### Layout Type
- **Stack**: Vertical arrangement (default)
- **Grid**: Column-based grid
- **Flex**: Horizontal arrangement

#### Grid Columns (Grid layout only)
- **Desktop Columns**: 1-12 (default: 3)
- **Tablet Columns**: 1-12 (default: 2)
- **Mobile Columns**: 1-12 (default: 1)

*Tip*: Desktop columns should be ≥ Tablet columns ≥ Mobile columns for best results.

#### Gap
Spacing between items:
- **0**: No gap (items touch)
- **12px**: Small gap
- **24px**: Medium gap (recommended)
- **48px**: Large gap
- **Custom**: Any CSS value (e.g., "2rem", "clamp(1rem, 5vw, 3rem)")

#### Constrain Width
- **Enabled** (default): Content width limited to 800px
- **Disabled**: Content fills entire container width

#### Content Width
Maximum width when "Constrain Width" is enabled:
- **800px** (default): Good for reading
- **1200px**: Wide content
- **600px**: Narrow content
- **Custom**: Any CSS value

### Video Background Panel

#### Video URL
- **Format**: MP4, WebM, or OGG
- **Recommended**: MP4 for best compatibility
- **Size**: Keep under 5MB for performance
- **Resolution**: 1920×1080 or smaller

#### Poster Image
- Image shown before video loads
- Shown on devices that don't autoplay video
- **Recommended**: Same dimensions as video

#### Video Settings
- **Autoplay**: Start automatically (default: on)
- **Loop**: Repeat continuously (default: on)
- **Muted**: No sound (default: on, required for autoplay)

*Note*: Browsers require video to be muted for autoplay to work.

### Overlay Panel

#### Enable Overlay
- Adds semi-transparent dark layer over background/video
- Improves text readability

#### Overlay Color
- **Default**: rgba(0, 0, 0, 0.5) - 50% black
- **Custom**: Any color with opacity

*Tip*: Use darker overlays (60-80% opacity) for better text contrast.

### Link Panel

#### Link URL
- Makes entire container clickable
- **Internal**: /about, /contact
- **External**: https://example.com
- **Anchor**: #section-id

#### Link Target
- **Same Window** (_self): Default
- **New Tab** (_blank): Opens in new window

#### Link Rel
- **nofollow**: Don't follow for SEO
- **noopener**: Security for external links (auto-added for _blank)
- **sponsored**: Paid/sponsored links

### Responsive Panel

#### Hide on Desktop
- Hides container on screens ≥ 1024px

#### Hide on Tablet
- Hides container on screens 768px - 1023px

#### Hide on Mobile
- Hides container on screens < 768px

*Use case*: Show different layouts on different devices.

---

## WordPress Native Controls

The Container block supports all WordPress core features:

### Spacing
- **Padding**: Space inside container
- **Margin**: Space outside container
- **Block Gap**: Space between inner blocks

### Colors
- **Background Color**: Solid color background
- **Text Color**: Default text color for content
- **Gradient**: Background gradient

### Background
- **Background Image**: Upload image background
- **Background Size**: Cover, contain, or custom

### Typography
- **Font Size**: Default font size for text inside
- **Line Height**: Default line height

### Border
- **Border Color**: Border color
- **Border Radius**: Rounded corners
- **Border Style**: Solid, dashed, dotted
- **Border Width**: Border thickness

### Dimensions
- **Min Height**: Minimum container height
- **Alignment**: Wide or Full width

---

## Common Use Cases

### Use Case 1: Hero Section with Video Background

**Goal**: Full-width hero with video background and centered text.

**Steps**:
1. Insert Container block
2. Set **Alignment** to **Full Width**
3. **Layout Panel**:
   - Layout Type: Stack
   - Constrain Width: Enabled
   - Content Width: 800px
   - Gap: 24px
4. **Video Background Panel**:
   - Video URL: (upload MP4)
   - Poster Image: (upload JPG)
   - Autoplay: On
   - Loop: On
   - Muted: On
5. **Overlay Panel**:
   - Enable Overlay: On
   - Overlay Color: rgba(0, 0, 0, 0.6)
6. **Spacing Panel** (WordPress):
   - Padding Top: 80px
   - Padding Bottom: 80px
7. **Add content inside**:
   - Heading (level 1, center-aligned)
   - Paragraph (center-aligned)
   - Buttons block (center-aligned)

**Result**: Full-screen video hero with dark overlay and centered content.

---

### Use Case 2: Three-Column Feature Grid

**Goal**: Responsive grid showcasing 3 features.

**Steps**:
1. Insert Container block
2. **Layout Panel**:
   - Layout Type: Grid
   - Desktop Columns: 3
   - Tablet Columns: 2
   - Mobile Columns: 1
   - Gap: 32px
3. **Add 3 Group blocks inside**, each containing:
   - Icon block (centered)
   - Heading (level 3, centered)
   - Paragraph (centered)

**Result**: 3 columns on desktop, 2 on tablet, 1 on mobile.

---

### Use Case 3: Clickable Card

**Goal**: Entire container links to a page.

**Steps**:
1. Insert Container block
2. **Link Panel**:
   - Link URL: /services
   - Link Target: Same Window
3. **Add Card Style** (optional):
   - Background Color: Light gray
   - Border Radius: 8px
   - Padding: 24px
   - Shadow: Enable
4. **Add content inside**:
   - Heading
   - Paragraph
   - (No button needed - entire card is clickable)

**Result**: Clicking anywhere on the card navigates to /services.

*Note*: Buttons and links inside still work independently.

---

### Use Case 4: Side-by-Side Image + Text

**Goal**: Image on left, text on right (desktop only).

**Steps**:
1. Insert Container block
2. **Layout Panel**:
   - Layout Type: Flex
   - Gap: 48px
3. **Responsive Panel**:
   - Hide on Mobile: On (use Stack layout for mobile instead)
4. **Add inside**:
   - Image block (set width to 50%)
   - Group block (50% width) containing:
     - Heading
     - Paragraph
     - Buttons

**For Mobile**:
Create a second Container with:
- Layout Type: Stack
- Hide on Desktop: On
- Hide on Tablet: On
- Same content (image + text stacked)

**Result**: Side-by-side on desktop/tablet, stacked on mobile.

---

## Block Styles

The Container block includes 10 pre-designed styles:

### Visual Styles
- **Card**: Light background, subtle shadow
- **Elevated**: Pronounced shadow, lifted appearance
- **Bordered**: Border with no shadow
- **Gradient**: Gradient background overlay
- **Glass**: Frosted glass effect (backdrop blur)

### Section Styles
- **Section 1**: Minimal, clean
- **Section 2**: Centered with icon
- **Section 3**: Large heading, small subtext
- **Section 4**: Split layout
- **Section 5**: Full-width with accent

**To apply**:
1. Select Container block
2. Open **Styles** tab in sidebar (right side)
3. Click a style thumbnail

**To customize**:
After applying a style, modify colors, spacing, and borders in the settings panel.

---

## Tips & Best Practices

### Performance

✅ **Do**:
- Keep video files under 5MB
- Use MP4 format for best compatibility
- Provide poster images for videos
- Use lazy loading for videos (built-in)
- Optimize images before uploading

❌ **Don't**:
- Use 4K videos (too large)
- Autoplay videos with sound (browsers block this)
- Use videos on mobile (use poster image instead)

### Layout

✅ **Do**:
- Use Grid for equal-width columns
- Use Flex for custom-width items
- Use Stack for vertical content
- Set responsive columns (Desktop ≥ Tablet ≥ Mobile)
- Use consistent gap values (multiples of 8: 8px, 16px, 24px, 32px)

❌ **Don't**:
- Mix layout types for same content (choose one)
- Set Mobile columns > Desktop columns
- Use Grid with only 1 item (use Stack instead)

### Accessibility

✅ **Do**:
- Ensure text has sufficient contrast against backgrounds
- Use overlays when text is over images/videos
- Provide alt text for background images (via Background panel)
- Use semantic HTML (headings, paragraphs, lists)
- Test with keyboard navigation

❌ **Don't**:
- Put light text on light backgrounds
- Forget overlays on busy backgrounds
- Use color as the only indicator
- Create clickable containers without visual affordance

### Responsive Design

✅ **Do**:
- Test on all device sizes
- Use responsive column counts
- Adjust padding for mobile (less padding on small screens)
- Consider touch targets on mobile (min 44px × 44px)
- Use responsive hide controls sparingly

❌ **Don't**:
- Assume desktop layout works on mobile
- Use fixed widths that break on small screens
- Hide essential content on any device
- Use tiny text on mobile

---

## Troubleshooting

### Video Not Playing

**Problem**: Video background not visible or playing.

**Solutions**:
1. **Check format**: Use MP4 for best compatibility
2. **Verify muted**: Video must be muted for autoplay
3. **Check file size**: Large files (>10MB) may not load
4. **Test URL**: Ensure video URL is accessible
5. **Disable browser extensions**: Ad blockers may block videos
6. **Check mobile**: Many mobile browsers don't autoplay video

### Grid Columns Not Changing

**Problem**: Grid stays same columns on all devices.

**Solutions**:
1. **Check Layout Type**: Must be "Grid" (not Stack or Flex)
2. **Clear cache**: Hard refresh browser (Ctrl+Shift+R)
3. **Check responsive values**: Ensure different values for Desktop/Tablet/Mobile
4. **Rebuild** (development): `npm run build`

### Content Not Centered

**Problem**: Content not centering when Constrain Width is enabled.

**Solutions**:
1. **Enable Constrain Width**: Check the toggle in Layout panel
2. **Set Content Width**: Ensure it's smaller than container width
3. **Check Alignment**: Text Align only affects text, not blocks
4. **Use Stack layout**: Grid and Flex don't auto-center

### Overlay Not Visible

**Problem**: Overlay enabled but not showing.

**Solutions**:
1. **Check Enable Overlay**: Toggle must be on
2. **Check Overlay Color**: Ensure it has opacity (alpha channel)
3. **Check Z-index**: Overlay should be below content
4. **Verify background**: Need background image or video to see overlay effect

### Clickable Container Not Working

**Problem**: Container link doesn't work.

**Solutions**:
1. **Check Link URL**: Ensure URL is valid
2. **Check for nested links**: Links inside container take precedence
3. **Test in preview**: Editor may not handle clicks
4. **Check JavaScript**: View browser console for errors

---

## Advanced Techniques

### Nested Containers

You can nest Container blocks for complex layouts:

```
Outer Container (Full Width, Grid 2 columns)
├─ Inner Container (Stack layout)
│  ├─ Heading
│  └─ Paragraph
└─ Inner Container (Stack layout)
   ├─ Heading
   └─ Paragraph
```

**Use case**: Split-screen layouts, magazine-style layouts.

### CSS Custom Properties

Container block supports CSS variables:

```css
/* In theme or custom CSS */
.dsgo-container {
  --dsgo-gap: clamp(1rem, 3vw, 3rem);
}
```

### Block Patterns

Save Container configurations as reusable patterns:

1. Design your Container
2. Click **(⋮)** menu → **Create Pattern**
3. Give it a name
4. Reuse via Pattern inserter

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Cmd/Ctrl + A** | Select container |
| **Cmd/Ctrl + Shift + D** | Duplicate container |
| **Cmd/Ctrl + Z** | Undo |
| **Cmd/Ctrl + Shift + Z** | Redo |
| **Cmd/Ctrl + Opt/Alt + T** | Insert block before |
| **Cmd/Ctrl + Opt/Alt + Y** | Insert block after |

---

## Related Blocks

- **[Group Block](https://wordpress.org/support/article/group-block/)** - WordPress core container
- **[Columns Block](https://wordpress.org/support/article/columns-block/)** - WordPress core columns
- **[Cover Block](https://wordpress.org/support/article/cover-block/)** - WordPress core cover with overlay
- **Row Block** - WordPress core horizontal layout

**When to use Container vs Group**:
- Use **Container** for: Responsive grids, video backgrounds, advanced layouts
- Use **Group** for: Simple grouping, basic layouts, theme compatibility

---

## Support

### Need Help?
- **[Troubleshooting Guide](Troubleshooting)** - Common issues
- **[FAQ](FAQ)** - Frequently asked questions
- **[GitHub Issues](https://github.com/jnealey88/designsetgo/issues)** - Report bugs
- **[Discussions](https://github.com/jnealey88/designsetgo/discussions)** - Ask questions

### Further Reading
- **[Quick Start Guide](Quick-Start)** - Getting started
- **[Installation](Installation)** - Installation methods
- **[Best Practices](Best-Practices)** - Development patterns

---

[← Back to Home](Home) | [Next: Tabs Block →](Tabs-Block)
