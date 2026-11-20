# Messdatenchecker · 3BHITS · Einzelarbeit

Klone dein Repo und öffne es in VS Code. Führe im Projektordner `python messdaten.py` aus (unter Windows alternativ `py messdaten.py`). Gib den Dateinamen ein. Du brauchst Python 3.10 oder neuer.

1. Öffne auf GitHub den Reiter **Issues** deines Repos. Jedes Issue beschreibt einen Fehler und einen Test.
2. Stelle den Fehler nach. Untersuche ihn mit `print()` oder mit einem Haltepunkt und der Variablenansicht im Debugger.
3. Korrigiere nur diesen Fehler. Führe den angegebenen Test erneut aus und vergleiche die betroffene Ausgabe mit der Erwartung. Andere Ausgaben können bis zu den nächsten Korrekturen noch abweichen.
4. Führe `git add messdaten.py` aus. Kopiere den Commit-Befehl aus dem Issue und führe danach `git push` aus.
5. Prüfe auf GitHub, ob das Issue geschlossen wurde. `Closes #NUMMER` verknüpft den Commit mit dem Issue. GitHub schließt es, sobald der Commit auf dem Standardbranch `main` ankommt.

Eine Temperaturzahl pro nicht leerer Zeile. Leere Zeilen werden ignoriert. Mittelwert und Maximum erscheinen mit zwei Nachkommastellen. Gezählt werden Werte strikt über 25 °C. Ohne Messwerte erscheint nur `Keine Messwerte vorhanden.`.

| Datei | Anzahl | Mittelwert | Maximum | Über 25 °C |
|---|---:|---:|---:|---:|
| normal.txt | 4 | 25.00 | 30.00 | 1 |
| frost.txt | 3 | -5.00 | -2.00 | 0 |
| einzelwert.txt | 1 | 25.00 | 25.00 | 0 |
| mit_leerzeilen.txt | 3 | 20.00 | 30.00 | 1 |

Teste zum Schluss alle mitgelieferten Dateien einschließlich `leer.txt`.
