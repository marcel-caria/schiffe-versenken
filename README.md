# Schiffe versenken

Browser-Spiel gegen den Computer oder gegen Freunde, ohne Build-Schritt: `index.html` plus Wasser-Sounds in `sounds/`.

**Spielen:** https://marcel-caria.github.io/schiffe-versenken/

Lokal über einen Webserver starten (z. B. `npx serve`), da Browser die Sounds über `file://` nicht laden. Das Spiel läuft auch ohne sie, Fehlschüsse sind dann still.

## Regeln

- 10×9-Feld (eine Zeile weniger als klassisch, damit es aufs Handy passt), Flotte aus 5 Schiffen (Längen 5, 4, 3, 3, 2)
- Schiffe dürfen sich nicht berühren (auch nicht diagonal)
- Nach einem Treffer darf man nochmal schießen

## Bedienung

- **Phase 1, Aufstellung:** Die Flotte ist zufällig verteilt. Schiffe lassen sich mit Maus oder Finger an jedem Feld ziehen; ↻ in der Schiffsmitte dreht um 90° im Uhrzeigersinn (bei Platzmangel rückt das Schiff automatisch auf die nächste freie Position).
- **Phase 2, Schlacht:** Abwechselnd auf das gegnerische Feld schießen.

- **Nach Spielende:** „Revanche“ startet eine neue Partie gegen denselben Gegner.

## Gegner und Statistik

👥 öffnet die Gegnerseite: Gesamtstatistik (Spiele, gewonnen, verloren), darunter Computer (leicht/schwer) und alle Freunde, gegen die man schon gespielt hat, jeweils mit eigener Statistik und Online-Punkt. Freunde lassen sich dort direkt einladen.

## Gegen Freunde

„Neuen Freund einladen“ legt eine Partie an und öffnet das Teilen-Menü (z. B. WhatsApp). Der Link `?spiel=<id>` lässt den Freund beitreten; beide stellen ihre Flotte auf und tippen „Bereit“. Beim ersten Mal wählt jeder einen Spielernamen.

Bekannte Freunde bekommen die Einladung direkt im Spiel angezeigt, sofern sie es gerade offen haben (Posteingang `inbox/<uid>`). Schließt der Einladende die Seite, verschwindet die Einladung wieder. Jeder Spieler ist ein anonymer Firebase-Nutzer; Gegnerliste und Ergebnisse liegen unter `users/<uid>` und gelten pro Browser.

Technik: Firebase Realtime Database (Projekt `schiffe-versenken-ce0f`, europe-west1) mit anonymer Anmeldung. Gegen Schummeln bleibt jede Flotte auf dem eigenen Gerät; in der Datenbank liegt nur ein SHA-256-Fingerabdruck von Aufstellung und Zufallssalz. Das Gerät des Beschossenen beantwortet jeden Schuss selbst. Am Ende legen beide ihre Aufstellung offen, und die Gegenseite prüft Fingerabdruck und alle Antworten. Sicherheitsregeln: `database.rules.json`, einspielen mit `firebase deploy --only database`.

## Gegen die KI

- **Leicht:** zufällige Schüsse, nach einem Treffer werden die Nachbarfelder abgesucht
- **Schwer:** Wahrscheinlichkeitskarte über alle noch möglichen Schiffspositionen

## Sounds

Explosionen werden per Web Audio API synthetisiert. Wasser-Sounds: CC0 von rubberduck auf OpenGameArt, Details in [`sounds/README.md`](sounds/README.md).
