English: [[Using the Chat|Using-the-Chat]]

Im Chat unterhalten Sie sich mit dem KI-Modell Ihrer Wahl. Diese Seite erklärt die Chat-Seite, das Senden von Nachrichten, die Arbeit mit den Antworten und die Optionen des Chats.

## Die Chat-Seite

- **Der Titel** zeigt, wohin der Chat gehört: „Chat im Arbeitsbereich“ mit dem Namen des Arbeitsbereichs oder „Selbstlöschender Chat“ für einen Chat außerhalb der Arbeitsbereiche.
- **Die Anbieterauswahl** unter dem Titel legt fest, welches Modell antwortet. Sie können sie zwischen zwei Nachrichten wechseln.
- **Das Eingabefeld** nennt in seiner Beschriftung den Anbieter, den Sie nutzen. Darunter zeigt ein Zähler, wie viele Token der Chat verbraucht.
- **Die Werkzeugleiste** unter dem Eingabefeld enthält die Knöpfe für neue Chats, Vorlagen, Anhänge, Formatierung, den System-Prompt, Profile, Werkzeuge und Datenquellen.

Am rechten Ende der Werkzeugleiste erinnert AI Studio Sie: „LLMs können Fehler machen. Überprüfen Sie wichtige Informationen.“

## Schreiben und senden

Tippen Sie Ihre Nachricht und drücken Sie die Eingabetaste, oder klicken Sie auf den Pfeil am Ende des Eingabefelds. Umschalt+Eingabe beginnt eine neue Zeile. Das können Sie in den „Chat-Optionen“ unter „Tastenkombination zum Senden der Eingabe“ ändern:

- „Die Enter- bzw. Eingabetaste sendet die Eingabe“: die Voreinstellung.
- „Mit gedrückter Modifikatortaste (z. B. Alt oder Strg) + Enter- bzw. Eingabetaste wird die Eingabe gesendet“: Die Eingabetaste allein beginnt eine neue Zeile; Umschalt, Strg, Alt oder Cmd zusammen mit der Eingabetaste sendet.
- „Keine Taste sendet die Eingabe; Sie müssen auf die Schaltfläche klicken, um zu senden“: Nur der Pfeil sendet.

Die Knöpfe „Fett“, „Kursiv“, „Überschrift“, „Aufzählungszeichen“ und „Code“ formatieren den markierten Text in Markdown.

Um Dateien anzuhängen, klicken Sie auf die Büroklammer oder legen die Dateien irgendwo auf der Chat-Seite ab. Siehe [[Anhänge]].

## Während die KI antwortet

Die Antwort erscheint, während das Modell sie schreibt. Solange können Sie weder die Eingabe noch den Anbieter, das Profil, die Werkzeuge oder die Datenquellen ändern; Ihre Auswahl gilt ab der nächsten Nachricht wieder.

- „Generierung stoppen“ beendet die Antwort vorzeitig. Was schon geschrieben ist, bleibt.
- Sie können in der Zwischenzeit einen anderen Chat oder eine andere Seite öffnen. Die Antwort wird weitergeschrieben, und das Symbol „Chat“ in der Navigationsleiste ändert dabei seine Farbe.

Nutzt das Modell Werkzeuge, zeigt ein Kasten „Verwendetes Werkzeug:“ und den Namen des Werkzeugs.

Bevor die Antwort erscheint, sagt Ihnen AI Studio, was gerade geschieht: „Prompt wird verarbeitet …“, bis das Modell zu antworten beginnt, und „Das Modell denkt nach …“, solange es überlegt, bevor es die Antwort schreibt. **Erfordert AI Studio v26.12.1 oder neuer.**

## Der Token-Zähler

Der Zähler unter dem Eingabefeld zeigt, wie viele Token der Chat verbraucht, zum Beispiel „ca. 12.000 von 128.000 Token“, einschließlich Ihrer aktuellen Nachricht und des Anteils der Werkzeuge. Er färbt sich orange, wenn der Chat 80 Prozent dessen verbraucht, was das Modell verarbeiten kann, und rot, wenn er alles verbraucht oder mehr Bilder enthält, als das Modell annimmt. Lange Chats werden dann langsam, teuer oder scheitern; beginnen Sie einen neuen Chat oder entfernen Sie Nachrichten, die Sie nicht mehr brauchen.

