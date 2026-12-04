# Lernspiele für die 4. Klasse

- **Sachkunde – Die 16 Bundesländer:** sieben Spielarten, die Geschichte „Paulas große Reise“ und Karten zum Ausdrucken.
- **Deutsch – Der Unfallbericht:** die 5 W-Fragen, vier Übungen und eine Schreibwerkstatt mit vier lustigen Unfallbildern, Musterberichten und Druckvorlagen.

Die Website besteht nur aus statischen Dateien und lädt nichts aus dem Internet nach.

## Inhalt

| Datei | Wozu |
| --- | --- |
| `index.html` | Übersicht mit beiden Fächern |
| `bundeslaender.html` | Startseite Sachkunde: Bundesländer |
| `spiel.html` | Das Bundesländer-Spiel (`spiel.html#puz` startet direkt das Puzzle usw.) |
| `geschichte.html` | Geschichte „Paulas große Reise“ |
| `unfallbericht.html` | Deutsch: Unfallbericht (Übungen und Schreibwerkstatt) |
| `bilder/` | Karten zum Ausdrucken und App-Symbole |
| `fonts/` | Schrift Fredoka (SIL Open Font License) |
| `manifest.webmanifest` | Damit das Spiel auf dem Home-Bildschirm wie eine App wirkt |
| `.nojekyll` | Sagt GitHub Pages, die Dateien unverändert auszuliefern |

## Mit GitHub Pages veröffentlichen

1. Auf github.com anmelden und oben rechts **+ → New repository** wählen.
2. Einen Namen eingeben, z. B. `bundeslaender-spiel`, **Public** auswählen und **Create repository** klicken.
3. Auf **uploading an existing file** klicken und **alle Dateien und Ordner** aus diesem Ordner hineinziehen
   (auch `bilder/` und `fonts/`). Mit **Commit changes** speichern.
4. Im Repository **Settings → Pages** öffnen.
5. Unter **Build and deployment** bei *Source* **Deploy from a branch** wählen,
   dann Branch **main** und Ordner **/ (root)** auswählen und **Save** klicken.
6. Nach ein bis zwei Minuten erscheint oben die Adresse, z. B.
   `https://DEIN-NAME.github.io/bundeslaender-spiel/`

Hinweis: Die Datei `.nojekyll` beginnt mit einem Punkt und ist auf manchen Computern unsichtbar.
Die Seite funktioniert auch ohne sie.

## Auf dem iPad

Die Adresse in Safari öffnen → Teilen-Symbol → **Zum Home-Bildschirm**.

## Quellen

- Kartengrundlage: [deutschlandGeoJSON](https://github.com/isellsoap/deutschlandGeoJSON)
- Schrift: [Fredoka](https://fonts.google.com/specimen/Fredoka), SIL Open Font License 1.1
