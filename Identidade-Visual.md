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
- Brilho de fundo bem discreto (tom latão) atrás das seções.
- `favicon.png` (monograma GN em latão) e `og-image.png` na mesma paleta.

## Como mudar a identidade

Quase tudo passa pelas variáveis do `:root`. Para ajustar cores ou fontes, altere os tokens e, se
trocar fontes, atualize o `<link>` do Google Fonts no `index.html`. Depois confira contraste AA nos dois
temas e o comportamento em tela estreita.