„ca.“ bedeutet, dass AI Studio die Zahl schätzt. Es zählt mit einem eigenen Tokenizer, der bei Fließtext um einige Prozent von dem des Modells abweicht, bei Code auch stärker. Sobald der Anbieter meldet, wie viele Token der Chat verbraucht hat, meist mit der ersten Antwort, ist die Zahl exakt, und „ca.“ verschwindet. Es erscheint wieder, wenn Sie eine Nachricht löschen oder zu einem anderen Modell wechseln, und bleibt bei Anbietern stehen, die nichts melden. Der Anteil der Nachricht, die Sie gerade schreiben („plus ca. … für Ihre Nachricht“), und, solange Werkzeuge arbeiten, deren Anteil („davon ca. … aus Werkzeugen“) bleiben immer Schätzungen. Ist die Vorschaufunktion für Datenquellen eingeschaltet, macht eine Tokenizer-Datei für das Modell in den [Experten-Einstellungen](https://github.com/MindWorkAI/AI-Studio/wiki/Anbieter-und-Modelle#experten-einstellungen) des Anbieters die Zahl von Anfang an exakt.

**Erfordert AI Studio v26.12.1 oder neuer.** Sobald der Chat mit Ihrer Nachricht 95 Prozent des Kontextfensters oder mehr belegen würde, fragt AI Studio vor dem Senden nach, außer Sie haben in den [Einstellungen zum Komprimieren](https://github.com/MindWorkAI/AI-Studio/wiki/Den-Chat-nutzen#einstellungen-zum-komprimieren) etwas anderes gewählt: „Dieser Chat füllt das Kontextfenster des Modells fast aus“ oder, wenn er gar nicht mehr hineinpasst, „Dieser Chat ist zu lang für das Modell“.

- „Trotzdem senden“ sendet Ihre Nachricht unverändert. Die Antwort kann abbrechen, oder der Anbieter lehnt Ihre Nachricht ab oder lässt einen Teil des Gesprächs weg.
- „Chat komprimieren“ komprimiert den Chat, siehe [Einen Chat komprimieren](https://github.com/MindWorkAI/AI-Studio/wiki/Den-Chat-nutzen#einen-chat-komprimieren). Der neue Chat übernimmt Ihre Nachricht in sein Eingabefeld, sodass Sie sie dort senden können. Der Dialog bietet das nur an, wenn das Komprimieren genug Platz für Ihre Nachricht schafft. Andernfalls nennt er den Grund, etwa weil schon Ihre Nachricht allein das Fenster fast füllt oder weil der neue Chat eine große Datei Ihrer letzten Nachricht behalten würde.
- „Abbrechen“ lässt Ihre Nachricht im Eingabefeld stehen.

Das Zahnrad oben im Hinweis, „Einstellungen zum Komprimieren von Chats“, öffnet diese Einstellungen. Dort legen Sie fest, was AI Studio in solchen Fällen künftig tut, etwa automatisch komprimieren.

Der Hinweis braucht das Kontextfenster des Modells. AI Studio kennt die Fenster gängiger Modelle und liest sie aus der Liste der Modelle vieler Dienste, siehe [Experten-Einstellungen](https://github.com/MindWorkAI/AI-Studio/wiki/Anbieter-und-Modelle#experten-einstellungen). Kennt es keines, etwa bei einem Modell auf Ihrem eigenen Server, der kein Fenster nennt, tragen Sie es unter „Modellbeschränkungen überschreiben“ in den Einstellungen des Anbieters ein.

## Der System-Prompt

Das Auge in der Werkzeugleiste, „Den vollständigen System-Prompt anzeigen, den die KI erhält“, öffnet den System-Prompt des Chats: die Anweisungen, die die KI vor Ihrer Unterhaltung erhält. AI Studio setzt ihn aus bis zu fünf Teilen zusammen und zeigt jeden unter einer eigenen Überschrift, in der Reihenfolge, in der die KI sie liest:

- das aktuelle Datum und die aktuelle Uhrzeit;
- den Standard-Prompt von AI Studio, den Prompt Ihrer Chat-Vorlage, der ihn ersetzt, oder den Prompt eines Assistenten;
- Daten aus Ihren Datenquellen;
- Ihr Profil, sofern die Chat-Vorlage Profile erlaubt;
- die Anweisungen für Ihre Werkzeuge, so formuliert, wie sie für diesen Chat gelten.

Ein Chat, den Sie aus dem Ergebnis eines Assistenten starten, zum Beispiel mit „Senden an …“ und „Neuer Chat“, erhält den Prompt, den der Assistent für ihn wählt: den Standard-Prompt von AI Studio, den System-Prompt des Assistenten oder einen Chat-Prompt, den der Assistent für Ihre Rückfragen schreibt. Ein Chat-Prompt behält die Rolle des Assistenten und Ihre Einstellungen, etwa die Sprache, nicht aber seine Regeln für das Ergebnis, etwa ein festes Format. Die Überschrift dieses Teils nennt den Assistenten, und bei einem Chat-Prompt weist ein Hinweis darunter darauf hin, dass er sich von den Anweisungen unterscheidet, mit denen der Assistent sein Ergebnis erstellt hat. **Erfordert AI Studio v26.11.1 oder neuer.**

Die Daten aus Ihren Datenquellen hat AI Studio mit Ihrer letzten Nachricht gesendet. Bei klassischem RAG durchsucht AI Studio Ihre Datenquellen erneut, wenn Sie Ihre nächste Nachricht senden, und ersetzt diesen Teil; bei der semantischen Suche erhält die KI, was sie findet, als Ergebnis ihrer Suche. Welche Textstellen eine Antwort erhalten hat, zeigen ihre [Quellen](https://github.com/MindWorkAI/AI-Studio/wiki/Datenquellen#quellen-in-der-antwort). Jeden Teil können Sie einzeln kopieren, den ganzen Prompt mit „Vollständigen Prompt kopieren“. **Erfordert AI Studio v26.11.1 oder neuer.**

## Mit Nachrichten arbeiten

Jede Nachricht hat eine Kopfzeile mit „Sie“ oder „KI“ und der Uhrzeit. Ihre Knöpfe hängen von der Nachricht ab:

| Knopf | Wo | Was er tut |
|---|---|---|
| Kopieren, „Kopiert den Inhalt in die Zwischenablage“ | jede Nachricht | Kopiert die Nachricht als Markdown, mit ihren Quellen. |
| „Bearbeiten“ | Ihre letzte Nachricht | Holt Ihre Nachricht und ihre Anhänge zurück ins Eingabefeld. Hat die KI schon geantwortet, fragt AI Studio vorher und entfernt die Antwort. |
| „Neu generieren“ | die letzte Antwort | Fragt den aktuellen Anbieter erneut. Nützlich, nachdem Sie zu einem anderen Modell gewechselt haben. |
| „Zu dieser Antwort zurücksetzen“ | frühere Antworten | Entfernt alles nach dieser Antwort, auch Anhänge. |
| „Entfernt diesen Block“ | jede Nachricht | Entfernt die Nachricht, nachdem AI Studio Sie gefragt hat. |
| „KI-Antwort exportieren“ | Antworten | Speichert die Antwort als Dokument, auch in einer Ihrer Word-Vorlagen, oder eine einzelne Tabelle oder einen Code-Block; siehe [Pandoc und Dateiformate](https://github.com/MindWorkAI/AI-Studio/wiki/Pandoc-und-Dateiformate) und [Dokumentvorlagen](https://github.com/MindWorkAI/AI-Studio/wiki/Dokumentvorlagen). |
| „Senden an …“ | Ihre Nachrichten und die Antworten | Schickt den Text an einen Assistenten oder mit „Neuer Chat“ in einen neuen Chat, wo er im Eingabefeld wartet. |

Code-Blöcke in einer Nachricht haben einen eigenen Speichern-Knopf, zum Beispiel „Als Python (.py) speichern“.

AI Studio färbt Code in Python, JavaScript, TypeScript, Java, C, C++, C#, Go, Kotlin, Rust, SQL, Shell-Skripten, PowerShell, Lua, CSS, HTML, XML, JSON und YAML ein. Nennt ein Code-Block keine Sprache, erkennt AI Studio sie am Code, sofern sie eindeutig ist: Es färbt den Block ein, und sein Speichern-Knopf schlägt die passende Endung vor, zum Beispiel „Als C# (.cs) speichern“. **Erfordert AI Studio v26.11.1 oder neuer.** Ältere Versionen färben mehr Sprachen ein, etwa Ruby oder PHP, speichern einen Code-Block ohne Sprache aber als Textdatei.

Auch Formeln haben Knöpfe: Zeigen Sie auf eine Formel, um ihren LaTeX-Code zu kopieren oder sie als LaTeX-Datei zu speichern; das Export-Menü einer Antwort bietet ihre Formeln ebenfalls an. Schreibt ein Modell eine einzelne Formel in einen Code-Block, der als LaTeX markiert ist, zeigt der Chat sie als Formel. **Erfordert AI Studio v26.11.1 oder neuer.** Ältere Versionen zeigen Formeln ohne Knöpfe und einen solchen Code-Block als Code.

## Werkzeuge und Quellen in Antworten

Hat die KI Werkzeuge genutzt, zeigt ein Knopf mit einem Schraubenschlüssel neben der Uhrzeit sie an, zum Beispiel „2 Werkzeugaufrufe anzeigen“. Ein Klick zeigt jeden Aufruf mit seinen Argumenten und seinem Ergebnis und ob er „Ausgeführt“, „Fehlgeschlagen“ oder „Blockiert“ ist.

Stützt sich eine Antwort auf Quellen, etwa Webseiten oder Ihre Datenquellen, stehen sie unter der Antwort mit Nummern wie [1]. „Anzahl der Quellen“ in der Kopfzeile springt zur Liste. Wie Sie die Werkzeuge einrichten, steht unter [[Werkzeuge im Chat|Werkzeuge-im-Chat]].

## Neue Chats und Kopien

| Knopf | Was er tut |
|---|---|
| „Neuen selbstlöschenden Chat starten“ | Beginnt einen neuen Chat außerhalb der Arbeitsbereiche. |
| „Neuen Chat im Arbeitsbereich '…' starten“ | Beginnt einen neuen Chat im Arbeitsbereich des geöffneten Chats. |
| „Diesen Chat löschen & einen neuen beginnen.“ | Löscht den geöffneten Chat nach einer Rückfrage und beginnt einen neuen. |
| „Verschieben Sie den Chat in einen Arbeitsbereich oder in einen anderen, falls er sich bereits in einem befindet“ | Verschiebt den Chat in einen Arbeitsbereich Ihrer Wahl. |
| „Diesen Chat kopieren & in der Kopie fortfahren.“ | Kopiert den Chat unter einem neuen Namen und öffnet die Kopie. |
| „Diesen Chat komprimieren & mit seiner Zusammenfassung in einen neuen Chat wechseln.“ | Setzt den Chat mit einer Zusammenfassung in einem neuen Chat fort, siehe [Einen Chat komprimieren](https://github.com/MindWorkAI/AI-Studio/wiki/Den-Chat-nutzen#einen-chat-komprimieren). Ohne Arbeitsbereiche heißt er stattdessen „Diesen Chat komprimieren: Seine Zusammenfassung ersetzt die bisherigen Nachrichten.“ Erfordert AI Studio v26.12.1 oder neuer. |
| „Chat speichern“ | Speichert den Chat, wenn Sie Chats manuell speichern. |

Ein neuer Chat erhält seinen Namen aus den ersten zehn Wörtern Ihrer ersten Nachricht. Umbenennen können Sie ihn in der Liste der Arbeitsbereiche; siehe [[Arbeitsbereiche und Chat-Suche|Arbeitsbereiche-und-Chat-Suche]].

## Einen Chat komprimieren

**Erfordert AI Studio v26.12.1 oder neuer.** Ein langer Chat wird langsam und teuer, und irgendwann passt er nicht mehr in das Kontextfenster des Modells. Mit „Diesen Chat komprimieren & mit seiner Zusammenfassung in einen neuen Chat wechseln.“ in der Werkzeugleiste fasst die KI den Chat zusammen, und das Gespräch geht in einem neuen Chat weiter:

- Der neue Chat enthält die Zusammenfassung, Ihre letzte Nachricht mit ihren Dateien und die letzte Antwort der KI. Die Zusammenfassung steht vor Ihrer letzten Nachricht, die so bleibt, wie Sie sie geschrieben haben, ebenso wie die Antwort.
- Er behält das Profil, die Chat-Vorlage, den Anbieter, die Werkzeuge und die Datenquellen Ihres Chats und wird nach ihm benannt, zum Beispiel „Projektplan (Fortsetzung)“.
- Die Zusammenfassung bezieht den Text der angehängten Dokumente und Transkripte ein. Von Bildern behält sie, was im Gespräch über sie gesagt wurde. Ein Hinweis über der Zusammenfassung erinnert Sie daran, dass sie die im ursprünglichen Chat angehängten Dateien nur beschreibt: Hängen Sie eine Datei erneut an, wenn die KI ihren vollständigen Inhalt braucht.
- Ihr ursprünglicher Chat bleibt unverändert, sodass Sie jederzeit zum ganzen Gespräch zurückkehren können.

Der Dialog „Chat komprimieren“ fragt nach dem „Name des neuen Chats“, und unter „Worauf soll die Zusammenfassung besonders achten? (optional)“ können Sie der Zusammenfassung einen Schwerpunkt geben. „Komprimieren & wechseln“ startet. Ein langer Chat wird in mehreren Teilen zusammengefasst, was eine Weile dauert. Hat Ihre letzte Nachricht keine Antwort bekommen, zum Beispiel weil der Chat für das Modell zu lang geworden war, übernimmt der neue Chat diese Nachricht in sein Eingabefeld, sodass Sie sie dort senden können.

Das Komprimieren braucht eine Antwort der KI und ein Modell mit einem Kontextfenster von mindestens 8.192 Token: das Modell des Chats oder das Modell, das Sie zum Komprimieren gewählt haben. Ist keines groß genug, bleibt der Knopf ausgeschaltet, und sein Tooltip nennt den Grund.

Ohne Arbeitsbereiche speichert AI Studio keine Chats, es gibt also keinen neuen Chat, in den es wechseln könnte: Die Zusammenfassung ersetzt die bisherigen Nachrichten des Chats, und Ihre letzte Nachricht und die letzte Antwort der KI bleiben, wie sie sind. Die Nachricht, die Sie gerade schreiben, bleibt im Eingabefeld. Der Dialog bietet dann „Komprimieren“ statt „Komprimieren & wechseln“.

### Einstellungen zum Komprimieren

„Einstellungen“ → „KI-Aufgabe: Komprimieren von Chats“ enthält die Einstellungen zum Komprimieren. Das Zahnrad „Einstellungen zum Komprimieren von Chats“ oben im Dialog „Chat komprimieren“ und im Hinweis vor dem Senden öffnet dieselben Einstellungen.

- „Was soll passieren, wenn ein Chat zu lang für das Kontextfenster wird?“ legt fest, was AI Studio vor dem Senden einer Nachricht tut, die das Fenster füllt: „Mich fragen, was zu tun ist“ zeigt den Hinweis, wie unter [Der Token-Zähler](https://github.com/MindWorkAI/AI-Studio/wiki/Den-Chat-nutzen#der-token-zähler) beschrieben. „Automatisch komprimieren und in einem neuen Chat fortfahren“ und „Automatisch komprimieren und die bisherigen Nachrichten ersetzen“ starten die Zusammenfassung sofort; der Dialog zeigt den Fortschritt, und Sie können noch abbrechen. Danach sendet AI Studio Ihre Nachricht. „Nachricht ohne Rückfrage senden“ sendet sie unverändert. Assistenten können ihre Anfrage nicht komprimieren und fragen deshalb nach, außer Sie haben das Senden ohne Rückfrage gewählt.
- „Füllstand des Kontextfensters, ab dem AI Studio eingreift“ legt den Anteil von 50 bis 95 Prozent fest; standardmäßig greift AI Studio bei 95 Prozent ein. Ein niedrigerer Anteil lässt mehr Platz für lange Antworten.
- „Wählen Sie ein minimales Vertrauensniveau aus“ legt das Vertrauen fest, das das zum Komprimieren gewählte Modell braucht, siehe [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]].
- Die Modellauswahl legt das Modell fest, das die Zusammenfassung schreibt, etwa eines mit großem Kontextfenster, das lange Chats in weniger Schritten zusammenfasst. „Modell des Chats verwenden“ überlässt sie dem Modell des Chats. Darf das gewählte Modell einen Chat nicht sehen, etwa wegen einer Datenquelle des Chats, oder ist es zu klein oder unter dem Mindestvertrauen, schreibt das Modell des Chats die Zusammenfassung, und der Dialog nennt den Grund. Der Chat geht in jedem Fall mit seinem eigenen Modell weiter.
- „Höchstlänge der Zusammenfassung“ legt fest, wie viele Token eine Zusammenfassung höchstens belegt, von 1.024 bis 32.768; standardmäßig 8.192. Eine Zusammenfassung belegt nie mehr als ein Viertel des Kontextfensters.
- „Schwerpunkt der Zusammenfassung vorauswählen“ füllt den Schwerpunkt im Dialog vor. Das automatische Komprimieren nutzt diesen Schwerpunkt.

Ihre Organisation kann diese Einstellungen vorgeben oder sperren.


## Chat-Optionen

Das Zahnrad neben dem Titel, „Chat-Optionen anzeigen“, öffnet die „Chat-Optionen“. Änderungen gelten sofort. Neben der Tastenkombination zum Senden und der Vorauswahl von Anbieter, Profil und Chat-Vorlage finden Sie dort:

- „Beim Zurückkehren zur Chat-Seite“: was die Chat-Seite zeigt, wenn Sie zu ihr zurückkehren, zum Beispiel von einem Assistenten oder aus den Einstellungen. „Letzten Chat wieder öffnen, bis AI Studio geschlossen wird“, die Voreinstellung, zeigt den Chat, den Sie verlassen haben, mitsamt der Nachricht, die Sie darin begonnen haben; auch ein nicht gespeicherter Chat wartet dort auf Sie. „Letzten Chat auch nach einem Neustart wieder öffnen“ bringt Ihren letzten Chat auch nach einem Neustart von AI Studio zurück, sofern er gespeichert ist. „Neuen Chat starten“ zeigt jedes Mal einen neuen Chat, wie ältere Versionen. Vorrang haben Inhalte, die ein Assistent an den Chat sendet, und Kacheln für einen Chat-Schnellstart. **Erfordert AI Studio v26.12.1 oder neuer.**
- „Die neueste Nachricht nach dem Laden anzeigen?“: ob ein geöffneter Chat seine neueste oder seine älteste Nachricht zeigt.
- „Geänderte Anhänge erneut einlesen?“: ob AI Studio den neuen Inhalt einer angehängten Datei sendet, die sich seit dem Senden geändert hat. Standardmäßig erhält die KI weiter den Inhalt, den die Datei beim ersten Senden hatte.
- „Anbieterauswahl beim Erstellen neuer Chats“: ob ein neuer Chat mit dem zuletzt genutzten oder mit Ihrem vorausgewählten Anbieter beginnt.
- „Anbieterauswahl beim Laden eines Chats und beim Senden von Assistentenergebnissen in den Chat“: ob ein geöffneter Chat mit seinem eigenen, dem zuletzt genutzten oder Ihrem vorausgewählten Anbieter weitermacht.
- „Standardwerkzeuge für den Chat“: die Werkzeuge, mit denen jeder neue Chat beginnt.

## Wenn etwas schiefgeht

Fehler erscheinen als Hinweis am Rand des Fensters. Die gescheiterte Antwort verschwindet, Ihre Nachricht bleibt, und Sie können sie mit „Bearbeiten“ erneut senden. Häufige Ursachen:

- Der API-Schlüssel ist womöglich ungültig: Prüfen Sie den Schlüssel in den Einstellungen des Anbieters.
- Der Anbieter ist überlastet oder es wurden zu viele Anfragen gesendet: Warten Sie einen Moment und versuchen Sie es erneut.
- Die Daten des Chats samt aller Anhänge sind vermutlich zu groß: Beginnen Sie einen neuen Chat oder hängen Sie weniger oder kleinere Dateien an.
- Das gewählte Modell ist nicht mehr verfügbar: Wählen Sie in den Einstellungen des Anbieters ein anderes Modell.

Steht im Eingabefeld, dass Sie zuerst einen Anbieter wählen sollen, wählen Sie einen Anbieter. Meldet die Anbieterauswahl, dass kein Anbieter eingerichtet ist oder keiner die Anforderungen erfüllt, richten Sie in den Einstellungen einen passenden Anbieter ein; siehe [[Anbieter und Modelle|Anbieter-und-Modelle]].

## Wie es weitergeht

- [[Arbeitsbereiche und Chat-Suche|Arbeitsbereiche-und-Chat-Suche]]: Chats aufbewahren, finden und ordnen.
- [[Anhänge]]: der KI Dateien, Bilder und Aufnahmen geben.
