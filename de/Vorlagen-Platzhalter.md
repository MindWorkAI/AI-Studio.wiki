English: [[Template Placeholders|Template-Placeholders]]

**Platzhalter** von AI Studio wie `{{meeting.date}}` oder `{{minutes.content}}` sagen der KI genau, was in Ihren Word- und PowerPoint-Vorlagen wohin gehört. Sie schreiben sie als gewöhnlichen Text in eine Vorlage, die KI füllt jeden mit dem, was Ihr Text dazu sagt, und in einer vorbereiteten Vorlage bleibt alles andere, wie Ihre Vorlage es vorgibt. **Erfordert AI Studio v26.12.1 oder neuer.**

## Einen Platzhalter schreiben

Ein Platzhalter ist ein Name zwischen zwei Paaren geschweifter Klammern: `{{date}}`, `{{recipient.address}}` oder `{{agendaItem.title}}`. Alle Namen finden Sie am Ende dieser Seite und in der App: In „Einstellungen“ unter „Dokumentvorlagen konfigurieren“ zeigt das Fragezeichen neben der Einleitung die Regeln, die Arten von Werten, Beispiele und alle Platzhalter, mit einem Suchfeld. Ein Knopf neben jedem Platzhalter und jedem Beispiel kopiert ihn in die Zwischenablage, sodass Sie ihn in Ihre Vorlage einfügen können.

- Groß- und Kleinschreibung spielt keine Rolle, und Leerzeichen innerhalb der Klammern sind erlaubt: `{{ Meeting.Date }}` funktioniert ebenso.
- Die Namen sind englisch, auch in einer deutschen Vorlage. Sie ändern sich nie, sodass eine vorbereitete Vorlage auch mit späteren Versionen funktioniert.
- Formatieren Sie einen Platzhalter so, wie sein Wert aussehen soll, etwa fett oder in der Schrift einer Überschrift: Ein Wert übernimmt das Aussehen seines Platzhalters. Teile des Inhalts, die ein Platzhalter der Art „Inhalt“ aufnimmt, behalten stattdessen die Formatvorlagen der Vorlage.
- Einen Namen, den AI Studio nicht kennt, lässt es unverändert im Dokument stehen, damit Ihnen ein Tippfehler auffällt.

Jeder Platzhalter hat eine Art, die sagt, welche Art von Wert er aufnimmt:

| Art | Was der Platzhalter aufnimmt |
|---|---|
| Text | Eine Zeile, z. B. ein Betreff. |
| Zeilen | Mehrere Zeilen, z. B. eine Postanschrift. |
| Liste | Einträge wie Namen werden innerhalb eines Satzes durch Kommas getrennt; stehen sie allein in einem Absatz, jeweils einer pro Zeile. |
| Datum | Ein Datum, geschrieben in der Sprache des Dokuments. |
| Uhrzeit | Eine Uhrzeit, geschrieben in der Sprache des Dokuments. |
| Zahl | Eine Zahl oder ein Betrag, wie im Inhalt angegeben. |
| Inhalt | Teile des Inhalts, wörtlich übernommen. Der Platzhalter steht allein in einem Absatz, der auch in einer Tabellenzelle oder einem Textfeld liegen kann. |
| Automatisch | AI Studio erzeugt den Wert selbst, ohne KI, z. B. das Inhaltsverzeichnis eines Word-Dokuments. |

## Vorbereitete und teilweise vorbereitete Vorlagen

Die KI füllt jeden Platzhalter mit dem, was Ihr Text dazu sagt. Ein Wert kommt an jede Stelle seines Platzhalters, etwa das Datum einer Sitzung in den Text und in eine Kopfzeile. Was mit dem Rest einer Word-Vorlage geschieht, hängt davon ab, ob ihre Platzhalter sagen, wohin Ihr Text kommt:

