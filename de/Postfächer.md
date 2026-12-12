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

### Zeichen jenseits von ASCII in Benutzername oder Passwort

**Erfordert AI Studio v26.12.1 oder neuer.** Enthält Ihr Benutzername oder Ihr Passwort Zeichen jenseits von ASCII, etwa `ä`, `é`, `ş`, `ж` oder `日`, muss der Mailserver sie in der Zeichenkodierung erhalten, die er erwartet. Die meisten Mailserver erwarten UTF-8, das AI Studio verwendet, solange Sie keine andere Zeichenkodierung wählen. Je nach Konfiguration kann ein Mailserver eine andere erwarten, etwa Microsoft Exchange die Codepage seines Windows-Systems: `windows-1252` in Westeuropa, `windows-1250` in Mitteleuropa, `windows-1251` für Kyrillisch, `windows-1254` in der Türkei oder `shift_jis` in Japan.

- Wählen Sie die Zeichenkodierung in den Servereinstellungen unter „Zeichenkodierung von Benutzername und Passwort“. Gibt Ihre Organisation die Zeichenkodierung für ihren Mailserver vor, zeigt das Feld sie an und lässt sich nicht ändern.
- Lehnt der Server einen solchen Benutzernamen oder ein solches Passwort ab, erklärt AI Studio das unter dem Test und bietet „Mit … erneut testen“ an, mit der Zeichenkodierung, die für die Sprache Ihres Betriebssystems üblich ist, oder mit UTF-8, wenn der Test jene schon verwendet hat. Eine Zeichenkodierung, der ein Zeichen Ihres Benutzernamens oder Passworts fehlt, bietet AI Studio nie an. Bei den bekannten Anbietern aus der Liste des Dialogs, etwa Gmail oder mailbox.org, entfällt beides, auch wenn Sie deren Host selbst eingeben, ebenso wenn Ihre Organisation die Zeichenkodierung vorgibt. AI Studio probiert nie von sich aus eine andere Zeichenkodierung: Jeder Test ist ein Anmeldeversuch, und zu viele Fehlversuche können Ihr Konto sperren. Fragen Sie im Zweifel Ihre IT-Abteilung, welche Zeichenkodierung der Server erwartet.
- AI Studio sendet nichts, wenn der gewählten Zeichenkodierung ein Zeichen Ihres Benutzernamens oder Passworts fehlt oder wenn der Server keine andere Zeichenkodierung als UTF-8 annimmt. Das sagt Ihnen dann der Test.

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

