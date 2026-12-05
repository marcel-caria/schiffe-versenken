# Schiffe versenken

Browser-Spiel gegen den Computer, ohne Abhängigkeiten: `index.html` plus Wasser-Sounds in `sounds/`.

**Spielen:** https://marcel-caria.github.io/schiffe-versenken/

Lokal über einen Webserver starten (z. B. `npx serve`), da Browser die Sounds über `file://` nicht laden. Das Spiel läuft auch ohne sie, Fehlschüsse sind dann still.

## Regeln

- 10×9-Feld (eine Zeile weniger als klassisch, damit es aufs Handy passt), Flotte aus 5 Schiffen (Längen 5, 4, 3, 3, 2)
- Optional: Schiffe dürfen sich nicht berühren (auch nicht diagonal)
- Optional: Nach einem Treffer darf man nochmal schießen

## Bedienung

- **Phase 1, Aufstellung:** Die Flotte ist zufällig verteilt. Schiffe lassen sich mit Maus oder Finger an jedem Feld ziehen; ↻ in der Schiffsmitte dreht um 90° im Uhrzeigersinn (bei Platzmangel rückt das Schiff automatisch auf die nächste freie Position).
- **Phase 2, Schlacht:** Abwechselnd auf das gegnerische Feld schießen.

## Gegner

- **Leicht:** zufällige Schüsse, nach einem Treffer werden die Nachbarfelder abgesucht
- **Schwer:** Wahrscheinlichkeitskarte über alle noch möglichen Schiffspositionen

## Sounds

Explosionen werden per Web Audio API synthetisiert. Wasser-Sounds: CC0 von rubberduck auf OpenGameArt, Details in [`sounds/README.md`](sounds/README.md).
