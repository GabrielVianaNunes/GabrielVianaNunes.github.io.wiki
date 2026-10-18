[[Home|Português]] · **English** · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Effects and interactions

All effects respect `prefers-reduced-motion` and were designed not to get in the way of reading.

## Scroll (`scroll-effects.js`, GSAP + ScrollTrigger)

- **Progress bar** for reading progress at the top of the page.
- **Background parallax** on sections (`.section-parallax`), with a very subtle warm glow.
- **Reveal cascade**: elements appear in sequence as they enter the screen (hero, about, contact, lists).
- **Timeline** in Experience drawing itself as you scroll.
- **Project cards** with reveal and parallax; also active on mobile.

## Interaction (`interactive-effects.js`)

- **Magnetic buttons**: slightly follow the pointer. Only on devices with hover and a fine pointer.
- **Hero terminal**: types the commands `whoami`, `cat stack.txt` and `./status.sh`, with responses
  translated by `i18n`.
- **Touch feedback**: `:active` workaround and a slight scale reduction on buttons and cards.

## Theme (`theme.js`)

- Light/dark switch with a circular animation from the click point (View Transitions API), with a no-animation fallback.
- An inline script in the `<head>` applies the theme before paint to avoid a flash.

## Navigation (`main.js`)

- Mobile menu with a hamburger icon that turns into an X and items that enter in a cascade.
- Highlight of the visible section's link.

## Removed effects

- 3D card tilt and gyroscope tilt were implemented and later removed at the site owner's request.
  The projects section keeps only background parallax, reveal cascade and touch feedback.
