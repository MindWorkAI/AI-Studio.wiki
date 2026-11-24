English: [[Backup and Restore|Backup-and-Restore]]

AI Studio sichert alle Ihre Daten in eine Datei und stellt sie wieder her, zum Beispiel auf einem neuen Computer. Öffnen Sie „Einstellungen“ → „Datensicherung & Wiederherstellung“; die Seite „Information“ hat denselben Bereich.

## Was eine Sicherung enthält

- Ihre Einstellungen.
- Ihre Chats in ihren Arbeitsbereichen und Ihre temporären Chats, samt dem, was die Chats außer Ihren Nachrichten erhalten haben, etwa den Inhalt angehängter Dateien, Ergebnisse von Werkzeugen und Passagen aus Datenquellen.
- Ihre eigenen Plugins.
- Die Indexe Ihrer Datenquellen und [[Postfächer]] und die Transkripte Ihrer Aufnahmen.
- Ihre visuellen Briefings.
- Ihre Vorbereitungen im BeyondFacts Lab mit ihrem Material und ihren Gesprächen. **Erfordert AI Studio v26.11.2 oder neuer.**
- Ihre Voreinstellungen, Ergebnisse und Vergleichsreihen im Assistenten [[Modellvergleich|Assistent-Modellvergleich]], mit den Chats der Vergleichsreihen. **Erfordert AI Studio v26.11.2 oder neuer.**

Eine Sicherung lässt aus:

- **API-Schlüssel, Passwörter und Token.** Sie bleiben im sicheren Speicher Ihres Systems; nach einer Wiederherstellung auf einem anderen Computer geben Sie sie erneut ein.
- Die Plugins und Einstellungen, die Ihre Organisation verwaltet.
- Die Protokolldateien und Pandoc.

Die Sicherungsdatei ist nicht verschlüsselt. Sie enthält Ihre Chats und den Text Ihrer Dokumente und E-Mails; bewahren Sie sie also so sorgfältig auf wie Ihre Daten.

## Sichern

1. Öffnen Sie den Reiter „Sichern“ und klicken Sie auf „Daten sichern“.
2. Wählen Sie, wo die Datei gespeichert wird. AI Studio schlägt einen Namen wie `ai-studio-backup-2026-10-31.mwbackup` vor.

Die Sicherung läuft weiter, wenn Sie die Seite verlassen, und „Abbrechen“ hält sie an, ohne eine Datei zu hinterlassen. Starten Sie sie, wenn gerade keine Antwort und kein Transkript entsteht. USB-Sticks im Format FAT32 nehmen keine Dateien über 4 GB auf; wählen Sie für eine große Sicherung ein anderes Laufwerk.

AI Studio sichert nicht von selbst. Sichern Sie regelmäßig oder nutzen Sie ein eigenes Sicherungsprogramm; siehe unten.

## Wiederherstellen

Öffnen Sie den Reiter „Wiederherstellen“, klicken Sie auf „Sicherung auswählen“ und wählen Sie die Datei. AI Studio zeigt, wann und mit welcher Version sie entstanden ist und welche Arbeitsbereiche und Chats sie enthält. Wählen Sie dann:

- „Alle Daten ersetzen“: ersetzt Ihre Einstellungen, Chats, Plugins und die Indexe Ihrer Datenquellen durch die der Sicherung. Was Sie seit der Sicherung geändert haben, geht verloren. AI Studio fragt nach und startet dann neu: Klicken Sie auf „Jetzt neu starten“ oder auf „Wiederherstellung verwerfen“.
- „Nur Chats hinzufügen“: fügt die Chats der Sicherung zu Ihren hinzu; sonst ändert sich nichts. Wählen Sie unter „Wenn ein Chat bereits vorhanden ist“ zwischen „Vorhandenen Chat behalten“ und „Als zusätzlichen Chat hinzufügen“. Bleiben Sie auf der Seite, bis es fertig ist.

Nach einer vollständigen Wiederherstellung zeigt AI Studio, was auf diesem Computer noch zu tun ist, etwa den API-Schlüssel eines Anbieters oder das Passwort eines Postfachs erneut einzugeben oder einen Ordner einer Datenquelle neu zu wählen, den es hier nicht gibt. Die Plugins und Einstellungen Ihrer Organisation bleiben, wie sie sind.

Eine Sicherung aus einer neueren Version von AI Studio lässt sich nicht wiederherstellen; aktualisieren Sie AI Studio zuerst.

## Mit einem eigenen Sicherungsprogramm

Sichern Sie Ihren Computer mit einem Programm wie Time Machine, Restic oder Borg, schließen Sie die Ordner von AI Studio ein. „Information“ → „Ihre Datenordner“ zeigt sie, erklärt, was in eine Sicherung gehört und was fehlen darf, und öffnet sie in Ihrem Dateimanager.

| | Datenordner | Konfigurationsordner |
|---|---|---|
| Windows | `%LOCALAPPDATA%\com.github.mindwork-ai.ai-studio\data\` | `%APPDATA%\com.github.mindwork-ai.ai-studio\` |
| macOS | `~/Library/Application Support/com.github.mindwork-ai.ai-studio/data/` | `~/Library/Application Support/com.github.mindwork-ai.ai-studio/` |
| Linux | `~/.local/share/org.mindworkai.AIStudio/data/` | `~/.config/org.mindworkai.AIStudio/` |
| Linux, Flatpak | `~/.var/app/org.mindworkai.AIStudio/data/org.mindworkai.AIStudio/data/` | `~/.var/app/org.mindworkai.AIStudio/config/org.mindworkai.AIStudio/` |

Sichern Sie die Indexe Ihrer Datenquellen nur, während AI Studio geschlossen ist. Ihre API-Schlüssel liegen nicht in diesen Ordnern.

Ihre Organisation kann Sicherungen oder Wiederherstellungen untersagen. Dann zeigen die Knöpfe ein Schloss.

## Wie es weitergeht

- [[Datenschutz und Sicherheit|Datenschutz-und-Sicherheit]]
- [[Einstellungen]]
