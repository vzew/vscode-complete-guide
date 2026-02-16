# Configuração de Performance

Otimize o VSCode para velocidade, uso reduzido de memória e tempos de inicialização mais rápidos—especialmente importante para projetos grandes.

---

## Exclusões de Arquivos

Exclua arquivos e pastas desnecessários para melhorar a velocidade de busca e reduzir uso de memória.

### Arquivos a Excluir

```json
{
  "files.exclude": {
    "**/.git": true,
    "**/*.log": true,
    "squarecloud.config": true
  }
}
```

**O que é excluído:**
* Pastas `.git` — Arquivos internos do Git (não precisa vê-los)
* Arquivos `*.log` — Arquivos de log poluem o explorador
* `squarecloud.config` — Config específica do projeto que você não precisa editar frequentemente

**Benefícios:**
* Explorador de arquivos mais limpo
* Busca de arquivos mais rápida
* Uso reduzido de memória

### Exclusões de Busca

```json
{
  "search.exclude": {
    "**/dist": true
  }
}
```

**Por que excluir dist?**
* Pastas `dist` contêm arquivos compilados/construídos
* Você raramente precisa buscar neles
* Excluí-los torna a busca muito mais rápida

**Pastas comuns para excluir:**
* `dist`, `build` — Saída de build
* `node_modules` — Dependências (já excluído por padrão)
* `.next`, `.nuxt` — Pastas de build de frameworks

---

## Desabilitar Recursos Intensivos de Recursos

Desligue recursos que você não usa para liberar recursos.

### Recursos Visuais para Desabilitar

```json
{
  "editor.minimap.enabled": false,
  "editor.stickyScroll.enabled": false,
  "editor.guides.indentation": false,
  "breadcrumbs.enabled": false
}
```

**Impacto na performance:**
* **Minimap** — Constantemente re-renderiza conforme você digita
* **Sticky scroll** — Adiciona overhead de processamento
* **Guias de indentação** — Renderização extra
* **Breadcrumbs** — Rastreia estrutura de arquivo continuamente

### Animações Suaves

```json
{
  "editor.cursorSmoothCaretAnimation": "off",
  "terminal.integrated.smoothScrolling": true
}
```

**Equilíbrio:**
* Desabilita animação do cursor (benefício visual negligenciável)
* Mantém scroll suave do terminal (melhor UX)

---

## Decorações Git

Reduza processamento relacionado ao Git para melhor performance.

### Configurações Git

```json
{
  "git.decorations.enabled": false,
  "scm.diffDecorations": "none"
}
```

**Por que desabilitar?**
* Decorações Git verificam status de arquivo constantemente
* Decorações de diff computam mudanças em tempo real
* Em repos grandes, isso pode deixar o editor lento

**Nota:** A funcionalidade Git ainda funciona—apenas sem decorações visuais.

---

## Otimização de Busca

Configure a busca para melhor performance.

### Configurações de Busca

```json
{
  "search.searchViewMode": "list",
  "search.defaultViewMode": "tree",
  "search.exclude": {
    "**/dist": true
  }
}
```

**Benefícios de performance:**
* Exclui pastas de build da busca
* Visualização em árvore é mais eficiente para grandes conjuntos de resultados

---

## Recursos Semânticos

Desabilite recursos pesados de análise de linguagem.

### Configurações Semânticas

```json
{
  "editor.semanticHighlighting.enabled": false
}
```

**Por que desabilitar?**
* Highlighting semântico requer análise profunda de código
* Highlighting de sintaxe geralmente é suficiente
* Pode deixar arquivos grandes lentos

---

## Performance do Terminal

Otimize o terminal integrado.

### Configurações do Terminal

```json
{
  "terminal.integrated.gpuAcceleration": "on",
  "terminal.integrated.scrollback": 5000,
  "terminal.integrated.smoothScrolling": true
}
```

**Ajustes de performance:**
* **Aceleração GPU** — Transfere renderização para GPU (mais rápido)
* **Limite de scrollback** — 5000 linhas é equilibrado (não muita memória)
* **Scroll suave** — Custo mínimo de performance, melhor UX

---

## Observadores de Arquivos

O VSCode observa arquivos por mudanças—limite isso para performance.

### Configuração de Observadores

As configurações padrão de observadores de arquivos geralmente são boas, mas se você notar lentidão em projetos grandes:

**Dicas:**
1. Exclua pastas desnecessárias da busca (já configurado)
2. Feche abas de arquivos não usadas
3. Use configurações de workspace para limitar observadores por projeto

---

## Gerenciamento de Extensões

Extensões podem impactar significativamente a performance.

### Melhores Práticas de Extensões

**Audite suas extensões:**
1. Pressione `Ctrl + Shift + X` para abrir Extensões
2. Desabilite extensões que você não usa ativamente
3. Verifique tempo de inicialização de extensões nas Developer Tools

**Extensões de alto impacto para observar:**
* Linters e formatadores
* Servidores de linguagem
* Extensões de preview ao vivo
* Assistentes de IA (se muitos)

### Code Lens

```json
{
  "codeium.enableCodeLens": false
}
```

**Por que desabilitar?**
Code Lens adiciona indicadores visuais acima de funções, que requer análise constante.

---

## Reduzir Processamento Visual

