# Appearance Configuration

Customizing the appearance of VSCode improves focus, readability, and overall comfort during long coding sessions.

---

## Color Themes

The color theme changes the syntax highlighting and overall editor colors.

### Recommended Setup

```json
{
  "workbench.colorTheme": "Catppuccin Noir"
}
```

**Popular alternatives:**
* **Catppuccin Noir** — Elegant dark theme with soft contrast
* **Tokyo City** — Modern vibrant dark theme
* **Tokyo Night Ported Nvim** — Neovim-inspired night theme
* **One Dark Pro Italic** — Classic with italic support
* **Vira** — Custom theme with teal accents

---

## Icon Themes

Icon themes make file and folder recognition faster and improve visual organization.

### Recommended Setup

```json
{
  "workbench.iconTheme": "material-icon-theme-simon",
  "workbench.productIconTheme": "material-product-icons"
}
```

**What each setting does:**
* `workbench.iconTheme` — File and folder icons in the explorer
* `workbench.productIconTheme` — VSCode UI icons (sidebar, toolbar, etc.)

### Icon Customization

```json
{
  "material-icon-theme-simon.folders.color": "#424243",
  "material-icon-theme.hidesExplorerArrows": true,
  "material-icon-theme-simon.hidesExplorerArrows": true
}
```

**Why disable arrows?**
Hiding folder arrows creates a cleaner, more minimal interface. You can still expand folders by clicking on them.

---

## Editor Font Configuration

Typography is crucial for readability and reducing eye strain.

### Font Family

```json
{
  "editor.fontFamily": "JetBrains Mono"
}
```

**Top font choices for coding:**
* **JetBrains Mono** — Designed specifically for developers (recommended)
* **FiraCode Nerd Font Mono** — Popular with ligature support
* **Cascadia Code** — Microsoft's coding font
* **Geist Mono** — Modern geometric font
* **Hack Nerd Font Mono** — Clean and highly legible

**Note:** Make sure the font is installed on your system before using it.

### Font Size and Spacing

```json
{
  "editor.fontSize": 14,
  "editor.letterSpacing": 2,
  "editor.padding.top": 16
}
```

**What each setting does:**
* `fontSize` — Size of editor text (default: 12)
* `letterSpacing` — Space between characters (prevents cramped text)
* `padding.top` — Adds breathing room at the top of the editor

### Font Weight and Style

```json
{
  "editor.fontWeight": "460",
  "editor.fontLigatures": false
}
```

**Font weight:**
* `normal` = 400
* `460` = Slightly bolder for better visibility
* `500` or `600` = Medium weight

**Font ligatures:**
* `true` — Combines characters like `=>` into single glyphs
* `false` — Keeps characters separate (more explicit)

---

## Terminal Font Configuration

The integrated terminal deserves special attention for readability.

### Terminal Font Settings

```json
{
  "terminal.integrated.fontFamily": "LucidaConsole Nerd Font Mono",
  "terminal.integrated.fontSize": 16,
  "terminal.integrated.lineHeight": 1.4
}
```

**Why different from editor font?**
Terminal text is often smaller and needs extra clarity. A slightly larger size and line height improves readability.

---

## Cursor Customization

Make your cursor more visible and pleasant to use.

### Cursor Settings

```json
{
  "editor.cursorStyle": "underline-thin",
  "editor.cursorBlinking": "phase",
  "editor.cursorSmoothCaretAnimation": "off"
}
```

**Cursor styles:**
* `line` — Vertical line (default)
* `block` — Solid block
* `underline` — Underline
* `underline-thin` — Subtle underline (recommended)

**Blink modes:**
* `blink` — Simple on/off
* `phase` — Smooth fade in/out (more pleasant)
* `smooth` — Smooth movement
* `solid` — No blinking

### Terminal Cursor

```json
{
  "terminal.integrated.cursorStyle": "underline",
  "terminal.integrated.cursorBlinking": true
}
```

---

## Window and Layout

Customize the overall VSCode window appearance.

### Window Settings

```json
{
  "window.zoomLevel": 2,
  "window.titleBarStyle": "custom",
  "window.commandCenter": false,
  "window.menuBarVisibility": "toggle",
  "window.density.editorTabHeight": "compact"
}
```

**What each setting does:**
* `zoomLevel` — Zoom the entire UI (0 = default, negative = smaller, positive = larger)
* `titleBarStyle: custom` — Use VSCode's custom title bar (cleaner look)
* `commandCenter: false` — Hide the command center for minimal UI
* `menuBarVisibility: toggle` — Hide menu bar (press `Alt` to show)
* `density.editorTabHeight: compact` — Smaller tabs = more space

