**Português** · [[EN-Home|English]] · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Estrutura e stack

## Tecnologias

- HTML5, CSS3 (variáveis CSS para os temas) e JavaScript puro (ES2017), sem bundler e sem framework.
- [GSAP](https://gsap.com/) 3.12.5 e ScrollTrigger via CDN, para os efeitos de rolagem e interação.
- Ícones: [devicon](https://devicon.dev/) via CDN, mais SVGs próprios para competências sem logo oficial.
- Bandeiras: [flag-icons](https://github.com/lipis/flag-icons) via CDN.
- Fontes (Google Fonts): Rye (títulos), Oswald (rótulos, botões e menu), Inter (texto) e JetBrains Mono (tags e terminal).

## Estrutura de arquivos

```
index.html                 conteúdo e estrutura de todas as seções
assets/
  css/styles.css           tokens (cores, tipografia) e componentes
  js/
    theme.js               tema claro/escuro (localStorage)
    i18n.js                traduções PT/EN/DE/ES e seletor de idioma
    main.js                menu mobile e destaque do link ativo
    scroll-effects.js      efeitos de rolagem (GSAP/ScrollTrigger)
    daylight.js            luz do dia: brilho de fundo que acompanha a rolagem
    interactive-effects.js botões magnéticos, terminal do Hero, feedback de toque
  cv/                      currículo em PDF
  img/                     foto de perfil, logo, favicon (svg e png) e imagem Open Graph
docs/superpowers/          specs e planos de cada reforma do site
graphify-out/              grafo de conhecimento do projeto
```

## Responsabilidade de cada script

| Arquivo | Faz |
|---|---|
| `theme.js` | Aplica `data-theme` no `<html>`, guarda a escolha em `site-theme`, anima a troca com View Transitions quando disponível |
| `i18n.js` | Dicionário das chaves por idioma, aplica `data-i18n`, detecta o idioma do navegador, guarda a escolha em `site-lang` |
| `main.js` | Abre e fecha o menu mobile com animação e marca o link da seção visível |
| `scroll-effects.js` | Barra de progresso, parallax de fundo, cascata de revelação, desenho da linha do tempo, parallax dos cards, marcação a fogo das marcas de ferro |
| `interactive-effects.js` | Botões magnéticos, terminal digitando no Hero, workaround de `:active` no toque |
| `daylight.js` | Camada fixa com um brilho radial que vai do amanhecer ao entardecer conforme a rolagem |

## Mapa do projeto

O grafo gerado com [graphify](https://github.com/safishamsi/graphify) fica em `graphify-out/`.
Comandos úteis: `graphify query "<pergunta>"`, `graphify path "<A>" "<B>"`, `graphify explain "<conceito>"` e
`graphify . --update` para atualizar só o que mudou.
