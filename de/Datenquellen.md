English: [[Data Sources|Data-Sources]]

Mit **Datenquellen** antwortet die KI aus Ihren eigenen Dokumenten: aus einer Datei, aus allen Dateien eines Ordners oder aus den Daten Ihrer Organisation auf einem ERI-Server. Die KI durchsucht sie, wenn eine Frage es erfordert, und nennt die Stellen, die sie genutzt hat.

Datenquellen sind eine Beta-Funktion: fast fertig, es können aber noch Fehler auftreten. Auch Ihre E-Mails können hinzukommen, als Postfächer, die ein eigener Prototyp sind; siehe [[Postfächer]].

## Datenquellen einschalten

1. Öffnen Sie „Einstellungen“ → „App-Einstellungen“.
2. Wählen Sie unter „Sichtbarkeit der Vorschaufunktionen“ die Option „Auch Beta-Funktionen anzeigen: Diese sind fast fertig zur Veröffentlichung; es können jedoch noch Fehler auftreten“.
3. Wählen Sie unter „Vorschaufunktionen auswählen“ die Funktion „RAG: Vorschau auf unsere RAG-Implementierung, mit der Sie auf Ihre Dateien zugreifen oder Unternehmensdaten in Ihrem Unternehmen integrieren können“.

Die Navigationsleiste zeigt dann „Datenquellen“, und der Chat erhält einen Knopf zur Wahl der Datenquellen.

## Was Sie brauchen

Dateien und Ordner auf Ihrem Computer brauchen einen **Anbieter für Einbettungen**. Er verwandelt Ihre Texte in Zahlen, die AI Studio durchsuchen kann. Richten Sie ihn unter „Einstellungen“ → „Anbieter für Einbettungen konfigurieren“ ein; siehe [[Anbieter und Modelle|Anbieter-und-Modelle]].

Mit einem Anbieter für Einbettungen in der Cloud gehen Ihre Dokumente an diesen Anbieter, und das Einbetten kann Geld kosten, nach Änderungen auch wiederholt. AI Studio lässt Sie das bestätigen. Ein Anbieter für Einbettungen auf Ihrem eigenen Computer, zum Beispiel mit ollama, behält Ihre Dokumente bei Ihnen.

Datenquellen auf einem ERI-Server brauchen keinen Anbieter für Einbettungen: Der Server durchsucht seine Daten selbst.

## Eine Datenquelle hinzufügen

Öffnen Sie „Einstellungen“ → „Datenquellen konfigurieren“ oder das Zahnrad auf der Seite „Datenquellen“ und klicken Sie auf „Datenquelle hinzufügen“:

- „Lokale Datei“: eine Datei. Audio- und Videodateien werden zuerst transkribiert; dafür brauchen Sie einen Anbieter für Transkriptionen.
- „Lokaler Ordner“: alle Dateien eines Ordners und mit „Unterordner einbeziehen?“ auch die seiner Unterordner.
- „Externe Daten (ERI-Server v1)“: die Daten Ihrer Organisation auf einem ERI-Server.
- „Postfach (IMAP)“: Ihre E-Mails auf einem Mailserver. Der Eintrag erscheint, sobald Sie den Prototyp für Postfächer einschalten; siehe [[Postfächer]].

### Dateien und Ordner

