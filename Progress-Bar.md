# Progress Bar

Display progress or statistics with animated horizontal bars.

---

## Overview

### What is the Progress Bar?

The Progress Bar block displays a horizontal bar that fills to a specified percentage. Perfect for showing progress, statistics, skill levels, or any metric from 0-100%.

### Key Features

- **Animated Fill** - Smooth animation when scrolling into view
- **Customizable Colors** - Bar color, background, and text
- **Flexible Labels** - Show custom label and/or percentage
- **Height Control** - Thin or thick bars
- **Border Radius** - Rounded or sharp corners
- **Bar Styles** - Solid, striped, or gradient
- **Scroll Trigger** - Animate when user scrolls to bar
- **Alignment** - Left, center, right, wide, full

---

## Getting Started

### Inserting the Block

1. Click **(+)** → Search "progress"
2. Select **Progress Bar** under DesignSetGo category
3. Or type `/progress`

### Quick Setup

1. **Set Percentage**: Enter value 0-100
2. **Add Label**: Enter descriptive text (e.g., "HTML & CSS")
3. **Choose Colors**: Bar color and background
4. **Adjust Height**: Default 20px, customize as needed

**Result**: Animated progress bar with label

---

## Progress Bar Settings

### Percentage

Control how far the bar fills:

- **0%**: Empty bar
- **50%**: Half full
- **75%** (default): Three-quarters full
- **100%**: Completely filled

**To change**: Settings → **Percentage** → Enter value

**Use cases**:
- Project completion: 85%
- Skill proficiency: 90%
- Goal progress: 60%
- Survey results: 73%

### Colors

#### Bar Color
The color of the filled portion:
- Theme colors
- Custom hex/RGB
- Gradients

**Default**: Theme primary color

#### Background Color
The color of the unfilled portion:
- Light gray (default)
- Custom color
- Transparent

**Tip**: Use high contrast for visibility

### Height

Control bar thickness:

**Presets**:
- **10px**: Thin (subtle indicator)
- **20px** (default): Standard (most use cases)
- **30px**: Thick (emphasis)
- **Custom**: Any pixel value

**To change**: Settings → **Height** → Enter value

**Visual Guide**:
```
10px:  ▬▬▬▬▬▬▬▬
20px:  ████████
30px:  ████████
       ████████
```

### Border Radius

Round the corners:

**Presets**:
- **0px**: Sharp corners (modern)
- **4px** (default): Slight round (balanced)
- **10px**: Rounded (soft)
- **50px**: Pill-shaped (circular ends)

**To change**: Settings → **Border Radius** → Enter value

---

## Label Settings

### Show Label

Display descriptive text above/below/inside bar:

**Options**:
- **On** (default): Show label
- **Off**: Hide label

### Label Text

Custom text describing the metric:

**Examples**:
- "Project Completion"
- "HTML & CSS"
- "Customer Satisfaction"
- "Loading..."

**To change**: Settings → **Label Text** → Enter text

### Show Percentage

Display the percentage value:

**Options**:
- **On** (default): Show percentage (e.g., "75%")
- **Off**: Hide percentage

**Use cases**:
- Show: When exact number matters
- Hide: When approximate visual is enough

### Label Position

Where to display label and percentage:

**Options**:
- **Top** (default): Above bar
- **Bottom**: Below bar
- **Inside**: Inside the filled portion

**Visual Guide**:
```
Top:
HTML & CSS - 85%
████████████████░░░

Bottom:
████████████████░░░
HTML & CSS - 85%

Inside:
█ HTML & CSS - 85% █░░░
```

**Recommendation**:
- **Top**: Most readable (default)
- **Bottom**: Alternative layout
- **Inside**: Space-saving (requires tall bar)

---

## Bar Styles

### Style Options

Choose visual appearance:

**Solid** (default):
```
████████████████░░░░░
```
Clean, professional, modern

**Striped**:
```
█▓█▓█▓█▓█▓█▓█▓█▓░░░░░
```
Dynamic, eye-catching, traditional

**Gradient**:
```
████████████████░░░░░
(Dark → Light gradient)
```
Modern, colorful, depth

**To change**: Settings → **Bar Style** → Select style

### Striped Animation

