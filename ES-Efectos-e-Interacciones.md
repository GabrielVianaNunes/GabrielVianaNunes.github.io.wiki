[[Home|Português]] · [[EN-Home|English]] · [[DE-Home|Deutsch]] · **Español**

# Efectos e interacciones

Todos los efectos respetan `prefers-reduced-motion` y fueron pensados para no entorpecer la lectura.

## Desplazamiento (`scroll-effects.js`, GSAP + ScrollTrigger)

- **Barra de progreso** de lectura en la parte superior de la página.
- **Parallax de fondo** en las secciones (`.section-parallax`), con un brillo cálido muy discreto.
- **Cascada de revelación**: los elementos aparecen en secuencia al entrar en pantalla (hero, sobre mí, contacto, listas).
- **Línea de tiempo** de la Experiencia que se dibuja a medida que se desplaza.
- **Tarjetas de proyectos** con revelación y parallax; activos también en móvil.

## Interacción (`interactive-effects.js`)

- **Botones magnéticos**: siguen levemente al puntero. Solo en dispositivos con hover y puntero fino.
- **Terminal del Hero**: escribe los comandos `whoami`, `cat stack.txt` y `./status.sh`, con las respuestas
  traducidas por `i18n`.
- **Feedback táctil**: workaround de `:active` y leve reducción de escala en los botones y tarjetas.

## Tema (`theme.js`)

- Cambio claro/oscuro con animación circular a partir del clic (View Transitions API), con respaldo sin animación.
- Un script inline en el `<head>` aplica el tema antes del pintado para evitar el parpadeo.

## Navegación (`main.js`)

- Menú móvil con ícono de hamburguesa que se transforma en X e ítems que entran en cascada.
- Resaltado del enlace de la sección visible.

## Efectos eliminados

- El tilt 3D de las tarjetas y el tilt por giroscopio se implementaron y luego se eliminaron a pedido del dueño del sitio.
  La sección de proyectos mantiene solo parallax de fondo, cascada de revelación y feedback táctil.
