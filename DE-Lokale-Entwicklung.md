[[Home|Português]] · [[EN-Home|English]] · **Deutsch** · [[ES-Home|Español]]

# Lokale Entwicklung

## Ausführen

Es muss nichts außer einem statischen Server installiert werden. Mit Python:

```bash
python -m http.server 8000
```

Öffne danach `http://localhost:8000`. Wer Claude Code verwendet, hat das Preset `portfolio` in `.claude/launch.json`
(Port 8080).

## Eine Änderung überprüfen

1. Lade ohne Cache neu: Der Browser behält oft altes CSS und HTML (das ist auch bei GitHub Pages passiert).
2. Teste **beide Themes** und **alle 4 Sprachen**.
3. Teste in Smartphone-Breite (etwa 375px) und stelle sicher, dass es **kein horizontales Scrollen** gibt.
4. Öffne die Konsole und bestätige, dass es **keine Fehler** gibt.
5. Prüfe bei Farbänderungen den AA-Kontrast (4,5:1 für Text) in beiden Themes.
6. Wenn du Texte änderst, stelle sicher, dass der Schlüssel in allen 4 Sprachen existiert und dass `node --check assets/js/i18n.js` erfolgreich ist.

## Tipps

- `favicon.png` (128×128) und `og-image.png` (1200×630) wurden mit Python und Pillow in der Palette der Website erzeugt.
- Specs und Pläne jeder Überarbeitung liegen in `docs/superpowers/specs` und `docs/superpowers/plans`.
