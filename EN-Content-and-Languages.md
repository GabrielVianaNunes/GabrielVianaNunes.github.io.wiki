[[Home|Português]] · **English** · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Content and languages

## How translations work

- Translatable text uses `data-i18n` attributes (and `data-i18n-attr` for attributes such as `aria-label`)
  pointing to dictionary keys in `assets/js/i18n.js`.
- Languages: Portuguese (`pt`), English (`en`), German (`de`) and Spanish (`es`).
- On the first visit the language is detected from the browser, with English as the fallback. A manual choice in the
  selector is saved in `localStorage` (`site-lang`) and takes priority.
- The HTML keeps the English text as default content; JavaScript swaps it for the active language.

## Key convention

`section.item.field`, for example `projects.blackbox.title`, `experience.zeiss.period`, `skills.other.desktop`.
Every new key must exist **in all 4 languages**.

## How to add a project

1. In `index.html`, inside `.cards` in the `#projetos` section, copy an `<article class="card">` and adjust:
   title (`data-i18n="projects.<id>.title"`), description (`projects.<id>.desc`), tags (`<ul class="tags">`)
   and, if there is a public repository, an `<a class="case-link" ... data-i18n="projects.repoLink">`.
2. In `assets/js/i18n.js`, add `projects.<id>.title` and `projects.<id>.desc` to all 4 dictionaries.
3. Check all 4 languages in the browser and at phone width.

The featured SENAI case uses `.case-study--featured` with Problem, Solution and Impact blocks.

## How to add a skill

- In the `#habilidades` section, add an `<li>` to the right group (Backend, Frontend, Database, Tools or Other):
  `<li><i class="devicon-<nome>-plain colored"></i> Nome</li>`.
- Check the icon name in the devicon catalog. If there is no official logo, use a custom SVG following the
  `skill-svg` pattern and a `skills.<grupo>.<item>` key translated into all 4 languages.
- Only add what makes sense in the group: a tool in Tools, a language in Backend or Frontend, a database in Database.

## Text rules

- No em dashes; periods use a hyphen, roles and locations use a middle dot, running sentences use a comma or period.
- Professional, direct tone, no humor.
- The site does not expose internal details of SENAI or ZEISS.

## Contact and résumé

Email (`mailto:`), LinkedIn, GitHub and the PDF at `assets/cv/Gabriel-Viana-Nunes-CV.pdf`.
