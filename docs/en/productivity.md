# Productivity Configuration

These settings will supercharge your coding workflow, reduce repetitive tasks, and help you write code faster.

---

## Editor Behavior

Configure how the editor responds to your actions.

### Smart Editing

```json
{
  "editor.formatOnSave": true,
  "editor.insertSpaces": true,
  "editor.tabSize": 1,
  "editor.detectIndentation": false
}
```

**What each setting does:**
* `formatOnSave` — Automatically format code when you save (no manual formatting needed)
* `insertSpaces` — Use spaces instead of tabs (more consistent across editors)
* `tabSize` — Number of spaces per tab (1 = compact, 2-4 = standard)
* `detectIndentation` — Don't auto-detect indentation (keeps your settings)

### Input Enhancements

```json
{
  "editor.mouseWheelZoom": false,
  "editor.parameterHints.enabled": true
}
```

**Why these matter:**
* Disable mouse wheel zoom to prevent accidental zooming
* Enable parameter hints for better function call guidance

---

## Code Intelligence

Enhance autocomplete and intelligent suggestions.

### IntelliSense Configuration

```json
{
  "editor.suggest.showWords": true,
  "editor.quickSuggestions": {
    "other": true,
    "comments": false,
    "strings": true
  }
}
```

**Quick suggestions explained:**
* `other` — Show suggestions in code (enabled)
* `comments` — Don't suggest in comments (cleaner)
* `strings` — Show suggestions in strings (useful for paths, etc.)

### Semantic Highlighting

```json
{
  "editor.semanticHighlighting.enabled": false
}
```

**Why disable?**
Semantic highlighting can be distracting. Syntax highlighting is usually sufficient.

---

## GitHub Copilot Integration

Maximize AI-powered code completion.

### Copilot Settings

```json
{
  "github.copilot.inlineSuggest.enable": true,
  "github.copilot.inlineSuggest.showGhostText": true,
  "github.copilot.inlineSuggest.autoTrigger": true,
  "github.copilot.nextEditSuggestions.enabled": true
}
```

**Complete AI assistance:**
* Enable inline suggestions for real-time completions
* Show ghost text to preview suggestions
* Auto-trigger for proactive help
* Next edit suggestions for multi-line changes

### Code Lens

```json
{
  "codeium.enableCodeLens": false
}
```

**Why disable?**
Code Lens can clutter the editor. Disable if you don't use it frequently.

---

## File Explorer

Make file navigation faster and more efficient.

### Explorer Settings

```json
{
  "explorer.compactFolders": false,
  "explorer.confirmDragAndDrop": false,
  "explorer.confirmDelete": false,
  "explorer.confirmPasteNative": false
}
```

**Streamlined workflow:**
* `compactFolders: false` — Show all folder levels (clearer structure)
* `confirmDragAndDrop: false` — Skip confirmation when moving files
* `confirmDelete: false` — Delete files without confirmation (be careful!)
* `confirmPasteNative: false` — Paste files without confirmation

### File Nesting

```json
{
  "explorer.fileNesting.enabled": true,
  "explorer.fileNesting.patterns": {
    "*.ts": "${capture}.js",
    "*.js": "${capture}.js.map, ${capture}.min.js, ${capture}.d.ts",
    "*.jsx": "${capture}.js",
    "*.tsx": "${capture}.ts",
    "tsconfig.json": "tsconfig.*.json",
    "package.json": "package-lock.json, yarn.lock, pnpm-lock.yaml, bun.lockb, README.md, request.http",
    "*.sqlite": "${capture}.${extname}-*",
    "*.db": "${capture}.${extname}-*",
    "*.sqlite3": "${capture}.${extname}-*",
    "*.db3": "${capture}.${extname}-*",
    "*.sdb": "${capture}.${extname}-*",
    "*.s3db": "${capture}.${extname}-*"
  }
}
```

**What is file nesting?**
Automatically groups related files together in the explorer. For example:
* `app.ts` becomes the parent of `app.js`
* `package.json` nests `package-lock.json`, `yarn.lock`, etc.
* Database files nest their related files

**Benefits:**
* Cleaner file tree
* Focus on source files
* Related files grouped logically

---

## Terminal Configuration

Optimize the integrated terminal for productivity.

### Terminal Behavior

```json
{
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "terminal.integrated.scrollback": 5000,
  "terminal.integrated.smoothScrolling": true,
  "terminal.integrated.gpuAcceleration": "on"
}
```

**What each setting does:**
* `defaultProfile.windows` — Use Git Bash as default shell (powerful Unix-like commands)
* `scrollback` — Keep 5000 lines of terminal history
* `smoothScrolling` — Smooth scroll animation
* `gpuAcceleration` — Use GPU for better performance

### Terminal Scrolling

```json
{
  "terminal.integrated.fastScrollSensitivity": 3,
  "terminal.integrated.scrollSensitivity": 1.2
}
```

**Fine-tuned scrolling:**
* Fast scroll is 3x faster (for quick navigation)
* Regular scroll is slightly faster than default

---

## File Auto-Save

Never lose work again with automatic saving.

### Auto-Save Configuration

```json
{
  "files.autoSave": "afterDelay"
}
```

**Auto-save modes:**
* `off` — Manual save only
* `afterDelay` — Save automatically after 1 second (recommended)
* `onFocusChange` — Save when switching files
* `onWindowChange` — Save when switching windows

---

## Git Integration

Fine-tune Git decorations and source control.

### Git Settings

```json
{
  "git.decorations.enabled": false,
  "scm.diffDecorations": "none"
}
```

**Minimal Git UI:**
* Disable Git decorations in file explorer (cleaner look)
* Hide diff decorations in editor gutter

