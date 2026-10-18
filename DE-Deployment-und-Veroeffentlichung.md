[[Home|Português]] · [[EN-Home|English]] · **Deutsch** · [[ES-Home|Español]]

# Deployment und Veröffentlichung

## Wie die Website online geht

Die Website wird von **GitHub Pages** aus der Branch `main`, Stammordner (`/`), ohne Build-Schritt ausgeliefert.
Die endgültige Adresse ist **https://gabrielviananunes.github.io/** (das Repository heißt `GabrielVianaNunes.github.io`).

Veröffentlichen bedeutet, in `main` zu mergen: Folge dem Ablauf in [[DE-Arbeitsablauf]] (Release `develop` nach `main`).

## Nach dem Merge

- Pages braucht von einigen Sekunden bis zu wenigen Minuten für die Aktualisierung.
- Browser und CDN liefern oft altes CSS und HTML aus; lade ohne Cache neu, bevor du annimmst, dass etwas fehlgeschlagen ist.
- Die kanonische URL und `og:url` zeigen auf `https://gabrielviananunes.github.io/`.

## Vorschau in sozialen Netzwerken

Das Bild `assets/img/og-image.png` (1200×630) speist die Vorschau auf LinkedIn, WhatsApp und Ähnlichem. Diese
Plattformen behalten die alte Vorschau eine Zeit lang; Werkzeuge wie der Facebook Sharing Debugger erzwingen das erneute Cachen.

## Release-Checkliste

- [ ] Beide Themes, 4 Sprachen, Smartphone und Konsole geprüft.
- [ ] `PROJECT_STATUS.md` und `README.md` aktualisiert.
- [ ] Graph aktualisiert (`graphify . --update`), wenn es relevante Änderungen gibt.
- [ ] Release-PR erstellt und gemergt, und Synchronisations-PR `main` nach `develop` erledigt.
