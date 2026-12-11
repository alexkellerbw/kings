# Kings

Ein Logikrätsel im Browser: Setze auf einem farbig aufgeteilten Raster genau einen König in jede Zeile, jede Spalte und jede Farbregion. Zwei Könige dürfen sich nie berühren, auch nicht diagonal.

## Funktionen

- Zufällig erzeugte Rätsel von 6×6 bis 10×10, jedes mit genau einer Lösung
- Drei Schwierigkeitsstufen (Leicht, Mittel, Schwer), eingestuft nach den Lösungstechniken, die ein logischer Löser braucht
- Antippen wechselt zwischen leer, ✕ und König; Ziehen setzt mehrere ✕
- Automatische Markierung gesperrter Felder, Konflikt-Hervorhebung, Tipp, Rückgängig, Leeren, Timer
- Der Spielstand wird im Browser gespeichert (localStorage)
- Tastaturbedienung: Pfeiltasten bewegen, Leertaste oder Enter wechselt

## Spielen

`index.html` lässt sich direkt im Browser öffnen.

## Als App aufs Handy installieren

Kings ist eine installierbare Web-App (PWA) mit Manifest, Icons und Service Worker und läuft nach dem ersten Laden auch offline. Installieren lässt sie sich nur, wenn sie über **HTTPS** ausgeliefert wird, also nicht als heruntergeladene Datei und nicht über die Dateiansicht von GitHub.

1. GitHub Pages einschalten: Settings → Pages → Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.
2. Nach ein bis zwei Minuten `https://alexkellerbw.github.io/kings/` auf dem Handy öffnen.
3. Android (Chrome): Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.
   iPhone (Safari): Teilen-Symbol → „Zum Home-Bildschirm“.
