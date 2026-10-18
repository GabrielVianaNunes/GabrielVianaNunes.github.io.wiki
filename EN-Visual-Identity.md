[[Home|Português]] · **English** · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Visual identity

## Direction

**Modern western**, in the tone of a contemporary ranch: a programmer meeting the cowboy world. The site
remains modern, professional and refined. Its aesthetic language converses with that of the GitHub
overview, but **without copying** its elements, phrases or animations.

Rules that always apply:

- No pixel art, illustration or decorative SVG.
- No humor or "clever bits"; the tone is of someone who takes the work seriously.
- The mood comes from color, typography, rhythm and small details (numbering, labels), not from themed images.

## Palette ("Ranch Noir")

| Token | Dark (default) | Light ("day") |
|---|---|---|
| `--bg` | `#14110e` | `#f4efe6` |
| `--surface` | `#1d1814` | `#ebe3d4` |
| `--text` | `#ece3d3` | `#1d1814` |
| `--muted` | `#9a8f7e` | `#6e5e4f` |
| `--border` | `#2e2620` | `#d8ccb8` |
| `--primary` (brass) | `#b8893f` | `#82581a` |
| `--ring` | `#6b4f22` | `#c9a566` |
| `--rust` | `#8c4a2b` | `#8c4a2b` |

The brass in the light theme is darker on purpose, to keep AA contrast (4.5:1) against the backgrounds.
The tokens live in `:root` and in `html[data-theme="dark"]` in `assets/css/styles.css`.

## Typography

- **Rye** (`--font-display`): `h1` and `h2` headings.
- **Oswald** (`--font-label`): menu, buttons, badges, labels; uppercase with wide letter spacing.
- **Inter**: body text and smaller headings.
- **JetBrains Mono** (`--mono`): tags, periods and terminal.

## Components and details

- Nearly square corners (2 to 4px) and thin 1px lines.
- Primary button in solid brass; secondary button outlined.
- Numbered sections ("01 ·", "02 ·"…) with CSS counters, without touching the HTML or the translations.
- Profile photo with a slight warm filter (`sepia`/`saturate`) applied via CSS.
- Very subtle background glow (brass tone) behind the sections.
- `favicon.png` (GN monogram in brass) and `og-image.png` in the same palette.

## How to change the identity

Almost everything goes through the `:root` variables. To adjust colors or fonts, change the tokens and, if
you swap fonts, update the Google Fonts `<link>` in `index.html`. Then check AA contrast in both themes
and the behavior on narrow screens.
