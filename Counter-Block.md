# Counter Block

Display animated statistics and numbers that count up on scroll - perfect for showcasing achievements, metrics, and key numbers.

---

## Overview

### What is the Counter Block?

The Counter block creates eye-catching animated numbers that count up from a start value to an end value. The animation triggers when the counter scrolls into view, using the powerful CountUp.js library.

### How It Works

**Counter Group** (parent block):
- Contains multiple Counter items
- Controls layout (responsive columns)
- Sets animation timing for all counters
- Manages number formatting

**Counter** (individual item):
- Displays a single stat
- Customizable start/end values
- Prefix/suffix support (e.g., "$", "+", "%")
- Optional icon and label
- Can override group animation

### Key Features

| Feature | Description |
|---------|-------------|
| **Count-Up Animation** | Smooth animated counting using CountUp.js |
| **Scroll Trigger** | Animation starts when visible |
| **Responsive Columns** | Set columns for Desktop/Tablet/Mobile |
| **Number Formatting** | Thousands separator, decimal places |
| **Prefix/Suffix** | Add "$", "+", "%", "K", "M", etc. |
| **Icons** | Optional icon above number |
| **Labels** | Descriptive text below number |
| **Custom Animation** | Duration, delay, and easing control |

### Best Used For

- **Statistics** - Company achievements, user counts
- **Metrics** - Sales numbers, growth percentages
- **Achievements** - Awards won, years in business
- **Performance** - Uptime, satisfaction rates
- **Testimonials** - Customer count, ratings
- **About Pages** - Company milestones

---

## Getting Started

### Inserting the Block

1. Click **(+)** → Search "counter"
2. Select **Counter Group** under DesignSetGo category
3. Or type `/counter` in an empty paragraph

**Note**: You insert "Counter Group" (not individual Counter), which creates 3 counters by default.

### Initial Setup

When you insert a Counter Group, you get:
- 3 counter items
- 3 columns (Desktop), 2 (Tablet), 1 (Mobile)
- 32px gap between items
- Center alignment
- 2-second animation duration

**First Steps**:
1. **Edit numbers**: Select each counter, set end value in sidebar
2. **Add prefix/suffix**: "$", "+", "%", etc.
3. **Edit labels**: Click label text to edit
4. **Customize layout**: Adjust columns and gap in group settings

---

## Counter Group Settings

### Responsive Layout

Control how many columns display on different devices.

#### Columns
- **Desktop Columns**: 1-6 (default: 3)
- **Tablet Columns**: 1-6 (default: 2)
- **Mobile Columns**: 1-3 (default: 1)

**Example**:
```
Desktop (3 columns):
┌──────┬──────┬──────┐
│ 500+ │ $1M+ │ 99%  │
└──────┴──────┴──────┘

Tablet (2 columns):
┌──────┬──────┐
│ 500+ │ $1M+ │
├──────┼──────┤
│ 99%  │      │
└──────┴──────┘

Mobile (1 column):
┌──────┐
│ 500+ │
├──────┤
│ $1M+ │
├──────┤
│ 99%  │
└──────┘
```

**To change**: Counter Group settings → **Columns** → Set for each breakpoint

#### Gap

Space between counter items:
- **16px**: Tight spacing
- **32px** (default): Medium spacing
- **48px**: Generous spacing
- **Custom**: Any CSS value

#### Content Alignment

Align content inside each counter:
- **Left**: Left-aligned numbers and labels
- **Center** (default): Center-aligned
- **Right**: Right-aligned

---

## Animation Settings (Group)

These settings apply to all counters in the group (unless overridden).

### Animation Duration

How long the count-up animation takes:
- **1 second**: Fast (quick stats)
- **2 seconds** (default): Balanced
- **3-5 seconds**: Dramatic (large numbers)

### Animation Delay

Delay before animation starts:
- **0 seconds** (default): Starts immediately when visible
- **0.5-1 second**: Slight delay for effect
- **Stagger**: Set different delays per counter for cascade effect

### Animation Easing

How the animation accelerates:
- **easeOutQuad** (default): Smooth deceleration
- **easeInOutQuad**: Smooth acceleration and deceleration
- **linear**: Constant speed
- **easeOutExpo**: Fast then slow
- **easeInExpo**: Slow then fast