- **Vorbereitet:** Ein Platzhalter der Art „Inhalt“ wie `{{content}}` oder die Felder einer Tabellenzeile wie `{{agendaItem.title}}` sagen, wohin Ihr Text kommt. AI Studio liest die Platzhalter und braucht keine Analyse der Vorlage, siehe [Eine Word-Vorlage ausfüllen](https://github.com/MindWorkAI/AI-Studio/wiki/Dokumentvorlagen#eine-word-vorlage-ausfüllen). Schon der erste Export geht darum so schnell wie jeder spätere, und kein Text der Vorlage erreicht ein Modell, nur die Namen ihrer Platzhalter und ihre Bedeutung. Alles ohne Platzhalter bleibt, wie Ihre Vorlage es vorgibt, auch Formularfelder und Inhaltssteuerelemente.
- **Teilweise vorbereitet:** Die Platzhalter nehmen nur Angaben auf, etwa das Datum, den Autor oder die Version, während der Hauptteil der Vorlage Beispieltext zeigt, z. B. Überschriften, Listen und Tabellen. Dann analysiert die KI den Rest der Vorlage einmal, wie bei einer Vorlage ohne Platzhalter, und ersetzt ihren Beispieltext durch Ihren Text, während AI Studio die Platzhalter füllt. Wie jede Analyse einer Vorlage liest sie dabei den Text der Vorlage.
- **Nicht vorbereitet:** Eine Vorlage ohne Platzhalter, den AI Studio ausfüllen kann, durchläuft die Analyse als Ganzes.

„Platzhalter prüfen“ zeigt Ihnen, ob eine Word-Vorlage vorbereitet oder teilweise vorbereitet ist, siehe [Eine Vorlage prüfen](https://github.com/MindWorkAI/AI-Studio/wiki/Vorlagen-Platzhalter#eine-vorlage-prüfen). Eine PowerPoint-Vorlage wird nie analysiert: Der Folien-Assistent plant seine Folien für die Layouts der Vorlage.

## Platzhalter in Word-Vorlagen

Platzhalter der Arten „Text“, „Zeilen“, „Liste“, „Datum“, „Uhrzeit“ und „Zahl“ funktionieren überall: im Text, in Tabellen, in Kopf- und Fußzeilen und in Textfeldern.

- **Inhalt:** Ein Platzhalter der Art „Inhalt“, etwa `{{content}}` oder `{{minutes.decisions}}`, steht allein in einem Absatz des Texts des Dokuments, einer Tabellenzelle oder eines Textfelds darin, denn die Teile Ihres Texts treten an seine Stelle: Absätze, Listen und Tabellen. In einer Kopf- oder Fußzeile kann er nicht stehen, und jeder darf nur einmal in einer Vorlage stehen. Ein Textfeld behält seine Größe und verbirgt, was nicht hineinpasst. Geben Sie ihm daher kurze Teile, etwa eine Zusammenfassung, oder lassen Sie Word seine Größe an den Text anpassen.
- **Inhaltsverzeichnis:** `{{toc}}`, allein in einem Absatz des Texts, aber nicht in einem Textfeld, wird ein Inhaltsverzeichnis. Wenn Sie das Dokument öffnen, fragt Word womöglich, ob es seine Felder aktualisieren soll; wählen Sie „Ja“, damit es das Verzeichnis füllt.
- **Kapitel und Abschnitt:** `{{chapter.title}}` und `{{section.title}}` zeigen die Überschrift des aktuellen Kapitels und Abschnitts, etwa in der Kopfzeile eines Romans oder eines Berichts. Sie funktionieren überall, wo Werte funktionieren, aber nicht in einer Tabellenzeile, die sich wiederholt. AI Studio fügt sie als Felder ein, und Word zeigt auf jeder Seite die Überschrift des Kapitels, in dem die Seite liegt. Die Kapitel sind die obersten Überschriften nach der Überschrift, mit der Ihr Text beginnt, etwa die `##`-Überschriften eines Texts mit `# Titel` und `## Kapitel 1`; beginnt Ihr Text nicht mit einer Überschrift, sind es seine obersten Überschriften. Die Abschnitte sind die Überschriften eine Ebene unter den Kapiteln. Hat Ihr Text keine Überschrift dieser Ebene, bleibt die Stelle leer. Im Text des Dokuments, statt in einer Kopf- oder Fußzeile, fragt Word beim Öffnen womöglich, ob es die Felder aktualisieren soll; wählen Sie „Ja“.
- **Tabellenzeilen:** Die Felder einer Tabellenzeile, in den Tabellen unten mit „(Tabellenzeile)“ markiert, etwa `{{agendaItem.title}}` oder `{{lineItem.amount}}`, stehen gemeinsam in einer Zeile einer Tabelle im Text des Dokuments, nicht in einer Tabelle innerhalb einer anderen. AI Studio wiederholt diese Zeile für jeden Eintrag, mitsamt ihrer Formatierung und ihrem festen Text, etwa „Verantwortlich: `{{actionItem.responsible}}`“. Alle anderen Zeilen der Tabelle bleiben, etwa eine Kopf- oder eine Summenzeile. Ein Feld, das ein Eintrag nicht füllt, bleibt leer, und ohne jeden Eintrag entfällt die Zeile. Jede Art von Eintrag, etwa Tagesordnungspunkte oder Aufgaben, bekommt eine Zeile, und eine Zeile enthält nur die Felder einer Art.
- **Inhaltssteuerelemente:** Platzhalter funktionieren auch in den Inhaltssteuerelementen von Word, außer ein Steuerelement ist an eine Eigenschaft des Dokuments gebunden; das Steuerelement zeigt dann den Wert statt seines Hinweistexts. Auch eine Tabelle, deren Zeilen sich wiederholen, darf in einem Inhaltssteuerelement liegen. Eine Tabellenzeile, die selbst ein Inhaltssteuerelement ist, etwa ein Eintrag eines wiederholten Abschnitts, nimmt keinen Platzhalter auf, ebenso wenig eine Fußnote oder eine Endnote: Die Prüfung meldet solche Platzhalter.
- **Platzhalter ohne Wert:** Ein Platzhalter, für den Ihr Text keinen Wert liefert, folgt der Einstellung „Platzhalter, die das Modell nicht ausgefüllt hat“ in „KI-Aufgabe: Dokumentvorlagen ausfüllen“ in den [[Einstellungen]]: „Beispieltext gelb markieren“ lässt den Platzhalter gelb markiert im Dokument stehen, „Beispieltext behalten“ lässt ihn unmarkiert stehen, „Platzhalter leer lassen“ entfernt ihn.

Füllt die KI die Vorlage nicht aus, weil Sie „Platzhalter in Word-Vorlagen ausfüllen?“ ausgeschaltet haben, kein Modell Ihren Text sehen darf oder das Modell keine brauchbare Antwort gab, nutzt AI Studio die Platzhalter trotzdem: `{{content}}`, sonst der erste Platzhalter der Art „Inhalt“ im Text, möglichst einer außerhalb eines Textfelds, nimmt Ihren ganzen Text auf, `{{date}}` das heutige Datum, `{{toc}}` wird das Inhaltsverzeichnis, und `{{chapter.title}}` und `{{section.title}}` zeigen die Überschriften Ihres Texts. Alle anderen Platzhalter bleiben ohne Wert, wie die Einstellung oben es sagt. Eine Vorlage ohne Platzhalter der Art „Inhalt“ bekommt Ihren Text anstelle ihres Beispieltexts, wie eine Vorlage ohne Platzhalter, und ihre Platzhalter, etwa das Datum in einer Kopfzeile, werden auf dieselbe Weise gefüllt.

## Platzhalter in PowerPoint-Vorlagen

Der [[Folien-Assistent]] füllt Platzhalter an drei Stellen:

- in den Textfeldern des Folienmasters und der Folienlayouts, etwa einer Fußzeile mit dem Namen des Projekts, die jede Folie zeigt;
- in jedem Text auf den Folien Ihrer Vorlage, die die Präsentation übernimmt, siehe „Folien der Vorlage“ im Folien-Assistenten;
- in der „(Optional) Fußzeile“, die Sie im Folien-Assistenten eingeben.

Jeder Platzhalter nimmt einen Wert für die ganze Präsentation auf. Besteht der Hinweistext eines Platzhalters in einem Folienlayout, den PowerPoint zeigt, bis jemand etwas eingibt, aus genau einem Platzhalter von AI Studio, etwa `{{minutes.decisions}}`, erfährt die KI, wofür dieses Feld des Layouts gedacht ist. Felder von Tabellenzeilen, `{{toc}}`, `{{chapter.title}}` und `{{section.title}}` funktionieren nur in Word.

Folien werden gezeigt und nicht später ausgefüllt, darum zeigt eine Folie keinen Platzhalter, für den Ihr Text keinen Wert liefert: AI Studio entfernt ihn, und der Assistent nennt die Platzhalter, die er entfernt hat.

## Eine Vorlage prüfen

In „Ihre Dokumentvorlagen“ zeigt „Platzhalter prüfen“ neben einer Word- oder PowerPoint-Vorlage, was AI Studio in ihr findet, auch bei den Vorlagen Ihrer Organisation:

- „Platzhalter, die AI Studio ausfüllt“, jeweils mit ihrer Art und einem Knopf, der sie kopiert. Bei einer Word-Vorlage sagt ein Hinweis darunter, ob ihre Platzhalter sagen, wohin Ihr Text kommt, sodass AI Studio keine Analyse braucht, oder ob die KI den Rest der Vorlage einmal analysiert, siehe [Vorbereitete und teilweise vorbereitete Vorlagen](https://github.com/MindWorkAI/AI-Studio/wiki/Vorlagen-Platzhalter#vorbereitete-und-teilweise-vorbereitete-vorlagen).
- „Platzhalter, die AI Studio nicht ausfüllen kann“, jeweils mit ihrem Ort, etwa „Kopf- oder Fußzeile“ oder „Folie 3“, und dem Grund, etwa einem Tippfehler im Namen oder einem Platzhalter der Art „Inhalt“ in einer Kopfzeile. Diese Platzhalter bleiben unverändert in der Vorlage. Korrigieren Sie sie in Word oder PowerPoint und prüfen Sie die Vorlage dann erneut.

Ein Platzhalter zählt nur als reiner Text: Läuft ein Link, ein Zeilenumbruch, eine nachverfolgte Änderung oder ein Feld durch ihn, meldet ihn die Prüfung. Löschen Sie den Platzhalter dann und geben Sie ihn neu ein.

Die Prüfung meldet auch einen Ausdruck, der wie ein Platzhalter aussieht, aber keiner ist, etwa `{{meeting_date}}` mit einem Unterstrich oder `{{meeting date}}` mit einem Leerzeichen. AI Studio lässt einen solchen Ausdruck unverändert. Ein Name besteht aus den Buchstaben A bis Z und Ziffern, beginnt mit einem Buchstaben und trennt seine Teile mit Punkten, etwa `{{meeting.date}}`.

## Beispiele

**Ein Brief**, ein Absatz pro Zeile: Die Empfängeradresse umfasst so viele Zeilen wie nötig, Ort und Datum stehen in derselben Zeile, und `{{content}}` steht allein in einem Absatz, in den der Brieftext eingefügt wird.

```text
{{recipient.address}}
{{place}}, {{date}}
{{subject}}
{{letter.salutation}}
{{content}}
{{letter.closing}}
{{signatory.name}}
```

**Mehrere Platzhalter innerhalb eines Satzes:** AI Studio gibt das Datum und die Uhrzeiten in der Sprache des Dokuments aus; die umgebenden Wörter bleiben unverändert.

```text
Sitzung am {{meeting.date}} von {{meeting.start}} bis {{meeting.end}} Uhr
```

**Eine Liste innerhalb eines Satzes** trennt ihre Einträge durch Kommas. Steht sie allein in einem Absatz, wird jeder Eintrag in einer eigenen Zeile angezeigt.

```text
Teilnehmende: {{meeting.participants}}
```

**Ein Protokoll in einer Word-Vorlage:** eine Kopfzeile und eine Zeile, deren linke Zelle den Titel und den Text eines Tagesordnungspunkts enthält, jeweils in einem eigenen Absatz, während die rechte Zelle nur die Aufgaben aufnimmt, oft keine. AI Studio wiederholt die zweite Zeile für jeden Tagesordnungspunkt und behält die Kopfzeile.

| Punkt | Aufgaben |
|---|---|
| `{{agendaItem.title}}`<br>`{{agendaItem.content}}` | `{{agendaItem.actions}}` |

**Eine Rechnung in einer Word-Vorlage:** AI Studio wiederholt die Zeile der Posten für jeden Posten, behält die Kopfzeile und füllt die Summenzeilen darunter.

| Position | Menge | Preis | Betrag |
|---|---|---|---|
| `{{lineItem.description}}` | `{{lineItem.quantity}}` | `{{lineItem.unitPrice}}` | `{{lineItem.amount}}` |
| Netto | | | `{{total.net}}` |
| Steuer | | | `{{total.tax}}` |
| Gesamt | | | `{{total.gross}}` |

**Ein Textfeld im Folienmaster einer PowerPoint-Vorlage:** Auf jeder Folie werden der Projektname und das Datum angezeigt. Auch für die Fußzeile, die Sie im Folien-Assistenten eingeben, können Sie Platzhalter verwenden.

```text
{{project.name}} · {{date}}
```

**Der Hinweistext eines Platzhalters in einem Folienlayout:** Besteht er aus genau einem Platzhalter von AI Studio, erfährt die KI, wofür dieses Feld des Layouts gedacht ist.

```text
{{minutes.decisions}}
```

## Alle Platzhalter

Die Art jedes Platzhalters sagt, was er aufnimmt, siehe [Einen Platzhalter schreiben](https://github.com/MindWorkAI/AI-Studio/wiki/Vorlagen-Platzhalter#einen-platzhalter-schreiben). „(Tabellenzeile)“ markiert die Felder einer Tabellenzeile, die nur in Word funktionieren.

### Allgemein

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{title}}`, `{{subtitle}}` | Text | Titel und Untertitel des Dokuments |
| `{{subject}}` | Text | Betreffzeile, z. B. eines Briefes |
| `{{date}}` | Datum | Datum des Dokuments |
| `{{place}}` | Text | Ort, an dem das Dokument verfasst wird, z. B. vor dem Datum eines Briefes |
| `{{content}}` | Inhalt | Hauptinhalt: alles, was von keinem anderen Platzhalter übernommen wird. Ohne KI wird der gesamte Inhalt hier eingefügt. |
| `{{summary}}`, `{{abstract}}` | Inhalt | Zusammenfassung und Abstract |
| `{{keywords}}` | Liste | Schlagwörter |
| `{{notes}}` | Inhalt | Notizen und Anmerkungen |
| `{{toc}}` | Automatisch | Inhaltsverzeichnis, das AI Studio als Word-Feld einfügt |
| `{{chapter.title}}`, `{{section.title}}` | Automatisch | Überschriften des aktuellen Kapitels und Abschnitts, z. B. in einer Kopfzeile: Word zeigt sie auf jeder Seite an |
| `{{authors}}`, `{{reviewers}}`, `{{approvers}}` | Liste | Autorinnen und Autoren, Prüferinnen und Prüfer sowie die Personen, die das Dokument genehmigen |
| `{{creator}}` | Text | Person, die das Dokument erstellt hat und es neben den weiteren Autorinnen und Autoren verantwortet |
| `{{distributionList}}`, `{{attachments}}` | Liste | Weitere Empfänger und Anlagen |
| `{{references}}` | Inhalt | Literatur- oder Quellenverzeichnis |
| `{{version}}`, `{{status}}` | Text | Version und Status, z. B. Entwurf |
| `{{classification}}` | Text | Einstufung oder Vertraulichkeit, z. B. intern |
| `{{fileNumber}}` | Text | Akten- oder Geschäftszeichen, unter dem die Organisation den Vorgang führt |
| `{{ourReference}}`, `{{yourReference}}` | Text | Bezugszeichen des Absenders und des Empfängers, z. B. in einem Brief |
| `{{yourReferenceDate}}` | Datum | Datum der Nachricht des Empfängers, auf die das Dokument antwortet |
| `{{deadline}}` | Datum | Frist, die das Dokument setzt |

### Briefe und Kontakte

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{sender.name}}`, `{{sender.role}}`, `{{sender.organization}}`, `{{sender.department}}` | Text | Absender mit Funktion, Organisation und Abteilung |
| `{{sender.address}}` | Zeilen | Postanschrift des Absenders |
| `{{sender.email}}`, `{{sender.phone}}` | Text | E-Mail-Adresse und Telefonnummer des Absenders |
| `{{recipient.name}}`, `{{recipient.organization}}`, `{{recipient.department}}` | Text | Empfänger mit Organisation und Abteilung |
| `{{recipient.address}}` | Zeilen | Postanschrift des Empfängers, wie auf einem Briefumschlag |
| `{{recipient.email}}` | Text | E-Mail-Adresse des Empfängers |
| `{{letter.salutation}}`, `{{letter.closing}}` | Text | Anrede und Grußformel eines Briefes |
| `{{signatory.name}}`, `{{signatory.role}}` | Text | Person, die das Dokument unterzeichnet, und ihre Funktion |
| `{{contact.details}}` | Zeilen | Kontaktdaten als ein Block |
| `{{contact.name}}`, `{{contact.email}}`, `{{contact.phone}}`, `{{contact.department}}` | Text | Ansprechperson mit E-Mail-Adresse, Telefonnummer und Abteilung |

### Organisation und Zahlung

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{organization.name}}`, `{{organization.website}}` | Text | Name und Website der Organisation, die das Dokument ausstellt |
| `{{organization.address}}` | Zeilen | Postanschrift der Organisation |
| `{{organization.taxNumber}}` | Text | Nationale Steuernummer, z. B. Steuernummer (DE), EIN (US), ABN (AU), Business Number (CA) oder Unified Social Credit Code (CN) |
| `{{organization.vatId}}` | Text | Umsatzsteuer-Kennung, z. B. USt-IdNr. (EU), VAT Number (UK), GSTIN (IN), GST/HST-Nummer (CA) oder die Registrierungsnummer mit T am Anfang (JP) |
| `{{organization.registerNumber}}` | Text | Nummer im Handels- oder Unternehmensregister, z. B. bei Companies House, oder eine Corporate Number (JP) |
| `{{customer.vatId}}` | Text | USt-IdNr. des Kunden, z. B. für das Reverse-Charge-Verfahren in der EU |
| `{{payment.bankDetails}}` | Zeilen | Bankverbindung als ein Block, so wie der Inhalt sie schreibt: in jedem Land die robusteste Wahl |
| `{{payment.accountHolder}}` | Text | Kontoinhaber oder Begünstigter des Bankkontos |
| `{{payment.bankName}}`, `{{payment.bankBranch}}` | Text | Bank und Filiale |
| `{{payment.bankAddress}}` | Zeilen | Postanschrift der Bank, z. B. für Auslandsüberweisungen |
| `{{payment.iban}}`, `{{payment.bic}}` | Text | IBAN und BIC, auch SWIFT-Code genannt |
| `{{payment.accountNumber}}` | Text | Kontonummer in der im jeweiligen Land üblichen Schreibweise, z. B. CLABE (MX), CBU oder CVU (AR) oder CCI (PE) |
| `{{payment.routingCode}}` | Text | Nationale Bankleitzahl, z. B. ABA Routing Number (US), Sort Code (UK), Institution and Transit Number (CA), BSB (AU), IFSC (IN), CNAPS-Code (CN), Bank- und Filialcode (JP) oder Bankleitzahl (DE) |
| `{{payment.accountType}}` | Text | Art des Bankkontos, z. B. Girokonto oder Sparkonto |
| `{{payment.alias}}` | Text | Alias für Sofortzahlungen, z. B. PIX-Schlüssel (BR), UPI-ID (IN), PayNow (SG) oder CBU-Alias (AR) |
| `{{payment.reference}}` | Text | Verwendungszweck |
| `{{payment.terms}}` | Zeilen | Zahlungsbedingungen |
| `{{payment.dueDate}}` | Datum | Datum, bis zu dem die Zahlung fällig ist |

### Sitzungen und Protokolle

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{meeting.title}}`, `{{meeting.type}}`, `{{meeting.number}}` | Text | Thema, Art und Nummer der Sitzung |
| `{{meeting.date}}` | Datum | Datum der Sitzung oder Veranstaltung |
| `{{meeting.start}}`, `{{meeting.end}}` | Uhrzeit | Beginn und Ende der Sitzung |
| `{{meeting.location}}` | Text | Ort, Raum oder Link der Sitzung |
| `{{meeting.chair}}`, `{{meeting.minuteTaker}}` | Text | Sitzungsleitung und Protokollführung |
| `{{meeting.participants}}`, `{{meeting.absentees}}`, `{{meeting.guests}}` | Liste | Teilnehmende, Abwesende und Gäste |
| `{{meeting.agenda}}` | Inhalt | Tagesordnung |
| `{{meeting.invitationDate}}`, `{{meeting.nextDate}}` | Datum | Datum der Einladung und der nächsten Sitzung |
| `{{minutes.number}}` | Text | Nummer des Protokolls |
| `{{minutes.content}}` | Inhalt | Was in der Sitzung berichtet und besprochen wurde |
| `{{minutes.decisions}}` | Inhalt | Beschlüsse der Sitzung |
| `{{actionItems}}` | Inhalt | Aufgaben in einer Liste |
| `{{agendaItem.number}}`, `{{agendaItem.title}}`, `{{agendaItem.presenter}}` | Text (Tabellenzeile) | Nummer, Titel und vortragende Person eines Tagesordnungspunkts |
| `{{agendaItem.content}}` | Inhalt (Tabellenzeile) | Was zu einem Tagesordnungspunkt berichtet und besprochen wurde |
| `{{agendaItem.decisions}}`, `{{agendaItem.actions}}` | Zeilen (Tabellenzeile) | Beschlüsse, Aufgaben und Hinweise zu einem Tagesordnungspunkt, oft leer |
| `{{agendaItem.responsible}}` | Text (Tabellenzeile) | Wer für die Aufgaben eines Tagesordnungspunkts verantwortlich ist |
| `{{agendaItem.dueDate}}` | Datum (Tabellenzeile) | Bis wann die Aufgaben eines Tagesordnungspunkts erledigt sein sollen |
| `{{actionItem.number}}`, `{{actionItem.task}}`, `{{actionItem.responsible}}`, `{{actionItem.status}}` | Text (Tabellenzeile) | Nummer, Beschreibung, zuständige Person und Status einer Aufgabe |
| `{{actionItem.dueDate}}` | Datum (Tabellenzeile) | Bis wann eine Aufgabe erledigt sein soll |
| `{{participant.name}}`, `{{participant.organization}}`, `{{participant.role}}`, `{{participant.attendance}}` | Text (Tabellenzeile) | Name, Organisation, Rolle und Anwesenheit einer teilnehmenden Person |

### Berichte, Projekte und Wissenschaft

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{report.number}}`, `{{report.period}}` | Text | Nummer und Zeitraum eines Berichts |
| `{{project.name}}`, `{{project.acronym}}`, `{{project.number}}` | Text | Name, Akronym und Nummer des Projekts |
| `{{project.grantNumber}}`, `{{project.funder}}`, `{{project.lead}}` | Text | Förderkennzeichen, Fördergeber und Leitung des Projekts |
| `{{project.start}}`, `{{project.end}}` | Datum | Beginn und Ende des Projekts |
| `{{section.introduction}}`, `{{section.methods}}`, `{{section.results}}`, `{{section.discussion}}` | Inhalt | Kapitel, deren Überschriften die Vorlage vorgibt: Einleitung, Methoden, Ergebnisse und Diskussion |
| `{{section.conclusion}}`, `{{section.outlook}}`, `{{section.acknowledgements}}`, `{{section.appendix}}` | Inhalt | Weitere Kapitel, deren Überschriften die Vorlage vorgibt: Fazit, Ausblick, Danksagung und Anhang |
| `{{review.recommendation}}` | Text | Empfehlung eines Gutachtens, z. B. „annehmen“ |
| `{{review.summary}}`, `{{review.strengths}}`, `{{review.weaknesses}}`, `{{review.comments}}` | Inhalt | Zusammenfassung, Stärken, Schwächen und Anmerkungen eines Gutachtens |
| `{{milestones}}`, `{{risks}}`, `{{revisions}}` | Inhalt | Meilensteine, Risiken und Änderungshistorie, jeweils als ein Block |
| `{{milestone.name}}`, `{{milestone.status}}` | Text (Tabellenzeile) | Name und Status eines Meilensteins |
| `{{milestone.date}}` | Datum (Tabellenzeile) | Datum eines Meilensteins |
| `{{risk.description}}`, `{{risk.probability}}`, `{{risk.impact}}`, `{{risk.mitigation}}` | Text (Tabellenzeile) | Beschreibung, Wahrscheinlichkeit, Auswirkung und Gegenmaßnahmen eines Risikos |
| `{{revision.version}}`, `{{revision.author}}`, `{{revision.changes}}` | Text (Tabellenzeile) | Version, Autor und Änderungen einer Überarbeitung |
| `{{revision.date}}` | Datum (Tabellenzeile) | Datum einer Überarbeitung |

### Labor und Experimente

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{experiment.title}}`, `{{experiment.number}}`, `{{experiment.location}}` | Text | Name, Nummer und Labor des Experiments |
| `{{experiment.date}}` | Datum | Datum des Experiments |
| `{{experiment.operator}}`, `{{experiment.supervisor}}`, `{{experiment.witness}}` | Text | Person, die das Experiment durchführt, verantwortliche Person und Zeugin oder Zeuge |
| `{{experiment.hypothesis}}` | Text | Hypothese des Experiments |
| `{{experiment.objective}}`, `{{experiment.setup}}`, `{{experiment.materials}}` | Inhalt | Zielsetzung, Aufbau sowie Materialien und Geräte des Experiments |
| `{{experiment.procedure}}`, `{{experiment.parameters}}`, `{{experiment.observations}}` | Inhalt | Durchführung, Parameter und Beobachtungen des Experiments |
| `{{experiment.results}}`, `{{experiment.deviations}}`, `{{experiment.safety}}` | Inhalt | Ergebnisse, Abweichungen vom Plan und Sicherheitshinweise |
| `{{experiment.samples}}` | Liste | Proben des Experiments |
| `{{labNotebook.number}}`, `{{labNotebook.page}}` | Text | Laborbuch und Seite |

### Angebote, Bestellungen und Rechnungen

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{invoice.number}}`, `{{invoice.servicePeriod}}` | Text | Rechnungsnummer und Datum oder Zeitraum der Leistung |
| `{{invoice.date}}` | Datum | Rechnungsdatum |
| `{{quote.number}}` | Text | Nummer des Angebots |
| `{{quote.date}}`, `{{quote.validUntil}}` | Datum | Datum des Angebots und Datum, bis zu dem es gilt |
| `{{order.number}}`, `{{customer.number}}` | Text | Bestell- und Kundennummer |
| `{{order.date}}`, `{{delivery.date}}` | Datum | Datum der Bestellung und der Lieferung |
| `{{delivery.address}}` | Zeilen | Lieferanschrift |
| `{{lineItems}}` | Inhalt | Posten als ein Block |
| `{{lineItem.position}}`, `{{lineItem.description}}`, `{{lineItem.unit}}` | Text (Tabellenzeile) | Position, Beschreibung und Einheit eines Postens |
| `{{lineItem.quantity}}`, `{{lineItem.unitPrice}}`, `{{lineItem.taxRate}}`, `{{lineItem.amount}}` | Zahl (Tabellenzeile) | Menge, Einzelpreis, Steuersatz und Betrag eines Postens |
| `{{total.net}}`, `{{total.tax}}`, `{{total.taxRate}}`, `{{total.gross}}`, `{{total.discount}}` | Zahl | Nettosumme, Steuern, Steuersatz, Bruttosumme und Rabatt |
| `{{total.currency}}` | Text | Währung der Beträge |
| `{{total.calculation}}` | Inhalt | Wie sich der Gesamtbetrag berechnet |

### Gerichte und Verträge

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{court.name}}`, `{{court.division}}` | Text | Gericht mit seiner Kammer oder seinem Senat |
| `{{case.number}}`, `{{case.title}}`, `{{case.subject}}`, `{{case.value}}` | Text | Aktenzeichen, Bezeichnung, Gegenstand und Streitwert eines Verfahrens |
| `{{case.claimant}}`, `{{case.defendant}}`, `{{case.claimantCounsel}}`, `{{case.defendantCounsel}}` | Text | Parteien eines Verfahrens und ihre Bevollmächtigten |
| `{{case.judges}}`, `{{case.witnesses}}`, `{{case.experts}}` | Liste | Richter, Zeugen und Sachverständige |
| `{{case.hearingDate}}` | Datum | Termin der mündlichen Verhandlung |
| `{{case.facts}}`, `{{case.motions}}`, `{{case.evidence}}` | Inhalt | Sachverhalt, Anträge und Beweismittel eines Verfahrens |
| `{{case.reasoning}}`, `{{case.ruling}}` | Inhalt | Begründung und Tenor einer Entscheidung |
| `{{client.name}}`, `{{client.number}}`, `{{attorney.name}}`, `{{attorney.firm}}` | Text | Mandant mit Nummer, Rechtsanwalt und Kanzlei |
| `{{contract.number}}`, `{{contract.title}}`, `{{contract.noticePeriod}}`, `{{contract.remuneration}}`, `{{contract.signingPlace}}` | Text | Nummer, Titel, Kündigungsfrist, Vergütung und Ort der Vertragsunterzeichnung |
| `{{contract.parties}}` | Zeilen | Vertragsparteien, jeweils eine pro Zeile |
| `{{contract.start}}`, `{{contract.end}}`, `{{contract.signingDate}}` | Datum | Beginn, Ende und Datum der Unterzeichnung eines Vertrags |
| `{{contract.subject}}`, `{{contract.clauses}}` | Inhalt | Vertragsgegenstand und Vertragsklauseln |

