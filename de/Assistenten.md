English: [[Assistants]]

**Assistenten** erledigen häufige Aufgaben, ohne dass Sie einen Prompt schreiben: Sie füllen ein Formular aus, und der Assistent formuliert die Anweisungen an die KI. Diese Seite erklärt, was alle Assistenten gemeinsam haben. Jeder Assistent hat eine eigene Seite; siehe [die Liste unten](https://github.com/MindWorkAI/AI-Studio/wiki/Assistenten#alle-assistenten).

## Die Seite Assistenten

Öffnen Sie „Assistenten“ in der Navigationsleiste. Die Seite ordnet die Assistenten in Kategorien: zuerst „Allgemein“, „Business“, „Lernen & Reflektieren“ und „Softwareentwicklung“, dann weitere Kategorien, die Assistenten-Plugins mitbringen, und zuletzt „AI-Studio-Entwicklung“. Assistenten, die Sie oder Ihre Organisation als Plugin installiert haben, erscheinen unter ihren Kategorien, neben den eingebauten Assistenten; siehe [Assistenten-Plugins](https://github.com/MindWorkAI/AI-Studio/wiki/Assistenten#assistenten-plugins). **Erfordert AI Studio v26.12.1 oder neuer;** ältere Versionen zeigen sie alle unter „Installierte Assistenten“.

Jede Kachel hat zwei Knöpfe:

- „Start“ öffnet den Assistenten.
- Das Zahnrad öffnet die Optionen des Assistenten, sofern er welche hat.

Während ein Assistent arbeitet, zeigt seine Kachel ein Abzeichen: Er läuft noch, sein Ergebnis ist fertig, oder er ist gescheitert oder wurde abgebrochen.

Einige Assistenten sind Beta-Funktionen und erscheinen erst, wenn Sie die Vorschaufunktionen einschalten; siehe [[Was AI Studio bietet|Was-AI-Studio-bietet]]. Ihre Organisation kann außerdem Assistenten ausblenden, die sie nicht braucht, oder ganze Kategorien deaktivieren. Eine Kategorie, die Ihre Organisation deaktiviert hat, können Sie nicht einblenden.

## Kategorien einklappen und ausblenden

**Erfordert AI Studio v26.12.1 oder neuer.**

- Klicken Sie auf die Überschrift einer Kategorie, um sie einzuklappen, etwa wenn Sie ihre Assistenten selten brauchen. Ein weiterer Klick klappt sie wieder aus. AI Studio merkt sich, welche Kategorien Sie eingeklappt haben.
- Klicken Sie auf das Auge neben der Überschrift, „Diese Kategorie ausblenden“, um eine Kategorie auszublenden, die Sie nicht brauchen. AI Studio fragt vorher nach: Der Dialog erklärt, was das Ausblenden mit den Assistenten der Kategorie macht und wie Sie sie wieder einblenden, und erinnert daran, dass vielleicht schon das Einklappen genügt. Mit „Ja“ blenden Sie die Kategorie aus.

Das Zahnrad neben der Überschrift der Seite, „Assistenten-Einstellungen öffnen“, öffnet die „Assistenten-Einstellungen“:

- „Was soll mit den Assistenten aus Kategorien geschehen, die Sie eingeklappt haben?“ und „Was soll mit den Assistenten aus Kategorien geschehen, die Sie ausgeblendet haben?“ entscheiden, ob AI Studio diese Assistenten an anderer Stelle anbietet. Wählen Sie „Biete mir die Assistenten weiterhin an, z. B. im Menü „Senden an …““ oder „Behandle die Assistenten so, als wären sie nicht vorhanden, z. B. nicht im Menü „Senden an …““. Standardmäßig bietet AI Studio die Assistenten eingeklappter Kategorien weiter an und lässt die ausgeblendeter Kategorien weg. Ihre Organisation kann beide Optionen vorgeben oder sperren.
- „Was soll mit Ihren Eingaben geschehen, wenn Sie einen Assistenten verlassen?“ entscheidet, ob Assistenten Ihre Eingaben behalten, während Sie anderswo in AI Studio sind; siehe [Einen Assistenten verlassen](https://github.com/MindWorkAI/AI-Studio/wiki/Assistenten#einen-assistenten-verlassen). Wählen Sie „Behalte meine Eingaben und das letzte Ergebnis, bis ich den Assistenten zurücksetze oder AI Studio beende“, die Voreinstellung, oder „Setze den Assistenten zurück, damit er beim nächsten Mal von vorn beginnt“. Ihre Organisation kann diese Option vorgeben oder sperren.
- Unter „Kategorien“ blendet ein Schalter je Kategorie sie ein oder aus. Die Liste enthält die Kategorien, die die Seite zeigt, und die, die Sie ausgeblendet haben.

Haben Sie alle Kategorien ausgeblendet, weist die Seite darauf hin und nennt das Zahnrad.

## Einen Assistenten nutzen

1. Füllen Sie das Formular aus.
2. Wählen Sie unten im Formular einen Anbieter.
3. Klicken Sie auf den Knopf unter dem Formular, zum Beispiel „Übersetzen“ oder „Zusammenfassen“.

Das Ergebnis erscheint unter dem Formular, während das Modell es schreibt. „Generierung stoppen“ beendet es vorzeitig. Fehlt etwas, listet ein Kasten „Probleme“, was zu tun ist.

**Erfordert AI Studio v26.12.1 oder neuer.** Würde eine Anfrage des Assistenten samt ihren Dateien 95 Prozent des Kontextfensters des Modells oder mehr belegen, fragt der Assistent vor dem Senden nach: „Diese Anfrage füllt das Kontextfenster des Modells fast aus“ oder, wenn sie gar nicht mehr hineinpasst, „Diese Anfrage ist zu lang für das Modell“. „Trotzdem senden“ sendet die Anfrage unverändert; die Antwort kann abbrechen, oder der Anbieter lehnt sie ab. „Abbrechen“ beendet den Durchlauf, sodass Sie weniger oder kleinere Dateien anhängen, Ihre Eingabe kürzen oder ein Modell wählen können, das längere Texte verarbeiten kann. Der Hinweis braucht das Kontextfenster des Modells, siehe „Modellbeschränkungen überschreiben“ unter [[Anbieter und Modelle|Anbieter-und-Modelle]]. Einige Assistenten, die viele eigene Anfragen senden, etwa die [[Stapelverarbeitung|Assistent-Stapelverarbeitung]], fragen nicht nach.

Jeder Durchlauf beginnt neu: Der Assistent erinnert sich nicht an frühere Durchläufe, und ein neuer Durchlauf ersetzt das vorige Ergebnis. Um an einem Ergebnis im Gespräch weiterzuarbeiten, senden Sie es in einen neuen Chat; siehe unten.

## Text aus Dateien und aus dem Web laden

Viele Assistenten bieten über ihrem Eingabefeld zwei Helfer:

- „Dateiinhalt als Eingabe verwenden“: lädt den Text einer Datei in das Eingabefeld. Sie können eine Datei auch irgendwo auf dem Assistenten ablegen. Audio- und Videodateien werden zuerst transkribiert; dafür brauchen Sie einen Anbieter für Transkriptionen.
- „Inhalte aus dem Internet lesen?“: lädt den Text einer Webseite. Geben Sie die Adresse unter „URL, von der der Inhalt geladen werden soll“ ein und klicken Sie auf „Abrufen“. Mit „Inhalte mit KI bereinigen?“, vor v26.12.1 „Inhalte mit einem LLM-Agenten bereinigen?“, entfernt ein Modell vorher Werbung und anderen Ballast, standardmäßig das Modell des Assistenten. Bei Seiten hinter einer Bezahlschranke funktioniert das nicht.

Beide ersetzen den Text im Eingabefeld. Manche Assistenten nennen den Datei-Knopf anders, zum Beispiel „Text aus Datei laden“.

## Das Ergebnis

Die Ergebniskarte hat zwei Symbole:

- „Kopiert den Inhalt in die Zwischenablage“: kopiert das Ergebnis.
- „Ergebnis exportieren“: speichert das Ergebnis, zum Beispiel als Word-Dokument; siehe [[Pandoc und Dateiformate|Pandoc-und-Dateiformate]].

Unter dem Ergebnis finden Sie:

- „Senden an …“: schickt das Ergebnis an einen anderen Assistenten, wo es im Eingabefeld landet, oder mit „Neuer Chat“ in einen neuen Chat, in dem Sie das Gespräch mit der KI fortsetzen können. Die meisten Assistenten geben diesem Chat ihre Rolle und Ihre Einstellungen mit, damit die KI Ihre Rückfragen zum Ergebnis beantwortet; siehe [Der System-Prompt](https://github.com/MindWorkAI/AI-Studio/wiki/Den-Chat-nutzen#der-system-prompt). **Erfordert AI Studio v26.11.1 oder neuer.**
- „Ergebnis kopieren“: kopiert das Ergebnis.
- „Zurücksetzen“: leert Formular und Ergebnis und stellt die vorausgewählten Werte wieder her.

Ganz unten zeigt das Schild das Vertrauensniveau des Anbieters, und in den Assistenten, die sie nutzen, erscheinen der Profil-Knopf und die Werkzeugauswahl.

## Einen Assistenten verlassen

Sie können einen Assistenten verlassen, während er arbeitet. Er läuft im Hintergrund weiter, und wenn Sie zurückkommen, finden Sie sein Ergebnis.

**Erfordert AI Studio v26.12.1 oder neuer.** Wenn Sie einen Assistenten verlassen, etwa für den Chat oder für einen anderen Assistenten, behält er Ihre Eingaben, Ihre Optionen und sein letztes Ergebnis. Wenn Sie zurückkommen, finden Sie alles so vor, wie Sie es verlassen haben, bis Sie auf „Zurücksetzen“ klicken oder AI Studio beenden. Das Laden einer Webseite mit „Inhalte aus dem Internet lesen?“ läuft samt Bereinigung ebenfalls im Hintergrund weiter: Wenn Sie zurückkommen, steht der Text im Eingabefeld. Ein Text, den Sie dem Assistenten mit „Senden an …“ schicken, ersetzt diese Inhalte. Ein Assistent, in dem Sie nichts geändert haben, behält nichts und beginnt beim nächsten Mal mit seinen vorausgewählten Werten. Sollen Assistenten jedes Mal neu beginnen, wählen Sie in den „Assistenten-Einstellungen“ „Setze den Assistenten zurück, damit er beim nächsten Mal von vorn beginnt“; siehe [Kategorien einklappen und ausblenden](https://github.com/MindWorkAI/AI-Studio/wiki/Assistenten#kategorien-einklappen-und-ausblenden).

Einiges kommt immer so zurück, wie es jetzt ist:

- Ein [Assistenten-Plugin](https://github.com/MindWorkAI/AI-Studio/wiki/Assistenten#assistenten-plugins) bringt Ihre Eingaben nur zurück, wenn sich das Plugin inzwischen nicht geändert hat und weiterhin starten darf.
- Der Assistent [[Dokumentenanalyse|Assistent-Dokumentenanalyse]] zeigt das gewählte Regelwerk immer so, wie es jetzt ist, auch wenn Ihre Organisation es inzwischen geändert hat.

AI Studio behält all das nur im Arbeitsspeicher. Die Ergebnisse von Assistenten speichert es nicht auf der Festplatte: Kopieren, exportieren oder senden Sie ein Ergebnis in einen Chat, um es zu behalten.

## Optionen

Das Zahnrad im Assistenten oder auf seiner Kachel öffnet seine Optionen. Änderungen gelten sofort und wirken, wenn Sie den Assistenten das nächste Mal öffnen, oder nach „Zurücksetzen“:

- „… vorauswählen?“, zum Beispiel „Übersetzeroptionen vorauswählen?“: Ist der Schalter an, beginnt der Assistent mit den Werten, die Sie hier wählen, etwa einer Sprache oder einem Anbieter. Ist er aus, beginnt er mit seinen Standardwerten.
- „Wählen Sie ein minimales Vertrauensniveau aus“: Nur Anbieter dieser Stufe oder höher sind nutzbar; siehe [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]].
- „Vorausgewählter Anbieter“: der Anbieter, mit dem der Assistent beginnt; siehe [[Anbieter und Modelle|Anbieter-und-Modelle]].
- „Werkzeugauswahl in diesem Assistenten anzeigen?“ und „Standardwerkzeuge für diesen Assistenten“: siehe [[Werkzeuge im Chat|Werkzeuge-im-Chat]].

**Erfordert AI Studio v26.12.1 oder neuer.** Ein Assistent, der noch Ihre Eingaben von einem früheren Besuch hält, behält sie. Geänderte Optionen wirken dort deshalb erst nach „Zurücksetzen“; siehe [Einen Assistenten verlassen](https://github.com/MindWorkAI/AI-Studio/wiki/Assistenten#einen-assistenten-verlassen).

## Alle Assistenten

| Kategorie | Assistent |
|---|---|
| Allgemein | [Texte zusammenfassen](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Texte-zusammenfassen), [Übersetzung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Übersetzung), [Grammatik & Rechtschreibung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Grammatik-und-Rechtschreibung), [Umformulieren & Verbessern](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Umformulieren-und-Verbessern), [Prompt-Optimierer](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Prompt-Optimierer), [Synonyme](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Synonyme), [Modellvergleich](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Modellvergleich), [Assistenten-Builder (Beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistenten-Builder) |
| Business | [E-Mail](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-E-Mail), [SWOT-Analyse](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-SWOT-Analyse), [Dokumentenanalyse](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Dokumentenanalyse), [Stapelverarbeitung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Stapelverarbeitung), [Meine Aufgaben](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Meine-Aufgaben), [Agenda-Assistent](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Agenda), [Stellenanzeige](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Stellenanzeige), [Rechtliche Prüfung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Rechtliche-Prüfung), [Icon Finder](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Icon-Finder), [Folien-Assistent](https://github.com/MindWorkAI/AI-Studio/wiki/Folien-Assistent), [Visuelle Briefings (Beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Visuelle-Briefings) |
| Lernen & Reflektieren | [Vorurteil des Tages](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Vorurteil-des-Tages), [BeyondFacts Lab (Prototyp)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab) |
| Softwareentwicklung | [Programmieren](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Programmieren), [ERI-Server (Beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-ERI-Server) |
| AI-Studio-Entwicklung | [Lokalisierung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Lokalisierung), [Protokollanzeige](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Protokollanzeige) |

## Assistenten-Plugins

Assistenten-Plugins bringen eigene Assistenten, geschrieben von Ihrer Organisation oder von anderen. Jeder erscheint unter den Kategorien, die sein Plugin nennt, etwa „Business“, und unter jeder Überschrift nur einmal. Ein Plugin kann auch eine eigene Kategorie nennen, etwa „Raumfahrt“: AI Studio zeigt diesen Namen so, wie das Plugin ihn schreibt, in jeder Sprache, und ordnet solche Kategorien vor „AI-Studio-Entwicklung“ ein. **Erfordert AI Studio v26.12.1 oder neuer;** ältere Versionen zeigen alle Assistenten-Plugins unter „Installierte Assistenten“.

Bevor AI Studio einen solchen Assistenten startet, prüft es das Plugin auf Sicherheitsrisiken. Ihre Organisation kann Plugins für Sie freigeben. Manche Plugins öffnen statt eines Formulars direkt einen Chat. Siehe [[Plugins verwalten|Plugins-verwalten]].