### Layout Controls

```json
{
  "workbench.layoutControl.enabled": false,
  "workbench.statusBar.visible": false,
  "workbench.activityBar.location": "top"
}
```

**Minimalist approach:**
* Disable layout controls for cleaner interface
* Hide status bar to maximize editor space
* Move activity bar to top for vertical space

---

## Editor UI Elements

Control what's visible in the editor.

### Visual Elements

```json
{
  "editor.minimap.enabled": false,
  "editor.lineNumbers": "on",
  "editor.renderLineHighlight": "none",
  "editor.stickyScroll.enabled": false,
  "editor.guides.indentation": false,
  "breadcrumbs.enabled": false
}
```

**Why disable these?**
* **Minimap** — Takes space and is rarely useful
* **Line highlight** — Reduces visual noise
* **Sticky scroll** — Can be distracting
* **Indentation guides** — Cleaner look
* **Breadcrumbs** — More vertical space

---

## Workbench Tree Customization

Customize the file explorer and sidebar trees.

### Tree Settings

```json
{
  "workbench.tree.renderIndentGuides": "none",
  "workbench.tree.indent": 10
}
```

**What this does:**
* Removes indentation guide lines (cleaner)
* Sets custom indent size (10 pixels = subtle)

---

## Color Customizations

Fine-tune specific UI colors beyond themes.

### Custom Accent Colors (for Vira theme)

```json
{
  "workbench.colorCustomizations": {
    "[Vira*]": {
      "activityBarBadge.background": "#80CBC4",
      "activityBar.activeBorder": "#80CBC4",
      "list.highlightForeground": "#80CBC4",
      "tab.activeBorder": "#80CBC4",
      "progressBar.background": "#80CBC4",
      "button.background": "#80CBC4"
    }
  }
}
```

**This creates a unified teal accent color across the UI.**

You can customize any theme by replacing `[Vira*]` with your theme name.

---

## Chat and AI Features

Configure Copilot Chat and AI integration appearance.

### Chat Settings

```json
{
  "chat.commandCenter.enabled": false,
  "github.copilot.inlineSuggest.showGhostText": true
}
```

---

## Complete Appearance Configuration

Here's the full appearance section for your `settings.json`:

```json
{
  // Color Theme
  "workbench.colorTheme": "Catppuccin Noir",
  
  // Icon Themes
  "workbench.iconTheme": "material-icon-theme-simon",
  "workbench.productIconTheme": "material-product-icons",
  "material-icon-theme-simon.folders.color": "#424243",
  "material-icon-theme.hidesExplorerArrows": true,
  "material-icon-theme-simon.hidesExplorerArrows": true,
  
  // Editor Font
  "editor.fontFamily": "JetBrains Mono",
  "editor.fontSize": 14,
  "editor.fontWeight": "460",
  "editor.fontLigatures": false,
  "editor.letterSpacing": 2,
  "editor.padding.top": 16,
  
  // Cursor
  "editor.cursorStyle": "underline-thin",
  "editor.cursorBlinking": "phase",
  "editor.cursorSmoothCaretAnimation": "off",
  
  // Terminal Font
  "terminal.integrated.fontFamily": "LucidaConsole Nerd Font Mono",
  "terminal.integrated.fontSize": 16,
  "terminal.integrated.lineHeight": 1.4,
  "terminal.integrated.cursorStyle": "underline",
  "terminal.integrated.cursorBlinking": true,
  
  // Window
  "window.zoomLevel": 2,
  "window.titleBarStyle": "custom",
  "window.commandCenter": false,
  "window.menuBarVisibility": "toggle",
  "window.density.editorTabHeight": "compact",
  
  // Layout
  "workbench.layoutControl.enabled": false,
  "workbench.statusBar.visible": false,
  "workbench.activityBar.location": "top",
  
  // Editor UI
  "editor.minimap.enabled": false,
  "editor.lineNumbers": "on",
  "editor.renderLineHighlight": "none",
  "editor.stickyScroll.enabled": false,
  "editor.guides.indentation": false,
  "breadcrumbs.enabled": false,
  
  // Tree
  "workbench.tree.renderIndentGuides": "none",
  "workbench.tree.indent": 10,
  
  // Chat
  "chat.commandCenter.enabled": false
}
```

---

## Next Steps

* **[Productivity](productivity.md)** — Configure editing and workflow features
* **[Performance](performance.md)** — Optimize VSCode for speed

---

**Pro Tip:** Restart VSCode after making major theme changes to ensure everything applies correctly.
