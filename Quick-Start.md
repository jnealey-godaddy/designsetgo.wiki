# Quick Start Guide

Get up and running with DesignSetGo in 5 minutes!

---

## Prerequisites

- WordPress 6.4 or higher
- PHP 7.4 or higher
- Modern browser (Chrome, Firefox, Safari, Edge)

---

## Step 1: Install DesignSetGo

### Via WordPress Admin (Coming Soon)
1. Go to **Plugins → Add New**
2. Search for "DesignSetGo"
3. Click **Install Now**
4. Click **Activate**

### Manual Installation
1. Download the [latest release](https://github.com/jnealey88/designsetgo/releases)
2. Upload to `/wp-content/plugins/designsetgo/`
3. Activate via **Plugins** page in WordPress admin

See [Installation Guide](Installation) for detailed instructions.

---

## Step 2: Create Your First Block

### 1. Open WordPress Editor
- Go to **Posts → Add New** or **Pages → Add New**
- You'll see the WordPress Block Editor (Gutenberg)

### 2. Insert a DesignSetGo Block

There are **3 ways** to add blocks:

#### Method A: Block Inserter
1. Click the **(+)** button in the top-left corner
2. Type the block name (e.g., "container")
3. Look for blocks under the **DesignSetGo** category
4. Click to insert

#### Method B: Slash Command
1. In an empty paragraph, type `/` followed by the block name
2. Example: `/container`, `/tabs`, `/accordion`
3. Select from the dropdown
4. Press Enter

#### Method C: Browse All
1. Click the **(+)** button
2. Click **"Browse all"**
3. Find the **"DesignSetGo"** category
4. Click your desired block

---

## Step 3: Try the Container Block

The Container block is perfect for your first DesignSetGo experience.

### Insert Container Block
1. Use any method above to insert "Container"
2. You'll see an empty container with a placeholder

### Customize the Layout
Click on the container, then look at the right sidebar:

#### Layout Panel
- **Layout Type**: Choose Stack, Grid, or Flexbox
- **Grid Columns**: Set columns for Desktop/Tablet/Mobile
- **Gap**: Adjust spacing between items

#### Responsive Panel
- **Hide on Desktop**: Toggle visibility on desktop
- **Hide on Tablet**: Toggle visibility on tablets
- **Hide on Mobile**: Toggle visibility on mobile

### Add Content Inside
1. Click inside the Container
2. Click the **(+)** button
3. Add any blocks (Headings, Paragraphs, Images, etc.)
4. The Container will layout its children based on your settings

---

## Step 4: Explore More Blocks

### Interactive Blocks
- **[Tabs](Tabs-Block)** - Tabbed content with icons
- **[Accordion](Accordion-Block)** - Collapsible panels
- **[Counter](Counter-Block)** - Animated counting numbers

### Visual Elements
- **[Icon](Icon-Block)** - 500+ icons
- **[Progress Bar](Progress-Bar)** - Animated progress
- **[Pill](Pill-Block)** - Badge/tag components

---

## Common Workflows

### Create a Hero Section
1. Insert **Container** block
2. Set **Alignment** to **Full Width**
3. Set **Layout Type** to **Stack**
4. Add **Heading**, **Paragraph**, and **Buttons** inside
5. Adjust padding in the **Spacing** panel

### Create a Three-Column Grid
1. Insert **Container** block
2. Set **Layout Type** to **Grid**
3. Set **Grid Columns**:
   - Desktop: 3
   - Tablet: 2
   - Mobile: 1
4. Add content blocks inside (3+ blocks recommended)

### Create a Tabbed Interface
1. Insert **Tabs** block
2. Each tab is automatically created
3. Click "Add Tab" to add more
4. Customize icons and labels in the sidebar

---

## Troubleshooting

### Blocks Not Appearing?
1. **Verify plugin is active**:
   ```bash
   npx wp-env run cli wp plugin list
   ```
   Should show `designsetgo | active`

2. **Check browser console** (F12):
   - Look for JavaScript errors
   - Search for "designsetgo"

3. **Clear WordPress cache**:
   - Hard refresh: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
   - Restart wp-env if using local development

See [Troubleshooting Guide](Troubleshooting) for more help.

###Styles Not Applying?
1. **Rebuild the plugin** (development only):
   ```bash
   npm run build
   ```

2. **Check theme compatibility**:
   - Try with Twenty Twenty-Five theme
   - Ensure theme has FSE support

3. **Clear browser cache**:
   - Hard refresh your browser

---

## Next Steps

### Learn More
- **[Block Guides](Container-Block)** - Detailed guides for each block
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

### For Developers
- **[Development Guide](Development-Guide)** - Set up local environment
- **[Best Practices](Best-Practices)** - WordPress block patterns
- **[API Reference](API-Reference)** - PHP and JavaScript APIs

### Get Help
- **[GitHub Issues](https://github.com/jnealey88/designsetgo/issues)** - Report bugs
- **[Discussions](https://github.com/jnealey88/designsetgo/discussions)** - Ask questions

---

**That's it!** You're ready to build with DesignSetGo. 🎉

[← Back to Home](Home) | [Installation Guide →](Installation)