Minimize o que o VSCode tem que renderizar.

### Otimização de Layout

```json
{
  "workbench.layoutControl.enabled": false,
  "workbench.statusBar.visible": false,
  "workbench.tree.renderIndentGuides": "none"
}
```

**Menos para renderizar = melhor performance:**
* Sem controles de layout
* Sem barra de status
* Sem guias de indentação da árvore

### Configurações de Ícones

```json
{
  "workbench.iconTheme": "material-icon-theme-simon",
  "material-icon-theme.hidesExplorerArrows": true,
  "material-icon-theme-simon.hidesExplorerArrows": true,
  "nvim-icons.showFolderArrows": false
}
```

**Ícones mais simples = renderização mais rápida.**

---

## Gerenciamento de Abas

Muitas abas abertas deixam o VSCode lento.

### Melhores Práticas de Abas

```json
{
  "window.density.editorTabHeight": "compact",
  "workbench.editor.labelFormat": "short"
}
```

**Dicas de performance:**
* Use abas compactas para ver mais de uma vez
* Feche abas que você não está usando ativamente
* Use `Ctrl + P` para abrir arquivos rapidamente ao invés de manter abas abertas
* Considere habilitar "Close Empty Groups" nas configurações

---

## Impacto do Nível de Zoom

Níveis de zoom mais altos requerem mais renderização.

### Configurações de Zoom

```json
{
  "window.zoomLevel": 2
}
```

**Considere:**
* Zoom maior = mais pixels para renderizar
* Se performance é crítica, use zoom menor
* Ajuste tamanho de fonte ao invés de zoom quando possível

---

## Performance do Auto-Save

Auto-save pode disparar formatadores e análise.

### Configurações de Auto-Save

```json
{
  "files.autoSave": "afterDelay"
}
```

**Nota de performance:**
* Auto-save dispara `formatOnSave`
* Formatadores podem ser lentos em arquivos grandes
* Considere desabilitar format-on-save para arquivos muito grandes

---

## Configuração Completa de Performance

Aqui está a seção completa de performance para seu `settings.json`:

```json
{
  // Exclusões de Arquivos
  "files.exclude": {
    "**/.git": true,
    "**/*.log": true,
    "squarecloud.config": true
  },
  "search.exclude": {
    "**/dist": true
  },
  
  // Recursos Visuais
  "editor.minimap.enabled": false,
  "editor.stickyScroll.enabled": false,
  "editor.guides.indentation": false,
  "breadcrumbs.enabled": false,
  "editor.cursorSmoothCaretAnimation": "off",
  
  // Git
  "git.decorations.enabled": false,
  "scm.diffDecorations": "none",
  
  // Recursos Semânticos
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
  
  // Ícones
  "material-icon-theme.hidesExplorerArrows": true,
  "material-icon-theme-simon.hidesExplorerArrows": true,
  "nvim-icons.showFolderArrows": false,
  
  // Abas
  "window.density.editorTabHeight": "compact",
  "workbench.editor.labelFormat": "short",
  
  // Busca
  "search.searchViewMode": "list",
  "search.defaultViewMode": "tree"
}
```

---

## Resolução de Problemas de Performance

Se o VSCode ainda está lento:

### 1. Verificar Uso de CPU

* Abra o Gerenciador de Tarefas (Windows) ou Monitor de Atividade (Mac)
* Procure por uso alto de CPU dos processos do VSCode
* Identifique qual extensão está causando problemas

### 2. Desabilitar Todas as Extensões

* Pressione `Ctrl + Shift + P`
* Digite "Developer: Reload With Extensions Disabled"
* Teste se a performance melhora
* Re-habilite extensões uma por uma para encontrar o culpado

### 3. Limpar Cache

```bash
# Feche o VSCode primeiro, depois:
# Windows
rd /s /q "%APPDATA%\Code\Cache"
rd /s /q "%APPDATA%\Code\CachedData"

# macOS/Linux
rm -rf ~/.config/Code/Cache
rm -rf ~/.config/Code/CachedData
```

### 4. Atualizar VSCode

* Verifique atualizações: Help → Check for Updates
* Novas versões frequentemente incluem melhorias de performance

### 5. Verificar Workspace

* Workspaces grandes (milhões de arquivos) sempre serão mais lentos
* Considere dividir em workspaces menores
* Use workspaces multi-raiz ao invés de abrir pastas enormes

---

## Benchmarking da Sua Configuração

Quer medir performance?

### Tempo de Inicialização

1. Feche todas as janelas do VSCode
2. Execute no terminal:
   ```bash
   code --verbose
   ```
3. Verifique a saída para timing de inicialização

### Impacto de Extensões

1. Pressione `Ctrl + Shift + P`
2. Digite "Developer: Startup Performance"
3. Veja quais extensões deixam a inicialização lenta

---

## Próximos Passos

* **[Introdução](introducao.md)** — Básicos do VSCode e configuração
* **[Aparência](aparencia.md)** — Personalização visual
* **[Produtividade](produtividade.md)** — Otimização de fluxo de trabalho

---

**Dica Profissional:** Ajuste de performance é sobre encontrar o equilíbrio certo entre recursos e velocidade. Comece com essas configurações e ajuste baseado nas suas necessidades.
