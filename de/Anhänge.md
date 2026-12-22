English: [[Attachments]]

Sie können der KI Dateien zum Arbeiten geben: Dokumente, Tabellen, Bilder und Aufnahmen. AI Studio liest die Dateien auf Ihrem Computer und sendet ihren Inhalt mit Ihrer Nachricht. Welche Formate funktionieren, steht unter [[Pandoc und Dateiformate|Pandoc-und-Dateiformate]].

## Dateien im Chat anhängen

- Klicken Sie auf die Büroklammer, „Klicken Sie hier, um Dateien anzuhängen.“, und wählen Sie eine oder mehrere Dateien.
- Oder ziehen Sie die Dateien irgendwo auf die Chat-Seite. Während Sie ziehen, zeigt AI Studio „Dateien hier ablegen, um sie anzuhängen.“

Sind Dateien angehängt, zeigt die Büroklammer ihre Anzahl. Ein Klick auf die Zahl öffnet „Ihre angehängten Dateien“:

- „Vorschau dessen, was wir an die KI senden.“ zeigt den Text, den AI Studio aus einer Datei gelesen hat. Bei großen Dateien zeigt die Vorschau nur den Anfang; die KI erhält trotzdem die ganze Datei.
- „Diesen Anhang entfernen.“ entfernt eine Datei.
- Dateien, die seit dem Anhängen gelöscht, umbenannt oder verschoben wurden, sind durchgestrichen.
- Dateien aus Ihren eigenen Ordnern stehen unter ihrem Ordner. Dateien, die AI Studio für Sie aufbewahrt, stehen dagegen nach Ihren Ordnern unter einem Namen: „Mit Ihrem Chat gespeicherte Transkripte“, „Mit Ihrem Chat gespeicherte Dokumente aus dem Web“ und „Temporärer Ordner von AI Studio“ für die Dateien eines Chats, der noch nicht gespeichert ist. Ein Transkript nennt die Audio- oder Videodatei, aus der es stammt: „AI Studio hat dieses Transkript aus … erstellt.“ **Erfordert AI Studio v26.12.1 oder neuer.**

Sie können auch weitere Dateien in dieses Fenster ziehen.

## Wie Anhänge zur KI gelangen

