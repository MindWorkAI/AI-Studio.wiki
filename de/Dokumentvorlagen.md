English: [[Document Templates|Document-Templates]]

Eine **Dokumentvorlage** ist eine Word- oder PowerPoint-Datei, deren Gestaltung Ihre Dokumente übernehmen: ihre Formatvorlagen, ihr Seitenlayout, ihre Kopf- und Fußzeilen und ihre Logos. Sie fügen die Vorlagen Ihrer Organisation einmal hinzu und wählen eine aus, wann immer Sie eine Antwort nach Word exportieren oder Folien erstellen. **Erfordert AI Studio v26.11.2 oder neuer.**

## Eine Vorlage hinzufügen

1. Öffnen Sie „Einstellungen“ und klicken Sie auf „Dokumentvorlagen konfigurieren“. Der Dialog „Ihre Dokumentvorlagen“ öffnet sich.
2. Klicken Sie auf „Dokumentvorlage hinzufügen“.
3. Geben Sie unter „Name der Dokumentvorlage“ einen Namen mit höchstens 40 Zeichen ein und wählen Sie die „Vorlagendatei“: ein Word-Dokument oder eine Word-Vorlage (`.docx`, `.dotx`) oder eine PowerPoint-Präsentation oder -Vorlage (`.pptx`, `.potx`).
4. Klicken Sie auf „Hinzufügen“.

AI Studio merkt sich, wo die Datei liegt, und kopiert sie nicht. Ersetzt Ihre Organisation die Vorlage am selben Ort, nutzt Ihr nächster Export die neue Fassung. Ist die Datei nicht auffindbar, etwa weil ein Netzlaufwerk fehlt, zeigt die Liste daneben eine Warnung.

Wo immer Sie eine Vorlage auswählen, öffnet „Verwalten Sie Ihre Vorlagen“ diesen Dialog ebenfalls.

## In eine Word-Vorlage exportieren

Word-Vorlagen dienen dem Export einer Antwort im Chat, dem Export eines Materials im [[BeyondFacts Lab (Prototyp)|Assistent-BeyondFacts-Lab]] und den Ergebnisdateien des Assistenten [[Stapelverarbeitung|Assistent-Stapelverarbeitung]].

1. Öffnen Sie das Exportmenü einer Antwort, „KI-Antwort exportieren“, und zeigen Sie auf „Microsoft Word (.docx)“.
2. Wählen Sie eine Ihrer Word-Vorlagen. „Ohne Vorlage exportieren“ lässt stattdessen Pandoc das Dokument schreiben; siehe [[Pandoc und Dateiformate|Pandoc-und-Dateiformate]].
3. Wählen Sie, wo Sie das Dokument speichern.

Das Dokument behält das Deckblatt der Vorlage, zusammen mit allem, was ihm bis zum Text folgt, etwa einer Tabelle mit Dokumenteigenschaften oder einem Inhaltsverzeichnis. Die Antwort ersetzt den Beispieltext der Vorlage und übernimmt ihre Formatvorlagen:

- Die Überschriften übernehmen die Überschriften-Formatvorlagen der Vorlage. Die oberste Überschriftenebene der Antwort wird zur ersten Ebene der Vorlage, sodass Ihre Kapitel aussehen und nummeriert sind wie in der Vorlage.
- Hat die erste Seite der Vorlage ein Titelfeld, kommt die Überschrift, mit der die Antwort beginnt, hinein.
- Listen und Tabellen übernehmen die Listen- und Tabellenformatvorlagen der Vorlage.

Wenn Sie das Dokument öffnen, fragt Word womöglich, ob es seine Felder aktualisieren soll. Wählen Sie „Ja“, damit es das Inhaltsverzeichnis füllt.

Manche Teile einer Antwort haben in einer Vorlage keine Entsprechung: Formeln bleiben in der Schreibweise von LaTeX, ein Bild wird durch seine Beschreibung ersetzt, und Fußnoten folgen dem Text als Liste. Ohne Vorlage schreibt Pandoc Formeln als Word-Formeln und Fußnoten an den Fuß der Seite.

Ein Export in eine Vorlage braucht weder Pandoc noch Microsoft Word. Ihr Text ohne ihre Bilder muss in den Arbeitsspeicher Ihres Computers passen: Auf einem Computer mit 16 GB Arbeitsspeicher darf eine Vorlage ohne ihre Bilder etwa 136 MB belegen, weit mehr, als übliche Vorlagen belegen. Andernfalls sagt AI Studio Ihnen das, bevor Sie wählen, wo Sie speichern.

## PowerPoint-Vorlagen

Der [[Folien-Assistent]] bietet Ihre PowerPoint-Vorlagen unter „PowerPoint-Vorlage“ an. Eine Vorlage, die Sie dort mit einer älteren Version gewählt haben, funktioniert weiter: AI Studio nimmt sie unter dem Namen ihrer Datei in Ihre Dokumentvorlagen auf.

## Bearbeiten, löschen und importieren

In „Ihre Dokumentvorlagen“ hat jede Vorlage „Bearbeiten“ und „Löschen“. Löschen entfernt die Vorlage aus der Liste; die Datei bleibt, wo sie ist. Mit „Dokumentvorlage importieren“ fügen Sie eine Vorlage hinzu, die Ihnen jemand als Text weitergegeben hat. Ihre Datei muss von Ihrem Computer aus erreichbar sein, zum Beispiel auf einem Netzlaufwerk.

## Vorlagen Ihrer Organisation

Ihre Organisation kann Ihnen Dokumentvorlagen bereitstellen. Sie zeigen ein Gebäude. Sie können sie nutzen und mit „Anzeigen“ ansehen, aber weder ändern noch löschen. Ihre Organisation kann auch eine Vorlage für den Folien-Assistenten und die Stapelverarbeitung vorauswählen, die Sie trotzdem ändern können, oder das Importieren abschalten. Für IT-Abteilungen siehe [Assistants and Templates](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#document-templates) (Englisch).

## Wie es weitergeht

- [[Pandoc und Dateiformate|Pandoc-und-Dateiformate]]: alle Formate, in die Sie exportieren können.
- [[Folien-Assistent]]: Folien im Design Ihrer PowerPoint-Vorlage.
- [[Stapelverarbeitung|Assistent-Stapelverarbeitung]]: viele Word-Dateien auf einmal in Ihrer Vorlage.
