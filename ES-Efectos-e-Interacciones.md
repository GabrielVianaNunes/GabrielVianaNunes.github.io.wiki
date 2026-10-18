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

## Marcas de hierro (`scroll-effects.js`)

Cuando una marca (proyectos, logo del encabezado y del pie de página) entra en pantalla, se "marca a fuego" con GSAP:

1. El hierro golpea: la marca empieza ampliada (1,5x) y se asienta en menos de 0,2 s, con un pequeño tirón.
2. La marca nace blanca incandescente, con un fuerte brillo naranja alrededor.
3. Se enfría a naranja y luego a latón en unos 2 segundos.
4. Deja una chamusquina en la tarjeta, como cuero quemado (más suave en el tema claro).
5. Ocho brasas suben y desaparecen.

Pasar el mouse sobre la marca repite el marcado. El logo del encabezado se quema apenas se abre la página. Con
`prefers-reduced-motion` la marca aparece quieta.

## Luz del día (`daylight.js`)

Una capa fija detrás del contenido dibuja un brillo radial que acompaña el desplazamiento: amanecer arriba (claro, a la
izquierda y abajo), mediodía en el medio (alto) y atardecer al final (óxido, a la derecha y abajo). La intensidad es
menor en el tema claro. Con `prefers-reduced-motion` el brillo queda quieto.

## Tema (`theme.js`)

- Cambio claro/oscuro con animación circular a partir del clic (View Transitions API), con respaldo sin animación.
- Un script inline en el `<head>` aplica el tema antes del pintado para evitar el parpadeo.

## Navegación (`main.js`)

- Menú móvil con ícono de hamburguesa que se transforma en X e ítems que entran en cascada.
- Resaltado del enlace de la sección visible.

## Efectos eliminados

- El tilt 3D de las tarjetas y el tilt por giroscopio se implementaron y luego se eliminaron a pedido del dueño del sitio.
  La sección de proyectos mantiene solo parallax de fondo, cascada de revelación y feedback táctil.
