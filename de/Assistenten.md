English: [[Assistants]]

**Assistenten** erledigen häufige Aufgaben, ohne dass Sie einen Prompt schreiben: Sie füllen ein Formular aus, und der Assistent formuliert die Anweisungen an die KI. Diese Seite erklärt, was alle Assistenten gemeinsam haben. Jeder Assistent hat eine eigene Seite; siehe [die Liste unten](#alle-assistenten).

## Die Seite Assistenten

Öffnen Sie „Assistenten“ in der Navigationsleiste. Die Seite ordnet die Assistenten in „Allgemein“, „Business“, „Lernen & Reflektieren“, „Software-Entwicklung“ und „AI-Studio-Entwicklung“. Assistenten, die Sie oder Ihre Organisation als Plugin installiert haben, erscheinen unter „Installierte Assistenten“.

Jede Kachel hat zwei Knöpfe:

- „Start“ öffnet den Assistenten.
- Das Zahnrad öffnet die Optionen des Assistenten, sofern er welche hat.

Während ein Assistent arbeitet, zeigt seine Kachel ein Abzeichen: Er läuft noch, sein Ergebnis ist fertig, oder er ist gescheitert oder wurde abgebrochen.

Einige Assistenten sind Beta-Funktionen und erscheinen erst, wenn Sie die Vorschaufunktionen einschalten; siehe [[Was AI Studio bietet|Was-AI-Studio-bietet]]. Ihre Organisation kann außerdem Assistenten ausblenden, die sie nicht braucht.

## Einen Assistenten nutzen

1. Füllen Sie das Formular aus.
2. Wählen Sie unten im Formular einen Anbieter.
3. Klicken Sie auf den Knopf unter dem Formular, zum Beispiel „Übersetzen“ oder „Zusammenfassen“.

Das Ergebnis erscheint unter dem Formular, während das Modell es schreibt. „Generierung stoppen“ beendet es vorzeitig. Fehlt etwas, listet ein Kasten „Probleme“, was zu tun ist.

Jeder Durchlauf beginnt neu: Der Assistent erinnert sich nicht an frühere Durchläufe, und ein neuer Durchlauf ersetzt das vorige Ergebnis. Um an einem Ergebnis im Gespräch weiterzuarbeiten, senden Sie es in einen neuen Chat; siehe unten.

## Text aus Dateien und aus dem Web laden

Viele Assistenten bieten über ihrem Eingabefeld zwei Helfer:

- „Dateiinhalt als Eingabe verwenden“: lädt den Text einer Datei in das Eingabefeld. Sie können eine Datei auch irgendwo auf dem Assistenten ablegen. Audio- und Videodateien werden zuerst transkribiert; dafür brauchen Sie einen Anbieter für Transkriptionen.
- „Inhalte aus dem Internet lesen?“: lädt den Text einer Webseite. Geben Sie die Adresse unter „URL, von der der Inhalt geladen werden soll“ ein und klicken Sie auf „Abrufen“. Mit „Inhalte mit einem LLM-Agenten bereinigen?“ entfernt das Modell des Assistenten vorher Werbung und anderen Ballast. Bei Seiten hinter einer Bezahlschranke funktioniert das nicht.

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

Sie können einen Assistenten verlassen, während er arbeitet. Er läuft im Hintergrund weiter, und wenn Sie zurückkommen, finden Sie sein Ergebnis. AI Studio speichert die Ergebnisse von Assistenten aber nicht: Kopieren, exportieren oder senden Sie ein Ergebnis in einen Chat, um es zu behalten.

## Optionen

Das Zahnrad im Assistenten oder auf seiner Kachel öffnet seine Optionen. Änderungen gelten sofort und wirken, wenn Sie den Assistenten das nächste Mal öffnen, oder nach „Zurücksetzen“:

- „… vorauswählen?“, zum Beispiel „Übersetzeroptionen vorauswählen?“: Ist der Schalter an, beginnt der Assistent mit den Werten, die Sie hier wählen, etwa einer Sprache oder einem Anbieter. Ist er aus, beginnt er mit seinen Standardwerten.
- „Wählen Sie ein minimales Vertrauensniveau aus“: Nur Anbieter dieser Stufe oder höher sind nutzbar; siehe [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]].
- „Vorausgewählter Anbieter“: der Anbieter, mit dem der Assistent beginnt; siehe [[Anbieter und Modelle|Anbieter-und-Modelle]].
- „Werkzeugauswahl in diesem Assistenten anzeigen?“ und „Standardwerkzeuge für diesen Assistenten“: siehe [[Werkzeuge im Chat|Werkzeuge-im-Chat]].

## Alle Assistenten

| Gruppe | Assistent |
|---|---|
| Allgemein | [Texte zusammenfassen](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Texte-zusammenfassen), [Übersetzung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Übersetzung), [Grammatik & Rechtschreibung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Grammatik-und-Rechtschreibung), [Umformulieren & Verbessern](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Umformulieren-und-Verbessern), [Prompt-Optimierer](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Prompt-Optimierer), [Synonyme](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Synonyme), [Modellvergleich](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Modellvergleich), [Assistenten-Builder (Beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistenten-Builder) |
| Business | [E-Mail](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-E-Mail), [SWOT-Analyse](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-SWOT-Analyse), [Dokumentenanalyse](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Dokumentenanalyse), [Stapelverarbeitung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Stapelverarbeitung), [Meine Aufgaben](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Meine-Aufgaben), [Agenda-Assistent](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Agenda), [Stellenanzeige](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Stellenanzeige), [Rechtliche Prüfung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Rechtliche-Prüfung), [Icon Finder](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Icon-Finder), [Folien-Assistent](https://github.com/MindWorkAI/AI-Studio/wiki/Folien-Assistent), [Visuelle Briefings (Beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Visuelle-Briefings) |
| Lernen & Reflektieren | [Vorurteil des Tages](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Vorurteil-des-Tages), [BeyondFacts Lab (Prototyp)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab) |
| Software-Entwicklung | [Programmieren](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Programmieren), [ERI-Server (Beta)](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-ERI-Server) |
| AI-Studio-Entwicklung | [Lokalisierung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Lokalisierung), [Protokollanzeige](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Protokollanzeige) |

## Installierte Assistenten

Assistenten-Plugins bringen eigene Assistenten, geschrieben von Ihrer Organisation oder von anderen. Bevor AI Studio einen solchen Assistenten startet, prüft es das Plugin auf Sicherheitsrisiken. Ihre Organisation kann Plugins für Sie freigeben. Manche Plugins öffnen statt eines Formulars direkt einen Chat. Siehe [[Plugins verwalten|Plugins-verwalten]].
