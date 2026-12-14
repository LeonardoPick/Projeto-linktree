# DevLinks — Agregador de Links Pessoal

Página pessoal responsiva para centralização de links de portfólio, projetos e redes sociais, com suporte a alternância dinâmica entre tema escuro e tema claro.

## Captura de Tela

![Interface do DevLinks em tema escuro](docs/preview.png)

## Funcionalidades

- **Perfil Personalizado**: Exibição de avatar e identificação do usuário (`@LeonardoPick`).
- **Alternância de Tema (Claro / Escuro)**: Interruptor interativo que alterna a classe `light` no elemento raiz (`<html>`), atualizando o plano de fundo, cores e imagem de avatar.
- **Lista de Links e Redes Sociais**: Botões de acesso rápido e ícones sociais integrados via biblioteca Ionicons.

## Estrutura de Arquivos

| Caminho | Descrição |
| :--- | :--- |
| `index.html` | Estrutura da página com área de perfil, interruptor de tema, lista de links, ícones sociais e rodapé. |
| `style.css` | Regras de estilização para modo escuro e modo claro usando variáveis CSS e media queries para desktop e mobile. |
| `script.js` | Função `toggleMode()` que alterna a classe `light` e troca dinamicamente a imagem do avatar. |
| `assets/` | Avatares (`avatar.png`, `avatar-light.png`), planos de fundo para desktop/mobile e ícones do seletor de tema (`Sun.svg`, `MoonStars.svg`). |
| `.vscode/` | Configurações de editor (`settings.json`) e recomendações de extensões (`extentions.json`). |

## Tecnologias Utilizadas

- HTML5
- CSS3 (variáveis CSS e Media Queries)
- JavaScript (Vanilla JS)
- Ionicons

## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/LeonardoPick/Projeto-linktree.git
```

2. Abra o arquivo `index.html` no navegador ou execute um servidor local:

```bash
python -m http.server 8080
```