- Anhänge gehören zu der Nachricht, die Sie als Nächstes senden. Danach ist das Eingabefeld wieder leer.
- Die KI erhält den Text jeder Datei, zusammen mit ihrem Namen und ihrem Pfad auf Ihrem Computer.
- **Erfordert AI Studio v26.12.1 oder neuer:** Eine Datei, die AI Studio für Sie aufbewahrt, etwa ein Transkript oder ein Dokument, das die KI aus dem Web geladen hat, erreicht die KI nur mit ihrem Namen, denn ihr Pfad würde nichts verraten als den Namen Ihres Benutzerkontos. Bei einem Transkript erfährt die KI zusätzlich den Namen der Audio- oder Videodatei, aus der es stammt.
- Bilder erreichen die KI als Bilder, sofern das Modell sie annimmt.
- Jede Anfrage enthält das ganze Gespräch, also geht der Inhalt früherer Anhänge mit jeder späteren Nachricht erneut mit. Viele oder große Dateien machen den Chat darum langsamer und teurer. Der [Token-Zähler](https://github.com/MindWorkAI/AI-Studio/wiki/Den-Chat-nutzen#der-token-zähler) zeigt, wie viel der Chat verbraucht.

Eine gesendete Nachricht zeigt in ihrer Kopfzeile „Anzahl der Anhänge“. Ein Klick darauf zeigt die Dateien dieser Nachricht.

Der Knopf neben der Büroklammer, „Alle an diesen Chat angehängten Dateien anzeigen“, öffnet die Dateien aller gesendeten Nachrichten in einer Liste, nach Ordnern sortiert; Dateien, die Sie noch nicht gesendet haben, zeigt weiterhin die Büroklammer. Haben Sie eine Datei in mehreren Versionen gesendet, zeigt die Liste jede davon mit „Version vom …“, dem Zeitpunkt, zu dem die Datei gespeichert wurde, die neueste zuerst. „Vorschau dessen, was wir an die KI senden.“ zeigt den Text, den die KI aus einer Datei erhalten hat; bei einer inzwischen verschobenen oder gelöschten Datei leistet „Den Text anzeigen, den die KI aus dieser Datei erhalten hat.“ dasselbe. Aus dieser Liste können Sie keine Dateien entfernen. **Erfordert AI Studio v26.11.1 oder neuer.**

## Dateien, die sich später ändern

AI Studio liest ein Dokument einmal, wenn Sie es zum ersten Mal senden, und behält den Text. Spätere Nachrichten tragen diesen Text, auch wenn Sie die Datei inzwischen ändern, verschieben oder löschen.

Um den neuen Inhalt einer geänderten Datei zu senden, hängen Sie sie erneut an. Oder schalten Sie in den „Chat-Optionen“ „Geänderte Anhänge erneut einlesen?“ ein: AI Studio liest eine geänderte Datei dann erneut und sendet ihren neuen Inhalt mit Ihrer nächsten Nachricht.

## Audio und Video

Mit einem Anbieter für Transkriptionen können Sie Aufnahmen, Audio- und Videodateien anhängen. AI Studio fragt zuerst, in „Mediendateien transkribieren“, denn es lädt die Tonspur zu Ihrem Anbieter für Transkriptionen hoch. Während die Transkription läuft, zeigt eine Statuszeile den Fortschritt, und „Medientranskription stoppen“ bricht sie ab. Danach ist das Transkript anstelle der Datei angehängt.

Ohne Anbieter für Transkriptionen weist AI Studio darauf hin, dass Mediendateien einen solchen Anbieter brauchen. Siehe [[Anbieter und Modelle|Anbieter-und-Modelle]].

## Schutz vor versteckten Anweisungen

Dateien von anderen können versteckte Anweisungen enthalten, die die KI zu etwas bringen sollen, worum Sie nicht gebeten haben. AI Studio prüft angehängten Text und entfernt solche Anweisungen, bevor die KI sie sieht. Es sagt Ihnen dann Bescheid, zum Beispiel: „AI Studio hat verdächtige Anweisungen aus ‚…‘ entfernt, bevor es verwendet wurde.“

Ob Sie die Einzelheiten sehen, legen Sie unter „Einstellungen“ → „App-Einstellungen“ → „Details anzeigen, wenn verdächtige Inhalte entfernt wurden?“ fest.

Bilder kann AI Studio nicht prüfen: Eine Anweisung, die in einem Bild steht, erreicht die KI. Hängen Sie nur Bilder an, deren Herkunft Sie vertrauen.

## Anhänge in Assistenten

Mehrere Assistenten nehmen Dateien an, zum Beispiel [[Programmieren|Assistent-Programmieren]], [[Meine Aufgaben|Assistent-Meine-Aufgaben]], [[SWOT-Analyse|Assistent-SWOT-Analyse]], [[Dokumentenanalyse|Assistent-Dokumentenanalyse]], der [[Folien-Assistent]] und der [[Assistent für visuelle Briefings|Assistent-Visuelle-Briefings]]. Sie zeigen einen markierten Bereich: Legen Sie Dateien dort ab oder klicken Sie auf „Datei hinzufügen“. „Dateiliste löschen“ entfernt alle Dateien. Assistenten lesen ihre Dateien bei jedem Durchlauf neu.

Andere Assistenten, etwa „Übersetzung“, laden eine Datei stattdessen in ihr Textfeld.

## Wie es weitergeht

- [[Den Chat nutzen|Den-Chat-nutzen]]
- [[Pandoc und Dateiformate|Pandoc-und-Dateiformate]]