Klicken Sie am Ende auf „Hinzufügen“. AI Studio beginnt sofort, das Postfach zu synchronisieren; siehe [Synchronisierung](https://github.com/MindWorkAI/AI-Studio/wiki/Postfächer#synchronisierung).

## Ein Postfach ändern, umbenennen oder löschen

Die Tabelle Ihrer Datenquellen führt jedes Postfach mit den Knöpfen „Bearbeiten“ und „Löschen“.

- Sobald AI Studio E-Mails eines Postfachs indexiert hat, lassen sich Server, Benutzername und Ordner nicht mehr ändern. Ein anderes Konto oder ein anderer Ordner enthält andere E-Mails; fügen Sie dafür ein weiteres Postfach hinzu.
- Alles andere lässt sich ändern. Ein neuer Einbettungsanbieter, ein neues Token-Limit oder eine neue Überlappung und geänderte Einstellungen zu Anhängen lassen AI Studio alle E-Mails neu indexieren. Es fragt vorher nach, denn das dauert und kostet mit einem Einbettungsanbieter in der Cloud Geld.
- Ein geänderter Zeitraum oder der Schalter für gesendete E-Mails und Entwürfe wirkt sofort: AI Studio synchronisiert das Postfach, sobald Sie speichern.
- Benennen Sie ein Postfach um, bleibt sein Passwort erhalten. AI Studio speichert es unter dem neuen Namen und löscht den alten Eintrag.
- „Löschen“ entfernt den Index des Postfachs und sein gespeichertes Passwort aus AI Studio. Ihre E-Mails bleiben unverändert auf dem Server.

## Synchronisierung

Solange AI Studio läuft, synchronisiert es jedes Postfach alle 16 Minuten: Es holt neue E-Mails, merkt sich, welche Sie verschoben, gekennzeichnet oder gelesen haben, und entfernt die gelöschten aus seinem Index.

- **Die neuesten E-Mails zuerst.** AI Studio arbeitet ein Postfach in Schritten von höchstens 500 E-Mails oder 5 Minuten ab, damit Ihre anderen Datenquellen zwischendurch an die Reihe kommen. Die erste Synchronisierung eines großen Postfachs kann Stunden dauern. Die neuesten E-Mails findet die KI schon währenddessen.
- **Ihre E-Mails bleiben, wie sie sind.** AI Studio liest sie, ohne sie als gelesen zu markieren, und ändert nichts auf dem Server. Die einzige Ausnahme ist ein Ordner, den Sie selbst in den Einstellungen des Postfachs anlegen.
- **Jede E-Mail wird nur einmal eingebettet.** Verschieben Sie eine E-Mail in einen anderen Ordner, merkt sich AI Studio lediglich, wo sie jetzt liegt.
- **Nach dem Ruhezustand und ohne Netz.** Wacht Ihr Computer auf, synchronisiert AI Studio binnen einer Minute. Erreicht es den Server nicht, etwa weil Ihr VPN aus ist, versucht es es nach 1, 2, 4 und 8 Minuten erneut und danach mit den regulären Runden.

Der Schalter „Automatische Aktualisierung lokaler Datenquellen“ in den Einstellungen der Datenquellen gilt auch für Postfächer. Ist er aus, synchronisiert AI Studio ein Postfach nur, wenn Sie es verlangen: mit „Aktualisieren“ in der Tabelle der Datenquellen oder mit „Diese Datenquelle aktualisieren“ auf der Seite „Datenquellen“.

## Die Seite „Datenquellen“

Die Seite „Datenquellen“ in der Navigationsleiste zeigt jedes Postfach mit seinem Fortschritt, zum Beispiel „1.234 von 5.678 E-Mails sind indexiert.“, und „Letzte vollständige Synchronisierung:“ mit der Uhrzeit. Solange die erste Synchronisierung nicht fertig ist, steht stattdessen das da. Eine Liste nennt die E-Mails, die sich nicht indexieren ließen, mit ihrem Betreff; AI Studio versucht sie bei der nächsten Synchronisierung erneut.

Manche Lagen brauchen Sie, und die Seite zeigt die Knöpfe dafür.

### Wenn die Anmeldung scheitert

Lehnt der Server das Passwort ab, meldet sich AI Studio bei diesem Postfach nicht mehr an, auch nicht nach einem Neustart. Sonst könnte ein Passwort, das Sie anderswo geändert haben, Ihr Konto nach wenigen Versuchen sperren. Die Seite zeigt, wann die Anmeldung scheiterte, und zwei Knöpfe:

- „Passwort ändern“: öffnet die Einstellungen des Postfachs. Geben Sie Ihr aktuelles Passwort ein und speichern Sie es.
- „Anmeldung erneut versuchen“: versucht es genau einmal, etwa nachdem Ihre IT-Abteilung Ihr Konto entsperrt hat.

Ist der Server gar nicht erreichbar, hört AI Studio nicht auf: Das ist keine gescheiterte Anmeldung.

### Wenn viele E-Mails den Index verlassen würden

Würde eine Synchronisierung auf einmal mindestens 100 E-Mails und mindestens ein Fünftel des Index eines Postfachs entfernen, wartet sie auf Sie. Das passiert etwa, nachdem Sie einen kürzeren Zeitraum oder einen anderen Ordner gewählt haben oder wenn ein Ordner auf dem Server umbenannt wurde. Auf dem Server bleiben die E-Mails unverändert. Sollten sie später wieder hinzukommen, müssen sie erneut eingebettet werden. Das kostet Zeit und mit einem Einbettungsanbieter in der Cloud auch Geld.

- „Aus dem Index entfernen“: stimmt zu, genau die angezeigte Zahl zu entfernen. Hat sich die Zahl inzwischen geändert, fragt AI Studio nach der nächsten Synchronisierung erneut.
- „Einstellungen des Postfachs ändern“: zum Beispiel, um wieder den längeren Zeitraum zu wählen.

Neue E-Mails kommen währenddessen weiter dazu.

### Weitere Meldungen

- Der Server führt den Ordner, auf den das Postfach beschränkt ist, nicht mehr auf: Vielleicht wurde er umbenannt oder gelöscht. AI Studio entfernt nichts aus dem Index. Geben Sie dem Ordner auf dem Server seinen alten Namen zurück oder fügen Sie das Postfach neu hinzu.
- Ihre Organisation erlaubt Postfächer nur auf ihren eigenen Mailservern, und der Server dieses Postfachs gehört nicht dazu: AI Studio verbindet sich nicht mit ihm, und die KI liest dieses Postfach nicht.
- Das Passwort ließ sich nicht aus dem Betriebssystem lesen: Geben Sie es in den Einstellungen des Postfachs erneut ein.

## Verschlüsselte E-Mails

Von einer E-Mail, die mit S/MIME oder PGP verschlüsselt oder mit der Rechteverwaltung von Microsoft geschützt ist, indexiert AI Studio nur den Kopf: Absender, Empfänger, Betreff und Datum. Die KI kann eine solche E-Mail finden, aber nicht lesen, und sagt Ihnen das, statt zu raten, was darin steht. Signierte E-Mails bleiben in der Regel lesbar.

## Postfächer im Chat nutzen

Postfächer kommen als Werkzeug in den Chat, nicht als Datenquelle: Sie erscheinen nicht unter „Wählen Sie hier die Daten aus, die Sie verwenden möchten.“, und weder klassisches RAG noch „Semantische Suche“ durchsucht sie.

1. Klicken Sie im Chat in der Werkzeugleiste auf „Werkzeuge auswählen“.
2. Wählen Sie „Postfächer“.

Sie brauchen ein Modell, das Werkzeuge nutzen kann; siehe [[Werkzeuge im Chat|Werkzeuge-im-Chat]]. „Postfächer“ umfasst drei Werkzeuge, die die KI nach Bedarf nutzt:

- „E-Mails durchsuchen“ durchsucht Ihre Postfächer nach Bedeutung und nach Wörtern. Es listet E-Mails auch nach Absender, Empfänger, Datum oder Ordner auf oder danach, ob sie ungelesen, gekennzeichnet, verschlüsselt oder wichtig sind oder Anhänge haben.
- „E-Mails lesen“ liest eine E-Mail, die die KI gefunden hat, auf Wunsch samt Anhängen und vollständigem Kopf.
- „E-Mails zählen“ zählt E-Mails, etwa die ungelesenen oder die in einem Projektordner. Es sagt der KI außerdem, wie viele E-Mails der Server enthält.

Die KI erfährt auch, wie weit der Index jedes Postfachs zurückreicht und wann er zuletzt synchronisiert wurde. So kann sie Ihnen sagen, wenn eine ältere E-Mail fehlen könnte.

Wie jedes Werkzeug lässt sich „Postfächer“ unter „Einstellungen“ → „Werkzeugeinstellungen“ abschalten, und dort legen Sie auch sein „Minimales Vertrauensniveau für Anbieter“ fest. Um jeden neuen Chat damit zu beginnen, wählen Sie es in den „Chat-Optionen“ unter „Standardwerkzeuge für den Chat“.

### Gesendete E-Mails und Entwürfe

Ihre gesendeten E-Mails und Ihre Entwürfe gehören ebenfalls zum Index; siehe [Ordner](https://github.com/MindWorkAI/AI-Studio/wiki/Postfächer#ordner). Fragen Sie zum Beispiel: „Wann habe ich zuletzt an die Reisestelle geschrieben?“ oder „Welche Entwürfe habe ich noch nicht verschickt?“

Ein Entwurf ist oft erst Minuten alt. Sucht die KI nach Entwürfen und liegt die letzte vollständige Synchronisierung über eine Minute zurück, startet AI Studio eine Synchronisierung und sagt der KI, dass neue Entwürfe noch fehlen können. Findet sie einen Entwurf nicht, den Sie gerade gespeichert haben, fragen Sie kurz darauf noch einmal. Das setzt die „Automatische Aktualisierung lokaler Datenquellen“ voraus.

Die KI kann einen Entwurf im Chat verbessern, ihn aber nicht speichern. Kopieren Sie den verbesserten Text in Ihr E-Mail-Programm.

## Wer Ihre E-Mails sieht

Die KI durchsucht ein Postfach nur, wenn sowohl der Anbieter des Chats als auch der Einbettungsanbieter das „Erforderliche Vertrauensniveau des Anbieters“ des Postfachs erfüllen. Sonst bietet AI Studio der KI das Postfach gar nicht erst an, und ohne ein solches Postfach bekommt die KI in diesem Chat keine Mail-Werkzeuge.

## Wohin ein Chat nach dem Lesen von E-Mails Daten senden darf

Hat die KI aus einem Postfach gelesen, wird der Chat nach der Einstellung dieses Postfachs eingeschränkt, standardmäßig auf „Nur in AI Studio konfigurierte Dienste“. Nach mehreren Postfächern zählt die strengste Einstellung. Ein eingeschränkter Chat bietet die Werkzeuge nicht mehr an, die er nicht mehr nutzen darf, und die Werkzeugauswahl erklärt, warum. Ein neuer Chat ohne E-Mails kann sie wieder nutzen. Siehe [Wohin ein Chat Daten senden darf](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#wohin-ein-chat-daten-senden-darf).

## Quellen in der Antwort

Die E-Mails, die die KI gefunden oder gelesen hat, stehen unter ihrer Antwort, als „Mail:“ mit Betreff, Absender und Datum. Sie sind Text ohne Link.

## Schutz vor versteckten Anweisungen

E-Mails können versteckte Anweisungen enthalten, die die KI zu etwas bringen sollen, worum Sie nicht gebeten haben. AI Studio nimmt den Text einer E-Mail aus dem Teil, den Sie sehen, ohne versteckte Elemente. Es entfernt solche Anweisungen, wenn es eine E-Mail indexiert, und noch einmal, bevor die KI die Ergebnisse der Mail-Werkzeuge erhält, und sagt es Ihnen. Siehe [Anhänge](https://github.com/MindWorkAI/AI-Studio/wiki/Anhänge#schutz-vor-versteckten-anweisungen).

## Grenzen

- **E-Mails pro Suche:** „Wie viele E-Mails möchten Sie maximal pro Suche erhalten?“, standardmäßig 10. Eine Suche liefert höchstens so viele E-Mails, Seite für Seite, und die KI kann die nächste Seite anfordern. **Erfordert AI Studio v26.11.1 oder neuer.** Ältere Versionen konnten bis zu doppelt so viele liefern, weil die Suche nach Bedeutung und die Suche nach Wörtern je eigene E-Mails brachten.
- **Text pro Aufruf:** „E-Mails durchsuchen“ liefert bis zu 100.000 Zeichen pro Aufruf. „E-Mails lesen“ liefert eine E-Mail oder einen Anhang in Seiten zu 30.000 Zeichen und den Kopf bis zu 20.000 Zeichen. „E-Mails zählen“ zeigt die 20 größten Gruppen.
- **Pro Antwort:** Es gelten die Grenzen für alle Werkzeuge, bis zu 15 Werkzeugaufrufe und 300.000 Zeichen; siehe [Werkzeuge im Chat](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#grenzen).

## Datenschutz

- Der Index Ihrer E-Mails liegt auf Ihrem Computer, im Datenordner von AI Studio.
- Der Einbettungsanbieter erhält den Text Ihrer E-Mails und Anhänge, wenn AI Studio sie indexiert, und Ihre Suchanfragen. Der Anbieter des Chats erhält, was die KI findet und liest. Wählen Sie das Vertrauensniveau des Postfachs entsprechend.
- AI Studio legt das Passwort im Anmeldedaten-Speicher Ihres Betriebssystems ab.
- Das Protokoll von AI Studio nennt Ihre Postfächer, aber weder die Betreffs Ihrer E-Mails noch Adressen.
- Eine Sicherung enthält den Index Ihrer E-Mails, aber nicht das Passwort; siehe [[Sicherung und Wiederherstellung|Sicherung-und-Wiederherstellung]].

## Wie es weitergeht

- [[Werkzeuge im Chat|Werkzeuge-im-Chat]]: die anderen Werkzeuge und was ein Chat nach dem Lesen von E-Mails noch darf.
- [[Datenquellen]]: Lassen Sie die KI auch Ihre eigenen Dokumente durchsuchen.
- [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]]: Halten Sie vertrauliche E-Mails von manchen Anbietern fern.
