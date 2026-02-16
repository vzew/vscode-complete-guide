# Configuração de Aparência

Personalizar a aparência do VSCode melhora o foco, legibilidade e conforto geral durante longas sessões de código.

---

## Temas de Cor

O tema de cor altera o highlighting de sintaxe e as cores gerais do editor.

### Configuração Recomendada

```json
{
  "workbench.colorTheme": "Catppuccin Noir"
}
```

**Alternativas populares:**
* **Catppuccin Noir** — Tema escuro elegante com contraste suave
* **Tokyo City** — Tema escuro moderno e vibrante
* **Tokyo Night Ported Nvim** — Inspirado no tema Neovim
* **One Dark Pro Italic** — Clássico com suporte a itálico
* **Vira** — Tema customizado com acentos teal

---

## Temas de Ícones

Os temas de ícones tornam o reconhecimento de arquivos e pastas mais rápido e melhoram a organização visual.

### Configuração Recomendada

```json
{
  "workbench.iconTheme": "material-icon-theme-simon",
  "workbench.productIconTheme": "material-product-icons"
}
```

**O que cada configuração faz:**
* `workbench.iconTheme` — Ícones de arquivos e pastas no explorador
* `workbench.productIconTheme` — Ícones da interface do VSCode (sidebar, toolbar, etc.)

### Personalização de Ícones

```json
{
  "material-icon-theme-simon.folders.color": "#424243",
  "material-icon-theme.hidesExplorerArrows": true,
  "material-icon-theme-simon.hidesExplorerArrows": true
}
```

**Por que desabilitar as setas?**
Ocultar as setas das pastas cria uma interface mais limpa e minimalista. Você ainda pode expandir pastas clicando nelas.

---

## Configuração de Fonte do Editor

A tipografia é crucial para legibilidade e redução de fadiga visual.

### Família da Fonte

```json
{
  "editor.fontFamily": "JetBrains Mono"
}
```

**Melhores fontes para programação:**
* **JetBrains Mono** — Projetada especificamente para desenvolvedores (recomendada)
* **FiraCode Nerd Font Mono** — Popular com suporte a ligaduras
* **Cascadia Code** — Fonte da Microsoft para código
* **Geist Mono** — Fonte geométrica moderna
* **Hack Nerd Font Mono** — Limpa e altamente legível

**Nota:** Certifique-se de que a fonte está instalada no seu sistema antes de usá-la.

### Tamanho e Espaçamento da Fonte

```json
{
  "editor.fontSize": 14,
  "editor.letterSpacing": 2,
  "editor.padding.top": 16
}
```

**O que cada configuração faz:**
* `fontSize` — Tamanho do texto do editor (padrão: 12)
* `letterSpacing` — Espaço entre caracteres (previne texto apertado)
* `padding.top` — Adiciona espaço respirável no topo do editor

### Peso e Estilo da Fonte

```json
{
  "editor.fontWeight": "460",
  "editor.fontLigatures": false
}
```

**Peso da fonte:**
* `normal` = 400
* `460` = Levemente mais negrito para melhor visibilidade
* `500` ou `600` = Peso médio

**Ligaduras de fonte:**
* `true` — Combina caracteres como `=>` em glifos únicos
* `false` — Mantém caracteres separados (mais explícito)

---

## Configuração de Fonte do Terminal

O terminal integrado merece atenção especial para legibilidade.

### Configurações de Fonte do Terminal

```json
{
  "terminal.integrated.fontFamily": "LucidaConsole Nerd Font Mono",
  "terminal.integrated.fontSize": 16,
  "terminal.integrated.lineHeight": 1.4
}
```

**Por que diferente da fonte do editor?**
O texto do terminal geralmente é menor e precisa de clareza extra. Um tamanho e altura de linha levemente maiores melhoram a legibilidade.

---

## Personalização do Cursor

Torne seu cursor mais visível e agradável de usar.

### Configurações do Cursor

```json
{
  "editor.cursorStyle": "underline-thin",
  "editor.cursorBlinking": "phase",
  "editor.cursorSmoothCaretAnimation": "off"
}
```

**Estilos de cursor:**
* `line` — Linha vertical (padrão)
* `block` — Bloco sólido
* `underline` — Sublinhado
* `underline-thin` — Sublinhado sutil (recomendado)

**Modos de piscar:**
* `blink` — Liga/desliga simples
* `phase` — Fade suave (mais agradável)
* `smooth` — Movimento suave
* `solid` — Sem piscar

### Cursor do Terminal

```json
{
  "terminal.integrated.cursorStyle": "underline",
  "terminal.integrated.cursorBlinking": true
}
```

---

## Janela e Layout