Make stripes move (only for Striped style):

**Options**:
- **Off** (default): Static stripes
- **On**: Animated stripes (left to right)

**Use case**: Loading indicators, active processes

---

## Animation Settings

### Animate on Scroll

Trigger animation when bar enters viewport:

**Options**:
- **On** (default): Animate when scrolled into view
- **Off**: Bar appears filled immediately

**Behavior**:
1. User scrolls down page
2. Progress bar enters viewport
3. Bar animates from 0% to target percentage
4. Animation plays once

**Why use it**:
- Draws attention to statistics
- More engaging than static bars
- Shows progression visually

### Animation Duration

How long the fill animation takes:

**Options**:
- **0.5 seconds**: Very fast
- **1.0 seconds**: Fast
- **1.5 seconds** (default): Standard
- **2.0 seconds**: Slow
- **3.0 seconds**: Very slow

**To change**: Settings → **Animation Duration** → Enter seconds

**Recommendation**:
- Fast (0.5-1s): Multiple bars on page
- Standard (1.5s): Single featured bar
- Slow (2-3s): Hero section, emphasis

---

## Alignment

- **Left**: Aligned left
- **Center**: Centered
- **Right**: Aligned right
- **Wide**: Extends beyond content width
- **Full**: Full page width

---

## Common Use Cases

### Use Case 1: Skills Display

```
Show multiple skills with progress bars
```

**Setup**:
1. Insert **Container** block (Grid, 1 column)
2. Add **Progress Bar** for each skill:
   - HTML & CSS → 90%
   - JavaScript → 85%
   - React → 75%
   - WordPress → 80%
3. **Settings for all bars**:
   - Height: 20px
   - Bar Color: Primary color
   - Background: Light gray
   - Show Label: On
   - Show Percentage: On
   - Label Position: Top
   - Animate on Scroll: On

**Result**: Professional skills section

### Use Case 2: Project Status

```
Single large progress bar showing completion
```

**Setup**:
1. Insert **Heading**: "Project Progress"
2. Insert **Progress Bar**
3. **Settings**:
   - Percentage: 73%
   - Label Text: "Website Redesign"
   - Height: 30px
   - Bar Color: Success color (green)
   - Border Radius: 10px
   - Bar Style: Solid
   - Alignment: Center

**Result**: Featured progress indicator

### Use Case 3: Survey Results

```
Multiple bars showing poll/survey data
```

**Setup**:
1. Insert **Container** block (Stack)
2. For each question, add:
   - **Heading** (H4): Question text
   - **Progress Bar**: Percentage of responses
3. **Bar settings**:
   - Height: 25px
   - Show Label: Off (question is heading)
   - Show Percentage: On
   - Label Position: Inside
   - Bar Color: Accent color

**Result**: Visual survey results

### Use Case 4: Loading Indicator

```
Animated striped bar for loading states
```

**Setup**:
1. Insert **Progress Bar**
2. **Settings**:
   - Percentage: 100%
   - Label Text: "Loading..."
   - Height: 15px
   - Bar Style: Striped
   - Striped Animation: On
   - Show Percentage: Off
   - Border Radius: 0px

**Result**: Animated loading bar

### Use Case 5: Goal Tracking

```
Show fundraising or goal progress
```

**Setup**:
1. Insert **Progress Bar**
2. **Settings**:
   - Percentage: 68% (calculated: $6,800 / $10,000)
   - Label Text: "Fundraising Goal"
   - Height: 40px
   - Bar Color: Gradient (brand colors)
   - Show Percentage: On
   - Label Position: Inside
   - Font Size: Large
   - Alignment: Wide

**Add below bar**:
- **Paragraph**: "$6,800 raised of $10,000 goal"

**Result**: Engaging goal tracker

---

## Styling Tips

### High Contrast Colors

Ensure visibility:

```
Good Contrast:
- Bar: #2563eb (blue)
- Background: #e5e7eb (light gray)

Low Contrast (Avoid):
- Bar: #93c5fd (light blue)
- Background: #dbeafe (lighter blue)
```

### Height Guidelines

**Thin (10-15px)**:
- Multiple bars on page
- Subtle indicators
- Dense layouts

**Standard (20-25px)**:
- General purpose
- Balanced visibility
- Most use cases

