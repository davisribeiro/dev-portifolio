# 💻 Portfólio Dev — Desafio Rocketseat

Portfólio pessoal desenvolvido em **HTML** e **CSS** como parte do primeiro módulo da formação Full-Stack da [Rocketseat](https://www.rocketseat.com.br/), seguindo o layout do template [Portfolio Dev](https://www.figma.com/community/file/1387080701963671866) da comunidade do Figma.

O site apresenta uma seção de boas-vindas com avatar, lista de habilidades, projetos em destaque, serviços oferecidos e formas de contato — tudo responsivo e fiel ao design original.

---

## 🖼️ Preview

> Adicione um print do projeto aqui depois de personalizar:
> `![preview](./preview.png)`

---

## ✨ Funcionalidades

- 🎨 Layout **responsivo** (celular, tablet e desktop)
- 🌙 Tema **dark** com identidade visual fiel ao Figma
- 🏷️ Tags de tecnologias com ícones SVG originais
- 🃏 6 cards de projetos com imagem, título e descrição
- 🛠️ 3 cards de serviços com ícones coloridos
- 📬 Botões sociais para LinkedIn, Instagram, GitHub e E-mail
- ⚡ Linhas decorativas de fundo nas seções principais
- 🎯 Avatar com borda em gradiente e badge `</>`
- ♿ Boas práticas de acessibilidade

---

## 🛠️ Tecnologias

| Tecnologia | Para que serve |
|------------|----------------|
| **HTML5** | Estrutura semântica da página |
| **CSS3** | Estilização, Flexbox, Grid e animações |
| [Google Fonts](https://fonts.google.com/) | Asap, Inconsolata e Maven Pro |
| [Phosphor Icons](https://phosphoricons.com/) | Ícones (via CDN) |

---

## 🎨 Design System

Cores e tipografia seguem o style guide do Figma:

**Cores principais**
- Red `#E3646E` · Purple `#BB72E9` · Blue `#3996DB` · Green `#82BC4F` · Yellow `#EABD5F`

**Escala de cinzas**
- `#E2E4E9` → `#0D0E11` (do mais claro ao mais escuro)

**Fontes**
- **Asap** → títulos (Bold)
- **Inconsolata** → etiquetas tipo `// código`
- **Maven Pro** → corpo do texto

---

## 📁 Estrutura

```
dev-portifolio/
├── index.html
├── styles.css
├── README.md
├── CHANGELOG.md
├── LICENSE
├── VERSION
├── RELEASE_NOTES.md
└── assets/
    ├── Background_Intro.png
    ├── Background_Contacts.png
    ├── Thumbnail_Project-01.png ... 06.png
    ├── HTML.svg, CSS.svg, JavaScript.svg
    ├── React.svg, Node.js.svg, GitHub.svg
```

---

## 🚀 Como rodar

Você não precisa instalar nada — é só HTML e CSS!

### Opção 1 — Abrir direto no navegador
1. Baixe ou clone o repositório
2. Entre na pasta `portfolio-dev`
3. Dê dois cliques em `index.html`

### Opção 2 — Live Server (recomendado para edição)
1. Abra a pasta no **VS Code**
2. Instale a extensão [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
3. Clique com o botão direito em `index.html` → **Open with Live Server**
4. A página recarrega automaticamente ao salvar 🚀

---

## 📦 Publicação

Como o projeto é estático, a publicação consiste em hospedar os arquivos (ou um pacote com eles) em um servidor/CDN (GitHub Pages, Netlify, Vercel, S3/CloudFront, Nginx etc.).

### Checklist pré-publicação
- Confirme que `index.html` e `styles.css` carregam sem erros no navegador.
- Valide links e recursos (imagens/SVGs) para garantir que não há caminhos quebrados.

### Homologação (staging)
- Suba um servidor estático local apontando para a pasta do projeto e valide o comportamento como se estivesse em produção.
- Exemplos: Live Server (VS Code) ou `python -m http.server` dentro da pasta.

### Produção
- Publique o conteúdo do repositório (ou do pacote gerado) no serviço de hospedagem escolhido.
- Recomenda-se habilitar HTTPS e cache de assets (imagens/SVG/PNG) via CDN.

---

## 🔒 Segurança e privacidade

- Não há coleta de dados via formulários/scripts. O único ponto de “dados pessoais” é o link `mailto:` (exibe endereço de e-mail).
- O site carrega recursos de terceiros via CDN (Google Fonts e Phosphor Icons via unpkg), o que pode gerar requisições externas e logs (IP, user-agent). Se necessário para LGPD/políticas internas, considere hospedar fonts/ícones localmente.

---

## 🤝 Contribuição

- Abra uma issue descrevendo a melhoria/correção.
- Crie um branch a partir de `main`, faça as alterações e envie um pull request com um resumo do que foi feito.

---

## ✏️ Como personalizar

Tudo está marcado com comentários no HTML/CSS. Veja o que trocar:

**No `index.html`:**
- Linha 8 → título da aba
- Linhas 32-33 → seu nome no avatar
- Linhas 41-45 → bio
- Linhas 36-38 → seu cargo
- Tags de tecnologias → adicione/remova `<li class="tag">`
- Projetos → cada `<article class="projeto-card">`
- Links sociais → coloque as suas URLs nos `<a href="...">`

**No `styles.css`:**
- Quer mudar a cor de destaque? Edite `--red` no topo
- Quer um tema claro? Inverta os tons da escala de cinzas

---

## 📚 Conceitos aplicados

- HTML semântico (`<header>`, `<section>`, `<article>`, `<footer>`)
- CSS Variables (Custom Properties)
- Flexbox e CSS Grid
- Mobile-first com `@media queries`
- Tipografia fluida com `clamp()`
- Animações com `@keyframes` e `transition`
- Metodologia **BEM** para nomear classes
- Acessibilidade básica (`alt`, `aria-label`, foco visível, `prefers-reduced-motion`)

---

## 🔗 Links úteis

- [Template no Figma Community](https://www.figma.com/community/file/1387080701963671866)
- [Documentação MDN — CSS](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
- [Phosphor Icons](https://phosphoricons.com/)

---

## 👤 Créditos

- Desenvolvimento: **Davi William Santos Ribeiro**
- Layout/Referência: Desafio Rocketseat + template *Portfolio Dev* (Figma Community)

---

Desenvolvido com 💜 durante a formação Full-Stack da **Rocketseat**.
