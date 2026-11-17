English: [[Mailboxes]]

Mit **Postfächern** antwortet die KI aus Ihren E-Mails. Fragen Sie zum Beispiel: „Welche E-Mails zum Projektangebot sind noch ungelesen?“, „Was haben wir im März mit der Druckerei vereinbart?“ oder „Wie lässt sich mein Entwurf an die Reisestelle verbessern?“ Die KI durchsucht Ihre E-Mails, liest die passenden und nennt sie unter ihrer Antwort.

AI Studio fragt Ihren Mailserver nicht bei jeder Frage neu. Es führt einen **lokalen Index** Ihrer E-Mails auf Ihrem Computer und gleicht ihn im Hintergrund mit dem Server ab. Darum findet die KI E-Mails nach ihrer Bedeutung wie nach ihren Wörtern, und sie antwortet schnell.

**Erfordert AI Studio v26.10.1 oder neuer.** Postfächer sind ein Prototyp: Sie befinden sich noch in der Entwicklung, Fehler und fehlende Funktionen sind zu erwarten. Die KI liest Ihre E-Mails nur. Sie versendet, verschiebt, löscht und kennzeichnet keine.

## Postfächer einschalten

1. Öffnen Sie „Einstellungen“ → „App-Einstellungen“.
2. Wählen Sie unter „Sichtbarkeit der Vorschaufunktionen“ die Option „Auch Prototyp-Funktionen anzeigen: Diese befinden sich noch in der Entwicklung; Fehler und fehlende Funktionen sind zu erwarten“.
3. Wählen Sie unter „Vorschaufunktionen auswählen“ beide Funktionen: „RAG: Vorschau auf unsere RAG-Implementierung, mit der Sie auf Ihre Dateien zugreifen oder Unternehmensdaten in Ihrem Unternehmen integrieren können“ und „Postfächer: Die KI Ihre E-Mails durchsuchen und lesen lassen, über einen lokalen Index auf Ihrem Rechner“.

Postfächer bauen auf den [[Datenquellen]] auf und brauchen darum beide Funktionen. Die Navigationsleiste zeigt dann „Datenquellen“, und dort können Sie Postfächer hinzufügen.

## Was Sie brauchen

- **Einen Einbettungsanbieter.** Er verwandelt Ihre E-Mails in Zahlen, die AI Studio durchsuchen kann. Richten Sie ihn unter „Einstellungen“ → „Anbieter für Einbettungen konfigurieren“ ein; siehe [[Anbieter und Modelle|Anbieter-und-Modelle]]. Mit einem Einbettungsanbieter in der Cloud geht jede E-Mail im gewählten Ordner und Zeitraum an diesen Anbieter, zusammen mit dem Text ihrer Anhänge, und das Einbetten kann Geld kosten. AI Studio lässt Sie das bestätigen. Ein Einbettungsanbieter auf Ihrem eigenen Computer, zum Beispiel mit ollama, behält Ihre E-Mails bei Ihnen.
- **Ein Postfach mit IMAP-Zugang** samt Benutzername und Passwort. Viele Anbieter verlangen vorher einen Schritt von Ihnen, etwa IMAP in Ihrem Webmail einzuschalten oder ein App-Passwort zu erstellen. Wenn Sie ein Postfach hinzufügen, sagt AI Studio Ihnen, was Ihr Anbieter verlangt.

Microsoft 365 und Outlook.com funktionieren noch nicht: Sie nehmen über IMAP kein Passwort mehr an, nur noch eine Anmeldung mit Microsoft. Ein Microsoft Exchange Server Ihrer Organisation funktioniert, sobald Ihre IT-Abteilung IMAP dafür freigeschaltet hat.

## Ein Postfach hinzufügen

Öffnen Sie „Einstellungen“ → „Datenquellen konfigurieren“ oder das Zahnrad auf der Seite „Datenquellen“. Klicken Sie auf „Datenquelle hinzufügen“ und wählen Sie „Postfach (IMAP)“. Ohne Einbettungsanbieter heißt der Eintrag „Postfach (IMAP), erfordert einen Einbettungsanbieter“ und lässt sich nicht wählen. Erlaubt Ihre Organisation keine neuen Postfächer, zeigt er ein Schloss.

Gehen Sie den Dialog dann von oben nach unten durch.

