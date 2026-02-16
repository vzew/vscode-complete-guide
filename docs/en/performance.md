# Performance Configuration

Optimize VSCode for speed, reduced memory usage, and faster startup times—especially important for large projects.

---

## File Exclusions

Exclude unnecessary files and folders to improve search speed and reduce memory usage.

### Files to Exclude

```json
{
  "files.exclude": {
    "**/.git": true,
    "**/*.log": true,
    "squarecloud.config": true
  }
}
```

**What gets excluded:**
* `.git` folders — Git internal files (no need to see them)
* `*.log` files — Log files clutter the explorer
* `squarecloud.config` — Project-specific config you don't need to edit often

**Benefits:**
* Cleaner file explorer
* Faster file search
* Reduced memory usage

### Search Exclusions

```json
{
  "search.exclude": {
    "**/dist": true
  }
}
```

**Why exclude dist?**
* `dist` folders contain compiled/built files
* You rarely need to search in them
* Excluding them makes search much faster

**Common folders to exclude:**
* `dist`, `build` — Build output
* `node_modules` — Dependencies (already excluded by default)
* `.next`, `.nuxt` — Framework build folders

---

## Disable Resource-Intensive Features

Turn off features you don't use to free up resources.

### Visual Features to Disable

```json
{
  "editor.minimap.enabled": false,
  "editor.stickyScroll.enabled": false,
  "editor.guides.indentation": false,
  "breadcrumbs.enabled": false
}
```

**Performance impact:**
* **Minimap** — Constantly re-renders as you type
* **Sticky scroll** — Adds processing overhead
* **Indentation guides** — Extra rendering
* **Breadcrumbs** — Tracks file structure continuously

### Smooth Animations

```json
{
  "editor.cursorSmoothCaretAnimation": "off",
  "terminal.integrated.smoothScrolling": true
}
```

**Balance:**
* Disable cursor animation (negligible visual benefit)
* Keep terminal smooth scrolling (better UX)

---

## Git Decorations

Reduce Git-related processing for better performance.

### Git Settings

```json
{
  "git.decorations.enabled": false,
  "scm.diffDecorations": "none"
}
```

**Why disable?**
* Git decorations check file status constantly
* Diff decorations compute changes in real-time
* In large repos, this can slow down the editor

**Note:** Git functionality still works—just without visual decorations.

---

## Search Optimization

Configure search for better performance.

### Search Settings

```json
{
  "search.searchViewMode": "list",
  "search.defaultViewMode": "tree",
  "search.exclude": {
    "**/dist": true
  }
}
```

**Performance benefits:**
* Exclude build folders from search
* Tree view is more efficient for large result sets

---

## Semantic Features

Disable heavy language analysis features.

### Semantic Settings

```json
{
  "editor.semanticHighlighting.enabled": false
}
```

**Why disable?**
* Semantic highlighting requires deep code analysis
* Syntax highlighting is usually sufficient
* Can slow down large files

---

## Terminal Performance

Optimize the integrated terminal.

### Terminal Settings

```json
{
  "terminal.integrated.gpuAcceleration": "on",
  "terminal.integrated.scrollback": 5000,
  "terminal.integrated.smoothScrolling": true
}
```

**Performance tweaks:**
* **GPU acceleration** — Offloads rendering to GPU (faster)
* **Scrollback limit** — 5000 lines is balanced (not too much memory)
* **Smooth scrolling** — Minimal performance cost, better UX

---

## File Watchers

VSCode watches files for changes—limit this for performance.

### Watcher Configuration

The default file watcher settings are usually fine, but if you notice slowness in large projects:

**Tips:**
1. Exclude unnecessary folders from search (already configured)
2. Close unused file tabs
3. Use workspace settings to limit watchers per project

---

## Extension Management

Extensions can significantly impact performance.

### Extension Best Practices

**Audit your extensions:**
1. Press `Ctrl + Shift + X` to open Extensions
2. Disable extensions you don't actively use
3. Check extension startup time in Developer Tools

**High-impact extensions to watch:**
* Linters and formatters
* Language servers
* Live preview extensions
* AI assistants (if too many)

### Code Lens

```json
{
  "codeium.enableCodeLens": false
}
```

**Why disable?**
Code Lens adds visual indicators above functions, which requires constant analysis.

---

## Reduce Visual Processing

Minimize what VSCode has to render.

### Layout Optimization

```json
{
  "workbench.layoutControl.enabled": false,
  "workbench.statusBar.visible": false,
  "workbench.tree.renderIndentGuides": "none"
}
```

**Less to render = better performance:**
* No layout controls
* No status bar
* No tree indent guides

