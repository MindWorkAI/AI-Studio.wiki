English: [[Tools in the Chat|Tools-in-the-Chat]]

KI-Modelle können selbstständig **Werkzeuge** nutzen: Fragen Sie etwas, das ein Modell nicht aus seinem Wissen beantworten kann, durchsucht es das Web oder liest eine Seite und antwortet mit den Quellen, die es genutzt hat. Sie entscheiden, welche Werkzeuge ein Modell nutzen darf, und Sie können verfolgen, was es tut.

## Die Werkzeuge

| Werkzeug | Was es tut |
|---|---|
| „Websuche“ | Durchsucht das Web mit einem Ihrer Suchdienste und liest die passendsten Seiten. Muss erst eingerichtet werden. |
| „Webseite lesen“ | Lädt eine Webseite und liest ihren Inhalt. |
| „Confluence durchsuchen“ | Findet Seiten im Confluence-Wiki Ihrer Organisation. Muss erst eingerichtet werden. |
| „Semantische Suche“ | Lässt die KI die Datenquellen Ihres Chats selbst durchsuchen. Sie arbeitet von allein, sobald ein Chat Datenquellen hat; siehe [Datenquellen](https://github.com/MindWorkAI/AI-Studio/wiki/Datenquellen). |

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

## Werkzeuge einrichten

Öffnen Sie „Einstellungen“ → „Werkzeugeinstellungen“. Die Tabelle listet jedes Werkzeug mit seinem „Status“: Ein grüner Haken bedeutet, dass es bereit ist; ein Warnsymbol bedeutet, dass noch Einstellungen fehlen. Das Zahnrad in der Spalte „Einstellungen“ öffnet die Einstellungen eines Werkzeugs.

### Websuche

Die Websuche braucht mindestens einen Suchdienst und eine „Standardsprache“:

- „SearXNG“: eine freie Suchmaschine, die Sie oder Ihre Organisation selbst betreiben. Geben Sie ihre Adresse unter „SearXNG-URL“ ein. Die Instanz muss ihre Ergebnisse im JSON-Format liefern. Öffentliche SearXNG-Instanzen tun das meist nicht und blockieren automatisierte Anfragen; mit AI Studio funktionieren sie darum nicht.
- „Staan“: ein europäischer Suchindex. Sie brauchen einen API-Schlüssel; die ersten Anfragen sind kostenlos.
- „Tavily“: ein Suchdienst mit 1.000 kostenlosen Anfragen pro Monat. Sie brauchen einen API-Schlüssel.

Die API-Schlüssel der Suchdienste legt AI Studio im Anmeldedaten-Speicher Ihres Betriebssystems ab. Bei mehreren Diensten legt „Nutzung mehrerer Suchdienste“ fest, ob AI Studio sie nacheinander, alle gleichzeitig oder nur den unter „Bevorzugter Suchdienst“ gewählten fragt.

Die „Standardsprache“ ist Pflicht, denn viele Suchdienste liefern ohne Sprache gar nichts. Wählen Sie „Beliebige Sprache“, wenn Sie die Ergebnisse nicht einschränken möchten. Weitere Einstellungen begrenzen die Zahl der Ergebnisse, die Wartezeiten und wie viel Text AI Studio von den Seiten liest. Eine „SafeSearch-Richtlinie“ filtert anstößige Ergebnisse; Suchdienste, die das nicht können, bleiben ungenutzt, solange eine Richtlinie gesetzt ist.

### Webseite lesen

„Webseite lesen“ funktioniert ohne Einrichtung. Seine Einstellungen decken Sonderfälle ab:

- „Freie Adresswahl“: standardmäßig aus. Die KI liest dann nur Adressen, die im Chat stehen, etwa in Ihren Nachrichten, angehängten Dokumenten oder den Ergebnissen anderer Werkzeuge. Schalten Sie sie ein, damit die KI Adressen selbst wählen darf.
- „Zulässige private Hosts“: Aus Sicherheitsgründen liest AI Studio keine Seiten auf privaten oder VPN-Adressen, etwa in Ihrem Intranet. Nennen Sie die Hosts, die es trotzdem lesen darf, zum Beispiel `intranet.example.org, *.example.org`. Solche Seiten brauchen einen Anbieter mit dem Vertrauensniveau „Hoch“.

### Confluence durchsuchen

Geben Sie unter „Confluence-Basis-URL“ die HTTPS-Adresse Ihres Wikis ein. Das funktioniert mit Confluence Data Center; Confluence Cloud wird noch nicht unterstützt. Liegt Ihr Wiki auf einer privaten Adresse, meldet AI Studio sich mit Ihrem Konto des Betriebssystems an, und Sie sollten seinen Host auch unter „Zulässige private Hosts“ von „Webseite lesen“ eintragen, das die gefundenen Seiten öffnet.

„Confluence durchsuchen“ braucht immer einen Anbieter mit dem Vertrauensniveau „Hoch“.

## Werkzeuge abschalten und Mindestvertrauen

- „Aktiviert“: Schalten Sie Werkzeuge ab, die Sie nie brauchen. Sie erscheinen dann in keiner Werkzeugauswahl, und die KI kann sie nicht nutzen.
- „Minimales Vertrauensniveau für Anbieter“: Ein Werkzeug läuft nur mit Anbietern dieser Stufe oder höher. Siehe [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]].