### Medizin

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{patient.name}}`, `{{patient.id}}`, `{{patient.insurer}}`, `{{patient.insuranceNumber}}`, `{{patient.caseNumber}}` | Text | Patient mit Patientennummer, Krankenkasse, Versichertennummer und Fallnummer |
| `{{patient.dateOfBirth}}` | Datum | Geburtsdatum des Patienten |
| `{{patient.address}}` | Zeilen | Postanschrift des Patienten |
| `{{medical.department}}`, `{{medical.physician}}`, `{{medical.referringPhysician}}`, `{{medical.followUp}}` | Text | Station, behandelnder und überweisender Arzt sowie Termin der Wiedervorstellung |
| `{{medical.admissionDate}}`, `{{medical.dischargeDate}}` | Datum | Aufnahme und Entlassung |
| `{{medical.history}}`, `{{medical.findings}}`, `{{medical.diagnoses}}`, `{{medical.procedures}}` | Inhalt | Anamnese, Befunde, Diagnosen und Eingriffe |
| `{{medical.therapy}}`, `{{medical.medication}}`, `{{medical.labResults}}`, `{{medical.recommendation}}` | Inhalt | Therapie, Medikation, Laborwerte und empfohlenes weiteres Vorgehen |
| `{{medical.allergies}}` | Liste | Allergien |

### Sicherheit und öffentliche Verwaltung

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{security.releasability}}`, `{{security.copyNumber}}`, `{{security.originator}}` | Text | Freigabevermerk, Ausfertigungsnummer und herausgebende Stelle einer Verschlusssache |
| `{{authority.name}}`, `{{authority.department}}`, `{{authority.officer}}` | Text | Behörde mit ihrem Referat und der zuständigen Sachbearbeitung |
| `{{application.number}}` | Text | Nummer eines Antrags |
| `{{application.date}}` | Datum | Datum eines Antrags |
| `{{applicant.name}}` | Text | Name der antragstellenden Person |
| `{{applicant.address}}` | Zeilen | Postanschrift der antragstellenden Person |
| `{{notice.legalBasis}}`, `{{notice.fee}}` | Text | Rechtsgrundlage und Gebühr eines Bescheids |
| `{{notice.ruling}}`, `{{notice.reasoning}}` | Inhalt | Entscheidung und Begründung eines Bescheids |

