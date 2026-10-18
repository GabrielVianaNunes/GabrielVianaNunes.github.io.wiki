[[Home|Português]] · **English** · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Structure and stack

## Technologies

- HTML5, CSS3 (CSS variables for the themes) and plain JavaScript (ES2017), with no bundler and no framework.
- [GSAP](https://gsap.com/) 3.12.5 and ScrollTrigger via CDN, for scroll and interaction effects.
- Icons: [devicon](https://devicon.dev/) via CDN, plus custom SVGs for skills without an official logo.
- Flags: [flag-icons](https://github.com/lipis/flag-icons) via CDN.
- Fonts (Google Fonts): Rye (headings), Oswald (labels, buttons and menu), Inter (body text) and JetBrains Mono (tags and terminal).

## File structure

```
index.html                 content and structure of all sections
assets/
  css/styles.css           tokens (colors, typography) and components
  js/
    theme.js               light/dark theme (localStorage)
    i18n.js                PT/EN/DE/ES translations and language selector
    main.js                mobile menu and active link highlight
    scroll-effects.js      scroll effects (GSAP/ScrollTrigger)
    daylight.js            daylight: background glow that follows the scroll
    interactive-effects.js magnetic buttons, Hero terminal, touch feedback
  cv/                      résumé in PDF
  img/                     profile photo, logo, favicon (svg and png) and Open Graph image
docs/superpowers/          specs and plans for each site overhaul
graphify-out/              project knowledge graph
```

## Responsibility of each script

| File | Does |
|---|---|
| `theme.js` | Applies `data-theme` on `<html>`, stores the choice in `site-theme`, animates the switch with View Transitions when available |
| `i18n.js` | Dictionary of keys per language, applies `data-i18n`, detects the browser language, stores the choice in `site-lang` |
| `main.js` | Opens and closes the mobile menu with animation and marks the link of the visible section |
| `scroll-effects.js` | Progress bar, background parallax, reveal cascade, timeline drawing, card parallax, branding of the iron brand marks |
| `interactive-effects.js` | Magnetic buttons, typing terminal in the Hero, `:active` workaround on touch |
| `daylight.js` | Fixed layer with a radial glow that moves from dawn to dusk as you scroll |

## Project map

The graph generated with [graphify](https://github.com/safishamsi/graphify) lives in `graphify-out/`.
Useful commands: `graphify query "<question>"`, `graphify path "<A>" "<B>"`, `graphify explain "<concept>"` and
`graphify . --update` to update only what changed.