Ihre Organisation kann Werkzeuge abschalten oder ihre Mindeststufe festlegen. Ein Schloss zeigt dann den Grund.

## Wohin ein Chat Daten senden darf

Enthält ein Chat interne Inhalte, etwa eine interne Webseite, eine Seite Ihres Confluence-Wikis oder eine Stelle aus Ihren Datenquellen, könnte eine Websuche diese Inhalte an Dritte tragen, zum Beispiel in einer Suchanfrage. AI Studio schränkt darum ein, was ein solcher Chat noch tun darf. Es gibt drei Stufen:

- „Nur in AI Studio konfigurierte Dienste“: Der Chat liest keine anderen Webseiten und durchsucht nicht das Web.
- „Konfigurierte Dienste und Adressen aus dem Chat“: Der Chat darf auch Webseiten lesen, deren Adressen im Chat stehen. Das Web durchsucht er nicht. Das ist die Voreinstellung.
- „Keine Einschränkung“: Der Chat darf jedes Werkzeug nutzen, das Sie gewählt haben.

Die Stufe für interne Seiten legen Sie in den Einstellungen von „Webseite lesen“ fest, unter „Wohin ein Chat Daten senden darf, nachdem er interne Seiten gelesen hat“, und für jede Datenquelle in ihren Einstellungen. Ist ein Werkzeug in einem Chat aus diesem Grund gesperrt, erklärt die Werkzeugauswahl das. Ein neuer Chat ohne diese Inhalte kann das Werkzeug wieder nutzen.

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
| „Webseite lesen“ | 30.000 Zeichen der Seite | „Maximale Inhaltszeichen“, bis zu 100.000 |
| „Confluence durchsuchen“ | 30.000 Zeichen an Suchergebnissen | Keine |
| „Semantische Suche“ | 100.000 Zeichen an Passagen | Keine |

Mit den Standardeinstellungen können schon drei Websuchen die 300.000 Zeichen aufbrauchen. Reicht das für eine Frage nicht, fragen Sie nach ihren Teilen in einzelnen Nachrichten. Oder senken Sie die Einstellungen oben: Jeder Aufruf liefert dann weniger Text, sodass mehr Aufrufe hineinpassen.

## Wie es weitergeht

- [[Datenquellen]]: die KI Ihre eigenen Dokumente durchsuchen lassen.
- [[Spracheingabe]]: diktieren statt tippen.
