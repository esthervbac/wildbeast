# 🐺 Wildbeast

Projeto de página web responsiva desenvolvida para praticar conceitos modernos de **CSS Grid Layout** e **Flexbox**, apresentando informações, características e curiosidades sobre o Lobo Cinza (_Canis lupus_).
Site feito durante o curso de CSS Grid Layout da Origamid.

Acessar: https://esthervbac.github.io/wildbeast/

---

## 📋 Sobre o Projeto

O **Wildbeast** é um projeto prático de front-end (baseado no curso de CSS Grid Layout da Origamid) cujo objetivo principal é estruturar uma página completa utilizando exclusivamente **HTML5 semântico** e **CSS3 puro**, sem dependência de frameworks externos.

O layout adapta-se de forma fluida a diferentes tamanhos de tela (Desktop, Tablet e Mobile) por meio de `grid-template-areas`, `minmax()`, `auto-fit` e media queries.

---

## 🚀 Funcionalidades e Destaques Técnicos

- **Layout Principal com CSS Grid:** Estrutura organizada em áreas nomeadas (`header`, `sidenav`, `content`, `anuncios` e `footer`) que se reorganizam dinamicamente em telas menores (`<= 1200px` e `<= 760px`).
- **Grid Interno no Conteúdo:** Utilização de colunas flexíveis (`1fr 1fr`), elementos que ocupam largura total (`grid-column: 1 / -1`) e imagens com expansão vertical (`grid-row: span 2`).
- **Barra Lateral Interativa:** Menu de navegação com ícones de animais (`Cervo`, `Leão`, `Gato`, `Vaca`, `Ovelha` e `Abelha`) que se transforma em uma barra com rolagem horizontal e indicador animado (`@keyframes`) em dispositivos móveis.
- **Alinhamento com Flexbox:** Aplicado nos menus de navegação e nos cartões de características (peso e idade média).
- **Tipografia e Identidade Visual:** Uso da fonte **Vollkorn** (via Google Fonts) combinada com gradientes em tons de roxo (`#8844ee` e `#b07dfb`).

---

## 🛠️ Tecnologias Utilizadas

- **HTML5** (Tags semânticas: `header`, `nav`, `main`, `aside`, `footer`, `blockquote`)
- **CSS3** (CSS Grid Layout, Flexbox, Keyframes Animations, Media Queries)
- **Google Fonts** (`Vollkorn`)

---

## 📂 Estrutura de Pastas

```text
wildbeast-projeto-final/
├── css/
│   └── style.css       # Folha de estilos principal (Grid, Flexbox e responsividade)
├── img/
│   ├── icones/         # Ícones SVG dos animais da navegação lateral
│   ├── anuncio-1.jpg
│   ├── anuncio-2.jpg
│   ├── wildbeast.svg   # Logotipo do projeto
│   ├── wolf1.jpg
│   ├── wolf2.jpg
│   └── wolf3.jpg
└── index.html          # Estrutura principal da página
```

---

## 💻 Como Executar o Projeto

1. Clone o repositório:

`git clone git clone https://github.com/seu-usuario/wildbeast-projeto-final.git `

2. Acesse a pasta do projeto:

`cd wildbeast-projeto-final`

3. Abra o arquivo `index.html` diretamente no seu navegador de preferência (ou utilize a extensão Live Server no VS Code).
