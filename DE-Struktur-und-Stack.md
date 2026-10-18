[[Home|Português]] · [[EN-Home|English]] · **Deutsch** · [[ES-Home|Español]]

# Struktur und Stack

## Technologien

- HTML5, CSS3 (CSS-Variablen für die Themes) und reines JavaScript (ES2017), ohne Bundler und ohne Framework.
- [GSAP](https://gsap.com/) 3.12.5 und ScrollTrigger über CDN, für die Scroll- und Interaktionseffekte.
- Icons: [devicon](https://devicon.dev/) über CDN, dazu eigene SVGs für Kompetenzen ohne offizielles Logo.
- Flaggen: [flag-icons](https://github.com/lipis/flag-icons) über CDN.
- Schriften (Google Fonts): Rye (Überschriften), Oswald (Beschriftungen, Buttons und Menü), Inter (Text) und JetBrains Mono (Tags und Terminal).

## Dateistruktur

```
index.html                 Inhalt und Struktur aller Abschnitte
assets/
  css/styles.css           Tokens (Farben, Typografie) und Komponenten
  js/
    theme.js               helles/dunkles Theme (localStorage)
    i18n.js                Übersetzungen PT/EN/DE/ES und Sprachauswahl
    main.js                mobiles Menü und Hervorhebung des aktiven Links
    scroll-effects.js      Scroll-Effekte (GSAP/ScrollTrigger)
    daylight.js            Tageslicht: Hintergrundleuchten, das dem Scrollen folgt
    interactive-effects.js magnetische Buttons, Hero-Terminal, Touch-Feedback
  cv/                      Lebenslauf als PDF
  img/                     Profilfoto, Logo, Favicon (svg und png) und Open-Graph-Bild
docs/superpowers/          Specs und Pläne jeder Überarbeitung der Website
graphify-out/              Wissensgraph des Projekts
```

## Zuständigkeit jedes Skripts

| Datei | Aufgabe |
|---|---|
| `theme.js` | Setzt `data-theme` auf `<html>`, speichert die Auswahl in `site-theme`, animiert den Wechsel mit View Transitions, wenn verfügbar |
| `i18n.js` | Wörterbuch der Schlüssel je Sprache, wendet `data-i18n` an, erkennt die Browsersprache, speichert die Auswahl in `site-lang` |
| `main.js` | Öffnet und schließt das mobile Menü mit Animation und markiert den Link des sichtbaren Abschnitts |
| `scroll-effects.js` | Fortschrittsbalken, Hintergrund-Parallax, Kaskade der Einblendungen, Zeichnen der Zeitleiste, Parallax der Karten, Einbrennen der Brandzeichen |
| `interactive-effects.js` | Magnetische Buttons, tippendes Terminal im Hero, Workaround für `:active` bei Touch |
| `daylight.js` | Feststehende Ebene mit radialem Leuchten, das beim Scrollen von der Morgendämmerung zur Abenddämmerung wandert |

## Projektkarte

Der mit [graphify](https://github.com/safishamsi/graphify) erzeugte Graph liegt in `graphify-out/`.
Nützliche Befehle: `graphify query "<pergunta>"`, `graphify path "<A>" "<B>"`, `graphify explain "<conceito>"` und
`graphify . --update`, um nur das Geänderte zu aktualisieren.
