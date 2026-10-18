[[Home|Português]] · [[EN-Home|English]] · **Deutsch** · [[ES-Home|Español]]

# Arbeitsablauf (Git Flow)

## Branches

| Branch | Rolle |
|---|---|
| `main` | Produktion. Ist die auf GitHub Pages veröffentlichte Branch. |
| `develop` | Integration. Nimmt die Features auf. |
| `feature/*` | Eine Änderung pro Branch, erstellt von `develop`. |
| `release/*` | Vorbereitung einer Version, wenn nötig. |
| `hotfix/*` | Dringende Korrektur, erstellt von `main`. |

Temporäre Branches werden **nach dem Merge gelöscht** (lokal und remote). Nur `main` und `develop` sind dauerhaft.

## Branch-Schutz

`main` und `develop` erfordern einen Pull Request und haben: 0 erforderliche Genehmigungen (das Repo hat nur einen Maintainer),
Konversationen müssen vor dem Merge gelöst sein, **kein Force Push** und **kein Löschen**. Die Option, dass die Regeln auch für Administratoren gelten,
ist deaktiviert, um Hotfixes im Notfall zu ermöglichen.

## Ablauf einer Änderung

1. `git switch -c feature/<tema> origin/develop`
2. Commits auf Portugiesisch, klein und mit klarer Nachricht.
3. PR von `feature/<tema>` nach `develop`; lösche die Branch nach dem Merge.
4. Wenn `develop` bereit ist, Release-PR von `develop` nach `main`. Der Merge in `main` veröffentlicht die Website.
5. PR von `main` nach `develop` mit **Merge Commit** (nicht Squash), damit beide wieder identisch sind.

## Konventionen

- Commit-Nachrichten und PR-Beschreibungen auf Portugiesisch.
- Ein PR pro Thema; der PR-Text enthält eine Zusammenfassung und wie getestet wurde.
- Specs und Pläne größerer Änderungen liegen in `docs/superpowers/`.