Personalize a aparência geral da janela do VSCode.

### Configurações de Janela

```json
{
  "window.zoomLevel": 2,
  "window.titleBarStyle": "custom",
  "window.commandCenter": false,
  "window.menuBarVisibility": "toggle",
  "window.density.editorTabHeight": "compact"
}
```

**O que cada configuração faz:**
* `zoomLevel` — Zoom de toda a interface (0 = padrão, negativo = menor, positivo = maior)
* `titleBarStyle: custom` — Usa a barra de título customizada do VSCode (visual mais limpo)
* `commandCenter: false` — Oculta o centro de comandos para interface minimal
* `menuBarVisibility: toggle` — Oculta a barra de menu (pressione `Alt` para mostrar)
* `density.editorTabHeight: compact` — Abas menores = mais espaço

### Controles de Layout

```json
{
  "workbench.layoutControl.enabled": false,
  "workbench.statusBar.visible": false,
  "workbench.activityBar.location": "top"
}
```

**Abordagem minimalista:**
* Desabilita controles de layout para interface mais limpa
* Oculta barra de status para maximizar espaço do editor
* Move barra de atividades para o topo para espaço vertical

---

## Elementos da Interface do Editor

Controle o que está visível no editor.

### Elementos Visuais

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

**Por que desabilitar?**
* **Minimap** — Ocupa espaço e raramente é útil
* **Highlight de linha** — Reduz poluição visual
* **Sticky scroll** — Pode ser distrativo
* **Guias de indentação** — Visual mais limpo
* **Breadcrumbs** — Mais espaço vertical

---

## Personalização da Árvore do Workbench

Personalize o explorador de arquivos e árvores da sidebar.

### Configurações da Árvore

```json
{
  "workbench.tree.renderIndentGuides": "none",
  "workbench.tree.indent": 10
}
```

**O que isso faz:**
* Remove linhas-guia de indentação (mais limpo)
* Define tamanho de indentação customizado (10 pixels = sutil)

---

## Personalizações de Cor

Ajuste fino de cores específicas da interface além dos temas.

### Cores de Destaque Customizadas (para tema Vira)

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

**Isso cria uma cor de destaque teal unificada em toda a interface.**

Você pode personalizar qualquer tema substituindo `[Vira*]` pelo nome do seu tema.

---

## Recursos de Chat e IA

Configure a aparência da integração Copilot Chat e IA.

### Configurações de Chat

```json
{
  "chat.commandCenter.enabled": false,
  "github.copilot.inlineSuggest.showGhostText": true
}
```

---

## Configuração Completa de Aparência

Aqui está a seção completa de aparência para seu `settings.json`:

```json
{
  // Tema de Cor
  "workbench.colorTheme": "Catppuccin Noir",
  
  // Temas de Ícones
  "workbench.iconTheme": "material-icon-theme-simon",
  "workbench.productIconTheme": "material-product-icons",
  "material-icon-theme-simon.folders.color": "#424243",
  "material-icon-theme.hidesExplorerArrows": true,
  "material-icon-theme-simon.hidesExplorerArrows": true,
  
  // Fonte do Editor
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
  
  // Fonte do Terminal
  "terminal.integrated.fontFamily": "LucidaConsole Nerd Font Mono",
  "terminal.integrated.fontSize": 16,
  "terminal.integrated.lineHeight": 1.4,
  "terminal.integrated.cursorStyle": "underline",
  "terminal.integrated.cursorBlinking": true,
  
  // Janela
  "window.zoomLevel": 2,
  "window.titleBarStyle": "custom",
  "window.commandCenter": false,
  "window.menuBarVisibility": "toggle",
  "window.density.editorTabHeight": "compact",
  
  // Layout
  "workbench.layoutControl.enabled": false,
  "workbench.statusBar.visible": false,
  "workbench.activityBar.location": "top",
  
  // Interface do Editor
  "editor.minimap.enabled": false,
  "editor.lineNumbers": "on",
  "editor.renderLineHighlight": "none",
  "editor.stickyScroll.enabled": false,
  "editor.guides.indentation": false,
  "breadcrumbs.enabled": false,
  
  // Árvore
  "workbench.tree.renderIndentGuides": "none",
  "workbench.tree.indent": 10,
  
  // Chat
  "chat.commandCenter.enabled": false
}
```

---

## Próximos Passos

* **[Produtividade](produtividade.md)** — Configure recursos de edição e fluxo de trabalho
* **[Performance](performance.md)** — Otimize o VSCode para velocidade

---

**Dica Profissional:** Reinicie o VSCode após fazer grandes mudanças de tema para garantir que tudo seja aplicado corretamente.
