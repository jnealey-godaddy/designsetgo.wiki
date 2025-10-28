# Installation Guide

Complete installation instructions for DesignSetGo.

---

## Requirements

### Minimum Requirements
- **WordPress**: 6.4 or higher
- **PHP**: 7.4 or higher
- **Node.js**: 18+ (for development only)
- **npm**: 8+ (for development only)

### Recommended
- **WordPress**: 6.7+
- **PHP**: 8.0+
- **Modern Browser**: Chrome, Firefox, Safari, or Edge (latest versions)

---

## Installation Methods

### Method 1: WordPress.org (Coming Soon)

1. **Navigate to Plugins**:
   - Log into WordPress admin
   - Go to **Plugins → Add New**

2. **Search for DesignSetGo**:
   - Type "DesignSetGo" in the search box
   - Find the plugin in results

3. **Install & Activate**:
   - Click **Install Now**
   - Click **Activate**

### Method 2: Manual Upload (Current)

1. **Download Plugin**:
   - Visit [GitHub Releases](https://github.com/jnealey88/designsetgo/releases)
   - Download the latest `designsetgo.zip`

2. **Upload via WordPress Admin**:
   - Go to **Plugins → Add New**
   - Click **Upload Plugin**
   - Choose the downloaded ZIP file
   - Click **Install Now**
   - Click **Activate Plugin**

### Method 3: Manual Installation

1. **Download & Extract**:
   ```bash
   cd /path/to/wordpress/wp-content/plugins/
   wget https://github.com/jnealey88/designsetgo/releases/latest/download/designsetgo.zip
   unzip designsetgo.zip
   ```

2. **Activate**:
   - Go to **Plugins** in WordPress admin
   - Find **DesignSetGo**
   - Click **Activate**

### Method 4: Git Clone (Development)

1. **Clone Repository**:
   ```bash
   cd /path/to/wordpress/wp-content/plugins/
   git clone https://github.com/jnealey88/designsetgo.git
   cd designsetgo
   ```

2. **Install Dependencies**:
   ```bash
   npm install
   ```

3. **Build**:
   ```bash
   npm run build
   ```

4. **Activate**:
   - Go to **Plugins** in WordPress admin
   - Find **DesignSetGo**
   - Click **Activate**

---

## Development Setup

### Using wp-env (Recommended)

[wp-env](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/) provides a local WordPress environment using Docker.

#### 1. Clone Repository
```bash
git clone https://github.com/jnealey88/designsetgo.git
cd designsetgo
```

#### 2. Install Dependencies
```bash
npm install
```

#### 3. Start WordPress Environment
```bash
npx wp-env start
```

This starts:
- **Frontend**: http://localhost:8888
- **Admin**: http://localhost:8888/wp-admin
- **Credentials**: admin / password
- **Database** (phpMyAdmin): http://localhost:8889

#### 4. Start Development
```bash
npm start
```

This watches files and rebuilds automatically.

#### 5. Access WordPress
- Visit http://localhost:8888/wp-admin
- Login with admin / password
- DesignSetGo is already activated!

### Using Other Local Environments

#### Local by Flywheel
1. Create new site (WordPress 6.4+, PHP 8.0+)
2. Clone plugin to `app/public/wp-content/plugins/designsetgo/`
3. Install dependencies and build:
   ```bash
   cd app/public/wp-content/plugins/designsetgo
   npm install
   npm run build
   ```
4. Activate in WordPress admin

#### MAMP/XAMPP
1. Ensure PHP 7.4+ and WordPress 6.4+ installed
2. Clone plugin to `wp-content/plugins/designsetgo/`
3. Install dependencies and build
4. Activate in WordPress admin

---

## Verification

### Check Plugin is Active

#### Via WordPress Admin
1. Go to **Plugins**
2. Look for **DesignSetGo**
3. Status should show **Active**

#### Via WP-CLI
```bash
wp plugin list
```

Should show:
```
name        | status | version
designsetgo | active | 1.0.0
```

#### Via wp-env
```bash
npx wp-env run cli wp plugin list
```

### Check Blocks Are Registered

#### Via WordPress Editor
1. Create new Post or Page
2. Click **(+)** block inserter
3. Search for "container" or "designsetgo"
4. You should see DesignSetGo blocks

#### Via WP-CLI
```bash
wp block list | grep designsetgo
```

Should show:
```
designsetgo/container
designsetgo/tabs
designsetgo/accordion
designsetgo/counter
designsetgo/icon
designsetgo/progress-bar
designsetgo/pill
```

### Check Assets Are Loading

1. Open WordPress editor
2. Open browser DevTools (F12)
3. Go to **Network** tab
4. Look for `designsetgo` in the list
5. You should see:
   - `index.js` (editor JavaScript)
   - `index.css` (editor styles)
   - `style-index.css` (frontend styles)

---

## Configuration

### No Configuration Required!

DesignSetGo works out of the box. No settings page needed.

### Optional: Theme.json Integration

DesignSetGo automatically integrates with your theme's `theme.json` file for:
- Color palettes
- Spacing scales
- Typography presets

If your theme supports Full Site Editing (FSE), DesignSetGo blocks will automatically inherit your theme's design system.

---

## Troubleshooting

### Plugin Not Activating

**Symptom**: "Plugin does not have a valid header" error

**Solution**:
- Ensure `designsetgo.php` is in the root of the plugin directory
- Check PHP version: `php -v` (must be 7.4+)
- Check for PHP errors: `wp-env logs` or check your error logs

### Blocks Not Appearing

**Symptom**: Can't find DesignSetGo blocks in editor

**Solutions**:
1. **Verify plugin is active** (see verification above)
2. **Clear cache**: Hard refresh browser (Ctrl+Shift+R or Cmd+Shift+R)
3. **Check console**: Open DevTools (F12), look for JavaScript errors
4. **Rebuild** (development): `npm run build && npx wp-env restart`

### Styles Not Loading

**Symptom**: Blocks work but look unstyled

**Solutions**:
1. **Clear theme cache**: Some themes cache CSS
2. **Rebuild**: `npm run build`
3. **Check theme compatibility**: Try Twenty Twenty-Five theme
4. **Check file permissions**: Ensure `build/` directory is readable

### Development Environment Issues

#### wp-env Won't Start

**Symptom**: `Error response from daemon` or port conflicts

**Solutions**:
```bash
# Stop and clean
npx wp-env stop
npx wp-env clean all

# Start fresh
npx wp-env start
```

#### Build Errors

**Symptom**: `npm run build` fails

**Solutions**:
```bash
# Clean install
rm -rf node_modules package-lock.json
npm install
npm run build
```

See [Troubleshooting Guide](Troubleshooting) for more help.

---

## Upgrading

### Via WordPress Admin (Future)
1. Go to **Plugins**
2. Click **Update Now** next to DesignSetGo
3. WordPress handles the rest

### Manual Upgrade
1. **Backup** your site
2. **Deactivate** DesignSetGo
3. **Delete** old plugin files
4. **Install** new version (Method 2 or 3 above)
5. **Activate** plugin

### Development Upgrade
```bash
cd /path/to/designsetgo
git pull origin main
npm install
npm run build
npx wp-env restart
```

---

## Uninstallation

### Via WordPress Admin
1. **Deactivate** DesignSetGo in **Plugins**
2. Click **Delete**
3. WordPress removes all plugin files

### Manual Uninstallation
1. **Deactivate** in WordPress admin
2. **Delete** `/wp-content/plugins/designsetgo/` directory

**Note**: Uninstalling removes the plugin but leaves your content intact. DesignSetGo blocks in your posts/pages will remain as HTML.

---

## Next Steps

- **[Quick Start Guide](Quick-Start)** - Create your first block
- **[Container Block](Container-Block)** - Learn the Container block
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[Development Guide](Development-Guide)** - For developers

---

[← Back to Home](Home) | [Quick Start Guide →](Quick-Start)