### Dienstreisen

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{trip.destination}}`, `{{trip.purpose}}` | Text | Ziel und Zweck einer Dienstreise |
| `{{trip.start}}`, `{{trip.end}}` | Datum | Beginn und Ende einer Dienstreise |
| `{{trip.travelers}}` | Liste | Reisende |
| `{{trip.costs}}` | Inhalt | Kosten einer Dienstreise |

### Hochschulen und Lehre

| Platzhalter | Art | Bedeutung |
|---|---|---|
| `{{university.name}}`, `{{university.faculty}}`, `{{university.institute}}` | Text | Hochschule, Fakultät und Lehrstuhl oder Institut |
| `{{student.name}}`, `{{student.id}}`, `{{student.program}}`, `{{student.degree}}`, `{{student.semester}}` | Text | Name, Matrikelnummer, Studiengang, Abschluss und Fachsemester einer studierenden Person |
| `{{course.title}}`, `{{course.number}}`, `{{course.term}}`, `{{course.lecturer}}`, `{{course.credits}}` | Text | Titel, Nummer, Semester, Dozent und Leistungspunkte einer Lehrveranstaltung |
| `{{thesis.title}}`, `{{thesis.type}}`, `{{thesis.supervisor}}` | Text | Titel, Art und Betreuungsperson einer Abschlussarbeit |
| `{{thesis.examiners}}` | Liste | Gutachter oder Prüfer einer Abschlussarbeit |
| `{{thesis.submissionDate}}`, `{{thesis.defenseDate}}` | Datum | Abgabe und Verteidigung einer Abschlussarbeit |
| `{{exam.grade}}`, `{{exam.examiner}}` | Text | Note und Prüfer einer Prüfung |
| `{{exam.date}}` | Datum | Prüfungsdatum |