**Note:** Git still works normally, just with less visual clutter.

---

## Search Configuration

Improve search functionality and results.

### Search Settings

```json
{
  "search.searchViewMode": "list",
  "search.defaultViewMode": "tree"
}
```

**Search modes:**
* `list` — Show all results in a flat list
* `tree` — Group results by file (easier navigation)

---

## Import Management

Automatically update imports when moving files.

### Import Settings

```json
{
  "javascript.updateImportsOnFileMove.enabled": "always",
  "typescript.updateImportsOnFileMove.enabled": "never"
}
```

**Why different settings?**
* JavaScript — Always update imports (convenient)
* TypeScript — Never auto-update (more control, avoid conflicts)

Adjust based on your preference and project needs.

---

## Bracket Colorization

Make nested code easier to read.

### Bracket Settings

```json
{
  "editor.bracketPairColorization.enabled": true
}
```

**What this does:**
Colors matching brackets/parentheses differently, making it easier to see code structure.

---

## Unicode Highlighting

Control how special characters are displayed.

### Unicode Settings

```json
{
  "editor.unicodeHighlight.nonBasicASCII": false
}
```

**Why disable?**
Prevents unnecessary highlighting of common non-ASCII characters (useful for international text).

---

## Window Restore

Control how VSCode reopens windows.

### Restore Settings

```json
{
  "window.restoreWindows": "all",
  "window.restoreFullscreen": true
}
```

**Session management:**
* Restore all windows from last session
* Restore fullscreen mode if it was active

---

## Workspace Label Format

Simplify tab and window titles.

### Label Settings

```json
{
  "workbench.editor.labelFormat": "short"
}
```

**Label formats:**
* `short` — Show only filename (cleaner)
* `medium` — Show relative path
* `long` — Show full path

---

## Custom CSS (Advanced)

Inject custom CSS/JS for ultimate customization.

### Custom CSS Settings

```json
{
  "vscode_custom_css.imports": [
    "file:///C:/Users/hax/Desktop/tlp/vsSettings/vscode-ui.css",
    "file:///C:/Users/hax/Desktop/tlp/vsSettings/vscode-ui.js"
  ]
}
```

**Note:** Requires the "Custom CSS and JS Loader" extension.

**Use cases:**
* Custom fonts not supported by default
* Advanced UI modifications
* Personal branding

---

## Complete Productivity Configuration

Here's the full productivity section for your `settings.json`:

```json
{
  // Editor Behavior
  "editor.formatOnSave": true,
  "editor.insertSpaces": true,
  "editor.tabSize": 1,
  "editor.detectIndentation": false,
  "editor.mouseWheelZoom": false,
  "editor.parameterHints.enabled": true,
  
  // Code Intelligence
  "editor.suggest.showWords": true,
  "editor.quickSuggestions": {
    "other": true,
    "comments": false,
    "strings": true
  },
  "editor.semanticHighlighting.enabled": false,
  
  // GitHub Copilot
  "github.copilot.inlineSuggest.enable": true,
  "github.copilot.inlineSuggest.showGhostText": true,
  "github.copilot.inlineSuggest.autoTrigger": true,
  "github.copilot.nextEditSuggestions.enabled": true,
  "codeium.enableCodeLens": false,
  
  // File Explorer
  "explorer.compactFolders": false,
  "explorer.confirmDragAndDrop": false,
  "explorer.confirmDelete": false,
  "explorer.confirmPasteNative": false,
  "explorer.fileNesting.enabled": true,
  "explorer.fileNesting.patterns": {
    "*.ts": "${capture}.js",
    "*.js": "${capture}.js.map, ${capture}.min.js, ${capture}.d.ts",
    "*.jsx": "${capture}.js",
    "*.tsx": "${capture}.ts",
    "tsconfig.json": "tsconfig.*.json",
    "package.json": "package-lock.json, yarn.lock, pnpm-lock.yaml, bun.lockb, README.md, request.http",
    "*.sqlite": "${capture}.${extname}-*",
    "*.db": "${capture}.${extname}-*",
    "*.sqlite3": "${capture}.${extname}-*",
    "*.db3": "${capture}.${extname}-*",
    "*.sdb": "${capture}.${extname}-*",
    "*.s3db": "${capture}.${extname}-*"
  },
  
  // Terminal
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "terminal.integrated.scrollback": 5000,
  "terminal.integrated.smoothScrolling": true,
  "terminal.integrated.gpuAcceleration": "on",
  "terminal.integrated.fastScrollSensitivity": 3,
  "terminal.integrated.scrollSensitivity": 1.2,
  
  // Auto-Save
  "files.autoSave": "afterDelay",
  
  // Git
  "git.decorations.enabled": false,
  "scm.diffDecorations": "none",
  
  // Search
  "search.searchViewMode": "list",
  "search.defaultViewMode": "tree",
  
  // Import Management
  "javascript.updateImportsOnFileMove.enabled": "always",
  "typescript.updateImportsOnFileMove.enabled": "never",
  
  // Brackets
  "editor.bracketPairColorization.enabled": true,
  
  // Unicode
  "editor.unicodeHighlight.nonBasicASCII": false,
  
  // Window
  "window.restoreWindows": "all",
  "window.restoreFullscreen": true,
  "workbench.editor.labelFormat": "short"
}
```

---

## Next Steps

* **[Performance](performance.md)** — Optimize VSCode speed and resource usage
* **[Appearance](appearance.md)** — Customize visual elements

---

**Pro Tip:** Combine these productivity settings with keyboard shortcuts to become even faster. Press `Ctrl + K Ctrl + S` to view all shortcuts.