**Visual**:
```
easeOutQuad:  0 → → → → → 100
              Fast→ Slow

linear:       0 → → → → → 100
              Even speed

easeInExpo:   0 → → → → → 100
              Slow → Fast
```

---

## Number Formatting (Group)

### Thousands Separator

**Enabled** (default):
- 1,000
- 1,234,567

**Disabled**:
- 1000
- 1234567

**To toggle**: Counter Group settings → **Use Grouping** → On/Off

### Separator Character

Choose separator:
- **Comma** (default): 1,000,000
- **Period**: 1.000.000 (European)
- **Space**: 1 000 000 (French)
- **Custom**: Any character

### Decimal Character

- **Period** (default): 99.9
- **Comma**: 99,9 (European)

**To change**: Counter Group settings → **Decimal** → Enter character

---

## Individual Counter Settings

Each counter has its own settings:

### Number Settings

#### Start Value
- Number to start counting from
- Default: 0
- Can be negative: -100 → 0

#### End Value
- Number to count to
- **Required** - this is the displayed stat
- Examples: 500, 1000000, 99.9

#### Decimals
- Number of decimal places
- **0** (default): Whole numbers (100)
- **1**: One decimal (99.9%)
- **2**: Two decimals (3.14)

### Prefix & Suffix

#### Prefix
Text before the number:
- **$**: $1,000,000
- **#**: #1
- **~**: ~500
- **Custom**: Any text

#### Suffix
Text after the number:
- **+**: 500+
- **%**: 99.9%
- **K**: 25K
- **M**: 1M
- **Custom**: Any text (" years", " items", etc.)

**Examples**:
```
$1,000,000+  → prefix: "$", suffix: "+"
99.9%        → suffix: "%"
~500         → prefix: "~"
#1 Rated     → prefix: "#", suffix: " Rated"
```

### Label

Descriptive text displayed below the number:
- "Happy Customers"
- "Revenue Generated"
- "Years in Business"
- "Customer Satisfaction"

**To edit**: Click label text or use sidebar

---

## Icons

### Adding an Icon

1. Select individual Counter
2. Settings → **Show Icon** → Toggle On
3. Click **Select Icon**
4. Choose from 500+ icons

### Icon Position

- **Top** (default): Icon above number
- **Left**: Icon to left of number
- **Right**: Icon to right of number
- **Bottom**: Icon below number

**Visual**:
```
Top:          Left:         Right:        Bottom:
  ⭐          ⭐ 500+       500+ ⭐         500+
 500+         Customers    Customers       ⭐
Customers                               Customers
```

### Icon Customization

- **Size**: Inherits from typography settings
- **Color**: Inherits from text color
- **Custom CSS**: Add classes for full control

---

## Override Group Animation

Individual counters can override group animation settings:

1. Select Counter
2. Settings → **Override Animation** → Toggle On
3. Set custom:
   - **Duration**: Different animation length
   - **Delay**: Start before/after others
   - **Easing**: Different easing function

**Use case**: Cascade effect
```
Counter 1: Delay 0s
Counter 2: Delay 0.2s
Counter 3: Delay 0.4s
→ Counters animate in sequence
```

---

## Common Use Cases

### Use Case 1: Company Statistics

**Goal**: Show company achievements in 3 columns.

**Setup**:
1. Insert Counter Group
2. **Group Settings**:
   - Desktop Columns: 3
   - Tablet Columns: 2
   - Mobile Columns: 1
   - Gap: 48px
   - Content Alignment: Center
3. **Counter 1**:
   - End Value: 500
   - Suffix: "+"
   - Label: "Happy Clients"
   - Icon: Star
4. **Counter 2**:
   - Prefix: "$"
   - End Value: 1000000
   - Suffix: "+"
   - Label: "Revenue Generated"
   - Icon: Money bag
5. **Counter 3**:
   - End Value: 15
   - Label: "Years in Business"
   - Icon: Calendar

**Result**: Professional stats section.

---

### Use Case 2: SaaS Metrics

**Goal**: Display SaaS performance metrics.

