# Configuração de Produtividade

Essas configurações vão turbinar seu fluxo de trabalho, reduzir tarefas repetitivas e ajudá-lo a escrever código mais rápido.

---

## Comportamento do Editor

Configure como o editor responde às suas ações.

### Edição Inteligente

```json
{
  "editor.formatOnSave": true,
  "editor.insertSpaces": true,
  "editor.tabSize": 1,
  "editor.detectIndentation": false
}
```

**O que cada configuração faz:**
* `formatOnSave` — Formata automaticamente o código ao salvar (sem formatação manual)
* `insertSpaces` — Usa espaços ao invés de tabs (mais consistente entre editores)
* `tabSize` — Número de espaços por tab (1 = compacto, 2-4 = padrão)
* `detectIndentation` — Não detecta indentação automaticamente (mantém suas configurações)

### Melhorias de Entrada

```json
{
  "editor.mouseWheelZoom": false,
  "editor.parameterHints.enabled": true
}
```

**Por que isso importa:**
* Desabilita zoom com scroll do mouse para prevenir zoom acidental
* Habilita dicas de parâmetros para melhor orientação em chamadas de função

---

## Inteligência de Código

Melhora autocomplete e sugestões inteligentes.

### Configuração do IntelliSense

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

**Sugestões rápidas explicadas:**
* `other` — Mostra sugestões no código (habilitado)
* `comments` — Não sugere em comentários (mais limpo)
* `strings` — Mostra sugestões em strings (útil para caminhos, etc.)

### Highlighting Semântico

```json
{
  "editor.semanticHighlighting.enabled": false
}
```

**Por que desabilitar?**
O highlighting semântico pode ser distrativo. O highlighting de sintaxe geralmente é suficiente.

---

## Integração com GitHub Copilot

Maximize o autocomplete com ajuda de IA.

### Configurações do Copilot

```json
{
  "github.copilot.inlineSuggest.enable": true,
  "github.copilot.inlineSuggest.showGhostText": true,
  "github.copilot.inlineSuggest.autoTrigger": true,
  "github.copilot.nextEditSuggestions.enabled": true
}
```

**Assistência completa de IA:**
* Habilita sugestões inline para completações em tempo real
* Mostra texto fantasma para preview de sugestões
* Auto-trigger para ajuda proativa
* Sugestões de próxima edição para mudanças multi-linha

### Code Lens

```json
{
  "codeium.enableCodeLens": false
}
```

**Por que desabilitar?**
Code Lens pode poluir o editor. Desabilite se você não usa frequentemente.

---

## Explorador de Arquivos

Torne a navegação de arquivos mais rápida e eficiente.

### Configurações do Explorador

```json
{
  "explorer.compactFolders": false,
  "explorer.confirmDragAndDrop": false,
  "explorer.confirmDelete": false,
  "explorer.confirmPasteNative": false
}
```

**Fluxo de trabalho otimizado:**
* `compactFolders: false` — Mostra todos os níveis de pasta (estrutura mais clara)
* `confirmDragAndDrop: false` — Pula confirmação ao mover arquivos
* `confirmDelete: false` — Deleta arquivos sem confirmação (cuidado!)
* `confirmPasteNative: false` — Cola arquivos sem confirmação

### Aninhamento de Arquivos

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

**O que é aninhamento de arquivos?**
Agrupa automaticamente arquivos relacionados no explorador. Por exemplo:
* `app.ts` se torna pai de `app.js`
* `package.json` aninha `package-lock.json`, `yarn.lock`, etc.
* Arquivos de banco de dados aninham seus arquivos relacionados

**Benefícios:**
* Árvore de arquivos mais limpa
* Foco em arquivos fonte
* Arquivos relacionados agrupados logicamente

---

## Configuração do Terminal

Otimize o terminal integrado para produtividade.

### Comportamento do Terminal

```json
{
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "terminal.integrated.scrollback": 5000,
  "terminal.integrated.smoothScrolling": true,
  "terminal.integrated.gpuAcceleration": "on"
}
```

**O que cada configuração faz:**
* `defaultProfile.windows` — Usa Git Bash como shell padrão (comandos Unix-like poderosos)
* `scrollback` — Mantém 5000 linhas de histórico do terminal
* `smoothScrolling` — Animação de scroll suave
* `gpuAcceleration` — Usa GPU para melhor performance

### Scroll do Terminal

```json
{
  "terminal.integrated.fastScrollSensitivity": 3,
  "terminal.integrated.scrollSensitivity": 1.2
}
```

**Scroll ajustado:**
* Scroll rápido é 3x mais rápido (para navegação rápida)
* Scroll regular é levemente mais rápido que o padrão

---

## Auto-Save de Arquivos

Nunca perca trabalho novamente com salvamento automático.

### Configuração de Auto-Save

```json
{
  "files.autoSave": "afterDelay"
}
```

