English: [[Assistant Log Viewer|Assistant-Log-Viewer]]

Die **Protokollanzeige** zeigt die Protokolldateien von AI Studio, nur lesend, mit Filtern und einer Suche. Sie hilft, wenn Sie die Ursache eines Problems suchen oder eines melden. Sie nutzt kein KI-Modell; nichts verlässt also Ihr Gerät.

## So nutzen Sie sie

Öffnen Sie **Assistenten** → **Protokollanzeige** oder **Information** → **Protokolldateien** → **Protokollanzeige öffnen**. Wählen Sie unter **Protokolldatei auswählen**:

- **Nutzungsprotokoll**: alles, seit AI Studio fertig gestartet ist. Die Datei heißt `events.log` und liegt im Ordner `data` von AI Studio.
- **Startprotokoll**: den Start von AI Studio. Die Datei heißt `.AI Studio Events.log` und liegt in Ihrem persönlichen Ordner; unter Windows fehlt der Punkt am Anfang.

Beide Dateien enthalten die Ereignisse der App und ihrer Laufzeitumgebung. Der Pfad der geöffneten Datei steht unter den Bedienelementen.

## Bedienelemente

- **Automatisch aktualisieren** liest die Datei alle 5 Sekunden neu. Ohne das liest **Aktualisieren** sie einmal.
- **Max. Zeilen**: wie viele der neuesten Zeilen geladen werden, standardmäßig 5.000.
- **Im Ordner öffnen** öffnet den Ordner der Datei in Ihrem Dateimanager.
- **Protokollierungsstufe**, **Logger** und **Quellendetails** zeigen nur bestimmte Zeilen, zum Beispiel nur Fehler und Warnungen.
- **Zeitstempel anzeigen** blendet die Uhrzeit jeder Zeile ein oder aus.
- **Suchen** sucht nach Wörtern und hebt sie hervor; eine Zeile passt, wenn sie eines davon enthält. Mit **Nur filtern** sehen Sie nur die passenden Zeilen, ohne alle Zeilen mit hervorgehobenen Treffern.
- **Löschen** leert die Suche und die Filter.

## Tipps

- Um ein Problem zu melden, filtern Sie nach den Fehlern um den Zeitpunkt herum und kopieren diese Zeilen: Markieren Sie sie mit der Maus; die Zeilennummern werden nicht mitkopiert.
- Die Suche sieht nur, was angezeigt wird. Sind die Zeitstempel ausgeblendet, durchsucht sie sie nicht.
- Sehen Sie die Zeilen durch, bevor Sie sie weitergeben. Protokolle können Dateipfade und andere Einzelheiten Ihrer Arbeit enthalten.

## Wie es weitergeht

- [[Assistenten]]
- [[Fehlerbehebung]]