### Icon Settings

```json
{
  "workbench.iconTheme": "material-icon-theme-simon",
  "material-icon-theme.hidesExplorerArrows": true,
  "material-icon-theme-simon.hidesExplorerArrows": true,
  "nvim-icons.showFolderArrows": false
}
```

**Simpler icons = faster rendering.**

---

## Tab Management

Too many open tabs slow down VSCode.

### Tab Best Practices

```json
{
  "window.density.editorTabHeight": "compact",
  "workbench.editor.labelFormat": "short"
}
```

**Performance tips:**
* Use compact tabs to see more at once
* Close tabs you're not actively using
* Use `Ctrl + P` to quickly open files instead of keeping tabs open
* Consider enabling "Close Empty Groups" in settings

---

## Zoom Level Impact

Higher zoom levels require more rendering.

### Zoom Settings

```json
{
  "window.zoomLevel": 2
}
```

**Consider:**
* Higher zoom = more pixels to render
* If performance is critical, use lower zoom
* Adjust font size instead of zoom when possible

---

## Auto-Save Performance

Auto-save can trigger formatters and analysis.

### Auto-Save Settings

```json
{
  "files.autoSave": "afterDelay"
}
```

**Performance note:**
* Auto-save triggers `formatOnSave`
* Formatters can be slow on large files
* Consider disabling format-on-save for very large files

---

## Complete Performance Configuration

Here's the full performance section for your `settings.json`:

```json
{
  // File Exclusions
  "files.exclude": {
    "**/.git": true,
    "**/*.log": true,
    "squarecloud.config": true
  },
  "search.exclude": {
    "**/dist": true
  },
  
  // Visual Features
  "editor.minimap.enabled": false,
  "editor.stickyScroll.enabled": false,
  "editor.guides.indentation": false,
  "breadcrumbs.enabled": false,
  "editor.cursorSmoothCaretAnimation": "off",
  
  // Git
  "git.decorations.enabled": false,
  "scm.diffDecorations": "none",
  
  // Semantic Features
  "editor.semanticHighlighting.enabled": false,
  "codeium.enableCodeLens": false,
  
  // Terminal
  "terminal.integrated.gpuAcceleration": "on",
  "terminal.integrated.scrollback": 5000,
  "terminal.integrated.smoothScrolling": true,
  
  // Layout
  "workbench.layoutControl.enabled": false,
  "workbench.statusBar.visible": false,
  "workbench.tree.renderIndentGuides": "none",
  
  // Icons
  "material-icon-theme.hidesExplorerArrows": true,
  "material-icon-theme-simon.hidesExplorerArrows": true,
  "nvim-icons.showFolderArrows": false,
  
  // Tabs
  "window.density.editorTabHeight": "compact",
  "workbench.editor.labelFormat": "short",
  
  // Search
  "search.searchViewMode": "list",
  "search.defaultViewMode": "tree"
}
```

---

## Performance Troubleshooting

If VSCode is still slow:

### 1. Check CPU Usage

* Open Task Manager (Windows) or Activity Monitor (Mac)
* Look for high CPU usage from VSCode processes
* Identify which extension is causing issues

### 2. Disable All Extensions

* Press `Ctrl + Shift + P`
* Type "Developer: Reload With Extensions Disabled"
* Test if performance improves
* Re-enable extensions one by one to find the culprit

### 3. Clear Cache

```bash
# Close VSCode first, then:
# Windows
rd /s /q "%APPDATA%\Code\Cache"
rd /s /q "%APPDATA%\Code\CachedData"

# macOS/Linux
rm -rf ~/.config/Code/Cache
rm -rf ~/.config/Code/CachedData
```

### 4. Update VSCode

* Check for updates: Help → Check for Updates
* New versions often include performance improvements

### 5. Check Workspace

* Large workspaces (millions of files) will always be slower
* Consider breaking into smaller workspaces
* Use multi-root workspaces instead of opening huge folders

---

## Benchmarking Your Setup

Want to measure performance?

### Startup Time

1. Close all VSCode windows
2. Run from terminal:
   ```bash
   code --verbose
   ```
3. Check the output for startup timing

### Extension Impact

1. Press `Ctrl + Shift + P`
2. Type "Developer: Startup Performance"
3. See which extensions slow down startup

---

## Next Steps

* **[Introduction](introduction.md)** — VSCode basics and configuration
* **[Appearance](appearance.md)** — Visual customization
* **[Productivity](productivity.md)** — Workflow optimization

---

**Pro Tip:** Performance tuning is about finding the right balance between features and speed. Start with these settings and adjust based on your needs.
