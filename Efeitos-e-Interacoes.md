**Português** · [[EN-Home|English]] · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Efeitos e interações

Todos os efeitos respeitam `prefers-reduced-motion` e foram pensados para não atrapalhar a leitura.

## Rolagem (`scroll-effects.js`, GSAP + ScrollTrigger)

- **Barra de progresso** de leitura no topo da página.
- **Parallax de fundo** nas seções (`.section-parallax`), com um brilho quente bem discreto.
- **Cascata de revelação**: elementos aparecem em sequência ao entrar na tela (hero, sobre, contato, listas).
- **Linha do tempo** da Experiência se desenhando conforme a rolagem.
- **Cards de projetos** com revelação e parallax; ativos também no mobile.

## Interação (`interactive-effects.js`)

- **Botões magnéticos**: seguem levemente o ponteiro. Só em dispositivos com hover e ponteiro fino.
- **Terminal do Hero**: digita os comandos `whoami`, `cat stack.txt` e `./status.sh`, com as respostas
  traduzidas pelo `i18n`.
- **Feedback de toque**: workaround de `:active` e leve redução de escala nos botões e cards.

## Marcas de ferro (`scroll-effects.js`)

Quando uma marca (projetos, logo do topo e do rodapé) entra na tela, ela é "marcada a fogo" com GSAP:

1. O ferro bate: a marca começa ampliada (1,5x) e assenta em menos de 0,2 s, com um pequeno tranco.
2. A marca nasce branca-incandescente, com brilho laranja forte ao redor.
3. Esfria para laranja e depois para o latão em cerca de 2 segundos.
4. Deixa uma chamuscada no card, como couro queimado (mais suave no tema claro).
5. Oito brasas sobem e somem.

Passar o mouse sobre a marca repete a marcação. O logo do topo queima assim que a página abre. Com
`prefers-reduced-motion` a marca aparece parada.

## Luz do dia (`daylight.js`)

Uma camada fixa atrás do conteúdo desenha um brilho radial que acompanha a rolagem: amanhecer no topo (claro, à
esquerda e embaixo), meio-dia no meio (alto) e entardecer no fim (ferrugem, à direita e embaixo). A intensidade é
menor no tema claro. Com `prefers-reduced-motion` o brilho fica parado.

## Tema (`theme.js`)

- Troca claro/escuro com animação circular a partir do clique (View Transitions API), com fallback sem animação.
- Um script inline no `<head>` aplica o tema antes da pintura para evitar flash.

## Navegação (`main.js`)

- Menu mobile com ícone hambúrguer que se transforma em X e itens que entram em cascata.
- Destaque do link da seção visível.

## Efeitos removidos

- Tilt 3D dos cards e tilt por giroscópio foram implementados e depois removidos a pedido do dono do site.
  A seção de projetos mantém só parallax de fundo, cascata de revelação e feedback de toque.
