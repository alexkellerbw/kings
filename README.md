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

Die Datei `index.html` ist komplett eigenständig: einfach im Browser öffnen. Über GitHub Pages (Settings → Pages → Branch `main`, Ordner `/`) lässt sich das Spiel auch online bereitstellen.