**Modos de auto-save:**
* `off` — Apenas salvamento manual
* `afterDelay` — Salva automaticamente após 1 segundo (recomendado)
* `onFocusChange` — Salva ao trocar de arquivo
* `onWindowChange` — Salva ao trocar de janela

---

## Integração com Git

Ajuste fino das decorações Git e controle de código.

### Configurações Git

```json
{
  "git.decorations.enabled": false,
  "scm.diffDecorations": "none"
}
```

**Interface Git minimal:**
* Desabilita decorações Git no explorador de arquivos (visual mais limpo)
* Oculta decorações de diff na margem do editor

**Nota:** O Git ainda funciona normalmente, apenas com menos poluição visual.

---

## Configuração de Busca

Melhore a funcionalidade e resultados de busca.

### Configurações de Busca

```json
{
  "search.searchViewMode": "list",
  "search.defaultViewMode": "tree"
}
```

**Modos de busca:**
* `list` — Mostra todos os resultados em uma lista plana
* `tree` — Agrupa resultados por arquivo (navegação mais fácil)

---

## Gerenciamento de Imports

Atualize imports automaticamente ao mover arquivos.

### Configurações de Imports

```json
{
  "javascript.updateImportsOnFileMove.enabled": "always",
  "typescript.updateImportsOnFileMove.enabled": "never"
}
```

**Por que configurações diferentes?**
* JavaScript — Sempre atualiza imports (conveniente)
* TypeScript — Nunca atualiza automaticamente (mais controle, evita conflitos)

Ajuste baseado em sua preferência e necessidades do projeto.

---

## Colorização de Colchetes

Torne código aninhado mais fácil de ler.

### Configurações de Colchetes

```json
{
  "editor.bracketPairColorization.enabled": true
}
```

**O que isso faz:**
Colore colchetes/parênteses correspondentes de forma diferente, tornando mais fácil ver a estrutura do código.

---

## Highlighting de Unicode

Controle como caracteres especiais são exibidos.

### Configurações Unicode

```json
{
  "editor.unicodeHighlight.nonBasicASCII": false
}
```

**Por que desabilitar?**
Previne highlighting desnecessário de caracteres não-ASCII comuns (útil para texto internacional).

---

## Restauração de Janela

Controle como o VSCode reabre janelas.

### Configurações de Restauração

```json
{
  "window.restoreWindows": "all",
  "window.restoreFullscreen": true
}
```

**Gerenciamento de sessão:**
* Restaura todas as janelas da última sessão
* Restaura modo tela cheia se estava ativo

---

## Formato de Rótulo do Workspace

Simplifique títulos de abas e janelas.

### Configurações de Rótulo

```json
{
  "workbench.editor.labelFormat": "short"
}
```

**Formatos de rótulo:**
* `short` — Mostra apenas nome do arquivo (mais limpo)
* `medium` — Mostra caminho relativo
* `long` — Mostra caminho completo

---

## CSS Customizado (Avançado)

Injete CSS/JS customizado para personalização máxima.

### Configurações de CSS Customizado

```json
{
  "vscode_custom_css.imports": [
    "file:///C:/Users/hax/Desktop/tlp/vsSettings/vscode-ui.css",
    "file:///C:/Users/hax/Desktop/tlp/vsSettings/vscode-ui.js"
  ]
}
```

**Nota:** Requer a extensão "Custom CSS and JS Loader".

**Casos de uso:**
* Fontes customizadas não suportadas por padrão
* Modificações avançadas da interface
* Branding pessoal

---

## Configuração Completa de Produtividade

Aqui está a seção completa de produtividade para seu `settings.json`:

```json
{
  // Comportamento do Editor
  "editor.formatOnSave": true,
  "editor.insertSpaces": true,
  "editor.tabSize": 1,
  "editor.detectIndentation": false,
  "editor.mouseWheelZoom": false,
  "editor.parameterHints.enabled": true,
  
  // Inteligência de Código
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
  
  // Explorador de Arquivos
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
  
  // Busca
  "search.searchViewMode": "list",
  "search.defaultViewMode": "tree",
  
  // Gerenciamento de Imports
  "javascript.updateImportsOnFileMove.enabled": "always",
  "typescript.updateImportsOnFileMove.enabled": "never",
  
  // Colchetes
  "editor.bracketPairColorization.enabled": true,
  
  // Unicode
  "editor.unicodeHighlight.nonBasicASCII": false,
  
  // Janela
  "window.restoreWindows": "all",
  "window.restoreFullscreen": true,
  "workbench.editor.labelFormat": "short"
}
```

---

## Próximos Passos

* **[Performance](performance.md)** — Otimize velocidade e uso de recursos do VSCode
* **[Aparência](aparencia.md)** — Personalize elementos visuais

---

**Dica Profissional:** Combine essas configurações de produtividade com atalhos de teclado para se tornar ainda mais rápido. Pressione `Ctrl + K Ctrl + S` para ver todos os atalhos.
