# Introduction to VSCode

Visual Studio Code (VSCode) is a free, open-source, and powerful code editor developed by Microsoft. It's lightweight, fast, and highly customizable, making it one of the most popular editors among developers worldwide.

---

## Why Customize VSCode?

Out of the box, VSCode works well, but customization unlocks its full potential:

* **Productivity** — Optimize your workflow with smart settings
* **Performance** — Make the editor faster and more responsive
* **Comfort** — Adjust the UI to reduce eye strain and distractions
* **Personalization** — Make it feel like YOUR editor

---

## How to Access Settings

There are two main ways to configure VSCode:

### 1. Settings UI (Graphical Interface)

* Press `Ctrl + ,` (Windows/Linux) or `Cmd + ,` (Mac)
* Browse and change settings visually
* Good for beginners

### 2. settings.json (Code-Based)

* Press `Ctrl + Shift + P` (Windows/Linux) or `Cmd + Shift + P` (Mac)
* Type `Preferences: Open User Settings (JSON)`
* Edit settings directly in JSON format
* More powerful and precise

**This guide uses `settings.json` for maximum control.**

---

## Where to Find settings.json

Your `settings.json` file is located at:

**Windows:**
```
C:\Users\YourUsername\AppData\Roaming\Code\User\settings.json
```

**macOS:**
```
~/Library/Application Support/Code/User/settings.json
```

**Linux:**
```
~/.config/Code/User/settings.json
```

---

## How to Apply Settings

1. Open VSCode
2. Press `Ctrl + Shift + P` (or `Cmd + Shift + P` on Mac)
3. Type `Preferences: Open User Settings (JSON)`
4. Paste or edit your configuration
5. Save the file (`Ctrl + S` or `Cmd + S`)
6. Settings apply immediately (some may require restart)

---

## Settings Scope

VSCode has three levels of settings:

* **User Settings** — Apply globally to all projects
* **Workspace Settings** — Apply only to the current project folder
* **Folder Settings** — Apply to specific folders in multi-root workspaces

This guide focuses on **User Settings**, which affect your entire VSCode installation.

---

## Understanding JSON Format

Settings are stored in JSON (JavaScript Object Notation), a simple key-value format:

```json
{
  "editor.fontSize": 14,
  "editor.fontFamily": "JetBrains Mono",
  "editor.minimap.enabled": false
}
```

* **Keys** — Setting names (in quotes)
* **Values** — Setting values (strings in quotes, numbers/booleans without)
* **Commas** — Separate each setting (except the last one)

---

## Comments in settings.json

You can add comments to organize your settings:

```json
{
  // Editor appearance
  "editor.fontSize": 14,
  "editor.fontFamily": "JetBrains Mono",
  
  // Disable features
  "editor.minimap.enabled": false
}
```

Lines starting with `//` are ignored by VSCode.

---

## Next Steps

Now that you understand the basics, explore the detailed guides:

* **[Appearance](appearance.md)** — Themes, fonts, and visual customization
* **[Productivity](productivity.md)** — Settings that boost your workflow
* **[Performance](performance.md)** — Optimize speed and reduce resource usage

---

## Quick Tips

**Tip 1:** Use the Command Palette (`Ctrl + Shift + P`) to search for any VSCode command.

**Tip 2:** Press `Ctrl + K Ctrl + S` to view all keyboard shortcuts.

**Tip 3:** Install extensions from the Extensions panel (`Ctrl + Shift + X`).

**Tip 4:** Use workspace settings for project-specific configurations.

---

**Ready to customize?** Start with the [Appearance](appearance.md) guide to make VSCode look great.
