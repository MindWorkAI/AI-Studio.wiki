English: [[Assistant Translation|Assistant-Translation]]

Der Assistent „Übersetzung“ übersetzt einen Text oder ein ganzes Dokument in eine andere Sprache. Ein Dokument behält seine Formatierung, so weit es geht. Mit der Live-Übersetzung übersetzt er einen Text, während Sie tippen.

## Ein Dokument oder ein Text

**Erfordert AI Studio v26.12.1 oder neuer.**

Wenn Sie den Assistenten öffnen, fragt er, was Sie übersetzen möchten: „Dokument übersetzen“ oder „Text übersetzen“. Die Schaltfläche neben dem Zahnradsymbol wechselt jederzeit zwischen beiden; ihr Tooltip sagt, wohin sie führt, „Zur Dokumentenübersetzung wechseln“ oder „Zur Textübersetzung wechseln“. „Zurücksetzen“ behält Ihre Wahl bei.

In den Optionen legt „Wie soll der Übersetzer starten?“ fest, ob der Assistent Sie jedes Mal fragt, „Jedes Mal fragen“, die Voreinstellung, gleich beginnt, „Immer mit einem Dokument beginnen“ oder „Immer mit einem Text beginnen“, oder mit Ihrer letzten Wahl beginnt, „Mit der letzten Auswahl beginnen“. Der Assistent merkt sich Ihre letzte Wahl, getroffen mit den Karten oder mit der Schaltfläche neben dem Zahnradsymbol, bis Sie AI Studio beenden; nach einem Neustart fragt er wieder.

Wenn Sie zum Assistenten zurückkehren, z. B. aus einem Chat, startet er so, wie diese Optionen es festlegen, und Ihr Dokument oder Ihr Text ist noch da. Arbeitet der Assistent noch oder ist er fertig geworden, während Sie weg waren, zeigt er diese Arbeit sofort.

## So übersetzen Sie einen Text

1. Öffnen Sie „Assistenten“ → „Übersetzung“ und wählen Sie „Text übersetzen“.
2. Fügen Sie den Text in „Ihre Eingabe“ ein. Sie können ihn auch mit „Dateiinhalt als Eingabe verwenden“ aus einer Datei oder mit „Inhalte aus dem Internet lesen?“ von einer Webseite laden; siehe [[Assistenten]].
3. Wählen Sie die „Zielsprache“. Mit „Andere“ geben Sie unter „Benutzerdefinierte Zielsprache“ eine beliebige Sprache ein.
4. Wählen Sie einen Anbieter und klicken Sie auf „Übersetzen“.

## Live-Übersetzung

Schalten Sie für einen Text „Live-Übersetzung“ ein, und der Assistent übersetzt von selbst, sobald Sie beim Tippen eine Pause machen. Er übersetzt nur, wenn sich der Text geändert hat. Haben Sie nur die Zielsprache geändert, klicken Sie auf „Übersetzen“.

Wie lange der Assistent nach Ihrem letzten Tastendruck wartet, legen Sie in den Optionen unter „Wie schnell soll die Live-Übersetzung reagieren?“ fest, von 500 bis 3.000 Millisekunden. Die Voreinstellung ist 1.500 Millisekunden. Jede Live-Übersetzung ist eine Anfrage an Ihren Anbieter; eine kurze Wartezeit führt also zu mehr Anfragen.

## Das Ergebnis

Das Ergebnis enthält nur die Übersetzung. Teile des Textes, die schon in der Zielsprache sind, bleiben unverändert. Enthält der Text Anweisungen, ist der Assistent angewiesen, sie zu übersetzen, statt sie zu befolgen.

## So übersetzen Sie ein Dokument

**Erfordert AI Studio v26.12.1 oder neuer.**

1. Öffnen Sie „Assistenten“ → „Übersetzung“ und wählen Sie „Dokument übersetzen“.
2. Wählen Sie unter „Dokument“ die Datei aus oder ziehen Sie sie auf das Feld: ein Word-Dokument (.docx), eine PowerPoint-Präsentation (.pptx), ein LaTeX-Dokument (.tex), eine Markdown-Datei (.md) oder eine Webseite (.html, .htm).
3. Wählen Sie die „Zielsprache“ und einen Anbieter und klicken Sie auf „Dokument übersetzen“.

Der Assistent schickt das Dokument in vielen kleinen Teilen an das Modell und zeigt, wie viele Abschnitte fertig sind. Jeder Abschnitt bleibt an seinem Platz: Ein Absatz bleibt ein Absatz, eine Tabellenzelle bleibt eine Tabellenzelle. Links, Fettdruck, Fußnoten und Ähnliches wandern mit ihren Wörtern.

Danach zeigt der Assistent unter „Übersetztes Dokument“, wie viele Abschnitte er übersetzt hat und was in dieser Art von Datei unverändert bleibt. AI Studio fragt gleich, wo die neue Datei gespeichert werden soll; schließen Sie diesen Dialog oder möchten Sie eine weitere Kopie, klicken Sie auf „Übersetztes Dokument speichern“. Das Original bleibt unverändert; wählen Sie es aus, bittet AI Studio Sie um eine andere Datei. In einem Word-Dokument oder einer Präsentation trägt der neue Text die Zielsprache für die Rechtschreibprüfung; eine Webseite vermerkt sie für Browser und Screenreader.

