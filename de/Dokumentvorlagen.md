English: [[Document Templates|Document-Templates]]

Eine **Dokumentvorlage** ist eine Word- oder PowerPoint-Datei, deren Gestaltung Ihre Dokumente übernehmen: ihre Formatvorlagen, ihr Seitenlayout, ihre Kopf- und Fußzeilen und ihre Logos. Sie fügen die Vorlagen Ihrer Organisation einmal hinzu und wählen eine aus, wann immer Sie eine Antwort nach Word exportieren oder Folien erstellen. **Erfordert AI Studio v26.12.1 oder neuer.**

## Eine Vorlage hinzufügen

1. Öffnen Sie „Einstellungen“ und klicken Sie auf „Dokumentvorlagen konfigurieren“. Der Dialog „Ihre Dokumentvorlagen“ öffnet sich.
2. Klicken Sie auf „Dokumentvorlage hinzufügen“.
3. Geben Sie unter „Name der Dokumentvorlage“ einen Namen mit höchstens 40 Zeichen ein und wählen Sie die „Vorlagendatei“: ein Word-Dokument oder eine Word-Vorlage (`.docx`, `.dotx`) oder eine PowerPoint-Präsentation oder -Vorlage (`.pptx`, `.potx`).
4. Klicken Sie auf „Hinzufügen“.

AI Studio merkt sich, wo die Datei liegt, und kopiert sie nicht. Ersetzt Ihre Organisation die Vorlage am selben Ort, nutzt Ihr nächster Export die neue Fassung. Ist die Datei nicht auffindbar, etwa weil ein Netzlaufwerk fehlt, zeigt die Liste daneben eine Warnung.

Wo immer Sie eine Vorlage auswählen, öffnet „Verwalten Sie Ihre Vorlagen“ diesen Dialog ebenfalls.

## In eine Word-Vorlage exportieren

Word-Vorlagen dienen dem Export einer Antwort im Chat, eines Ergebnisses eines Assistenten und eines Materials im [[BeyondFacts Lab (Prototyp)|Assistent-BeyondFacts-Lab]] sowie den Ergebnisdateien des Assistenten [[Stapelverarbeitung|Assistent-Stapelverarbeitung]].

