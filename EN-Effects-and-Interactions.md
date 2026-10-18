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

## Iron brand marks (`scroll-effects.js`)

When a mark (projects, header and footer logo) enters the screen, it is "branded with fire" using GSAP:

1. The iron strikes: the mark starts enlarged (1.5x) and settles in under 0.2 s, with a small jolt.
2. The mark is born white-hot, with a strong orange glow around it.
3. It cools to orange and then to brass in about 2 seconds.
4. It leaves a scorch on the card, like burnt leather (softer in the light theme).
5. Eight embers rise and fade.

Hovering over the mark repeats the branding. The header logo burns as soon as the page opens. With
`prefers-reduced-motion` the mark appears static.

## Daylight (`daylight.js`)

A fixed layer behind the content draws a radial glow that follows the scroll: dawn at the top (light, on the
left and at the bottom), noon in the middle (high) and dusk at the end (rust, on the right and at the bottom). The intensity is
lower in the light theme. With `prefers-reduced-motion` the glow stays still.

## Theme (`theme.js`)

- Light/dark switch with a circular animation from the click point (View Transitions API), with a no-animation fallback.
- An inline script in the `<head>` applies the theme before paint to avoid a flash.

## Navigation (`main.js`)

- Mobile menu with a hamburger icon that turns into an X and items that enter in a cascade.
- Highlight of the visible section's link.

## Removed effects

- 3D card tilt and gyroscope tilt were implemented and later removed at the site owner's request.
  The projects section keeps only background parallax, reveal cascade and touch feedback.
