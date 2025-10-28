# Icon Block

Display inline SVG icons from a library of 500+ icons with customizable styling, shapes, and animations.

---

## Overview

### What is the Icon Block?

The Icon block displays a single scalable vector icon. Perfect for adding visual interest, illustrating points, or creating icon-based navigation.

### Key Features

- **500+ Icons** - Comprehensive icon library
- **Scalable** - SVG format, perfect at any size
- **Customizable Colors** - Icon color, background, border
- **Shapes** - Circle, square, or no background
- **Rotation** - Rotate 0-360 degrees
- **Clickable** - Link icons to pages/URLs
- **Animations** - Hover effects and entrance animations
- **Alignment** - Left, center, right, wide, full

---

## Getting Started

### Inserting the Block

1. Click **(+)** → Search "icon"
2. Select **Icon** under DesignSetGo category
3. Or type `/icon`

### Select an Icon

1. Click **Select Icon** button in sidebar
2. Browse categories or search
3. Click icon to select
4. Icon appears in editor

**Default icon**: Star ⭐

---

## Icon Library

### Categories

- **Social**: Facebook, Twitter, Instagram, LinkedIn, YouTube, etc.
- **UI**: Menu, close, search, settings, user, etc.
- **Arrows**: Up, down, left, right, diagonal, curved
- **Communication**: Email, phone, chat, notification
- **Media**: Play, pause, video, music, camera
- **Business**: Briefcase, chart, dollar, percent
- **Education**: Book, graduation, pencil, light bulb
- **E-commerce**: Cart, bag, credit card, tag
- **Technology**: Code, database, cloud, wifi
- **And more**: 500+ total icons

### Searching Icons

In icon picker:
- Type keyword: "heart", "star", "arrow"
- Browse by category
- Recent icons shown first

---

## Icon Settings

### Size

Control icon dimensions:
- **24px**: Small (inline with text)
- **48px** (default): Medium (standalone)
- **64px**: Large (featured)
- **Custom**: Any pixel value

**To change**: Settings → **Icon Size** → Enter value

### Rotation

Rotate icon 0-360 degrees:
- **0°** (default): No rotation
- **90°**: Quarter turn
- **180°**: Upside down
- **Custom**: Any degree value

**Use cases**:
- Arrows pointing different directions
- Decorative angles
- Mirror effects (180°)

### Color

- **Icon Color**: Color of the icon itself
- **Background Color**: Behind the icon
- **Hover Color**: Changes on mouse over

### Shape Backgrounds

Add background shape:

**Circle**:
```
  ┌───┐
 │  ⭐  │
  └───┘
```

**Square**:
```
┌─────┐
│  ⭐  │
└─────┘
```

**None** (default): Just the icon

**To add**: Use Background Color + Border Radius settings

---

## Link Settings

Make icons clickable:

### Link URL
- Internal: `/about`, `/contact`
- External: `https://example.com`
- Email: `mailto:hello@example.com`
- Phone: `tel:+1234567890`

### Link Target
- **Same Window** (_self): Default
- **New Tab** (_blank): External links

### Link Rel
- **nofollow**: Don't follow for SEO
- **noopener**: Security (auto-added for _blank)

**To add**: Settings → **Link** panel

---

## Alignment

- **Left**: Aligned left
- **Center**: Centered
- **Right**: Aligned right
- **Wide**: Extends beyond content width
- **Full**: Full page width

---

## Common Use Cases

### Use Case 1: Social Media Icons

```
Create horizontal row of clickable social icons
```

**Setup**:
1. Insert **Container** block
2. Layout: Flex (horizontal)
3. Gap: 16px
4. Inside container, add **Icon** blocks:
   - Facebook → Link: your Facebook URL
   - Twitter → Link: your Twitter URL
   - Instagram → Link: your Instagram URL
5. **Settings for all icons**:
   - Size: 32px
   - Background Color: Brand color
   - Border Radius: 50% (circle)
   - Padding: 12px
   - Link Target: New Tab

**Result**: Professional social media icon bar

### Use Case 2: Feature Icons

```
Icons above feature descriptions
```

**Setup**:
1. Insert **Container** block (Grid, 3 columns)
2. In each column, add:
   - **Icon** block (centered)
   - Heading
   - Paragraph
3. **Icon settings**:
   - Size: 64px
   - Color: Brand color
   - Alignment: Center

**Result**: Icon-led feature section

### Use Case 3: List Icons

```
Icons as bullet points
```

**Setup**:
1. Insert **Group** block for each item
2. Layout: Flex (horizontal)
3. Add **Icon** + **Paragraph**
4. **Icon settings**:
   - Size: 24px
   - Color: Accent color
   - Icon: Checkmark

**Result**: Icon-based list

### Use Case 4: Call-to-Action Icons

```
Large clickable icons with labels
```

**Setup**:
1. Insert **Icon** block
2. **Settings**:
   - Icon: Arrow right
   - Size: 48px
   - Background Color: Primary color
   - Border Radius: 8px
   - Padding: 20px
   - Link: Your CTA URL
   - Alignment: Center

**Result**: Eye-catching CTA button

---

## Styling Tips

### Create Circle Backgrounds

```
Settings:
- Background Color: Choose color
- Border Radius: 50%
- Padding: Equal on all sides (e.g., 16px)
```

### Create Square Backgrounds

```
Settings:
- Background Color: Choose color
- Border Radius: 0 or 4px (slight round)
- Padding: Equal on all sides
```

### Add Borders

```
Settings:
- Border Width: 2px
- Border Color: Choose color
- Border Style: Solid
- Border Radius: As desired
```

### Hover Effects

```
Settings:
- Add custom CSS class: "icon-hover"
- Create CSS:
  .icon-hover:hover {
    transform: scale(1.1);
    transition: transform 0.3s;
  }
```

---

## Accessibility

### Alt Text

Icons should have purpose:
- **Decorative icons**: No alt needed (aria-hidden="true")
- **Functional icons**: Add aria-label
- **Linked icons**: Link has title

### Color Contrast

Ensure sufficient contrast:
- Icon vs background: 3:1 minimum
- Use WCAG AA standards

### Keyboard Navigation

Linked icons:
- **Tab**: Focus icon link
- **Enter**: Follow link

---

## Troubleshooting

### Icon Not Showing

**Solutions**:
1. Check icon selected (not "none")
2. Verify icon library loaded (Network tab)
3. Check size > 0
4. Clear cache

### Wrong Color

**Solutions**:
1. Check "Icon Color" setting (not background)
2. Verify no theme CSS overriding
3. Check specificity in DevTools

### Link Not Working

**Solutions**:
1. Verify URL format correct
2. Test in preview/frontend (editor handles differently)
3. Check for JavaScript errors

---

## Related Blocks

- **[Icon List](Icon-List)** - List with icons (future)
- **[Counter Block](Counter-Block)** - Icons in counters
- **[Container Block](Container-Block)** - Layout wrapper

---

## Support

- **[Troubleshooting](Troubleshooting)** - Common issues
- **[FAQ](FAQ)** - Questions
- **[GitHub Issues](https://github.com/jnealey88/designsetgo/issues)** - Bugs

---

[← Counter Block](Counter-Block) | [Home](Home) | [Progress Bar →](Progress-Bar)
