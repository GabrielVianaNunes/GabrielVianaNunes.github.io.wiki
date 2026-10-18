[[Home|Português]] · [[EN-Home|English]] · **Deutsch** · [[ES-Home|Español]]

# Inhalte und Sprachen

## Wie die Übersetzungen funktionieren

- Übersetzbarer Text verwendet `data-i18n`-Attribute (und `data-i18n-attr` für Attribute wie `aria-label`),
  die auf Schlüssel des Wörterbuchs in `assets/js/i18n.js` verweisen.
- Sprachen: Portugiesisch (`pt`), Englisch (`en`), Deutsch (`de`) und Spanisch (`es`).
- Beim ersten Besuch wird die Sprache vom Browser erkannt, mit Englisch als Fallback. Die manuelle Auswahl im
  Sprachwähler wird in `localStorage` (`site-lang`) gespeichert und hat Vorrang.
- Das HTML enthält den englischen Text als Standardinhalt; JavaScript ersetzt ihn durch die aktive Sprache.

## Schlüsselkonvention

`abschnitt.eintrag.feld`, zum Beispiel `projects.blackbox.title`, `experience.zeiss.period`, `skills.other.desktop`.
Jeder neue Schlüssel muss **in allen 4 Sprachen** existieren.

## Wie man ein Projekt hinzufügt

1. Kopiere in `index.html`, innerhalb von `.cards` im Abschnitt `#projetos`, ein `<article class="card">` und passe an:
   Titel (`data-i18n="projects.<id>.title"`), Beschreibung (`projects.<id>.desc`), Tags (`<ul class="tags">`)
   und, falls es ein öffentliches Repository gibt, ein `<a class="case-link" ... data-i18n="projects.repoLink">`.
2. Füge in `assets/js/i18n.js` `projects.<id>.title` und `projects.<id>.desc` in den 4 Wörterbüchern hinzu.
3. Prüfe die 4 Sprachen im Browser und die Smartphone-Breite.

Der hervorgehobene SENAI-Case verwendet `.case-study--featured` mit den Blöcken Problem, Lösung und Wirkung.

## Wie man eine Fähigkeit hinzufügt

- Füge im Abschnitt `#habilidades` ein `<li>` in der richtigen Gruppe hinzu (Backend, Frontend, Database, Tools oder Other):
  `<li><i class="devicon-<nome>-plain colored"></i> Nome</li>`.
- Prüfe den Icon-Namen im devicon-Katalog. Gibt es kein offizielles Logo, verwende ein eigenes SVG im Muster
  `skill-svg` und einen übersetzten Schlüssel `skills.<grupo>.<item>` in den 4 Sprachen.
- Aufgenommen wird nur, was in die Gruppe passt: Werkzeug unter Tools, Sprache unter Backend oder Frontend, Datenbank unter Database.

## Textregeln

- Keine Gedankenstriche: Zeiträume mit Bindestrich, Rollen und Orte mit Mittelpunkt, Fließtext mit Komma oder Punkt.
- Professioneller und direkter Ton, ohne Humor.
- Die Website gibt keine internen Details von SENAI oder ZEISS preis.

## Kontakt und Lebenslauf

E-Mail (`mailto:`), LinkedIn, GitHub und das PDF unter `assets/cv/Gabriel-Viana-Nunes-CV.pdf`.
