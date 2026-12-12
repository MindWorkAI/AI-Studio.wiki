English: [[Plugins]]

Plugins erweitern AI Studio. Öffnen Sie „Plugins“ in der Navigationsleiste, um sie zu sehen, zu installieren und zu verwalten.

## Arten von Plugins

- **Sprach-Plugins** übersetzen die Oberfläche. AI Studio bringt Englisch (US) und Deutsch mit; beide sind immer eingeschaltet.
- **Assistenten-Plugins** bringen weitere Assistenten, die auf der Seite „Assistenten“ unter ihren Kategorien erscheinen, etwa „Business“; siehe [Assistenten-Plugins](https://github.com/MindWorkAI/AI-Studio/wiki/Assistenten#assistenten-plugins). Versionen vor v26.12.1 zeigen sie unter „Installierte Assistenten“. Sie erstellen sie mit dem [[Assistenten-Builder]] (Beta), erhalten sie von Kolleginnen und Kollegen, oder Ihre Organisation stellt sie bereit. Manche öffnen statt eines Formulars direkt einen Chat.
- **Konfigurations-Plugins** richten Anbieter, Datenquellen, Chat-Vorlagen, Profile und Einstellungen ein und können Einstellungen sperren. Meist stellt Ihre IT-Abteilung sie bereit; siehe [[Enterprise IT|Enterprise-IT]] (Englisch). Sie sind immer eingeschaltet.

## Die Seite Plugins

Die Seite führt die Plugins unter „Aktivierte Plugins“, „Deaktivierte Plugins“ und „Interne Plugins“ auf, jeweils mit Symbol, Name, Version und Beschreibung. Je nach Plugin bietet seine Zeile:

- Einen Schalter zum Ein- und Ausschalten, für Assistenten- und Sprach-Plugins. Hat Ihre Organisation jede Kategorie eines Assistenten-Plugins deaktiviert, bleibt sein Schalter aus und gesperrt, und sein Tooltip nennt die Kategorie, etwa „Ihre Organisation hat die Kategorie „Unterhaltung“ dieses Assistenten deaktiviert.“ Löschen können Sie ein solches Plugin weiterhin. **Erfordert AI Studio v26.12.1 oder neuer.**
- „Plugin-Informationen“: die Angaben seiner Autorinnen und Autoren, etwa Art, Version, Autoren, Support-Kontakt und Plugin-ID.
- Einen Knopf, der die Website des Plugins öffnet oder eine Mail an seine Autoren schreibt.
- „Assistenten-Plugin bearbeiten“ und „Assistenten-Plugin mit KI überarbeiten“, für Assistenten-Plugins auf Ihrem Gerät.
- „Plugin-Archiv teilen“ oder, unter Linux, „Plugin-Archiv exportieren“: gibt das Plugin als Datei weiter.
- Einen Knopf, der das Plugin löscht.

Die internen Plugins haben keine Aktionen. Plugins Ihrer Organisation zeigen in ihren Informationen „Von Ihrer Organisation verwaltet“; Sie können sie weder löschen noch teilen oder ändern.

## Ein Plugin installieren

Klicken Sie auf „Importieren“ und wählen Sie ein Plugin-Archiv (`.mwplugin` oder `.zip`), oder legen Sie das Archiv auf der Seite ab. AI Studio zeigt, was Sie installieren: Art, Version, Autoren, Quelle und Support-Kontakt, bei einem Konfigurations-Plugin auch, wohin es Daten sendet. Klicken Sie auf „Plugin installieren“, oder auf „Plugin ersetzen“, wenn Sie ein installiertes Plugin aktualisieren.

Plugins enthalten Code, der in AI Studio läuft. Installieren Sie sie nur aus Quellen, denen Sie vertrauen.

Sie können einen Plugin-Ordner auch in den Ordner `plugins` im Datenordner von AI Studio legen:

- Windows: `%LOCALAPPDATA%\com.github.mindwork-ai.ai-studio\data\plugins\`
- macOS: `~/Library/Application Support/com.github.mindwork-ai.ai-studio/data/plugins/`
- Linux: `~/.local/share/org.mindworkai.AIStudio/data/plugins/`; mit dem Flatpak `~/.var/app/org.mindworkai.AIStudio/data/org.mindworkai.AIStudio/data/plugins/`

AI Studio bemerkt Änderungen in diesem Ordner binnen einer Sekunde, ohne Neustart. Ein ungültiges Plugin erscheint nicht; den Grund finden Sie im Protokoll, siehe [[Protokollanzeige|Assistent-Protokollanzeige]].

## Die Sicherheitsprüfung von Assistenten-Plugins

Ein Assistenten-Plugin bringt eigene Anweisungen für die KI mit und darf Werkzeuge nutzen. AI Studio prüft es darum, bevor Sie es einschalten, und erneut, sobald sich sein Code ändert. Schalten Sie einen solchen Assistenten ein, öffnet sich „Assistentenprüfung“: „Sicherheitsprüfung starten“ lässt ein Modell das Plugin begutachten. Das Ergebnis lautet „Sicher“, „Bedenklich“ oder „Gefährlich“, mit den Befunden. Erreicht es die verlangte Stufe, schaltet „Assistenten-Plugin aktivieren“ den Assistenten ein.

Ein Abzeichen in der Zeile des Plugins und auf seiner Kachel zeigt seinen Zustand. Ein Klick darauf zeigt die Einzelheiten oder startet die Prüfung erneut.

Eingerichtet wird die Prüfung unter „Einstellungen“ → „KI-Aufgabe: Sicherheitsprüfung für externe Assistenten“, vor v26.12.1 „Agent: Sicherheitsaudit für externe Assistenten“:

- „Vor dem Aktivieren externer Assistenten ein Sicherheitsaudit verlangen?“: standardmäßig eingeschaltet.
- „Wählen Sie ein minimales Vertrauensniveau aus“: Nur Anbieter dieser Stufe oder höher führen die Prüfungen aus. **Erfordert AI Studio v26.12.1 oder neuer.**
- „Vorausgewählter Anbieter“: das Modell, das die Prüfungen ausführt. Mit „App-Standard verwenden, sonst das bei der Prüfung gewählte Modell“ nutzt AI Studio den Standardanbieter der App und sonst das Modell, das Sie in der „Assistentenprüfung“ wählen.
- „Minimale erforderliche Audit-Stufe“: standardmäßig „Bedenklich“.
- „Aktivierung unterhalb der Mindest-Audit-Stufe blockieren?“: standardmäßig eingeschaltet. Ist es aus, warnt AI Studio Sie, lässt Sie den Assistenten aber einschalten.
- „Neue oder aktualisierte Plugins automatisch im Hintergrund prüfen?“: standardmäßig ausgeschaltet. Die Prüfungen im Hintergrund brauchen ein Modell: den vorausgewählten Anbieter und sonst den Standardanbieter der App. **Erfordert AI Studio v26.12.1 oder neuer:** Darf keiner von beiden sie ausführen, prüft AI Studio im Hintergrund nichts und sagt Ihnen das einmal, und die Einstellungen zeigen eine Warnung.

Assistenten, die Ihre Organisation freigegeben hat, brauchen keine Prüfung; sie zeigen „Von Ihrer Organisation freigegeben“. Ihre Organisation kann auch verlangen, dass ein Assistent eingeschaltet bleibt.

## Die Sprache der Oberfläche

Unter „Einstellungen“ → „App-Einstellungen“ entscheidet „Sprachverhalten“:

- „Sprache automatisch anhand Ihrer Systemsprache auswählen“: die Voreinstellung. Eine regionale Variante nutzt ihre Hauptsprache, etwa österreichisches Deutsch die deutsche. Ohne passendes Plugin nutzt AI Studio Englisch (US).
- „Sprache manuell auswählen“: Dann wählen Sie die „Sprache“.

Ein Sprach-Plugin anderer müssen Sie auf der Seite Plugins einschalten. Erscheint es nicht gleich unter „Sprache“, starten Sie AI Studio neu. Texte, die dem Plugin fehlen, erscheinen auf Englisch. Um AI Studio in eine andere Sprache zu übersetzen, siehe [[Lokalisierung|Assistent-Lokalisierung]].

## Wie es weitergeht

- [[Assistenten]]
- [[Einstellungen]]