1. Öffnen Sie das Exportmenü einer Antwort, „KI-Antwort exportieren“, und zeigen Sie auf „Microsoft Word (.docx)“.
2. Wählen Sie eine Ihrer Word-Vorlagen. „Ohne Vorlage exportieren“ lässt stattdessen Pandoc das Dokument schreiben; siehe [[Pandoc und Dateiformate|Pandoc-und-Dateiformate]].
3. Wählen Sie, wo Sie das Dokument speichern. Die Datei der Vorlage selbst kann das Dokument nicht aufnehmen: AI Studio bittet Sie dann, erneut zu exportieren und eine andere Datei zu wählen.
4. Die KI füllt die Vorlage aus, siehe [Eine Word-Vorlage ausfüllen](https://github.com/MindWorkAI/AI-Studio/wiki/Dokumentvorlagen#eine-word-vorlage-ausfüllen). Eine Meldung unten links zeigt, wie weit sie ist. Derweil können Sie in einem anderen Chat oder Assistenten weiterarbeiten, und „Abbrechen“ in der Meldung beendet den Export.

Die Antwort übernimmt die Formatvorlagen der Vorlage:

- Die Überschriften übernehmen die Überschriften-Formatvorlagen der Vorlage. Die oberste Überschriftenebene der Antwort wird zur ersten Ebene der Vorlage, sodass Ihre Kapitel aussehen und nummeriert sind wie in der Vorlage. Nummeriert die Vorlage ihre Überschriften und die Antwort ebenfalls, etwa „1. Einleitung“, entfällt die Nummer der Antwort, sodass keine Überschrift zwei Nummern zeigt.
- Listen und Tabellen übernehmen die Listen- und Tabellenformatvorlagen der Vorlage.
- Linien, die die Antwort zwischen ihre Teile setzt, entfallen, da eine Vorlage ihren Text mit ihren Überschriften gliedert.

Wenn Sie das Dokument öffnen, fragt Word womöglich, ob es seine Felder aktualisieren soll. Wählen Sie „Ja“, damit es das Inhaltsverzeichnis und die anderen Verzeichnisse des Dokuments füllt, etwa ein Abbildungsverzeichnis oder einen Index.

Manche Teile einer Antwort haben in einer Vorlage keine Entsprechung: Formeln bleiben in der Schreibweise von LaTeX, ein Bild wird durch seine Beschreibung ersetzt, und Fußnoten folgen dem Text als Liste. Ohne Vorlage schreibt Pandoc Formeln als Word-Formeln und Fußnoten an den Fuß der Seite.

Ein Export in eine Vorlage braucht weder Pandoc noch Microsoft Word. Ihr Text ohne ihre Bilder muss in den Arbeitsspeicher Ihres Computers passen: Auf einem Computer mit 16 GB Arbeitsspeicher darf eine Vorlage ohne ihre Bilder etwa 136 MB belegen, weit mehr, als übliche Vorlagen belegen. Andernfalls sagt AI Studio Ihnen das, bevor Sie wählen, wo Sie speichern.

## Eine Word-Vorlage ausfüllen

Die KI füllt eine Word-Vorlage so aus, wie Sie es selbst tun würden:

- Sie füllt die Platzhalter der Vorlage, etwa Datum, Empfänger und Betreff eines Briefs: Formularfelder, Inhaltssteuerelemente, Textmarken, Textfelder oder eine Tabellenzelle neben einer Beschriftung.
- Sie setzt die Antwort dort ein, wo die Vorlage Text erwartet, etwa in den Text eines Briefs oder die Kapitel eines Berichts. Alles darum herum bleibt, wie die Vorlage es vorgibt, etwa das Deckblatt, die Abschnitte, die Kopf- und Fußzeilen und die Logos. Ebenso bleiben das Inhaltsverzeichnis und die anderen Verzeichnisse, die Word aus dem Dokument füllt, etwa ein Abbildungsverzeichnis oder ein Index: Sie behalten keine Einträge des Beispieltexts, und Word listet die der Antwort auf, sobald es die Felder aktualisiert.
- Eine Tabelle, deren Zeilen Beispiele zeigen, etwa Einträge mit Hinweisen daneben, füllt sie Zeile für Zeile: Die Zeilen oben, die die Spalten benennen, bleiben, ebenso die Zeilen am Ende, die sie abschließen, etwa eine Summenzeile; die Beispielzeilen entfallen. Die Beschriftungen über den Spalten und die Beispielzeilen zeigen der KI, was in welche Spalte gehört, etwa der Text eines Punkts in die eine und nur Hinweise oder Aufgaben in die andere; den Text übernimmt sie wörtlich. Geben Sie einer solchen Tabelle darum Beschriftungen oder Beispielzeilen, die zeigen, was jede Spalte aufnimmt. Läuft die Seite in Spalten und ist eine solche Tabelle breiter als die breiteste davon, wird ihr Abschnitt einspaltig, damit die Tabelle nicht abgeschnitten wird.
- Sie kann Teile der Antwort weglassen, die nicht ins Dokument gehören, etwa eine Bemerkung an Sie oder einen Wert, den sie schon in einen Platzhalter geschrieben hat. Nach dem Export sagt Ihnen eine Meldung, wie viele Teile sie weggelassen hat und wie bis zu drei davon beginnen, sodass Sie bemerken, wenn etwas fehlt.
- Sie darf Teile der Antwort in die Form bringen, die die Vorlage erwartet, etwa eine Tabelle auf die Platzhalter der Vorlage verteilen oder eine fette Zeile in eine Überschrift umwandeln. Sie ändert nur die Form und behält jede Aussage, jeden Namen, jede Zahl und jedes Datum bei. Alles andere übernimmt sie wörtlich.
- Haben Sie „KI-generierte Inhalte kennzeichnen?“ in den [[Einstellungen]] eingeschaltet, folgt der Hinweis dem letzten Teil der Antwort, vor ihren Fußnoten; in einem Formular, das nur Werte aufnimmt, beendet er das Dokument. Die KI sieht den Hinweis nie, kann ihn also weder verschieben noch weglassen.

Vor dem ersten Export in eine Vorlage, die nicht mit Platzhaltern vorbereitet ist, ermittelt die KI, wofür deren Platzhalter und Teile stehen; das dauert einen Moment länger. AI Studio behält diese Analyse, bis sich die Datei der Vorlage ändert, sodass spätere Exporte schneller gehen. Nach 90 Tagen ohne Export in die Vorlage oder sobald ein Update von AI Studio Vorlagen auf eine neue Weise liest, analysiert der nächste Export sie erneut. Hat die KI eine Vorlage falsch verstanden, klicken Sie in „Ihre Dokumentvorlagen“ daneben auf „Erneut analysieren“, und der nächste Export analysiert sie neu.

Eine Vorlage mit mehr als 400 Absätzen und Tabellen ist für die Analyse zu lang: Die Antwort ersetzt dann ihren Beispieltext, und AI Studio sagt es Ihnen. Ein Platzhalter wie `{{content}}` sagt AI Studio auch ohne Analyse, wohin die Antwort kommt.

Eine Vorlage, die mit Platzhaltern von AI Studio vorbereitet ist, braucht keine Analyse, wenn ein Platzhalter wie `{{content}}` oder die Felder einer Tabellenzeile sagen, wohin die Antwort kommt. Nehmen ihre Platzhalter nur Angaben auf, etwa `{{date}}` oder `{{creator}}`, analysiert die KI den Rest der Vorlage einmal und ersetzt ihren Beispieltext durch die Antwort, während AI Studio die Platzhalter füllt. „Platzhalter prüfen“ neben einer Vorlage zeigt, welche Platzhalter AI Studio ausfüllt und ob die Vorlage die Analyse braucht. Siehe [[Vorlagen-Platzhalter]].

Platzhalter, für die die Antwort keinen Wert liefert, etwa das Aktenzeichen eines Briefs, behalten ihren Beispieltext, gelb markiert, sodass Sie sie in Word schnell finden. Die Markierung erscheint auch im Ausdruck, bis Sie diese Platzhalter bearbeiten. Dasselbe gilt für einen Platzhalter, für den die KI einen Wert gewählt hat, den AI Studio dort nicht schreiben kann; eine Meldung nennt solche Platzhalter nach dem Export.

Kann die KI die Vorlage nicht ausfüllen, etwa weil kein Modell die Antwort sehen darf oder das Modell keine brauchbare Antwort gab, sagt AI Studio Ihnen, warum, und schreibt das Dokument ohne sie: Die Antwort ersetzt den Beispieltext der Vorlage, und hat die erste Seite ein Titelfeld, kommt die Überschrift, mit der die Antwort beginnt, hinein. Platzhalter von AI Studio in einer solchen Vorlage, etwa das Datum in einer Kopfzeile, werden ebenfalls gefüllt. Der Assistent [[Stapelverarbeitung|Assistent-Stapelverarbeitung]] füllt jede seiner Word-Ergebnisdateien genauso aus; die Tabelle zeigt einen Hinweis neben einer Datei, die die KI nicht ausfüllen konnte.

In den [[Einstellungen]] richten zwei Bereiche diese Arbeit ein:

- „KI-Aufgabe: Analyse der Dokumentstruktur“: das Modell, das eine Vorlage analysiert, und das Mindestvertrauen, das es braucht.
- „KI-Aufgabe: Dokumentvorlagen ausfüllen“: Mit „Platzhalter in Word-Vorlagen ausfüllen?“ schalten Sie das Ausfüllen aus oder ein. Mit „Inhalt an die Vorlage anpassen?“ legen Sie fest, ob das Modell Teile der Antwort in die Form der Vorlage bringen darf oder die Antwort wörtlich übernimmt. Außerdem wählen Sie das Modell, das eine Vorlage ausfüllt, das Mindestvertrauen, das es braucht, und mit „Platzhalter, die das Modell nicht ausgefüllt hat“, ob Sie den „Beispieltext gelb markieren“, den „Beispieltext behalten“ oder den „Platzhalter leer lassen“ möchten.

Ohne eigenes Modell verwenden beide Aufgaben das Modell, das im Chat oder Assistenten ausgewählt ist, aus dem Sie exportieren, sonst den Standardanbieter der App. Soll also ein anderes Modell eine Vorlage ausfüllen, wählen Sie es vor dem Export im Chat aus. Das Modell, das eine Vorlage ausfüllt, muss das Mindestvertrauen dreier Stellen erreichen: das von „KI-Aufgabe: Dokumentvorlagen ausfüllen“, das von „KI-Aufgabe: Analyse der Dokumentstruktur“, wenn die KI die Vorlage analysiert hat, denn dann sieht das Ausfüllen Text der Vorlage, und das des Chats oder Assistenten, aus dem Sie exportieren. Ein Modell, das eines davon verfehlt oder das die Regeln Ihres Chats oder Assistenten von der Antwort fernhalten, füllt die Vorlage nie aus.

## PowerPoint-Vorlagen

Der [[Folien-Assistent]] bietet Ihre PowerPoint-Vorlagen unter „PowerPoint-Vorlage“ an. Eine Vorlage, die Sie dort mit einer älteren Version gewählt haben, funktioniert weiter: AI Studio nimmt sie unter dem Namen ihrer Datei in Ihre Dokumentvorlagen auf.

Platzhalter von AI Studio funktionieren auch in PowerPoint-Vorlagen, etwa `{{project.name}}` in einem Textfeld des Folienmasters; siehe [[Vorlagen-Platzhalter]].

## Bearbeiten, löschen und importieren

In „Ihre Dokumentvorlagen“ hat jede Vorlage „Bearbeiten“ und „Löschen“. Löschen entfernt die Vorlage aus der Liste, samt ihrer Analyse, außer eine andere Vorlage nutzt dieselbe Datei; die Datei bleibt, wo sie ist. Mit „Dokumentvorlage importieren“ fügen Sie eine Vorlage hinzu, die Ihnen jemand als Text weitergegeben hat. Ihre Datei muss von Ihrem Computer aus erreichbar sein, zum Beispiel auf einem Netzlaufwerk.

## Vorlagen Ihrer Organisation

Ihre Organisation kann Ihnen Dokumentvorlagen bereitstellen. Sie zeigen ein Gebäude. Sie können sie nutzen und mit „Anzeigen“ ansehen, aber weder ändern noch löschen. Ihre Organisation kann auch eine Vorlage für den Folien-Assistenten und die Stapelverarbeitung vorauswählen, die Sie trotzdem ändern können, oder das Importieren abschalten. Für IT-Abteilungen siehe [Assistants and Templates](https://github.com/MindWorkAI/AI-Studio/wiki/Assistants-and-Templates#document-templates) (Englisch).

## Wie es weitergeht

- [[Vorlagen-Platzhalter]]: Platzhalter wie `{{date}}`, die der KI sagen, was in Ihren Vorlagen wohin gehört.
- [[Pandoc und Dateiformate|Pandoc-und-Dateiformate]]: alle Formate, in die Sie exportieren können.
- [[Folien-Assistent]]: Folien im Design Ihrer PowerPoint-Vorlage.
- [[Stapelverarbeitung|Assistent-Stapelverarbeitung]]: viele Word-Dateien auf einmal in Ihrer Vorlage.
