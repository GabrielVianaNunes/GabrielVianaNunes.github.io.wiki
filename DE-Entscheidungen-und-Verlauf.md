[[Home|Português]] · [[EN-Home|English]] · **Deutsch** · [[ES-Home|Español]]

# Entscheidungen und Verlauf

## Inhaltsentscheidungen

- Standardsprache: die des Browsers (pt, de oder es), mit Englisch als Fallback; die manuelle Auswahl bleibt erhalten.
- SENAI-Case: verlinkt das öffentliche Repository `TCC`; der Text bleibt allgemein, um keine internen Details
  von SENAI oder ZEISS preiszugeben.
- Die Kontakt-E-Mail verwendet `mailto:`, eine bewusste Entscheidung des Website-Inhabers.
- Visuelle Identität: moderner und professioneller Western; keine Pixel Art, keine Illustration, kein Humor, nichts von der
  GitHub-Übersicht kopiert.
- Standard-Theme: dunkel. Wer bereits ein Theme gewählt hat, behält die Auswahl.
- Fähigkeiten: Es wird nur Technologie aufgenommen, die in die Gruppe passt und die der Inhaber tatsächlich nutzt.

## Zeitleiste

| Wann | Was geschah |
|---|---|
| Jul/2026 | Komplette Überarbeitung der Website (Redesign in 11 Aufgaben), echte Inhalte und Lebenslauf in der Zeitleiste |
| Jul/2026 | Scroll-Storytelling mit GSAP, interaktive Effekte und Mobile-Effekte; 3D-Tilt und Gyroskop getestet und entfernt |
| Jul/2026 | Repository in `GabrielVianaNunes.github.io` umbenannt und GitHub Pages aktiv |
| Jul/2026 | Favicon und og-image erzeugt (waren leer) |
| Okt/2026 | Projekte aktualisiert: SENAI verweist auf `TCC` und Developer Black Box kommt hinzu |
| Okt/2026 | Fähigkeiten für Black Box, Docker und Entfernung der Gedankenstriche |
| Okt/2026 | Redesign "moderner Western" (Ranch Noir), dunkles Theme als Standard, neues Favicon und og-image |
| Okt/2026 | Git Flow mit geschützten Branches `main` und `develop`; README, `PROJECT_STATUS.md`, Graph und dieses Wiki aktualisiert |

## Bereits behobene Bugs (damit sie sich nicht wiederholen)

- `.tags li` war an `prefers-color-scheme` statt an `data-theme` gebunden.
- Einträge des Sprachwählers ohne Tastaturunterstützung.
- Angular-Icon im hellen Theme unsichtbar (devicon definiert es als weiß).
- Grid von "Other competencies" richtete die Icons falsch aus.
- Kanonische URL und `og:url` zeigten auf die falsche Domain.
- Button mit `[hidden]` wurde wegen gleicher Spezifität nicht ausgeblendet.

## Bekannte offene Punkte

- `assets/img/profile.jpg` durch ein professionelleres Foto ersetzen (Layout ist bereits vorbereitet, ohne Code anzufassen).
- Die Karte von Ultralino überprüfen, wenn sich der Roboter weiterentwickelt.
- Die voraussichtliche Abschlussprognose (Ende 2026) kurz vor dem Termin bestätigen.
- Die echte Linkvorschau in WhatsApp und LinkedIn nach dem nächsten Deploy testen.
