[[Home|Português]] · [[EN-Home|English]] · [[DE-Home|Deutsch]] · **Español**

# Contenido e idiomas

## Cómo funcionan las traducciones

- El texto traducible usa atributos `data-i18n` (y `data-i18n-attr` para atributos como `aria-label`)
  que apuntan a claves del diccionario en `assets/js/i18n.js`.
- Idiomas: portugués (`pt`), inglés (`en`), alemán (`de`) y español (`es`).
- En el primer acceso el idioma se detecta por el navegador, con respaldo en inglés. La elección manual en el
  selector se guarda en `localStorage` (`site-lang`) y tiene prioridad.
- El HTML guarda el texto en inglés como contenido predeterminado; el JavaScript lo cambia por el idioma activo.

## Convención de claves

`sección.ítem.campo`, por ejemplo `projects.blackbox.title`, `experience.zeiss.period`, `skills.other.desktop`.
Toda clave nueva debe existir **en los 4 idiomas**.

## Cómo agregar un proyecto

1. En `index.html`, dentro de `.cards` en la sección `#projetos`, copie un `<article class="card">` y ajuste:
   título (`data-i18n="projects.<id>.title"`), descripción (`projects.<id>.desc`), etiquetas (`<ul class="tags">`)
   y, si hay repositorio público, un `<a class="case-link" ... data-i18n="projects.repoLink">`.
2. En `assets/js/i18n.js`, agregue `projects.<id>.title` y `projects.<id>.desc` en los 4 diccionarios.
3. Verifique los 4 idiomas en el navegador y el ancho de celular.

El caso destacado del SENAI usa `.case-study--featured` con bloques Problema, Solución e Impacto.

## Cómo agregar una habilidad

- En la sección `#habilidades`, agregue un `<li>` en el grupo correcto (Backend, Frontend, Database, Tools u Other):
  `<li><i class="devicon-<nombre>-plain colored"></i> Nombre</li>`.
- Verifique el nombre del ícono en el catálogo de devicon. Si no hay logo oficial, use un SVG propio con el patrón
  `skill-svg` y una clave `skills.<grupo>.<ítem>` traducida en los 4 idiomas.
- Solo entra lo que tiene sentido en el grupo: herramienta en Tools, lenguaje en Backend o Frontend, base de datos en Database.

## Reglas de texto

- Sin rayas largas: los períodos usan guion, los cargos y lugares usan punto medio, las frases corridas usan coma o punto.
- Tono profesional y directo, sin humor.
- El sitio no expone detalles internos del SENAI ni de ZEISS.

## Contacto y currículum

Correo electrónico (`mailto:`), LinkedIn, GitHub y el PDF en `assets/cv/Gabriel-Viana-Nunes-CV.pdf`.
