English: [[Chat Templates|Chat-Templates]]

Eine **Chat-Vorlage** beginnt einen Chat mit vorbereiteten Anweisungen. Nutzen Sie sie für wiederkehrende Aufgaben, zum Beispiel um Texte nach den Regeln Ihres Teams zu prüfen oder der KI eine feste Rolle zu geben. Eine Vorlage kann einen eigenen System-Prompt, eine erste Nachricht, Dateien und Beispielnachrichten mitbringen, und sie kann festlegen, mit welchem Anbieter, Profil, welchen Werkzeugen und in welchem Arbeitsbereich ein Chat beginnt.

Chat-Vorlagen richten sich an alle, die ein wenig Erfahrung mit Prompts haben. Für alltägliche Aufgaben ohne Prompts sind die Assistenten oft die einfachere Wahl.

## Eine Vorlage anlegen

Chat-Vorlagen stehen nicht auf der Seite „Einstellungen“. Sie verwalten sie aus dem Chat heraus:

1. Klicken Sie im Chat auf den Vorlagen-Knopf. Sein Tooltip lautet „Neuen Chat mit einer Chat-Vorlage starten“.
2. Wählen Sie „Verwalten Sie Ihre Vorlagen“. Der Dialog „Ihre Chat-Vorlagen“ öffnet sich.
3. Klicken Sie auf „Chat-Vorlage hinzufügen“, geben Sie unter „Name der Chat-Vorlage“ einen Namen mit höchstens 40 Zeichen ein und füllen Sie aus, was Sie brauchen.
4. Klicken Sie auf „Hinzufügen“.

Schneller geht es so: Führen Sie einen Chat, der gut funktioniert, und wählen Sie dann im selben Menü „Vorlage aus aktuellem Chat erstellen“. Die Vorlage übernimmt den Namen, den System-Prompt und alle Nachrichten des Chats als Beispiel-Konversation.

## Was eine Vorlage enthalten kann

| Abschnitt | Was er bewirkt |
|---|---|
| „System-Prompt“ | Die Anweisungen an die KI, anstelle der Standardanweisungen des Chats. „Verwenden Sie den Standard-System-Prompt“ gibt Ihnen einen Ausgangspunkt. |
| „Vordefinierte Benutzereingabe“ | Eine erste Nachricht, die im Eingabefeld landet, zum Beispiel ein Formular zum Ausfüllen. |
| „Dateianhänge“ | Dateien, die mit der ersten Nachricht jedes Chats mit dieser Vorlage mitgehen. |
| „Profilnutzung“ | Ob Profile mit dieser Vorlage erlaubt sind und mit welchem Profil ein Chat beginnt. |
| „Anbieter“ | Mit welchem Anbieter ein Chat beginnt. Er muss das Vertrauensniveau erfüllen, das für Chats verlangt ist. |
| „Arbeitsbereich“ | Ein eigener Arbeitsbereich für die Chats dieser Vorlage. AI Studio legt ihn bei Bedarf an. |
| „Werkzeuge“ | Mit welchen Werkzeugen ein Chat beginnt. Auch gar kein Werkzeug ist eine gültige Wahl. |
| „Datenquellen“ | Mit welchen Datenquellen ein Chat beginnt. Dieser Abschnitt erscheint nur, wenn die Vorschaufunktion für Datenquellen eingeschaltet ist. |
| „Beispiel-Konversation“ | Beispielnachrichten von Ihnen und der KI, die Format und Stil zeigen, die Sie erwarten. Jeder Chat mit dieser Vorlage beginnt mit ihnen. |

Alles, was eine Vorlage vorauswählt, bleibt im Chat änderbar.

## Einen Chat mit einer Vorlage beginnen

Klicken Sie im Chat auf den Vorlagen-Knopf und wählen Sie eine Vorlage. AI Studio beginnt damit einen neuen Chat. Die vordefinierte Eingabe erscheint im Eingabefeld, und die Dateien der Vorlage sind angehängt.

Um jeden neuen Chat mit einer bestimmten Vorlage zu beginnen, öffnen Sie mit dem Zahnrad die „Chat-Optionen“, schalten „Chat-Optionen vorauswählen?“ ein und wählen unter „Eine Ihrer Chat-Vorlagen vorab auswählen?“. Ein Chat, den Sie aus dem Ergebnis eines Assistenten starten, nutzt keine Vorlage, auch nicht die vorausgewählte. Versionen vor v26.11.1 zeigen in einem solchen Chat trotzdem die vorausgewählte Vorlage und ihre vordefinierte Nachricht im Eingabefeld an, obwohl die KI die Vorlage nicht erhält.

## Bearbeiten, löschen und importieren

In „Ihre Chat-Vorlagen“ hat jede Vorlage „Bearbeiten“ und „Löschen“. Mit „Chat-Vorlage importieren“ fügen Sie eine Vorlage hinzu, die Ihnen jemand als Text weitergegeben hat. Fehlen Dateien der Vorlage auf Ihrem Computer, bittet AI Studio Sie, sie neu zu verknüpfen oder zu entfernen.

## Vorlagen Ihrer Organisation

Ihre Organisation kann Ihnen Chat-Vorlagen bereitstellen. Sie zeigen ein Gebäude. Sie können sie nutzen und mit „Anzeigen“ ansehen, aber nicht ändern. Ihre Organisation kann auch eine Vorlage für Sie vorauswählen oder das Importieren abschalten.

## Wie es weitergeht

- [[Profile]]: der KI sagen, wer Sie sind.
- [[Pandoc und Dateiformate|Pandoc-und-Dateiformate]]: welche Dateien Sie anhängen können.
