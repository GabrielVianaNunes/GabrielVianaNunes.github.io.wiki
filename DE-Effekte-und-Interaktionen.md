[[Home|Português]] · [[EN-Home|English]] · **Deutsch** · [[ES-Home|Español]]

# Effekte und Interaktionen

Alle Effekte respektieren `prefers-reduced-motion` und wurden so konzipiert, dass sie das Lesen nicht stören.

## Scrollen (`scroll-effects.js`, GSAP + ScrollTrigger)

- **Fortschrittsbalken** zum Lesefortschritt am oberen Seitenrand.
- **Hintergrund-Parallax** in den Abschnitten (`.section-parallax`), mit einem sehr dezenten warmen Leuchten.
- **Kaskade der Einblendungen**: Elemente erscheinen nacheinander beim Eintritt in den sichtbaren Bereich (Hero, Über mich, Kontakt, Listen).
- **Zeitleiste** der Erfahrung, die sich beim Scrollen zeichnet.
- **Projektkarten** mit Einblendung und Parallax; auch auf Mobilgeräten aktiv.

## Interaktion (`interactive-effects.js`)

- **Magnetische Buttons**: folgen leicht dem Mauszeiger. Nur auf Geräten mit Hover und feinem Zeiger.
- **Hero-Terminal**: tippt die Befehle `whoami`, `cat stack.txt` und `./status.sh`, mit den durch `i18n`
  übersetzten Antworten.
- **Touch-Feedback**: Workaround für `:active` und leichte Skalierungsverkleinerung bei Buttons und Karten.

## Theme (`theme.js`)

- Wechsel zwischen hell und dunkel mit kreisförmiger Animation ab dem Klick (View Transitions API), mit Fallback ohne Animation.
- Ein Inline-Skript im `<head>` wendet das Theme vor dem Rendern an, um Flackern zu vermeiden.

## Navigation (`main.js`)

- Mobiles Menü mit Hamburger-Icon, das sich in ein X verwandelt, und Einträgen, die kaskadenartig erscheinen.
- Hervorhebung des Links des sichtbaren Abschnitts.

## Entfernte Effekte

- 3D-Tilt der Karten und Gyroskop-Tilt wurden implementiert und dann auf Wunsch des Website-Inhabers entfernt.
  Der Projektabschnitt behält nur Hintergrund-Parallax, Kaskade der Einblendungen und Touch-Feedback.
