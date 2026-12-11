English: [[Assistant Grammar and Spelling|Assistant-Grammar-and-Spelling]]

Der Assistent „Grammatik & Rechtschreibung“ prüft einen Text oder ein ganzes Dokument auf Fehler in Grammatik und Rechtschreibung. Bei einem Text zeigt er Ihnen jede Korrektur; ein Dokument behält seine Formatierung, so weit es geht. Er korrigiert nur: Er formuliert den Text nicht um und verbessert nicht seinen Stil.

## Ein Dokument oder ein Text

**Erfordert AI Studio v26.12.1 oder neuer.**

Wenn Sie den Assistenten öffnen, fragt er, was Sie prüfen möchten: „Dokument prüfen“ oder „Text prüfen“. Die Schaltfläche neben dem Zahnradsymbol wechselt jederzeit zwischen beiden; ihr Tooltip sagt, wohin sie führt, „Zur Dokumentenprüfung wechseln“ oder „Zur Textprüfung wechseln“. „Zurücksetzen“ behält Ihre Wahl bei.

In den Optionen legt „Wie soll die Grammatik- und Rechtschreibprüfung starten?“ fest, ob der Assistent Sie jedes Mal fragt, „Jedes Mal fragen“, die Voreinstellung, gleich beginnt, „Immer mit einem Dokument beginnen“ oder „Immer mit einem Text beginnen“, oder mit Ihrer letzten Wahl beginnt, „Mit der letzten Auswahl beginnen“. Der Assistent merkt sich Ihre letzte Wahl, getroffen mit den Karten oder mit der Schaltfläche neben dem Zahnradsymbol, bis Sie AI Studio beenden; nach einem Neustart fragt er wieder.

Wenn Sie zum Assistenten zurückkehren, z. B. aus einem Chat, startet er so, wie diese Optionen es festlegen, und Ihr Dokument oder Ihr Text ist noch da. Arbeitet der Assistent noch oder ist er fertig geworden, während Sie weg waren, zeigt er diese Arbeit sofort.

## So prüfen Sie einen Text

1. Öffnen Sie „Assistenten“ → „Grammatik & Rechtschreibung“ und wählen Sie „Text prüfen“.
2. Fügen Sie den Text in „Ihre Eingabe zur Überprüfung“ ein oder laden Sie ihn mit „Text aus Datei laden“.
3. Wählen Sie die „Sprache“. Mit „Sprache nicht angeben“ nutzt der Assistent die Sprache des Textes. Mit „Andere“ geben Sie unter „Benutzerdefinierte Sprache“ eine beliebige Sprache ein. Wählen Sie eine Sprache, schreibt der Assistent außerdem jeden Teil des Textes, der in einer anderen Sprache verfasst ist, in der gewählten Sprache neu; Namen, Zitate und Code bleiben unverändert. **Erfordert AI Studio v26.12.1 oder neuer.** Ältere Versionen lassen solchen Text unverändert.
4. Wählen Sie einen Anbieter und klicken Sie auf „Korrekturlesen“.

## Das Ergebnis

Der Assistent zeigt zwei Dinge:

- **Einen Vergleich** Ihres Textes mit dem korrigierten: Eingefügter Text, gelöschter Text und verschobene Blöcke sind farbig markiert. Eine Legende erklärt die Farben.
- **Den korrigierten Text** darunter.

„Ergebnis kopieren“ kopiert den korrigierten Text, und „Senden an …“ reicht ihn weiter, zum Beispiel an [[Umformulieren & Verbessern|Assistent-Umformulieren-und-Verbessern]].

## So prüfen Sie ein Dokument

**Erfordert AI Studio v26.12.1 oder neuer.**

1. Öffnen Sie „Assistenten“ → „Grammatik & Rechtschreibung“ und wählen Sie „Dokument prüfen“.
2. Wählen Sie unter „Dokument“ die Datei aus oder ziehen Sie sie auf das Feld: ein Word-Dokument (.docx), eine PowerPoint-Präsentation (.pptx), ein LaTeX-Dokument (.tex), eine Markdown-Datei (.md) oder eine Webseite (.html, .htm).
3. Wählen Sie die „Sprache“ wie für einen Text; eine gewählte Sprache schreibt auch in einem Dokument Teile in einer anderen Sprache neu. Wählen Sie einen Anbieter und klicken Sie auf „Dokument prüfen“.

Der Assistent schickt das Dokument in vielen kleinen Teilen an das Modell und zeigt, wie viele Abschnitte fertig sind. Danach zeigt er unter „Korrigiertes Dokument“, wie viele Abschnitte er korrigiert hat und was in dieser Art von Datei unverändert bleibt. AI Studio fragt gleich, wo die neue Datei gespeichert werden soll; schließen Sie diesen Dialog oder möchten Sie eine weitere Kopie, klicken Sie auf „Korrigiertes Dokument speichern“. Das Original bleibt unverändert; wählen Sie es aus, bittet AI Studio Sie um eine andere Datei.

Ein Dokument bekommt keinen Vergleich. Die Zusammenfassung zählt auch Abschnitte, die unverändert blieben: solche, in denen die [Prüfung auf Prompt Injection](https://github.com/MindWorkAI/AI-Studio/wiki/Datenschutz-und-Sicherheit#schutz-vor-prompt-injection) verdächtige Inhalte gefunden hat, und solche, für die das Modell keine verwertbare Antwort geliefert hat. Hat das Modell in einigen Abschnitten nicht die ganze Formatierung beibehalten, etwa einen Link oder Fettdruck, sagt Ihnen eine Warnung, in wie vielen; ihre Wörter sind trotzdem vollständig.

Was in jeder Art von Datei unverändert bleibt, warum Markdown-Dateien, LaTeX-Dokumente und Webseiten in UTF-8 gespeichert sein müssen und wie groß ein Dokument sein darf, beschreibt der [Assistent „Übersetzung“](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Übersetzung#was-unverändert-bleibt); es gilt hier genauso.

## Optionen

In „Assistent: Optionen für die Grammatik- und Rechtschreibprüfung“ können Sie:

- festlegen, wie der Assistent startet, siehe oben;
- „Optionen für die Grammatik- und Rechtschreibprüfung vorauswählen?“: mit Ihrer bevorzugten Sprache und Ihrem bevorzugten Anbieter beginnen.

## Tipps

- Prüfen Sie den Vergleich, bevor Sie den korrigierten Text verwenden: Modelle korrigieren gelegentlich etwas, das richtig war. Bei einem Word-Dokument zeigt der Dokumentvergleich von Word, was sich geändert hat.
- Um auch den Stil zu verbessern, nutzen Sie [[Umformulieren & Verbessern|Assistent-Umformulieren-und-Verbessern]].

## Wie es weitergeht

- [[Assistenten]]
- [[Umformulieren & Verbessern|Assistent-Umformulieren-und-Verbessern]]
