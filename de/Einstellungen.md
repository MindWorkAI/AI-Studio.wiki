English: [[Settings]]

Öffnen Sie „Einstellungen“ in der Navigationsleiste. Die Seite gliedert die Einstellungen in Bereiche; ein Klick öffnet einen Bereich. AI Studio speichert jede Änderung sofort, einen Knopf zum Speichern gibt es nicht.

## Die Bereiche

| Bereich | Wofür | Mehr |
|---|---|---|
| „Vertrauen in die Anbieter“ | Wie sehr Sie welchem Anbieter vertrauen, und eine Mindeststufe für die ganze App | [Vertrauen in Anbieter](https://github.com/MindWorkAI/AI-Studio/wiki/Vertrauen-in-Anbieter) |
| „Anbieter für LLMs konfigurieren“ | Die Anbieter und Modelle, mit denen Sie chatten | [Anbieter und Modelle](https://github.com/MindWorkAI/AI-Studio/wiki/Anbieter-und-Modelle) |
| „Anbieter für Einbettungen konfigurieren“ (Beta) | Die Modelle, die Ihre Dokumente für Datenquellen aufbereiten | [Datenquellen](https://github.com/MindWorkAI/AI-Studio/wiki/Datenquellen) |
| „Anbieter für Transkriptionen konfigurieren“ | Die Modelle, die Sprache in Text verwandeln | [Spracheingabe](https://github.com/MindWorkAI/AI-Studio/wiki/Spracheingabe) |
| „App-Einstellungen“ | Sprache, Aussehen, Updates, Standardwerte und mehr; siehe unten | |
| „Werkzeugeinstellungen“ | Welche Werkzeuge es gibt, ihre Einstellungen, ihr Mindestvertrauen und welche Werkzeugaufrufe Sie bestätigen | [Werkzeuge im Chat](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat) |
| „Datenquellen konfigurieren“ (Beta) | Ihre Dateien, Ordner und ERI-Server als Datenquellen | [Datenquellen](https://github.com/MindWorkAI/AI-Studio/wiki/Datenquellen) |
| „Dokumentvorlagen konfigurieren“ | Ihre Word- und PowerPoint-Vorlagen für Exporte und Folien | [Dokumentvorlagen](https://github.com/MindWorkAI/AI-Studio/wiki/Dokumentvorlagen) |
| „KI-Aufgabe: Wahl der Datenquellen“ (Beta) und „KI-Aufgabe: Validierung der Abrufkontexte“ (Beta) | Die Modelle, die Datenquellen auswählen und prüfen, was sie gefunden haben | [Datenquellen](https://github.com/MindWorkAI/AI-Studio/wiki/Datenquellen) |
| „KI-Aufgabe: Komprimieren von Chats“ | Das Modell, das einen langen Chat zusammenfasst, und was passiert, wenn ein Chat das Kontextfenster füllt | [Den Chat nutzen](https://github.com/MindWorkAI/AI-Studio/wiki/Den-Chat-nutzen#einstellungen-zum-komprimieren) |
| „KI-Aufgabe: Inhaltsbereinigung“ | Das Modell, das mit „Inhalte aus dem Internet lesen?“ geladene Webseiten bereinigt | [Assistenten](https://github.com/MindWorkAI/AI-Studio/wiki/Assistenten) |
| „KI-Aufgabe: Sicherheitsprüfung für externe Assistenten“ | Die Prüfung von Assistenten-Plugins, bevor Sie sie aktivieren | [Plugins verwalten](https://github.com/MindWorkAI/AI-Studio/wiki/Plugins-verwalten) |
| „KI-Aufgabe: Analyse der Dokumentstruktur“ und „KI-Aufgabe: Dokumentvorlagen ausfüllen“ | Die Modelle, die Ihre Word-Vorlagen analysieren und ausfüllen, wenn Sie in sie exportieren, und was mit Platzhaltern geschieht, die sie nicht ausfüllen | [Dokumentvorlagen](https://github.com/MindWorkAI/AI-Studio/wiki/Dokumentvorlagen) |
| „Datensicherung & Wiederherstellung“ | Alle Ihre Daten sichern oder wiederherstellen | [Sicherung und Wiederherstellung](https://github.com/MindWorkAI/AI-Studio/wiki/Sicherung-und-Wiederherstellung) |

Die als Beta gekennzeichneten Bereiche erscheinen, sobald Sie die Datenquellen einschalten; siehe [[Was AI Studio bietet|Was-AI-Studio-bietet]].

Die Bereiche, die mit „KI-Aufgabe:“ beginnen, legen jeweils das Modell einer Aufgabe fest, die AI Studio selbst an ein Modell gibt: die Wahl der Datenquellen, die Validierung der Abrufkontexte, die Zusammenfassung beim Komprimieren eines Chats, die Inhaltsbereinigung, die Sicherheitsprüfung sowie die Analyse und das Ausfüllen von Word-Vorlagen. **Erfordert AI Studio v26.12.1 oder neuer:** Sie legen auch das Mindestvertrauen dieses Modells fest, und der leere Eintrag der Modellauswahl nennt das Modell, das AI Studio stattdessen verwendet, etwa „Modell des Chats verwenden“. Ältere Versionen nennen diese Bereiche „Agent: …“, etwa „Agent: Inhaltsbereinigung“.

Manche Einstellungen liegen woanders:

- **Chat-Optionen** und **Optionen der Arbeitsbereiche**: die Zahnräder auf der Chat-Seite; siehe [[Den Chat nutzen|Den-Chat-nutzen]] und [[Arbeitsbereiche und Chat-Suche|Arbeitsbereiche-und-Chat-Suche]].
- **Profile** und **Chat-Vorlagen**: „Verwalten Sie Ihre Profile“ und „Verwalten Sie Ihre Vorlagen“; siehe [[Profile]] und [[Chat-Vorlagen]].
- **Die Optionen jedes Assistenten**: das Zahnrad auf seiner Kachel oder im Assistenten; siehe [[Assistenten]].

## App-Einstellungen

„Sprache und Aussehen“

- „Sprachverhalten“: der Sprache Ihres Systems folgen oder selbst eine „Sprache“ wählen.
- „Anrede“: ob AI Studio Sie siezt oder duzt, mit „Formelle Anrede (Sie)“ oder „Informelle Anrede (du)“. Die Option erscheint nur, wenn AI Studio eine Sprache mit beiden Anreden spricht, etwa Deutsch. Nach einem Wechsel ändern sich alle Texte sofort, ebenso die Gespräche des BeyondFacts Lab. **Erfordert AI Studio v26.12.1 oder neuer.**
- „Farbschema“: Ihrem System folgen oder immer hell oder dunkel.
- „Größe der Benutzeroberfläche auf diesem Bildschirm“: wie groß AI Studio auf dem Bildschirm erscheint, auf dem sein Fenster gerade ist. „Systemskalierung“ richtet sich nach Ihrem Betriebssystem; mit „Benutzerdefiniert“ wählen Sie einen Prozentwert per Schieberegler. Auf dem Bildschirm eines Laptops zeigt „App-Standard“, dort die Voreinstellung, AI Studio auf jedem Laptop in derselben Größe. AI Studio merkt sich die Größe für jeden Bildschirm und wechselt zu ihr, wenn Sie sein Fenster auf einen anderen Bildschirm verschieben. **Erfordert AI Studio v26.11.1 oder neuer.** Ältere Versionen folgen immer der Skalierung Ihres Betriebssystems.
- „Verhalten der Navigationsleiste“: ob sich die Navigationsleiste ausklappt und ob sie Tooltips zeigt.
- „Startseite“: die Seite, mit der AI Studio öffnet, ab dem nächsten Start.
- „Rechtschreibprüfung aktivieren?“: Rechtschreibprüfung in allen Eingabefeldern. Je nach System finden Sie Korrekturen per Rechtsklick auf ein Wort.
- „Energie sparen?“: aktualisiert eine laufende Antwort alle drei Sekunden statt fortlaufend.

„Meldungen und Anfragen“

- „Meldungen zu exportierten Dateien automatisch schließen?“: ob sich die Meldung nach einem Export von selbst schließt.
- „Details anzeigen, wenn verdächtige Inhalte entfernt wurden?“: siehe [[Datenschutz und Sicherheit|Datenschutz-und-Sicherheit]].
- „Zeitlimit für Anfragen“: wie lange AI Studio auf einen Anbieter wartet, von 2 bis 60 Minuten; standardmäßig 60.
- „Mit Betreibern selbst gehosteter Server teilen, welche Funktionen Sie nutzen?“: siehe [[Datenschutz und Sicherheit|Datenschutz-und-Sicherheit]].

„Updates“

- „Nach Updates suchen“: nie, bei jedem Start oder jede Stunde, jeden Tag oder jede Woche; standardmäßig jede Stunde.
- „Installationsmethode für Updates“: Updates selbst oder automatisch installieren.

Manche Installationen werden auf anderem Weg aktualisiert, zum Beispiel über Flatpak oder Ihre IT-Abteilung. Dann sind diese Einstellungen gesperrt; siehe [Updates](https://github.com/MindWorkAI/AI-Studio/wiki/AI-Studio-installieren#updates).

„Standardwerte“

- „Vorausgewählter Anbieter“: der Anbieter für die ganze App. Ein Anbieter, den Sie in den Optionen eines Assistenten wählen, hat Vorrang.
- „Möchten Sie eines Ihrer Profile vorauswählen?“: das Profil für die ganze App.

„Spracheingabe“

- „Wählen Sie einen Transkriptionsanbieter aus“, „Tastaturkurzbefehl für Sprachaufnahme“ und „Audioqualität der Transkription“; siehe [[Spracheingabe]].

„Weiteres“

- „KI-generierte Inhalte kennzeichnen?“: siehe [[Datenschutz und Sicherheit|Datenschutz-und-Sicherheit]].
- „Sichtbarkeit der Vorschaufunktionen“ und „Vorschaufunktionen auswählen“: Funktionen einschalten, die noch in Entwicklung sind; siehe [Vorschaufunktionen](https://github.com/MindWorkAI/AI-Studio/wiki/Was-AI-Studio-bietet#vorschaufunktionen).
- „Optionen für die Administration anzeigen?“: zeigt die Werkzeuge für IT-Abteilungen, etwa um einen Anbieter als Konfiguration zu exportieren; siehe [[Enterprise IT|Enterprise-IT]] (Englisch).

## Einstellungen Ihrer Organisation

Ihre Organisation kann einige Einstellungen für Sie verwalten. Eine solche Einstellung zeigt ein rotes Schloss und den Tooltip „Diese Funktion wird von Ihrer Organisation verwaltet und wurde daher deaktiviert.“ Anbieter, Datenquellen und Werkzeuge Ihrer Organisation zeigen in ihrer Zeile ein Gebäude-Symbol oder einen Hinweis. Manche Einstellungen sind nur Standardwerte Ihrer Organisation, die Sie trotzdem ändern können.

## Wo AI Studio Ihre Einstellungen ablegt

In der Datei `settings.json` im Konfigurationsordner von AI Studio:

- Windows: `%APPDATA%\com.github.mindwork-ai.ai-studio\`
- macOS: `~/Library/Application Support/com.github.mindwork-ai.ai-studio/`
- Linux: `~/.config/org.mindworkai.AIStudio/`; mit dem Flatpak `~/.var/app/org.mindworkai.AIStudio/config/org.mindworkai.AIStudio/`

Die Seite „Information“ zeigt die Ordner auf Ihrem Gerät. Ihre API-Schlüssel stehen nicht in der Datei, sondern im sicheren Speicher Ihres Systems. Um Ihre Einstellungen auf ein anderes Gerät mitzunehmen, nutzen Sie eine Sicherung; siehe [[Sicherung und Wiederherstellung|Sicherung-und-Wiederherstellung]].

## Wie es weitergeht

- [[Sicherung und Wiederherstellung|Sicherung-und-Wiederherstellung]]
- [[Fehlerbehebung]]
