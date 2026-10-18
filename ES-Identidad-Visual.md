[[Home|Português]] · [[EN-Home|English]] · [[DE-Home|Deutsch]] · **Español**

# Identidad visual

## Dirección

**Western moderno**, con el tono de un rancho contemporáneo: el encuentro de un programador con el universo
cowboy. El sitio sigue siendo moderno, profesional y refinado. El lenguaje estético dialoga con el del
overview de GitHub, pero **sin copiar** elementos, frases ni animaciones de él.

Reglas que valen siempre:

- Nada de pixel art, ilustración ni SVG decorativo.
- Nada de humor ni "ocurrencias"; el tono es el de quien se toma el trabajo en serio.
- El clima viene del color, la tipografía, el ritmo y pequeños detalles (numeración, rótulos), no de imágenes temáticas.

## Paleta ("Ranch Noir")

| Token | Oscuro (predeterminado) | Claro ("día") |
|---|---|---|
| `--bg` | `#14110e` | `#f4efe6` |
| `--surface` | `#1d1814` | `#ebe3d4` |
| `--text` | `#ece3d3` | `#1d1814` |
| `--muted` | `#9a8f7e` | `#6e5e4f` |
| `--border` | `#2e2620` | `#d8ccb8` |
| `--primary` (latón) | `#b8893f` | `#82581a` |
| `--ring` | `#6b4f22` | `#c9a566` |
| `--rust` | `#8c4a2b` | `#8c4a2b` |

El latón del tema claro es más oscuro a propósito, para mantener contraste AA (4,5:1) sobre los fondos.
Los tokens están en `:root` y en `html[data-theme="dark"]` en `assets/css/styles.css`.

## Tipografía

- **Rye** (`--font-display`): títulos `h1` y `h2`.
- **Oswald** (`--font-label`): menú, botones, insignias, rótulos; mayúsculas con espaciado amplio.
- **Inter**: texto corrido y títulos menores.
- **JetBrains Mono** (`--mono`): etiquetas, períodos y terminal.

## Componentes y detalles

- Esquinas casi rectas (2 a 4px) y líneas finas de 1px.
- Botón principal en latón sólido; secundario con contorno.
- Secciones numeradas ("01 ·", "02 ·"…) con CSS counters, sin tocar el HTML ni las traducciones.
- Foto de perfil con un leve filtro cálido (`sepia`/`saturate`) aplicado por CSS.
- Brillo de fondo muy discreto (tono latón) detrás de las secciones.
- `favicon.png` (monograma GN en latón) y `og-image.png` en la misma paleta.

## Cómo cambiar la identidad

Casi todo pasa por las variables de `:root`. Para ajustar colores o fuentes, cambie los tokens y, si
cambia las fuentes, actualice el `<link>` de Google Fonts en `index.html`. Después verifique el contraste AA en los dos
temas y el comportamiento en pantalla estrecha.
