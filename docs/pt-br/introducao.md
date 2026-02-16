# Introdução ao VSCode

Visual Studio Code (VSCode) é um editor de código gratuito, open-source e poderoso desenvolvido pela Microsoft. É leve, rápido e altamente personalizável, tornando-se um dos editores mais populares entre desenvolvedores em todo o mundo.

---

## Por Que Personalizar o VSCode?

Pronto para uso, o VSCode funciona bem, mas a personalização desbloqueia todo o seu potencial:

* **Produtividade** — Otimize seu fluxo de trabalho com configurações inteligentes
* **Performance** — Torne o editor mais rápido e responsivo
* **Conforto** — Ajuste a interface para reduzir fadiga visual e distrações
* **Personalização** — Faça parecer SEU editor

---

## Como Acessar as Configurações

Existem duas maneiras principais de configurar o VSCode:

### 1. Interface Gráfica de Configurações

* Pressione `Ctrl + ,` (Windows/Linux) ou `Cmd + ,` (Mac)
* Navegue e altere configurações visualmente
* Bom para iniciantes

### 2. settings.json (Baseado em Código)

* Pressione `Ctrl + Shift + P` (Windows/Linux) ou `Cmd + Shift + P` (Mac)
* Digite `Preferences: Open User Settings (JSON)`
* Edite configurações diretamente no formato JSON
* Mais poderoso e preciso

**Este guia usa `settings.json` para máximo controle.**

---

## Onde Encontrar o settings.json

Seu arquivo `settings.json` está localizado em:

**Windows:**
```
C:\Users\SeuUsuário\AppData\Roaming\Code\User\settings.json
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

## Como Aplicar as Configurações

1. Abra o VSCode
2. Pressione `Ctrl + Shift + P` (ou `Cmd + Shift + P` no Mac)
3. Digite `Preferences: Open User Settings (JSON)`
4. Cole ou edite sua configuração
5. Salve o arquivo (`Ctrl + S` ou `Cmd + S`)
6. As configurações se aplicam imediatamente (algumas podem requerer reinício)

---

## Escopo das Configurações

O VSCode tem três níveis de configurações:

* **Configurações de Usuário** — Aplicam globalmente a todos os projetos
* **Configurações de Workspace** — Aplicam apenas à pasta do projeto atual
* **Configurações de Pasta** — Aplicam a pastas específicas em workspaces multi-raiz

Este guia foca em **Configurações de Usuário**, que afetam toda sua instalação do VSCode.

---

## Entendendo o Formato JSON

As configurações são armazenadas em JSON (JavaScript Object Notation), um formato simples de chave-valor:

```json
{
  "editor.fontSize": 14,
  "editor.fontFamily": "JetBrains Mono",
  "editor.minimap.enabled": false
}
```

* **Chaves** — Nomes das configurações (entre aspas)
* **Valores** — Valores das configurações (strings entre aspas, números/booleanos sem)
* **Vírgulas** — Separam cada configuração (exceto a última)

---

## Comentários no settings.json

Você pode adicionar comentários para organizar suas configurações:

```json
{
  // Aparência do editor
  "editor.fontSize": 14,
  "editor.fontFamily": "JetBrains Mono",
  
  // Desabilitar recursos
  "editor.minimap.enabled": false
}
```

Linhas começando com `//` são ignoradas pelo VSCode.

---

## Próximos Passos

Agora que você entende o básico, explore os guias detalhados:

* **[Aparência](aparencia.md)** — Temas, fontes e personalização visual
* **[Produtividade](produtividade.md)** — Configurações que melhoram seu fluxo de trabalho
* **[Performance](performance.md)** — Otimize velocidade e reduza uso de recursos

---

## Dicas Rápidas

**Dica 1:** Use a Paleta de Comandos (`Ctrl + Shift + P`) para buscar qualquer comando do VSCode.

**Dica 2:** Pressione `Ctrl + K Ctrl + S` para ver todos os atalhos de teclado.

**Dica 3:** Instale extensões pelo painel de Extensões (`Ctrl + Shift + X`).

**Dica 4:** Use configurações de workspace para configurações específicas de projeto.

---

**Pronto para personalizar?** Comece com o guia de [Aparência](aparencia.md) para deixar o VSCode visualmente agradável.
