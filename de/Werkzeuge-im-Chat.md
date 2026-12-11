English: [[Tools in the Chat|Tools-in-the-Chat]]

KI-Modelle können selbstständig **Werkzeuge** nutzen: Fragen Sie etwas, das ein Modell nicht aus seinem Wissen beantworten kann, durchsucht es das Web oder liest eine Seite und antwortet mit den Quellen, die es genutzt hat. Sie entscheiden, welche Werkzeuge ein Modell nutzen darf, und Sie können verfolgen, was es tut.

## Die Werkzeuge

| Werkzeug | Was es tut |
|---|---|
| „Websuche“ | Durchsucht das Web mit einem Ihrer Suchdienste und liest die passendsten Seiten. Muss erst eingerichtet werden. |
| „Webseite lesen“ | Lädt eine Webseite und liest ihren Inhalt. Dokumente, etwa PDF- oder Word-Dateien, erfordern AI Studio v26.12.1 oder neuer. |
| „Confluence durchsuchen“ | Findet Seiten im Confluence-Wiki Ihrer Organisation und liest ab AI Studio v26.12.1 die besten Ergebnisse sofort. Muss erst eingerichtet werden. |
| „Semantische Suche“ | Lässt die KI die Datenquellen Ihres Chats selbst durchsuchen. Sie arbeitet von allein, sobald ein Chat Datenquellen hat; siehe [Datenquellen](https://github.com/MindWorkAI/AI-Studio/wiki/Datenquellen). |
| „Mathematik“ | Ein Prototyp: Lässt die KI exakt rechnen und mit Formeln arbeiten, direkt auf Ihrem Rechner; siehe [Mathematik](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#mathematik-prototyp). |
| „Postfächer“ | Ein Prototyp: Lässt die KI die E-Mails in Ihren Postfächern durchsuchen, lesen und zählen; siehe [Postfächer](https://github.com/MindWorkAI/AI-Studio/wiki/Postfächer). |

Eine Antwort darf bis zu 15 Werkzeugaufrufe enthalten.

## Welche Modelle Werkzeuge nutzen können

Nicht jedes Modell kann Werkzeuge nutzen. In der Anbieterauswahl markiert ein Symbol „Werkzeugaufrufe möglich“ die Modelle, die es können. Bei anderen Modellen erklärt die Werkzeugauswahl, warum sie nicht verfügbar ist.

Sind Sie sicher, dass ein Modell Werkzeuge nutzen kann, auch wenn AI Studio es nicht weiß, schalten Sie das in den Einstellungen des Anbieters ein: „Experten-Einstellungen anzeigen“ → „Modellfähigkeiten überschreiben“ → „Werkzeugaufrufe“. Siehe [[Anbieter und Modelle|Anbieter-und-Modelle]].

## Werkzeuge im Chat wählen

1. Klicken Sie im Chat in der Werkzeugleiste auf „Werkzeuge auswählen“.
2. Wählen Sie die Werkzeuge, die die KI in diesem Chat nutzen darf.

Der Chat merkt sich Ihre Wahl. Während eine Antwort geschrieben wird, können Sie die Werkzeuge nicht ändern; Ihre Wahl gilt ab der nächsten Nachricht wieder.

Um jeden neuen Chat mit bestimmten Werkzeugen zu beginnen, öffnen Sie mit dem Zahnrad die „Chat-Optionen“ und wählen sie unter „Standardwerkzeuge für den Chat“. Auch eine Chat-Vorlage kann eigene Werkzeuge mitbringen.

Während die KI ein Werkzeug nutzt, zeigt ein Kasten „Verwendetes Werkzeug:“ und seinen Namen. Nach der Antwort listet ein Knopf mit einem Schraubenschlüssel jeden Werkzeugaufruf mit seinen Argumenten und seinem Ergebnis; siehe [[Den Chat nutzen|Den-Chat-nutzen]].

**Erfordert AI Studio v26.12.1 oder neuer.** In späteren Nachrichten weiß die KI, welche Werkzeuge sie für ihre früheren Antworten mit welchen Argumenten aufgerufen und welche Webseiten sie als Quellen genutzt hat. Was die Werkzeuge geliefert haben, behält sie jedoch nicht: Braucht sie diesen Inhalt erneut, ruft sie das Werkzeug noch einmal auf. Eine Ausnahme sind Dokumente, die „Webseite lesen“ an Ihre Nachricht angehängt hat, siehe [Webseite lesen](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#webseite-lesen). Eine Webseite, die ein Werkzeug gefunden und eine Antwort genutzt hat, etwa ein Ergebnis der „Websuche“, kann „Webseite lesen“ im selben Chat erneut lesen, auch nach einem Neustart von AI Studio und während die „Freie Adresswahl“ aus ist.

## Werkzeugaufrufe bestätigen

**Erfordert AI Studio v26.12.1 oder neuer.** Manche Werkzeuge sind bestätigungspflichtig. Bevor einer ihrer Aufrufe läuft, zeigt die Antwort das Werkzeug und was die KI senden möchte, und Sie wählen:

- „Ausführen“: Der Aufruf läuft.
- „In diesem Chat immer erlauben“: Der Aufruf läuft, und das Werkzeug läuft für den restlichen Chat ohne Nachfrage. AI Studio speichert das mit dem Chat, es gilt also weiter, wenn Sie zu dem Chat zurückkehren, auch nach einem Neustart. Ein neuer Chat beginnt ohne diese Erlaubnis, auch einer, der das Ergebnis eines Assistenten fortsetzt.
- „Ablehnen“: Der Aufruf läuft nicht. Die KI macht mit dem Rest Ihrer Anfrage weiter und sagt Ihnen, was deshalb fehlt.

Nach der Antwort sagt ein Hinweis je Werkzeug, was geschehen ist: blau, wenn Sie jeden Aufruf erlaubt haben, rot, wenn kein Aufruf lief, und orange, wenn einige Aufrufe liefen und andere nicht.

Ein Chat, der auf Ihre Bestätigung wartet, wartet weiter, während Sie woanders sind. AI Studio benachrichtigt Sie, ein Warndreieck markiert den Chat in den Arbeitsbereichen, und das Symbol von „Chat“ in der Navigation wird orange. Ein wartender Assistent zeigt das Dreieck auf seiner Kachel, und das Symbol von „Assistenten“ in der Navigation wird orange. Brechen Sie die Antwort ab, endet auch das Warten.

### Welche Werkzeuge bestätigungspflichtig sind

Standardmäßig sind die Werkzeuge bestätigungspflichtig, die von der KI Geschriebenes an Dritte senden: Die „Websuche“ sendet ihre Suchanfrage an einen Suchdienst, und „Webseite lesen“ sendet eine Adresse, die die KI selbst gewählt hat, an den Server dieser Seite. „Webseite lesen“ fragt nicht bei einer Adresse, die im Chat steht, etwa in Ihrer Nachricht oder in einem Ergebnis der „Websuche“, es sei denn, Sie wählen unten „Vor jedem Werkzeugaufruf nachfragen“. Werkzeuge, die auf Ihrem Rechner oder bei einem in AI Studio konfigurierten Dienst bleiben, etwa „Semantische Suche“, „Confluence durchsuchen“, „Mathematik“ und „Postfächer“, sind standardmäßig nicht bestätigungspflichtig.

Ob ein Werkzeug eine Bestätigung braucht, hängt davon ab, wohin seine Daten gehen: Eine Suche in Ihren Postfächern zum Beispiel sendet Suchanfragen an einen Anbieter in der Cloud, wenn Ihre E-Mails dort liegen, bleibt aber auf Ihren eigenen Servern, wenn Sie diese selbst betreiben. Darum legen Sie es für jedes Werkzeug fest. Öffnen Sie „Einstellungen“ → „Werkzeugeinstellungen“, klicken Sie auf das Zahnrad des Werkzeugs, schalten Sie „Aufrufe dieses Werkzeugs sind bestätigungspflichtig“ ein oder aus, und klicken Sie auf „Speichern“. Der Dialog nennt die Voreinstellung des Werkzeugs. Legt Ihre Organisation das für ein Werkzeug fest, ist der Schalter gesperrt.

Im selben Bereich legt „Werkzeugaufrufe bestätigen“ fest, wann AI Studio nachfragt:

- „Nur bei bestätigungspflichtigen Werkzeugen nachfragen“. Das ist die Voreinstellung.
- „Vor jedem Werkzeugaufruf nachfragen“.
- „Nie nachfragen: jeden Werkzeugaufruf erlauben, den der Datenschutz zulässt“. [Wohin ein Chat Daten senden darf](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#wohin-ein-chat-daten-senden-darf) gilt weiterhin.

Der Schalter in den Einstellungen eines Werkzeugs gilt nur bei der ersten Wahl. In der Tabelle des Bereichs markiert eine Hand in der Spalte „Status“ die Werkzeuge, deren Aufrufe Sie bei der aktuellen Wahl bestätigen.

„Ein Werkzeug für den restlichen Chat bzw. den Assistenten erlauben?“ legt fest, ob „In diesem Chat immer erlauben“ angeboten wird und ob Assistenten, die im Hintergrund arbeiten, Sie vorab fragen dürfen, siehe unten. Schalten Sie die Option aus, nennt der Dialog „Jeden Werkzeugaufruf einzeln bestätigen“ zuerst die Assistenten, die dann ohne die bestätigungspflichtigen Werkzeuge arbeiten oder gar nicht starten können, und die Werkzeuge, die derzeit bestätigungspflichtig sind. Solange die Option aus ist, gilt keine Erlaubnis, die Sie einem Chat zuvor gegeben haben. Ihre Organisation kann beide Optionen vorgeben oder sperren.

### Assistenten, die im Hintergrund arbeiten

Manche Assistenten senden ihre Anfragen an die KI, ohne sie Ihnen zu zeigen, etwa die [[Stapelverarbeitung|Assistent-Stapelverarbeitung]], die [[SWOT-Analyse|Assistent-SWOT-Analyse]], der [[Folien-Assistent]] und das [[BeyondFacts Lab|Assistent-BeyondFacts-Lab]]. Ein solcher Assistent ruft ein Werkzeug womöglich sehr oft auf, und jeden Aufruf zu bestätigen, würde Sie ständig unterbrechen. Darum fragt er Sie einmal, bevor er startet, im Dialog „Werkzeuge für die Arbeit im Hintergrund erlauben“, der die Werkzeuge nennt und erklärt, was sie erhalten:

- „Diese Werkzeuge erlauben“: Der Assistent darf die Werkzeuge für diese Arbeit nutzen.
- „Ohne diese Werkzeuge ausführen“: Der Assistent arbeitet ohne sie, soweit er kann.
- „Abbrechen“: Nichts startet.

Nicht jeder Assistent bietet alle drei an: Das BeyondFacts Lab zum Beispiel braucht seine Websuche und startet nicht ohne sie. Der Dialog erscheint nur, wenn Ihre Einstellungen Sie einen Aufruf dieser Werkzeuge bestätigen ließen. Ist „Ein Werkzeug für den restlichen Chat bzw. den Assistenten erlauben?“ aus, kann niemand die Werkzeuge vorab erlauben: Der Assistent läuft dann ohne sie oder sagt Ihnen, dass er nicht starten kann. Der Hinweis nennt Ihre Organisation nur, wenn sie die Option gesperrt hat; sonst verweist er Sie auf die Werkzeugeinstellungen.

## Mathematik (Prototyp)

**Erfordert AI Studio v26.11.1 oder neuer.** Sprachmodelle raten oft Ziffern und nennen Ergebnisse, die sie nie geprüft haben. Mit „Mathematik“ rechnet die KI stattdessen. Die Mathematik ist ein Prototyp; schalten Sie sie darum zuerst ein:

1. Öffnen Sie „Einstellungen“ → „App-Einstellungen“.
2. Wählen Sie unter „Sichtbarkeit der Vorschaufunktionen“ die Option „Auch Prototyp-Funktionen anzeigen: Diese befinden sich noch in der Entwicklung; Fehler und fehlende Funktionen sind zu erwarten“.
3. Wählen Sie unter „Vorschaufunktionen auswählen“ die Funktion „Mathematik: Die KI exakt rechnen und mit Formeln arbeiten lassen, direkt auf Ihrem Rechner“.
4. Wählen Sie im Chat unter „Werkzeuge auswählen“ die „Mathematik“.

Die „Mathematik“ umfasst zwei Werkzeuge:

- „Berechnen“ berechnet einen Wert exakt, wo es geht, sodass Brüche Brüche bleiben, und sonst auf bis zu 100 signifikante Stellen. Außerdem prüft es, ob beide Seiten einer Gleichung übereinstimmen.
- „Symbolisch berechnen“ vereinfacht Formeln, multipliziert sie aus und faktorisiert sie, leitet sie ab und integriert sie, berechnet Grenzwerte und löst Gleichungen.

Alles wird auf Ihrem Rechner berechnet, und nichts wird irgendwohin gesendet. Die Werkzeuge funktionieren darum mit Anbietern jedes Vertrauensniveaus. Eine Berechnung darf bis zu 10 Sekunden dauern, und ein Ausdruck darf bis zu 2.000 Zeichen lang sein.

### Worauf Sie sich verlassen können

- Eine Dezimalzahl enthält nur die Stellen, für die die Rechnung bürgt. Ein numerisch berechnetes Integral etwa hat rund 14 Stellen, und die KI erfährt, dass es ein Näherungswert ist.
- „Symbolisch berechnen“ prüft jedes Ergebnis numerisch, wo es geht. Die KI erfährt, ob die Prüfung bestanden wurde oder nicht.
- Stimmen beide Seiten einer Gleichung numerisch überein, stützt das die Gleichung, beweist sie aber nicht.
- Die KI kann sich trotzdem irren, wenn sie Ihre Frage in eine Formel übersetzt. Nach der Antwort zeigt der Knopf mit dem Schraubenschlüssel jeden Ausdruck, den die Werkzeuge berechnet haben. So können Sie ihn mit dem vergleichen, was Sie gemeint haben.

### Was sie kann

„Ja“ heißt, dass die Werkzeuge es selbst können. „Mit der KI“ heißt, dass sie exakt rechnen, die KI aber die Formel kennen, sie mit der „Websuche“ nachschlagen oder die Aufgabe ausschreiben muss. „Noch nicht“ heißt, dass es heute nicht geht.

| Aufgabe | Möglich | Wie |
|---|---|---|
| Rechnen mit Brüchen, großen ganzen Zahlen wie 100! und komplexen Zahlen | Ja | Exakt |
| Wurzeln, Potenzen, Logarithmen, Winkelfunktionen, Fakultäten und Binomialkoeffizienten | Ja | Auf bis zu 100 Stellen |
| Größter gemeinsamer Teiler, kleinstes gemeinsames Vielfaches und Summen wie 1 + 2 + … + n | Ja | Exakt; eine Summe nur, wenn sie eine geschlossene Form hat, etwa eine Summe von Potenzen |
| Bestimmte Integrale, auch über unendliche Intervalle | Ja | Numerisch, auf rund 14 Stellen |
| Eine Gleichung prüfen, zum Beispiel ∫₀^∞ x³/(eˣ−1) dx = π⁴/15 | Ja | Numerisch; exakt, wenn beide Seiten Brüche sind |
| Polynome vereinfachen, ausmultiplizieren und faktorisieren | Ja | Mit numerischer Prüfung |
| Ableitungen, auch höherer Ordnung | Ja | Mit numerischer Prüfung |
| Stammfunktionen, Integrale in geschlossener Form und Grenzwerte | Ja, wenn das Werkzeug eine geschlossene Form findet | Mit numerischer Prüfung, wo es geht |
| Eine Gleichung mit einer Unbekannten: Polynome bis zum Grad vier, viele trigonometrische Gleichungen und Ungleichungen | Ja | Exakt, auch mit komplexen Lösungen |
| Zinsen, Zinseszinsen und Kreditraten | Mit der KI | Die KI kennt die Formel oder schlägt sie nach; das Werkzeug rechnet exakt |
| Der Zinssatz einer Einmalzahlung oder von bis zu vier Zahlungsterminen | Mit der KI | Exakt gelöst |
| Mittelwert, Standardabweichung sowie Normal- und Binomialwahrscheinlichkeiten weniger Werte | Mit der KI | Die KI schreibt die Formel aus |
| Summen ohne geschlossene Form, zum Beispiel 1 + 1/2 + … + 1/100 | Mit der KI | Die KI schreibt die Summanden aus |
| Formeln aus Physik, Chemie und Technik | Mit der KI | Die KI liefert die Konstanten und rechnet die Einheiten um; die Werkzeuge kennen keine Einheiten |
| Maxima und Minima einer Funktion | Mit der KI | Ableiten, dann lösen; die KI muss eventuell zuerst faktorisieren |
| Vektoren und Matrizen, zum Beispiel Determinanten, Inverse oder lineare Gleichungssysteme | Noch nicht | |
| Systeme aus mehreren Gleichungen | Noch nicht | |
| Gleichungen ohne geschlossene Form, zum Beispiel eˣ = 3x, Polynome ab dem Grad fünf oder die Rendite einer längeren Zahlungsreihe | Noch nicht | Die KI kann eine Lösung nur durch Probieren eingrenzen |
| Unendliche Reihen, Mehrfachintegrale, Differentialgleichungen und Reihenentwicklungen | Noch nicht | |
| Größere Datensätze, Regression, Kurvenanpassung und Simulationen | Noch nicht | |
| Einheiten, Datums- und Zeitangaben | Noch nicht | |
| Diagramme | Noch nicht | |

**Erfordert AI Studio v26.12.1 oder neuer.** Bei einer Gleichung mit unendlich vielen Lösungen, etwa sin(x) = 1/2, liefert „Symbolisch berechnen“ alle als Lösungsscharen, hier π/6 + 2πn und 5π/6 + 2πn für jede ganze Zahl n, und dazu die Lösungen für n = 0, hier π/6 und 5π/6.

## Werkzeuge einrichten

Öffnen Sie „Einstellungen“ → „Werkzeugeinstellungen“. Die Tabelle listet jedes Werkzeug mit seinem „Status“: Ein grüner Haken bedeutet, dass es bereit ist; ein Warnsymbol bedeutet, dass noch Einstellungen fehlen. **Erfordert AI Studio v26.12.1 oder neuer:** Eine Hand markiert die Werkzeuge, deren Aufrufe Sie bestätigen; siehe [Welche Werkzeuge bestätigungspflichtig sind](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#welche-werkzeuge-bestätigungspflichtig-sind). Das Zahnrad in der Spalte „Einstellungen“ öffnet die Einstellungen eines Werkzeugs.

### Websuche

Die Websuche braucht mindestens einen Suchdienst und eine „Standardsprache“:

- „SearXNG“: eine freie Suchmaschine, die Sie oder Ihre Organisation selbst betreiben. Geben Sie ihre Adresse unter „SearXNG-URL“ ein. Die Instanz muss ihre Ergebnisse im JSON-Format liefern. Öffentliche SearXNG-Instanzen tun das meist nicht und blockieren automatisierte Anfragen; mit AI Studio funktionieren sie darum nicht.
- „Staan“: ein europäischer Suchindex. Sie brauchen einen API-Schlüssel; die ersten Anfragen sind kostenlos.
- „Tavily“: ein Suchdienst mit 1.000 kostenlosen Anfragen pro Monat. Sie brauchen einen API-Schlüssel.

Die API-Schlüssel der Suchdienste legt AI Studio im Anmeldedaten-Speicher Ihres Betriebssystems ab. Bei mehreren Diensten legt „Nutzung mehrerer Suchdienste“ fest, ob AI Studio sie nacheinander, alle gleichzeitig oder nur den unter „Bevorzugter Suchdienst“ gewählten fragt.

Die „Standardsprache“ ist Pflicht, denn viele Suchdienste liefern ohne Sprache gar nichts. Wählen Sie „Beliebige Sprache“, wenn Sie die Ergebnisse nicht einschränken möchten. Weitere Einstellungen begrenzen die Zahl der Ergebnisse, die Wartezeiten und wie viel Text AI Studio von den Seiten liest. Die „Standard-SafeSearch-Richtlinie“ filtert anstößige Ergebnisse; Suchdienste, die das nicht können, bleiben ungenutzt, solange eine Richtlinie gesetzt ist.

**Erfordert AI Studio v26.12.1 oder neuer.** Ein Ergebnis, das ein Dokument ist, etwa eine PDF-Datei, liest die Websuche in der Regel nur dann wie eine Seite, wenn „Dokumente lesen“ von „Webseite lesen“ auf „Keine Einschränkung“ steht, siehe [Webseite lesen](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#webseite-lesen).

### Webseite lesen

„Webseite lesen“ funktioniert ohne Einrichtung. Seine Einstellungen decken Sonderfälle ab:

- „Freie Adresswahl“: standardmäßig aus. Die KI liest dann nur Adressen, die im Chat stehen, etwa in Ihren Nachrichten, angehängten Dokumenten oder den Ergebnissen anderer Werkzeuge. Schalten Sie sie ein, damit die KI Adressen selbst wählen darf.
- „Zulässige private Hosts“: Aus Sicherheitsgründen liest AI Studio keine Seiten auf privaten oder VPN-Adressen, etwa in Ihrem Intranet. Nennen Sie die Hosts, die es trotzdem lesen darf, zum Beispiel `intranet.example.org, *.example.org`. Solche Seiten brauchen einen Anbieter mit dem Vertrauensniveau „Hoch“.
- „Dokumente lesen“: **Erfordert AI Studio v26.12.1 oder neuer.** Woher die KI Dokumente wie PDF-, Word-, PowerPoint-, Excel- oder OpenDocument-Dateien lesen darf, z. B. die Formulare und Richtlinien Ihres Intranets:
  - „Aus: nur Webseiten und Textformate“.
  - „Nur in AI Studio konfigurierte Dienste“: Dokumente Ihres Confluence-Wikis und der Hosts unter „Zulässige private Hosts“. Das ist die Standardeinstellung.
  - „Konfigurierte Dienste und Adressen aus dem Chat“: zusätzlich Dokumente, deren Adresse im Chat steht, von Ihnen geschrieben oder von einem Werkzeug zurückgegeben.
  - „Keine Einschränkung“: Dokumente von jeder Adresse, die die KI lesen darf.
- „Maximale Dokumentgröße (MB)“: **Erfordert AI Studio v26.12.1 oder neuer.** Das größte Dokument, das die KI herunterladen darf: standardmäßig 50 MB, höchstens 200 MB. Ein großes Dokument von einem langsamen Server kann Minuten dauern: AI Studio lädt weiter, solange Daten ankommen, und bricht erst ab, wenn so lange keine ankommen, wie „Zeitlimit in Sekunden“ festlegt, standardmäßig 60 Sekunden.
- „Dokumente an den Chat anhängen“: **Erfordert AI Studio v26.12.1 oder neuer.** Ob AI Studio die Dokumente, die die KI gelesen hat, an Ihre Nachricht anhängt, siehe unten:
  - „Aus: Die KI liest Dokumente nur für die aktuelle Antwort“.
  - „Nur Dokumente von öffentlichen Adressen“: Dokumente Ihres Wikis und der zulässigen privaten Hosts liest die KI nur für die aktuelle Antwort.
  - „Alle Dokumente, auch interne“. Das ist die Standardeinstellung.

Dokumente Ihres Wikis und der zulässigen privaten Hosts sind interne Inhalte. Um eines zu lesen, braucht es einen Anbieter mit dem Vertrauensniveau „Hoch“, auch wenn Ihr Wiki eine öffentliche Adresse hat, und AI Studio sagt Ihnen, wenn es ein Dokument deshalb abgelehnt hat. „Websuche“ und „Confluence durchsuchen“ folgen „Dokumente lesen“ und „Maximale Dokumentgröße (MB)“ für die Dokumente unter ihren Ergebnissen, hängen aber keines an Ihre Nachricht an; solange „Webseite lesen“ abgeschaltet ist, lesen sie keine.

AI Studio behält ein Dokument nur, solange es seinen Text liest, und löscht es gleich danach, es sei denn, es hängt das Dokument an Ihre Nachricht an. Es öffnet oder startet nie eine heruntergeladene Datei: Programme, Installationsprogramme und App-Pakete lehnt es ab, auch wenn ihr Name ein Dokument vorgibt. Zeigt eine Seite ein Dokument in sich an, etwa in einem PDF-Viewer auf einer Intranetseite, erhält die KI die Adresse dieses Dokuments. Ein langes Dokument wird wie eine Seite nach der Zahl unter „Maximale Anzahl an Inhaltszeichen“ abgeschnitten, es sei denn, AI Studio hängt es vollständig an.

**Erfordert AI Studio v26.12.1 oder neuer.** Passt der ganze Text eines Dokuments in das Kontextfenster Ihres Modells, hängt AI Studio das Dokument an Ihre Nachricht an, als hätten Sie die Datei selbst angehängt. Der Text passt, wenn der Chat mit ihm unter dem Anteil bleibt, ab dem AI Studio vor dem Senden nachfragt, standardmäßig 95 Prozent, siehe [Einstellungen zum Komprimieren](https://github.com/MindWorkAI/AI-Studio/wiki/Den-Chat-nutzen#einstellungen-zum-komprimieren). Die KI erhält dann sofort das ganze Dokument, und AI Studio hängt es an, sobald die Antwort endet, auch wenn Sie die Antwort stoppen. Sie können Folgefragen zum ganzen Dokument stellen, und braucht die KI es erneut, etwa nach „Neu generieren“, nutzt sie den Anhang, statt das Dokument neu zu laden. Ein Dokument, das nicht passt, erhält die KI nach „Maximale Anzahl an Inhaltszeichen“ abgeschnitten und nur für die aktuelle Antwort, und sie erfährt, dass das Kontextfenster des Modells für den Rest zu klein ist. AI Studio hängt Dokumente nur in Chats an, nicht in Assistenten.

AI Studio hängt ein Dokument nur an, wenn es das Kontextfenster Ihres Modells kennt. Die Kontextfenster gängiger Modelle kennt es. Für ein Modell, das es nicht kennt, etwa eines, das Ihre Organisation selbst betreibt, tragen Sie das Kontextfenster in den Einstellungen des Anbieters unter „Modellbeschränkungen überschreiben“ ein, siehe [Experten-Einstellungen](https://github.com/MindWorkAI/AI-Studio/wiki/Anbieter-und-Modelle#experten-einstellungen); für die Anbieter Ihrer Organisation legt Ihre IT-Abteilung es fest. Ohne bekanntes Kontextfenster erhält die KI das Dokument nach „Maximale Anzahl an Inhaltszeichen“ abgeschnitten und nur für die aktuelle Antwort.

Ein angehängtes Dokument erscheint unter den Dateien Ihrer Nachricht unter „Anzahl der Anhänge“, mit einem Globus-Symbol und dem Tooltip „Die KI hat diese Datei von … geladen.“ Sie können es dort entfernen wie eine Datei, die Sie selbst angehängt haben. Der Chat bewahrt eine Kopie in seinem Ordner auf, sodass das Dokument mitkommt, wenn Sie den Chat verschieben oder Ihre Daten sichern. Eine Chat-Vorlage, die aus dem Chat entsteht, lässt diese Dokumente weg.

### Confluence durchsuchen

Geben Sie unter „Confluence-Basis-URL“ die HTTPS-Adresse Ihres Wikis ein. Das funktioniert mit Confluence Data Center; Confluence Cloud wird noch nicht unterstützt. Liegt Ihr Wiki auf einer privaten Adresse, meldet AI Studio sich mit Ihrem Konto des Betriebssystems an, und Sie sollten seinen Host auch unter „Zulässige private Hosts“ von „Webseite lesen“ eintragen, das die gefundenen Seiten öffnet.

„Confluence durchsuchen“ braucht immer einen Anbieter mit dem Vertrauensniveau „Hoch“.

**Erfordert AI Studio v26.12.1 oder neuer.** „Confluence durchsuchen“ liest die besten Ergebnisse sofort, Wiki-Seiten wie Anhänge. Die KI braucht dann keinen weiteren Schritt je Ergebnis, und einer Antwort, die mehrere Suchen braucht, gehen die Werkzeugaufrufe nicht aus:

- „Sofort gelesene Ergebnisse“: wie viele Ergebnisse, standardmäßig 5, höchstens 10. 0 schaltet dies ab.
- „Maximale Gesamtanzahl Zeichen“: der Text aller sofort gelesenen Ergebnisse zusammen, standardmäßig 100.000 Zeichen, höchstens 200.000. Schlägt ein Ergebnis fehl oder fällt es kürzer aus, steht der Rest den anderen zur Verfügung.
- „Zeitlimit für den Abruf aller Seiten in Sekunden“: wie lange das Lesen der Ergebnisse insgesamt dauern darf, standardmäßig 60 Sekunden, höchstens 120.

Gelesen werden nur Ergebnisse in Ihrem Wiki. Anhänge, etwa PDF-Dateien, folgen „Dokumente lesen“ von „Webseite lesen“, und solange „Webseite lesen“ abgeschaltet ist, liest die Suche keine Ergebnisse.

## Werkzeuge abschalten und Mindestvertrauen

- „Aktiviert“: Schalten Sie Werkzeuge ab, die Sie nie brauchen. Sie erscheinen dann in keiner Werkzeugauswahl, und die KI kann sie nicht nutzen.
- „Minimales Vertrauensniveau für Anbieter“: Ein Werkzeug läuft nur mit Anbietern dieser Stufe oder höher. Siehe [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]].

Ihre Organisation kann Werkzeuge abschalten oder ihre Mindeststufe festlegen. Ein Schloss zeigt dann den Grund.

## Wohin ein Chat Daten senden darf

Enthält ein Chat interne Inhalte, etwa eine interne Webseite, eine Seite Ihres Confluence-Wikis, eine Stelle aus Ihren Datenquellen oder eine E-Mail, könnte eine Websuche diese Inhalte an Dritte tragen, zum Beispiel in einer Suchanfrage. AI Studio schränkt darum ein, was ein solcher Chat noch tun darf. Es gibt drei Stufen:

- „Nur in AI Studio konfigurierte Dienste“: Der Chat liest keine anderen Webseiten und durchsucht nicht das Web.
- „Konfigurierte Dienste und Adressen aus dem Chat“: Der Chat darf auch Webseiten lesen, deren Adressen im Chat stehen. Das Web durchsucht er nicht. Das ist die Voreinstellung.
- „Keine Einschränkung“: Der Chat darf jedes Werkzeug nutzen, das Sie gewählt haben.

Die Stufe für interne Seiten legen Sie in den Einstellungen von „Webseite lesen“ fest, unter „Wohin ein Chat Daten senden darf, nachdem er interne Seiten gelesen hat“, und für jede Datenquelle und jedes Postfach in deren Einstellungen. Postfächer beginnen mit „Nur in AI Studio konfigurierte Dienste“, weil E-Mails von unbekannten Absendern stammen; siehe [[Postfächer]]. Nach mehreren Quellen zählt die strengste Stufe. Ist ein Werkzeug in einem Chat aus diesem Grund gesperrt, erklärt die Werkzeugauswahl das. Ein neuer Chat ohne diese Inhalte kann das Werkzeug wieder nutzen.

## Schutz vor versteckten Anweisungen

Webseiten können versteckte Anweisungen enthalten, die die KI zu etwas bringen sollen, worum Sie nicht gebeten haben. AI Studio entfernt solche Anweisungen aus den Ergebnissen von Werkzeugen, bevor die KI sie sieht, und sagt Ihnen Bescheid. Siehe [Anhänge](https://github.com/MindWorkAI/AI-Studio/wiki/Anhänge#schutz-vor-versteckten-anweisungen).

## Werkzeuge in Assistenten

Die meisten Assistenten blenden die Werkzeugauswahl aus; der Assistent [[Programmieren|Assistent-Programmieren]] und der [[Folien-Assistent]] zeigen sie. In den Optionen eines Assistenten blendet „Werkzeugauswahl in diesem Assistenten anzeigen?“ sie ein oder aus, und „Standardwerkzeuge für diesen Assistenten“ wählt die Werkzeuge, mit denen er beginnt. Manche Assistenten, etwa die [[Dokumentenanalyse|Assistent-Dokumentenanalyse]], nehmen ihre Werkzeuge stattdessen aus einem Regelwerk.

## Grenzen

Jede Antwort hat zwei Grenzen für Werkzeuge:

- Bis zu 15 Werkzeugaufrufe. Jeder Aufruf zählt, auch einer, der fehlschlug oder gesperrt wurde.
- Bis zu 300.000 Zeichen für die Ergebnisse aller Werkzeugaufrufe der Antwort zusammen, je nach Sprache etwa 75.000 bis 100.000 Token.

Ist eine Grenze erreicht, kann die KI keine weiteren Werkzeuge aufrufen. Sie antwortet dann mit den Ergebnissen, die sie schon hat, und die Antwort nennt trotzdem die Quellen. Ihre nächste Nachricht beginnt wieder mit den vollen Grenzen.

Außerdem begrenzt jedes Werkzeug, wie viel Text ein einzelner Aufruf liefert. Längere Ergebnisse kürzt AI Studio.

| Werkzeug | Text je Aufruf | Einstellung |
|---|---|---|
| „Websuche“ | 100.000 Zeichen für alle Seiten einer Suche zusammen | „Maximale Gesamtanzahl Zeichen“, bis zu 200.000 |
| „Webseite lesen“ | 80.000 Zeichen der Seite oder des Dokuments; vor AI Studio v26.12.1 30.000 | „Maximale Anzahl an Inhaltszeichen“, bis zu 100.000 |
| „Confluence durchsuchen“ | 30.000 Zeichen an Suchergebnissen, dazu 100.000 Zeichen für die sofort gelesenen Ergebnisse, die AI Studio v26.12.1 oder neuer erfordern | „Maximale Gesamtanzahl Zeichen“ für die sofort gelesenen Ergebnisse, bis zu 200.000 |
| „Semantische Suche“ | 100.000 Zeichen an Passagen | Keine |
| „E-Mails durchsuchen“ | 100.000 Zeichen an E-Mails | Keine |
| „E-Mails lesen“ | 30.000 Zeichen einer E-Mail oder eines Anhangs | Keine |

**Erfordert AI Studio v26.12.1 oder neuer.** Ein Dokument, das „Webseite lesen“ vollständig anhängt, wird nicht auf den Text je Aufruf oben gekürzt und zählt nicht zu den 300.000 Zeichen, weil schon das Kontextfenster des Modells seine Größe begrenzt. Der Aufruf selbst zählt weiter zu den 15 Werkzeugaufrufen.

Mit den Standardeinstellungen können schon drei Websuchen die 300.000 Zeichen aufbrauchen. Reicht das für eine Frage nicht, fragen Sie nach ihren Teilen in einzelnen Nachrichten. Oder senken Sie die Einstellungen oben: Jeder Aufruf liefert dann weniger Text, sodass mehr Aufrufe hineinpassen.

## Wie es weitergeht

- [[Datenquellen]]: die KI Ihre eigenen Dokumente durchsuchen lassen.
- [[Spracheingabe]]: diktieren statt tippen.
