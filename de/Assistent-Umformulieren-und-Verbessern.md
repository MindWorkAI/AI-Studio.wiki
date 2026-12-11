English: [[Assistant Rewrite and Improve|Assistant-Rewrite-and-Improve]]

Der Assistent „Umformulieren & Verbessern“ formuliert einen Text oder ein ganzes Dokument in einem Stil Ihrer Wahl um und verbessert ihn, auch in Rechtschreibung und Grammatik. Er fügt keine Informationen hinzu und gibt nur den verbesserten Text zurück. Ein Dokument behält seine Formatierung, so weit es geht.

## Ein Dokument oder ein Text

**Erfordert AI Studio v26.12.1 oder neuer.**

Wenn Sie den Assistenten öffnen, fragt er, was Sie verbessern möchten: „Dokument verbessern“ oder „Text verbessern“. Die Schaltfläche neben dem Zahnradsymbol wechselt jederzeit zwischen beiden; ihr Tooltip sagt, wohin sie führt, „Zur Dokumentenverbesserung wechseln“ oder „Zur Textverbesserung wechseln“. „Zurücksetzen“ behält Ihre Wahl bei.

In den Optionen legt „Wie soll ‚Text umformulieren & verbessern‘ starten?“ fest, ob der Assistent Sie jedes Mal fragt, „Jedes Mal fragen“, die Voreinstellung, gleich beginnt, „Immer mit einem Dokument beginnen“ oder „Immer mit einem Text beginnen“, oder mit Ihrer letzten Wahl beginnt, „Mit der letzten Auswahl beginnen“. Der Assistent merkt sich Ihre letzte Wahl, getroffen mit den Karten oder mit der Schaltfläche neben dem Zahnradsymbol, bis Sie AI Studio beenden; nach einem Neustart fragt er wieder.

Wenn Sie zum Assistenten zurückkehren, z. B. aus einem Chat, startet er so, wie diese Optionen es festlegen, und Ihr Dokument oder Ihr Text ist noch da. Arbeitet der Assistent noch oder ist er fertig geworden, während Sie weg waren, zeigt er diese Arbeit sofort.

## So verbessern Sie einen Text

1. Öffnen Sie „Assistenten“ → „Umformulieren & Verbessern“ und wählen Sie „Text verbessern“.
2. Fügen Sie den Text in „Ihr Text, der verbessert werden soll“ ein oder laden Sie ihn mit „Text aus Datei laden“.
3. Wählen Sie die Optionen, die Sie brauchen:
   - „Sprache“: die Sprache, deren Regeln der Assistent folgt. Sie übersetzt den Text nicht. Mit „Sprache nicht angeben“ nutzt der Assistent die Sprache des Textes.
   - „Schreibstil“: zum Beispiel „Geschäftlich (geschäftliche E-Mails, Berichte, Präsentationen)“, „Wissenschaftlich (wissenschaftliche Arbeiten, Forschungsberichte)“ oder „Technisch (Handbücher, Dokumentation)“. „Nicht angegeben“ behält den Stil Ihres Textes bei. „Änderungsprotokoll (Versionshinweise, Versionsverlauf)“ macht aus dem Text eine Liste von Änderungen in der Vergangenheitsform.
   - „Satzstruktur“: „Aktiv“ oder „Passiv“.
4. Wählen Sie einen Anbieter und klicken Sie auf „Verbessern Sie Ihren Text“.

## Das Ergebnis

Wie der Assistent [[Grammatik & Rechtschreibung|Assistent-Grammatik-und-Rechtschreibung]] zeigt er einen Vergleich Ihres Textes mit dem neuen, mit farbig markiertem eingefügtem, gelöschtem und verschobenem Text, und darunter den verbesserten Text. Braucht der Text keine Änderungen, kommt er unverändert zurück.

## So verbessern Sie ein Dokument

**Erfordert AI Studio v26.12.1 oder neuer.**

1. Öffnen Sie „Assistenten“ → „Umformulieren & Verbessern“ und wählen Sie „Dokument verbessern“.
2. Wählen Sie unter „Dokument“ die Datei aus oder ziehen Sie sie auf das Feld: ein Word-Dokument (.docx), eine PowerPoint-Präsentation (.pptx), ein LaTeX-Dokument (.tex), eine Markdown-Datei (.md) oder eine Webseite (.html, .htm).
3. Wählen Sie „Sprache“, „Schreibstil“ und „Satzstruktur“ wie für einen Text. Wählen Sie einen Anbieter und klicken Sie auf „Dokument verbessern“.

Der Assistent verbessert das Dokument Absatz für Absatz: Jeder Satz bleibt in seinem Absatz, Überschriften bleiben kurz, und die Struktur des Dokuments bleibt unverändert. Er zeigt, wie viele Abschnitte fertig sind, und danach unter „Verbessertes Dokument“, wie viele Abschnitte er verbessert hat und was in dieser Art von Datei unverändert bleibt. AI Studio fragt gleich, wo die neue Datei gespeichert werden soll; schließen Sie diesen Dialog oder möchten Sie eine weitere Kopie, klicken Sie auf „Verbessertes Dokument speichern“. Das Original bleibt unverändert; wählen Sie es aus, bittet AI Studio Sie um eine andere Datei.

Ein Dokument bekommt keinen Vergleich. Die Zusammenfassung zählt auch Abschnitte, die unverändert blieben: solche, in denen die [Prüfung auf Prompt Injection](https://github.com/MindWorkAI/AI-Studio/wiki/Datenschutz-und-Sicherheit#schutz-vor-prompt-injection) verdächtige Inhalte gefunden hat, und solche, für die das Modell keine verwertbare Antwort geliefert hat. Hat das Modell in einigen Abschnitten nicht die ganze Formatierung beibehalten, etwa einen Link oder Fettdruck, sagt Ihnen eine Warnung, in wie vielen; ihre Wörter sind trotzdem vollständig.

Was in jeder Art von Datei unverändert bleibt, warum Markdown-Dateien, LaTeX-Dokumente und Webseiten in UTF-8 gespeichert sein müssen und wie groß ein Dokument sein darf, beschreibt der [Assistent „Übersetzung“](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Übersetzung#was-unverändert-bleibt); es gilt hier genauso.

## Optionen

In „Assistent: Optionen für ‚Text umformulieren & verbessern‘“ können Sie:

- festlegen, wie der Assistent startet, siehe oben;
- „Optionen für ‚Text umformulieren & verbessern‘ vorauswählen?“: mit Ihrer bevorzugten Sprache, Ihrem Schreibstil, Ihrer Satzstruktur und Ihrem Anbieter beginnen.

## Tipps

- Wie gut der Assistent umformuliert, hängt vom Modell ab. Vergleichen Sie einige Modelle für Ihre Art von Texten.
- Um nur Fehler zu beheben und die Formulierungen stehen zu lassen, nutzen Sie [[Grammatik & Rechtschreibung|Assistent-Grammatik-und-Rechtschreibung]].

## Wie es weitergeht

- [[Assistenten]]
- [[Synonyme|Assistent-Synonyme]]
