[[Home|Português]] · [[EN-Home|English]] · [[DE-Home|Deutsch]] · **Español**

# Estructura y stack

## Tecnologías

- HTML5, CSS3 (variables CSS para los temas) y JavaScript puro (ES2017), sin bundler y sin framework.
- [GSAP](https://gsap.com/) 3.12.5 y ScrollTrigger vía CDN, para los efectos de desplazamiento e interacción.
- Íconos: [devicon](https://devicon.dev/) vía CDN, más SVG propios para competencias sin logo oficial.
- Banderas: [flag-icons](https://github.com/lipis/flag-icons) vía CDN.
- Fuentes (Google Fonts): Rye (títulos), Oswald (rótulos, botones y menú), Inter (texto) y JetBrains Mono (etiquetas y terminal).

## Estructura de archivos

```
index.html                 contenido y estructura de todas las secciones
assets/
  css/styles.css           tokens (colores, tipografía) y componentes
  js/
    theme.js               tema claro/oscuro (localStorage)
    i18n.js                traducciones PT/EN/DE/ES y selector de idioma
    main.js                menú móvil y resaltado del enlace activo
    scroll-effects.js      efectos de desplazamiento (GSAP/ScrollTrigger)
    daylight.js            luz del día: brillo de fondo que acompaña el desplazamiento
    interactive-effects.js botones magnéticos, terminal del Hero, feedback táctil
  cv/                      currículum en PDF
  img/                     foto de perfil, logo, favicon (svg y png) e imagen Open Graph
docs/superpowers/          specs y planes de cada reforma del sitio
graphify-out/              grafo de conocimiento del proyecto
```

## Responsabilidad de cada script

| Archivo | Hace |
|---|---|
| `theme.js` | Aplica `data-theme` en el `<html>`, guarda la elección en `site-theme`, anima el cambio con View Transitions cuando está disponible |
| `i18n.js` | Diccionario de las claves por idioma, aplica `data-i18n`, detecta el idioma del navegador, guarda la elección en `site-lang` |
| `main.js` | Abre y cierra el menú móvil con animación y marca el enlace de la sección visible |
| `scroll-effects.js` | Barra de progreso, parallax de fondo, cascada de revelación, dibujo de la línea de tiempo, parallax de las tarjetas, marcado a fuego de las marcas de hierro |
| `interactive-effects.js` | Botones magnéticos, terminal que escribe en el Hero, workaround de `:active` en pantallas táctiles |
| `daylight.js` | Capa fija con un brillo radial que va del amanecer al atardecer según el desplazamiento |

## Mapa del proyecto

El grafo generado con [graphify](https://github.com/safishamsi/graphify) queda en `graphify-out/`.
Comandos útiles: `graphify query "<pregunta>"`, `graphify path "<A>" "<B>"`, `graphify explain "<concepto>"` y
`graphify . --update` para actualizar solo lo que cambió.
