# Contributing to VSCode Complete Guide

Thank you for your interest in contributing! This guide will help you get started.

---

## How to Contribute

There are several ways you can help improve this project:

### 1. Improve Documentation

* Fix typos or grammar issues
* Clarify confusing explanations
* Add more examples
* Improve code snippets

### 2. Add New Configuration Tips

* Share useful settings you've discovered
* Explain advanced configurations
* Document extension-specific settings

### 3. Translate Content

We currently support:
* English (`docs/en/`)
* Portuguese (`docs/pt-br/`)

Want to add a new language? Follow these steps:

1. Create a new language folder: `docs/[language-code]/`
2. Translate all documentation files:
   - `introduction.md` (or `introducao.md` for non-English)
   - `appearance.md` (or `aparencia.md` for non-English)
   - `productivity.md` (or `produtividade.md` for non-English)
   - `performance.md`
3. Update `README.md` with links to your translation

### 4. Suggest Extensions

Found an amazing VSCode extension? Add it to:
* `.vscode/extensions.json` (for automatic recommendations)
* `README.md` (in the Recommended Extensions section)
* Relevant documentation files (if it relates to specific settings)

---

## Contribution Guidelines

### Writing Style

* **Clear and concise** — Use simple language
* **Practical** — Include real examples
* **Beginner-friendly** — Explain what each setting does
* **No jargon** — Or explain technical terms when necessary

### Code Style

* Use JSON formatting for settings examples
* Include comments to explain complex configurations
* Keep settings organized by category
* Follow the existing structure

### Documentation Structure

Each language folder should contain:

```
docs/[language]/
├── introduction.md     # VSCode basics and settings.json
├── appearance.md       # Themes, fonts, UI customization
├── productivity.md     # Workflow and editing features
└── performance.md      # Speed and optimization
```

---

## Pull Request Process

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes**
   - Follow the contribution guidelines
   - Test your changes
4. **Commit with a clear message**
   ```bash
   git commit -m "Add: explanation of what you added"
   ```
5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```
6. **Open a Pull Request**
   - Describe what you changed and why
   - Reference any related issues

---

## Reporting Issues

Found a problem? Please open an issue with:

* **Clear title** — Describe the issue briefly
* **Description** — What's wrong and how to reproduce it
* **Expected behavior** — What should happen instead
* **Screenshots** — If applicable

---

## Code of Conduct

* Be respectful and inclusive
* Provide constructive feedback
* Help others learn
* Keep discussions on-topic

---

## Questions?

If you have questions about contributing:

1. Check existing issues and pull requests
2. Read the documentation thoroughly
3. Open an issue with the `question` label

---

## Recognition

Contributors will be recognized in the project's README.md file.

Thank you for helping make VSCode better for everyone!