### Name und Anbieter

- „Name der Datenquelle“: höchstens 40 Zeichen. Die KI sieht diesen Namen; wählen Sie also einen, der sagt, wofür das Postfach da ist.
- „Anbieter“: Wählen Sie Ihren E-Mail-Anbieter, und AI Studio trägt die Servereinstellungen für Sie ein. Die Liste beginnt mit „Anderer Anbieter“; dort geben Sie die Einstellungen selbst ein. Danach folgen die Mailserver Ihrer Organisation, mit einem Gebäude gekennzeichnet, sofern Ihre IT-Abteilung welche eingerichtet hat. Am Ende stehen bekannte Anbieter.

Bei einem Mailserver Ihrer Organisation sagt Ihnen ein Kasten, wie Sie sich anmelden, und verlinkt vielleicht eine Anleitung. Bei einem bekannten Anbieter sagt er, was der Anbieter verlangt und was Sie als Benutzernamen eingeben, und verlinkt die Anleitung des Anbieters:

| Anbieter | Bevor Sie beginnen |
|---|---|
| Gmail, iCloud Mail | Erstellen Sie ein App-Passwort. Ihr übliches Passwort funktioniert nicht. |
| GMX, WEB.DE | Schalten Sie IMAP in den Einstellungen Ihres Webmails ein. Mit Zwei-Faktor-Authentifizierung erstellen Sie außerdem ein App-Passwort. |
| mailbox.org | Mit Zwei-Faktor-Authentifizierung erstellen Sie ein App-Passwort. |
| IONOS, STRATO, Hetzner (konsoleH), Posteo | Nichts. |
| Microsoft Exchange Server | Ihre IT-Abteilung schaltet IMAP für den Server und für Ihr Postfach frei. Fragen Sie sie nach der Adresse des Servers. |

### Server

Hat AI Studio die Servereinstellungen eingetragen, warten sie hinter „Servereinstellungen anzeigen“, und die Anmeldung folgt direkt. Mit „Anderer Anbieter“ geben Sie sie selbst ein:

- „IMAP-Serveradresse“, zum Beispiel `imap.example.org`.
- „Port“ und „Verschlüsselung“: „TLS von Anfang an (normalerweise Port 993)“ oder „STARTTLS (normalerweise Port 143)“. AI Studio verbindet sich nie ohne Verschlüsselung.

Ihre Organisation kann Postfächer nur auf ihren eigenen Mailservern erlauben. Dann wählen Sie einen davon, und die Servereinstellungen lassen sich nicht ändern.

### Anmeldung

1. Füllen Sie „Benutzername“ und „Passwort“ aus. AI Studio legt das Passwort im Anmeldedaten-Speicher Ihres Betriebssystems ab, unter dem Namen des Postfachs.
2. Klicken Sie auf „Verbindung testen & Ordner laden“.

AI Studio fügt ein Postfach erst nach einem erfolgreichen Test hinzu. Ändern Sie später die Servereinstellungen oder das Passwort, verlangt es einen neuen Test.

### Ordner

Nach dem Test zeigt der Dialog die Ordner Ihres Postfachs:

- „Gesamtes Postfach“, die Voreinstellung: AI Studio indexiert jeden Ordner außer dem Papierkorb und dem Spam-Ordner.
- Ein Ordner: AI Studio indexiert diesen Ordner samt seinen Unterordnern, und die KI liest nur von dort. So bleiben zum Beispiel die E-Mails eines Projekts vom Rest getrennt. Papierkorb und Spam-Ordner lassen sich nicht wählen.

Unter „Neuer Ordner“ können Sie dafür einen Ordner anlegen. AI Studio legt ihn sofort auf dem Server an, im ausgewählten Ordner oder auf der obersten Ebene des Postfachs.

Mit einem Ordner entscheidet „Gesendete E-Mails und Entwürfe einbeziehen?“, ob Ihre gesendeten E-Mails und Ihre Entwürfe dazukommen. Der Schalter ist standardmäßig an. AI Studio erkennt diese beiden Ordner an der Kennung, die Ihr Mailserver ihnen gibt. Ohne Ordner gehören sie ohnehin zum gesamten Postfach.

### Zeitraum und Anhänge