- „Name der Datenquelle“: höchstens 40 Zeichen.
- „Beschreibung“: was die Datenquelle enthält. Sie hilft der KI, die richtige Datenquelle zu wählen.
- „Einbettung“: der Anbieter für Einbettungen.
- „Erforderliches Vertrauensniveau des Anbieters“: Nur Anbieter dieser Stufe oder höher dürfen den Inhalt sehen.
- „Wohin ein Chat Daten senden darf, nachdem er diese Datenquelle gelesen hat“: siehe [Wohin ein Chat Daten senden darf](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#wohin-ein-chat-daten-senden-darf). Die Voreinstellung hält Ihre Inhalte aus Websuchen heraus.

Bei einem Ordner legt „Einbezogene Dateien“ fest, welche Dateien AI Studio liest, standardmäßig alle Dokumente und Textdateien. Trennen Sie Muster mit Semikolons, zum Beispiel `*.pdf;*.docx`. Die Experten-Einstellungen bieten mehr: versteckte Dateien und Ordner, Dateien und Ordner, die außen vor bleiben, etwa `node_modules/`, eine Größengrenze von standardmäßig 1.024 MB und wie AI Studio die Dokumente in Stücke teilt.

### ERI-Server

Geben Sie den „Hostname des ERI-v1-Servers“ und den „Port“ ein und klicken Sie auf „Verbindung testen & verfügbare Metadaten auslesen“. Nach einem erfolgreichen Test wählen Sie die Anmeldemethode, die der Server anbietet, geben Ihre Zugangsdaten ein und wählen einen Abrufprozess. Unter „Ihre Sicherheitsrichtlinie“ legen Sie fest, ob der Inhalt an jeden Anbieter oder nur an selbst gehostete gehen darf.

Die Adresse und die Art der Anmeldung erhalten Sie von Ihrer IT-Abteilung. Um selbst einen ERI-Server zu bauen, siehe [[ERI-Server|Assistent-ERI-Server]].

## Indexieren

AI Studio bereitet Dateien und Ordner im Hintergrund vor. Die Seite „Datenquellen“ zeigt den Fortschritt jeder Datenquelle: wie viele Dateien indexiert sind, welche noch warten und welche übersprungen wurden und warum, zum Beispiel weil ein PDF keinen lesbaren Text hat, eine Datei zu groß ist oder eine Aufnahme einen Anbieter für Transkriptionen braucht. Bilder werden nicht indexiert.

AI Studio indexiert große Datenquellen in Etappen von wenigen Minuten, damit zwischendurch auch Ihre anderen Datenquellen an die Reihe kommen. Zwischen zwei Etappen kann AI Studio pausieren, um einen Einbettungsserver zu entlasten, den sich viele Nutzer teilen, zum Beispiel in Ihrer Organisation. Die Pause legen Sie unter „Einstellungen“ → „Datenquellen konfigurieren“ oder mit dem Zahnrad auf der Seite „Datenquellen“ fest: AI Studio wartet eine zufällige Zeit zwischen „Kürzeste Pause zwischen den Etappen der Indexierung“ und „Längste Pause zwischen den Etappen der Indexierung“, jeweils von 0 bis 300 Sekunden. Standardmäßig stehen beide auf 0 Sekunden, also ohne Pause. Die Pause gilt auch für Postfächer. Ist eine Pause eingestellt, nennt die Seite „Datenquellen“ sie unter „Einbettungen im Hintergrund“, zum Beispiel „Zwischen zwei Etappen pausiert AI Studio 30 bis 90 Sekunden, um einen Einbettungsserver zu entlasten, den sich viele Nutzer teilen.“ Auch Ihre Organisation kann eine Grenze oder beide festlegen; ein Schloss zeigt dann, welche Sie nicht ändern können. **Erfordert AI Studio v26.10.1 oder neuer.**

Statt mit zwei Reglern legen Sie die Pause mit den beiden Griffen eines Reglers fest: „Pause zwischen den Etappen der Indexierung“, von 0 bis 300 Sekunden in Schritten von 5 Sekunden. Hat Ihre Organisation eine Grenze festgelegt, zeigt die Option ein Schloss, und den Griff dieser Grenze können Sie nicht bewegen. **Erfordert AI Studio v26.12.1 oder neuer.**

AI Studio bemerkt, wenn sich Dateien ändern, und aktualisiert den Index von selbst. Mit „Automatische Aktualisierung lokaler Datenquellen“ können Sie das abschalten und eine Datenquelle stattdessen mit „Aktualisieren“ auf den neuesten Stand bringen. Einen neuen Ordner können Sie durchsuchen, sobald sein erstes Indexieren abgeschlossen ist.

## Datenquellen im Chat nutzen

1. Klicken Sie im Chat in der Werkzeugleiste auf „Wählen Sie hier die Daten aus, die Sie verwenden möchten.“
2. Schalten Sie „Sind Datenquellen aktiviert?“ ein.
3. Wählen Sie, wie die KI sie nutzt:
   - „KI-basierte Datenauswahl“ an: Die KI wählt die passenden Datenquellen selbst. Aus: Sie wählen sie unter „Verfügbare Datenquellen“.
   - „Semantische Suche“ an, die Voreinstellung: Die KI durchsucht Ihre Datenquellen, wann immer eine Frage es erfordert. Aus: AI Studio durchsucht sie mit jeder Nachricht, bevor die KI antwortet; das nennt sich klassisches RAG.

Die semantische Suche braucht ein Modell, das Werkzeuge nutzen kann. Sonst nutzt AI Studio klassisches RAG, und die Auswahl sagt, warum.

Datenquellen, die der gewählte Anbieter nicht sehen darf, sind ausgegraut oder fehlen. Um jeden neuen Chat mit bestimmten Datenquellen zu beginnen, legen Sie sie in den „Chat-Optionen“ unter „Datenauswahl“ fest.

## Quellen in der Antwort

Die Stellen, die die KI erhalten hat, stehen unter ihrer Antwort als „Von den Datenanbietern bereitgestellte Quellen“. Der Knopf mit dem Auge zeigt genau, was die KI aus einer Quelle erhalten hat.

Bei Dokumenten mit Seiten sind die Seitenzahlen einer Quelle Links: Jede öffnet das Dokument an ihrer Seite, und ein Bereich von Seiten wie „33–57“ öffnet an seiner ersten Seite. Das gelingt nur bei PDFs und nur mit Programmen, denen AI Studio eine Seite sagen kann. Sonst öffnet das Dokument so, wie sein Programm es von sich aus öffnet, meist am Anfang, und die Seitenzahl in der Quelle sagt Ihnen, wo die Stelle steht. **Erfordert AI Studio v26.10.1 oder neuer.**

Diesen Programmen kann AI Studio eine Seite sagen:

- Windows: Adobe Acrobat und Acrobat Reader, Foxit PDF Reader und Foxit PDF Editor, PdfCraft sowie die Browser Microsoft Edge, Google Chrome, Firefox, Opera und Brave.
- Linux: Evince, Atril, Xreader, Okular, Zathura, PdfCraft außer als AppImage sowie die Browser Google Chrome, Chromium, Microsoft Edge und Firefox. Papers, der neuere Dokumentenbetrachter von GNOME, gehört nicht dazu.
- macOS: PdfCraft. Unter macOS kann AI Studio weder der Vorschau noch einem Browser eine Seite sagen.

Läuft AI Studio als Flatpak, öffnet kein Dokument an seiner Seite. Das ist eine technische Grenze des Flatpaks und kein Fehler von AI Studio: Die Sandbox lässt AI Studio das Programm nicht selbst starten, und der Weg über das System, den AI Studio stattdessen nehmen muss, kennt keine Seiten.

Öffnet ein Dokument ohne die angeklickte Seite, sagt Ihnen AI Studio, auf welcher Seite die Stelle steht und warum es das Dokument dort nicht öffnen konnte: zum Beispiel, weil AI Studio als Flatpak läuft oder weil das Programm, das das Dokument zeigt, keine Wahl der Seite erlaubt. Im Flatpak sagt das schon der Tooltip einer Seitenzahl. **Erfordert AI Studio v26.12.1 oder neuer.**

## Grenzen

Zwei Einstellungen einer Datenquelle bestimmen, wie viel Text die KI aus ihr erhält:

- „Wie viele Treffer möchten Sie maximal pro Abfrage erhalten?“: standardmäßig 10, mindestens 10.
- „Token-Limit“: wie lang ein einzelner Treffer sein darf. Standardmäßig darf ein Treffer so lang sein, wie der Anbieter für Einbettungen auf einmal verarbeitet. Das Feld nennt diese Grenze, oft 8.192 Token.

Bei Dateien und Ordnern finden Sie beide unter „Experten-Einstellungen anzeigen“. Bei einem ERI-Server bestimmt der Server, wie lang ein Treffer ist.

Dateien und Ordner liefern höchstens so viele Treffer. **Erfordert AI Studio v26.11.1 oder neuer.** Ältere Versionen konnten bis zu doppelt so viele liefern, weil die Suche nach Bedeutung und die Suche nach Wörtern je eigene Treffer beitrugen.

Mit klassischem RAG schickt AI Studio die Treffer aller gewählten Datenquellen mit Ihrer Nachricht. Bei Treffern von 8.192 Token können schon die standardmäßigen 10 Treffer etwa 80.000 Token je Datenquelle umfassen. Das ist mehr, als viele Modelle verarbeiten, besonders selbst betriebene. AI Studio schickt darum nur so viele Treffer, wie in die Hälfte des Kontextfensters des Modells passen; der Rest bleibt für den Chat und die Antwort. Kennt AI Studio das Kontextfenster nicht, schickt es höchstens 100.000 Zeichen. Bei einem selbst betriebenen Modell können Sie das Fenster unter „Modellbeschränkungen überschreiben“ angeben; siehe [[Anbieter und Modelle|Anbieter-und-Modelle]]. Die Datenquellen wechseln sich ab: zuerst der beste Treffer jeder Datenquelle, dann der zweitbeste und so fort. Einen Treffer, der länger ist als die ganze Grenze, kürzt AI Studio. Treffer, die nicht passen, fallen weg, und AI Studio sagt Ihnen das bei jeder Antwort. **Erfordert AI Studio v26.11.1 oder neuer.** Ältere Versionen schickten alle Treffer, und der Anbieter lehnte die Nachricht ab, wenn es zu viele waren. Ein langer Chat mit großen Anhängen kann trotzdem mehr sein, als das Modell verarbeitet; siehe [[Fehlerbehebung]].

Die „KI-gestützte Datenvalidierung“ behält nur die Treffer, die am besten zu Ihrer Frage passen. Sie fragt die KI aber einmal je Treffer; viele Treffer bedeuten also viele Anfragen. Sie erscheint im Chat, sobald Sie in den Einstellungen unter „KI-Aufgabe: Validierung der Abrufkontexte“ die Option „Abrufkontexte validieren?“ einschalten; vor v26.12.1 heißt die Option „Den Validierungs-Agenten für den Abrufkontext aktivieren?“ unter „Agent: Validierung der Abrufkontexte“.

Treffer, die nach dem Urteil der KI nicht zu Ihrer Frage passen, fallen weg, wie sicher sich die KI auch ist. Passt keiner, antwortet die KI ohne Ihre Datenquellen, wie bei einer Suche ohne Treffer. Scheitert die Prüfung eines Treffers, etwa weil die KI keine verwertbare Antwort gibt, bleibt der Treffer; scheitert sie bei allen Treffern, sagt AI Studio Ihnen Bescheid. **Erfordert AI Studio v26.12.1 oder neuer.** Ältere Versionen behielten auch Treffer, die die KI als unpassend beurteilt hatte.

Die semantische Suche holt die Treffer seitenweise. Eine Suche liefert höchstens 100.000 Zeichen; siehe [Werkzeuge im Chat](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#grenzen). Treffer, die nicht hineinpassen, beginnen die nächste Seite, die die KI abrufen kann; so erreicht sie jeden Treffer. Einen Treffer, der länger ist als eine ganze Seite, kürzt AI Studio und sagt das der KI. Durchsucht die KI mehrere Datenquellen auf einmal, teilen diese sich eine Seite; den Rest holt die KI, indem sie eine Datenquelle allein durchsucht. **Erfordert AI Studio v26.11.1 oder neuer.** In älteren Versionen fielen Treffer, die nicht hineinpassten, weg, und keine spätere Seite brachte sie zurück.

Was hilft:

- Behalten Sie die standardmäßigen 10 Treffer.
- Senken Sie das „Token-Limit“. Dann passen mehr Treffer in eine Nachricht und in eine Suche. AI Studio indexiert die Datenquelle danach neu, was mit einem Anbieter für Einbettungen in der Cloud Geld kostet.
- Schalten Sie bei klassischem RAG die „Semantische Suche“ ein, wählen Sie weniger Datenquellen oder ein Modell mit größerem Kontextfenster. Dann erreichen mehr Treffer die KI.

## Wie es weitergeht

- [[Werkzeuge im Chat|Werkzeuge-im-Chat]]: die semantische Suche und die übrigen Werkzeuge.
- [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]]: vertrauliche Dokumente von manchen Anbietern fernhalten.
