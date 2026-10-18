[[Home|Português]] · [[EN-Home|English]] · **Deutsch** · [[ES-Home|Español]]

# Visuelle Identität

## Richtung

**Moderner Western**, im Ton einer zeitgenössischen Ranch: die Begegnung eines Programmierers mit der
Cowboy-Welt. Die Website bleibt modern, professionell und gepflegt. Die ästhetische Sprache steht im Dialog mit der der
GitHub-Übersicht, aber **ohne** deren Elemente, Sätze oder Animationen zu **kopieren**.

Regeln, die immer gelten:

- Keine Pixel Art, keine Illustration, keine dekorativen SVGs.
- Kein Humor und keine "Pointen"; der Ton ist der von jemandem, der seine Arbeit ernst nimmt.
- Die Stimmung entsteht aus Farbe, Typografie, Rhythmus und kleinen Details (Nummerierung, Beschriftungen), nicht aus thematischen Bildern.

## Palette ("Ranch Noir")

| Token | Dunkel (Standard) | Hell ("Tag") |
|---|---|---|
| `--bg` | `#14110e` | `#f4efe6` |
| `--surface` | `#1d1814` | `#ebe3d4` |
| `--text` | `#ece3d3` | `#1d1814` |
| `--muted` | `#9a8f7e` | `#6e5e4f` |
| `--border` | `#2e2620` | `#d8ccb8` |
| `--primary` (Messing) | `#b8893f` | `#82581a` |
| `--ring` | `#6b4f22` | `#c9a566` |
| `--rust` | `#8c4a2b` | `#8c4a2b` |

Das Messing des hellen Themes ist absichtlich dunkler, um den AA-Kontrast (4,5:1) auf den Hintergründen zu halten.
Die Tokens stehen in `:root` und in `html[data-theme="dark"]` in `assets/css/styles.css`.

## Typografie

- **Rye** (`--font-display`): Überschriften `h1` und `h2`.
- **Oswald** (`--font-label`): Menü, Buttons, Badges, Beschriftungen; Großbuchstaben mit weitem Abstand.
- **Inter**: Fließtext und kleinere Überschriften.
- **JetBrains Mono** (`--mono`): Tags, Zeiträume und Terminal.

## Komponenten und Details

- Fast rechtwinklige Ecken (2 bis 4px) und feine 1px-Linien.
- Hauptbutton in massivem Messing; sekundärer Button mit Kontur.
- Nummerierte Abschnitte ("01 ·", "02 ·"…) mit CSS Counters, ohne HTML oder Übersetzungen anzufassen.
- Profilfoto mit leichtem Warmfilter (`sepia`/`saturate`), per CSS angewendet.
- Dezentes Hintergrundleuchten hinter den Abschnitten und ein Tageslicht, das dem Scrollen folgt.
- Trennlinien mit einem feinen Strich und einem Stern zwischen den Abschnitten.
- Favicon (`favicon.svg` und `favicon.png`) und `og-image.png` mit dem Logo, in derselben Palette.

## GVN-Logo "Lasso Dial V"

Symbol in Messing, gezeichnet als **ein einziges Seil** (Datei `assets/img/logo.svg`):

- **N:** der linke Schaft plus die Diagonale.
- **V:** die Diagonale plus der nach oben und rechts "geworfene" Arm, wie der Arm von jemandem, der ein Lasso schleudert.
- **G:** die große Schlinge, mit Balken und dem Knoten der Schlaufe. Sie ist zugleich das Zifferblatt eines Messinstruments.

**Zweite Bedeutung:** Die Diagonale und der Arm bilden die Silhouette eines Wurzelzeichens (√) und erinnern an das
Symbol für die Oberflächengüte in Zerspanungszeichnungen, ein Verweis auf die Messtechnik. Der Raum zwischen Arm und Balken
ist ein echtes V, wie das eines Prismenblocks oder einer Visierkerbe. Es ist ein Anklang der Form, keine Kopie eines
genormten Symbols.

**Bekannte Schwächen:** Das N ist der schwächste Buchstabe (aus dem Kontext gerissen kann es als "NV" oder "IV" gelesen werden), und bei 16px
wird das Ganze zu einem kompakten Symbol. Die Eintragung als Marke hängt von einer Ähnlichkeitsrecherche beim INPI ab, die nicht durchgeführt wurde.

Erscheint in der Kopfzeile (mit Name und Berufsbezeichnung daneben), in der Fußzeile, im Favicon und im Bild für das Teilen.

## Brandzeichen

Jedes Projekt hat ein Zeichen im Stil von Rinder-Brandzeichen, nur mit CSS aufgebaut (Buchstabe in Rye mit einem Modifikator):
**Rocking M** beim SENAI-Case (Bogen unten), **Lazy U** bei Ultralino (liegender Buchstabe) und **Bar B** beim Developer
Black Box (Balken oben). Die Namen sind Ranch-Jargon und bleiben unübersetzt. Details zum Effekt unter
[[DE-Effekte-und-Interaktionen]].

## Wie man die Identität ändert

Fast alles läuft über die Variablen in `:root`. Um Farben oder Schriften anzupassen, ändere die Tokens und, wenn
du Schriften wechselst, aktualisiere den Google-Fonts-`<link>` in `index.html`. Prüfe danach den AA-Kontrast in beiden
Themes und das Verhalten auf schmalen Bildschirmen.