**Setup**:
1. Insert Counter Group
2. **Group Settings**:
   - Columns: 4
   - Gap: 32px
   - Animation Duration: 3s (dramatic)
3. **Counter 1 - Uptime**:
   - End Value: 99.99
   - Decimals: 2
   - Suffix: "%"
   - Label: "Uptime"
4. **Counter 2 - Users**:
   - End Value: 10000
   - Suffix: "+"
   - Label: "Active Users"
5. **Counter 3 - Speed**:
   - End Value: 50
   - Suffix: "ms"
   - Label: "Response Time"
6. **Counter 4 - Satisfaction**:
   - End Value: 4.9
   - Decimals: 1
   - Suffix: "/5"
   - Label: "Customer Satisfaction"

**Result**: Impressive metrics dashboard.

---

### Use Case 3: Fundraising Progress

**Goal**: Show fundraising goal progress.

**Setup**:
1. Insert Counter Group
2. **Group Settings**:
   - Columns: 1 (single stat)
   - Content Alignment: Center
3. **Counter Settings**:
   - Prefix: "$"
   - End Value: 50000
   - Label: "Raised of $100,000 Goal"
   - Icon: Heart
   - Animation Duration: 4s
   - Decimals: 0

**Add Progress Bar below** (optional):
- Use Progress Bar block
- Set to 50%

**Result**: Eye-catching fundraising display.

---

### Use Case 4: E-commerce Stats

**Goal**: Product/store statistics in 3 columns.

**Setup**:
1. Insert Counter Group
2. **Counter 1 - Products**:
   - End Value: 1000
   - Suffix: "+"
   - Label: "Products"
3. **Counter 2 - Orders**:
   - End Value: 5000
   - Suffix: "+"
   - Label: "Orders Shipped"
4. **Counter 3 - Rating**:
   - End Value: 4.8
   - Decimals: 1
   - Suffix: "/5"
   - Label: "Average Rating"
   - Icon: Star

**Result**: Trust-building statistics.

---

## Animation Behavior

### Scroll Trigger

Counters animate when they scroll into view:
- User scrolls down page
- Counter becomes visible
- Animation starts automatically
- Counts from start → end value

**Threshold**: 50% of counter must be visible.

### One-Time Animation

Animation plays once per page load:
- First scroll into view → animates
- Scroll away and back → stays at end value
- Page refresh → resets, animates again

### No JavaScript Fallback

If JavaScript disabled or fails:
- Displays end value immediately
- No animation, but content still accessible
- Progressive enhancement approach

---

## Styling & Colors

### Group Colors

Apply to all counters:
- **Background Color**: Behind entire group
- **Text Color**: Numbers, labels, icons

### Individual Counter Colors

- **Background**: Individual counter background
- **Text**: Override group text color
- **Hover Color**: Color on mouse hover

### Typography

- **Font Size**: Size of numbers
- **Line Height**: Spacing between number and label
- **Font Weight**: Bold numbers for emphasis

**Recommendation**: Use large font for numbers (36px+), smaller for labels (14-16px).

---

## Troubleshooting

### Counters Not Animating

**Problem**: Numbers appear instantly, no count-up.

**Solutions**:
1. **Check JavaScript**: View browser console for errors
2. **Verify CountUp.js loaded**: Check Network tab
3. **Scroll into view**: Animation triggers on scroll
4. **Rebuild** (dev): `npm run build`
5. **Clear cache**: Hard refresh browser

### Numbers Format Incorrectly

**Problem**: 1000 shows as 1,000 when you want 1000.

**Solutions**:
1. **Disable grouping**: Counter Group → Use Grouping → Off
2. **Check separator**: Ensure correct character (comma, period, etc.)
3. **Decimal places**: Set Decimals to 0 for whole numbers

### Layout Breaks on Mobile

**Problem**: Counters overlap or cut off on mobile.

**Solutions**:
1. **Check mobile columns**: Counter Group → Mobile Columns → 1
2. **Reduce gap**: Gap → 16px or 24px
3. **Reduce font size**: Typography → Responsive font sizes
4. **Test real device**: Emulation may differ

### Icons Not Showing

**Problem**: Icon missing despite being selected.