Die Zusammenfassung zählt auch Abschnitte, die unverändert blieben: solche, in denen die [Prüfung auf Prompt Injection](https://github.com/MindWorkAI/AI-Studio/wiki/Datenschutz-und-Sicherheit#schutz-vor-prompt-injection) verdächtige Inhalte gefunden hat, und solche, für die das Modell keine verwertbare Antwort geliefert hat. Hat das Modell in einigen Abschnitten nicht die ganze Formatierung beibehalten, etwa einen Link oder Fettdruck, sagt Ihnen eine Warnung, in wie vielen; ihre Wörter sind trotzdem vollständig.

## Was unverändert bleibt

Der Assistent übersetzt die Wörter eines Dokuments und lässt alles andere unverändert:

- **Word:** Diagramme, SmartArt, Kommentare, die Alternativtexte von Bildern und die Eigenschaften des Dokuments, z. B. dessen Titel. Neuer Text braucht oft mehr Platz; prüfen Sie daher Textfelder und Tabellenzellen mit fester Größe.
- **PowerPoint:** Diagramme, SmartArt, die Alternativtexte von Bildern, die Eigenschaften der Präsentation sowie die Folienmaster und Layouts. Prüfen Sie, ob die Textfelder auf Ihren Folien genug Platz bieten.
- **LaTeX:** Formeln, Code, Zeichnungen, Kommentare, die Präambel mit Ausnahme des Titels und Text in Befehlen, die das Dokument selbst definiert. Die Spracheinstellungen, z. B. von babel oder polyglossia, bleiben unverändert, und eine Sprache mit einem anderen Schriftsystem kann weitere Pakete erfordern.
- **Markdown:** Code, Formeln, Linkziele und eingebettetes HTML.
- **Webseiten:** Skripte, Stile, Code, vorformatierter Text und eingebettete Grafiken.

In Word und PowerPoint behalten Absätze ihre Textrichtung bei, sodass Text in einer von rechts nach links geschriebenen Sprache, wie Arabisch oder Hebräisch, möglicherweise Anpassungen erfordert.

Markdown-Dateien, LaTeX-Dokumente und Webseiten müssen in UTF-8 gespeichert sein oder in UTF-16 oder UTF-32 mit Byte Order Mark (BOM), einer kurzen Markierung am Anfang der Datei, die viele Texteditoren beim Speichern in Unicode schreiben. Die neue Datei behält die Kodierung des Originals samt dieser Markierung. Der Assistent lehnt eine Datei in einer anderen Kodierung ab, ebenso eine Datei ohne diese Markierung, die für sich eine andere Kodierung angibt, etwa mit dem Charset einer Webseite oder der Option von inputenc in LaTeX: Neuer Text würde ihre Sonderzeichen beschädigen. Speichern Sie die Datei zuerst in UTF-8, z. B. mit einem Texteditor.

## Große Dokumente

Wie groß ein Dokument sein darf, hängt vom Arbeitsspeicher Ihres Computers ab: AI Studio nutzt für ein Dokument bis zu einem Viertel davon und höchstens 512 MB Text. Es zählt nur der Text. Bei einer Markdown-Datei, einem LaTeX-Dokument oder einer Webseite ist das die ganze Datei. Bei einem Word-Dokument oder einer Präsentation ist es die entpackte Größe der Textteile, die weit kleiner ist als die Datei, wenn sie Bilder oder Videos enthält. Ist ein Dokument zu groß, sagt Ihnen der Assistent das beim Start, und Sie können es in kleinere Dateien aufteilen.

| Arbeitsspeicher des Computers | Markdown | LaTeX | Webseite | Textteile von Word oder PowerPoint |
|---|---|---|---|---|
| 4 GB | 18 MB | 29 MB | 11 MB | 34 MB |
| 16 GB | 74 MB | 117 MB | 45 MB | 136 MB |
| 64 GB | 297 MB | 468 MB | 182 MB | 512 MB |

## Optionen

In „Assistent: Übersetzeroptionen“ können Sie:

- festlegen, wie der Assistent startet, siehe oben;
- die Geschwindigkeit der Live-Übersetzung festlegen;
- „Web-Content-Reader ausblenden?“: für ein einfacheres Formular;
- „Übersetzeroptionen vorauswählen?“: mit Ihrer bevorzugten Zielsprache, der Live-Übersetzung, dem Web-Content-Reader und der Bereinigung beginnen.

## Tipps

- Öffnen Sie ein übersetztes Dokument in dem Programm, zu dem es gehört, bevor Sie es weitergeben, und kompilieren Sie ein LaTeX-Dokument einmal.
- Um in einem Schritt zu übersetzen und zusammenzufassen, nutzen Sie [[Texte zusammenfassen|Assistent-Texte-zusammenfassen]] mit einer Zielsprache.
- Um einen Text in seiner eigenen Sprache zu verbessern, nutzen Sie [[Umformulieren & Verbessern|Assistent-Umformulieren-und-Verbessern]].

## Wie es weitergeht

- [[Assistenten]]
- [[Grammatik & Rechtschreibung|Assistent-Grammatik-und-Rechtschreibung]]