**Thick (30-50px)**:
- Featured metrics
- Hero sections
- Strong emphasis

### Color Meaning

Use conventional color associations:

| Color | Meaning | Use Case |
|-------|---------|----------|
| 🟢 Green | Success, completion, positive | Project done, high scores |
| 🔵 Blue | Information, neutral, trust | General stats, progress |
| 🟡 Yellow | Warning, caution, in-progress | Partial completion |
| 🔴 Red | Error, danger, critical | Low scores, urgent |
| 🟣 Purple | Premium, creative | Special achievements |

### Grouping Multiple Bars

**Use consistent styling**:
- Same height for all
- Same border radius
- Same animation duration
- Same label position

**Stack with spacing**:
- 16-24px gap between bars
- Use Container block with gap setting

---

## Accessibility

### Color Contrast

Progress bars must meet WCAG standards:

- **Bar vs Background**: 3:1 minimum (for non-text)
- **Label Text**: 4.5:1 minimum (for text)

### Alternative Text

Include text labels:
- **Don't**: Rely only on visual bar
- **Do**: Always show label or percentage
- Screen readers announce: "HTML & CSS, 85 percent"

### Keyboard Navigation

Progress bars are display-only (no interaction):
- No focus needed
- No keyboard navigation required

---

## Troubleshooting

### Bar Not Animating

**Solutions**:
1. Check "Animate on Scroll" is enabled
2. Ensure bar is below fold (not visible on page load)
3. Clear browser cache
4. Test in different browser
5. Check JavaScript console for errors

### Bar Too Tall/Short

**Solutions**:
1. Adjust Height setting (Settings → Height)
2. Check parent container isn't constraining height
3. Verify units (px, em, rem)

### Percentage Not Showing

**Solutions**:
1. Check "Show Percentage" is enabled
2. Verify Label Position (may be hidden if inside thin bar)
3. Check text color contrast
4. Ensure percentage value is set (0-100)

### Colors Not Applying

**Solutions**:
1. Check Bar Color setting (not background)
2. Verify no theme CSS overriding
3. Check specificity in DevTools
4. Try using !important (rare)

### Striped Animation Not Working

**Solutions**:
1. Verify Bar Style is "Striped" (not Solid)
2. Check "Striped Animation" toggle is On
3. Test in different browser (some browsers disable animations)
4. Check for reduced motion user preference

---

## Best Practices

### Performance

**Multiple Bars**:
- Use same animation duration for all
- Limit to 10-15 bars per page
- Consider lazy loading for many bars

### User Experience

**Don't Overuse**:
- Not every statistic needs a progress bar
- Too many bars = visual clutter
- Use for important metrics only

**Be Accurate**:
- Update percentages as data changes
- Don't exaggerate for effect
- Provide context (e.g., "85% customer satisfaction")

### Design Consistency

**Match Site Style**:
- Use theme colors
- Match border radius to other elements
- Consistent height across page

---

## Advanced Techniques

### Vertical Bars

Progress Bar is horizontal only. For vertical:

**Workaround**:
1. Use CSS transform: `transform: rotate(90deg);`
2. Add via Additional CSS Classes
3. Adjust parent container width/height

### Circular Progress

Progress Bar is linear only. For circular:

**Alternative**:
- Use SVG-based circular progress plugin
- Or create custom CSS circular progress

### Multi-Segment Bars

Show multiple values in one bar:

**Workaround**:
1. Use multiple Progress Bars side-by-side
2. Container block with Flex layout (horizontal)
3. No gap between bars
4. Different colors for each segment

**Example**: Budget breakdown (30% salaries + 25% marketing + 45% operations)

---

## Related Blocks

- **[Counter Block](Counter-Block)** - Animated numbers
- **[Icon Block](Icon-Block)** - Icons for labels
- **[Container Block](Container-Block)** - Layout wrapper

---

## Support

- **[Troubleshooting](Troubleshooting)** - Common issues
- **[FAQ](FAQ)** - Questions
- **[GitHub Issues](https://github.com/jnealey88/designsetgo/issues)** - Bugs

---

[← Icon Block](Icon-Block) | [Home](Home) | [Pill Block →](Pill-Block)