**Solutions**:
1. **Check Show Icon**: Counter → Show Icon → On
2. **Verify icon name**: Ensure icon exists in library
3. **Check CSS**: Styles may be overridden
4. **Icon library loaded**: Check Network tab for icon font

---

## Advanced Techniques

### Cascade Animation

Counters animate in sequence:

1. **Counter 1**:
   - Override Animation: On
   - Delay: 0s

2. **Counter 2**:
   - Override Animation: On
   - Delay: 0.3s

3. **Counter 3**:
   - Override Animation: On
   - Delay: 0.6s

**Result**: Left-to-right cascade effect.

### Large Number Formatting

For millions/billions:
- **Option 1**: Use suffix
  - End Value: 1.5
  - Decimals: 1
  - Suffix: "M"
  - Displays: 1.5M

- **Option 2**: Full number
  - End Value: 1500000
  - Use Grouping: On
  - Displays: 1,500,000

### Custom Separator

European formatting:
- Separator: "." (period)
- Decimal: "," (comma)
- Result: 1.234.567,89

### Percentage Formatting

Multiple ways:
- **99.9%**: End Value: 99.9, Decimals: 1, Suffix: "%"
- **99%**: End Value: 99, Decimals: 0, Suffix: "%"
- **0.999**: End Value: 0.999, Decimals: 3 (no suffix)

---

## Tips & Best Practices

### Number Selection

✅ **Do**:
- Use round numbers (500+, 1000+)
- Highlight impressive stats
- Be truthful and verifiable
- Update regularly

❌ **Don't**:
- Exaggerate numbers
- Use arbitrary numbers (1234 looks fake)
- Display numbers that are too small (3+ customers)
- Forget to update outdated stats

### Label Writing

✅ **Do**:
- Keep labels short (1-3 words)
- Be specific ("Happy Customers" not "People")
- Match user language
- Use consistent style

❌ **Don't**:
- Write paragraph labels
- Use jargon
- Create vague labels ("Things", "Stuff")
- Mix styles (some capital, some lowercase)

### Layout

✅ **Do**:
- Use 2-4 counters (optimal)
- Maintain visual balance
- Align counters in grid
- Use consistent icons (all or none)

❌ **Don't**:
- Overcrowd with 10+ counters
- Mix aligned and non-aligned
- Use random icon styles
- Create unbalanced layouts

### Animation

✅ **Do**:
- Use 2-3 second duration (default)
- Test scroll trigger works
- Respect reduced motion preferences
- Keep easing consistent

❌ **Don't**:
- Use 10+ second duration
- Trigger on page load (annoying)
- Override user motion preferences
- Mix different easings randomly

---

## Accessibility

### Semantic HTML

Counters use proper structure:
```html
<div class="counter">
  <span class="counter__number">500+</span>
  <p class="counter__label">Happy Customers</p>
</div>
```

### Screen Readers

- End value announced immediately (no waiting for animation)
- Label associated with number
- Icon has aria-label if present

### Keyboard Navigation

- Counters are not interactive (no keyboard needed)
- Focus skips counters, stays on page content

### Reduced Motion

Respects `prefers-reduced-motion`:
```css
@media (prefers-reduced-motion: reduce) {
  /* No animation, instant display */
}
```

---

## Related Blocks

- **[Progress Bar](Progress-Bar)** - Animated progress indicators
- **[Icon Block](Icon-Block)** - Standalone icons
- **[Container Block](Container-Block)** - Layout wrapper

**Counter vs Progress Bar**:
- Use **Counter** for: Absolute numbers, statistics, achievements
- Use **Progress Bar** for: Percentages, goals, completion status

---

## Support

### Need Help?
- **[Troubleshooting Guide](Troubleshooting)** - Common issues
- **[FAQ](FAQ)** - Frequently asked questions
- **[GitHub Issues](https://github.com/jnealey88/designsetgo/issues)** - Report bugs

### Further Reading
- **[Quick Start](Quick-Start)** - Getting started
- **[Progress Bar](Progress-Bar)** - Related block
- **[Best Practices](Best-Practices)** - Development patterns

---

[← Accordion Block](Accordion-Block) | [Home](Home) | [Icon Block →](Icon-Block)