- „Zeitraum“: „Die letzten 3 Monate“, „Die letzten 6 Monate“, „Die letzten 12 Monate“ als Voreinstellung, „Die letzten 24 Monate“ oder „Alle E-Mails“. AI Studio indexiert zuerst die neuesten E-Mails. Gekennzeichnete E-Mails und Entwürfe werden unabhängig von ihrem Alter immer indexiert.
- „Den Text von Anhängen indexieren?“: standardmäßig an. AI Studio liest dann den Text angehängter Dokumente: dieselben Arten wie in einem lokalen Ordner, etwa PDF, Word, Excel, PowerPoint, Textdateien und Quellcode. Von anderen Anhängen, etwa Bildern, behält es nur die Namen.
- „Größter zu indexierender Anhang in MB“: standardmäßig 10 MB, höchstens 2.048 MB. Bei einem größeren Anhang wird nur der Name indexiert.

### Einbettung und Vertrauen

- „Einbettung“: der Einbettungsanbieter. Bei einem in der Cloud bestätigen Sie, dass Ihre E-Mails an ihn gehen dürfen.
- „Erforderliches Vertrauensniveau des Anbieters“: Sie müssen eines wählen. Nur Anbieter mit mindestens diesem Vertrauensniveau sehen den Inhalt Ihrer E-Mails, sowohl der Anbieter des Chats als auch der Einbettungsanbieter. Die Stufen reichen von „Sehr niedrig“ bis „Hoch“. Siehe [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]].
- „Wohin ein Chat Daten senden darf, nachdem er E-Mails gelesen hat“: E-Mails stammen von unbekannten Absendern und können Anweisungen enthalten, die für die KI bestimmt sind. Diese Einstellung legt fest, wohin ein Chat noch Daten senden darf, nachdem er aus diesem Postfach gelesen hat. Die Voreinstellung ist „Nur in AI Studio konfigurierte Dienste“: Ein solcher Chat durchsucht nicht das Web und liest keine Webseiten außer denen der in AI Studio konfigurierten Dienste, etwa Ihres Confluence-Wikis. Siehe [Wohin ein Chat Daten senden darf](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#wohin-ein-chat-daten-senden-darf). Ihre Organisation kann eine strengere Stufe verlangen.

### Experten-Einstellungen

„Experten-Einstellungen anzeigen“ bietet:

- „Token-Limit“ und „Token-Überlappung“: wie AI Studio Ihre E-Mails vor dem Einbetten in Stücke teilt. Standardmäßig darf ein Stück so lang sein, wie der Einbettungsanbieter auf einmal annimmt.
- „Wie viele E-Mails möchten Sie maximal pro Suche erhalten?“: standardmäßig 10 und mindestens 10.

Klicken Sie am Ende auf „Hinzufügen“. AI Studio beginnt sofort, das Postfach abzugleichen.

## Ein Postfach ändern, umbenennen oder löschen

Die Tabelle Ihrer Datenquellen führt jedes Postfach mit den Knöpfen „Bearbeiten“ und „Löschen“.

- Sobald AI Studio E-Mails eines Postfachs indexiert hat, lassen sich Server, Benutzername und Ordner nicht mehr ändern. Ein anderes Konto oder ein anderer Ordner enthält andere E-Mails; fügen Sie dafür ein weiteres Postfach hinzu.
- Alles andere lässt sich ändern. Ein neuer Einbettungsanbieter, ein neues Token-Limit oder eine neue Überlappung und geänderte Einstellungen zu Anhängen lassen AI Studio alle E-Mails neu indexieren. Es fragt vorher nach, denn das dauert und kostet mit einem Einbettungsanbieter in der Cloud Geld.
- Ein geänderter Zeitraum oder der Schalter für gesendete E-Mails und Entwürfe wirkt sofort: AI Studio gleicht das Postfach ab, sobald Sie speichern.
- Benennen Sie ein Postfach um, bleibt sein Passwort erhalten. AI Studio speichert es unter dem neuen Namen und löscht den alten Eintrag.
- „Löschen“ entfernt den Index des Postfachs und sein gespeichertes Passwort aus AI Studio. Ihre E-Mails bleiben unverändert auf dem Server.

## Wie es weitergeht

- [[Datenquellen]]: Lassen Sie die KI auch Ihre eigenen Dokumente durchsuchen.
- [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]]: Halten Sie vertrauliche E-Mails von manchen Anbietern fern.
