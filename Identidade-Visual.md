**Português** · [[EN-Home|English]] · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Identidade visual

## Direção

**Western moderno**, no tom de um rancho contemporâneo: o encontro de um programador com o universo
cowboy. O site continua moderno, profissional e refinado. A linguagem estética conversa com a do
overview do GitHub, mas **sem copiar** elementos, frases ou animações dele.

Regras que valem sempre:

- Nada de pixel art, ilustração ou SVG decorativo.
- Nada de humor ou "sacadas"; o tom é de quem leva o trabalho a sério.
- O clima vem de cor, tipografia, ritmo e pequenos detalhes (numeração, rótulos), não de imagens temáticas.

## Paleta ("Ranch Noir")

| Token | Escuro (padrão) | Claro ("dia") |
|---|---|---|
| `--bg` | `#14110e` | `#f4efe6` |
| `--surface` | `#1d1814` | `#ebe3d4` |
| `--text` | `#ece3d3` | `#1d1814` |
| `--muted` | `#9a8f7e` | `#6e5e4f` |
| `--border` | `#2e2620` | `#d8ccb8` |
| `--primary` (latão) | `#b8893f` | `#82581a` |
| `--ring` | `#6b4f22` | `#c9a566` |
| `--rust` | `#8c4a2b` | `#8c4a2b` |

O latão do tema claro é mais escuro de propósito, para manter contraste AA (4,5:1) sobre os fundos.
Os tokens ficam em `:root` e em `html[data-theme="dark"]` no `assets/css/styles.css`.

## Tipografia

- **Rye** (`--font-display`): títulos `h1` e `h2`.
- **Oswald** (`--font-label`): menu, botões, badges, rótulos; caixa-alta com espaçamento largo.
- **Inter**: texto corrido e títulos menores.
- **JetBrains Mono** (`--mono`): tags, períodos e terminal.

## Componentes e detalhes

- Cantos quase retos (2 a 4px) e linhas finas de 1px.
- Botão principal em latão sólido; secundário com contorno.
- Seções numeradas ("01 ·", "02 ·"…) com CSS counters, sem mexer no HTML nem nas traduções.
- Foto de perfil com leve filtro quente (`sepia`/`saturate`) aplicado por CSS.
- Brilho de fundo discreto atrás das seções e uma luz do dia que acompanha a rolagem.
- Divisores com um fio fino e uma estrela entre as seções.
- Favicon (`favicon.svg` e `favicon.png`) e `og-image.png` com a logo, na mesma paleta.

## Logo GVN "Lasso Dial V"

Símbolo em latão desenhado como **uma corda só** (arquivo `assets/img/logo.svg`):

- **N:** a haste esquerda mais a diagonal.
- **V:** a diagonal mais o braço "lançado" para cima e para a direita, como o braço de quem arremessa um laço.
- **G:** o laço grande, com a barra e o nó da honda. É também o mostrador de um instrumento.

**Segundo significado:** a diagonal e o braço formam a silhueta de um sinal de raiz (√) e lembram o símbolo de
acabamento de superfície dos desenhos de usinagem, uma referência à metrologia. O espaço entre o braço e a barra
é um V de verdade, como o de um bloco em V ou o de uma mira. É uma ressonância de forma, não uma cópia de símbolo
normalizado.

**Fraquezas conhecidas:** o N é a letra mais fraca (fora de contexto pode ser lido como "NV" ou "IV") e em 16px o
conjunto vira um símbolo compacto. O registro como marca depende de busca de anterioridade no INPI, que não foi feita.

Aparece no cabeçalho (com o nome e o cargo ao lado), no rodapé, no favicon e na imagem de compartilhamento.

## Marcas de ferro

Cada projeto tem uma marca no estilo das marcas de gado, montada só com CSS (letra em Rye com um modificador):
**Rocking M** no case do SENAI (arco embaixo), **Lazy U** no Ultralino (letra deitada) e **Bar B** no Developer
Black Box (barra em cima). Os nomes são jargão de rancho e ficam sem tradução. Detalhes do efeito em
[[Efeitos-e-Interacoes]].

## Como mudar a identidade

Quase tudo passa pelas variáveis do `:root`. Para ajustar cores ou fontes, altere os tokens e, se
trocar fontes, atualize o `<link>` do Google Fonts no `index.html`. Depois confira contraste AA nos dois
temas e o comportamento em tela estreita.
