English: [[Assistant BeyondFacts Lab|Assistant-BeyondFacts-Lab]]

**Erfordert AI Studio v26.12.1 oder neuer.** Das „BeyondFacts Lab“ (Prototyp) hilft Forschenden, sich Schritt für Schritt auf einen herausfordernden Auftritt vorzubereiten, etwa eine Podiumsdiskussion, ein Interview oder eine Anhörung. Jede Veranstaltung bekommt eine eigene Vorbereitung, die Sie durch sieben Schritte führt und Ihnen zeigt, welche wichtigen Angaben noch fehlen. In jedem Schritt führt Sie das Lab in einem Gespräch mit Fragen. Konzept und Inhalte des Labs stammen von Lara Wüster von der Technischen Universität München (TUM).

## Einschalten

Das Lab ist ein Prototyp; schalten Sie es darum zuerst ein. Unter „Einstellungen“ → „App-Einstellungen“:

1. Wählen Sie unter „Sichtbarkeit der Vorschaufunktionen“ die Option „Auch Prototyp-Funktionen anzeigen: Diese befinden sich noch in der Entwicklung; Fehler und fehlende Funktionen sind zu erwarten“.
2. Wählen Sie unter „Vorschaufunktionen auswählen“ die Funktion „BeyondFacts Lab: Sich Schritt für Schritt auf herausfordernde Gespräche über die eigene Forschung vorbereiten“.

Seine Kachel erscheint dann unter „Lernen & Reflektieren“; vor v26.12.1 hieß die Kategorie „Lernen“. Siehe auch [[Was AI Studio bietet|Was-AI-Studio-bietet]].

## Die Hinweise

Wenn Sie das Lab zum ersten Mal öffnen, zeigt es Hinweise zum Datenschutz und dazu, wie Sie seine Ergebnisse lesen sollten. Bestätigen Sie sie mit „Ich habe die Hinweise gelesen“. Die Hinweise erscheinen erneut, sobald sich ihr Text ändert und nachdem Sie AI Studio auf eine andere Sprache umgestellt haben.

## Der Einstieg

Über „Ihre Vorbereitungen“ helfen Ihnen zwei Bereiche beim Einstieg:

- „Mit dem Lab arbeiten“ erklärt, wofür das Lab gedacht ist und wofür nicht, dass eine Vorbereitung etwa 30 bis 60 Minuten dauert, wie Sie vorgehen und woran Sie gute Ergebnisse erkennen. Der Bereich ist aufgeklappt, solange Sie noch keine Vorbereitung haben.
- „Passt das Lab zu meiner Aufgabe?“ enthält ein Gespräch, in dem Sie Ihre Aufgabe beschreiben und das Lab Ihnen sagt, ob es passt und wie Sie damit arbeiten. Das Lab bereitet dort Ihren Auftritt nicht vor und übernimmt das Gespräch nicht in eine Vorbereitung.

Dieses Gespräch funktioniert wie das Gespräch eines Schritts, siehe [Das Gespräch](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#das-gespräch), mit wenigen Unterschieden:

- Es hat einen eigenen „Anbieter“, der mit dem zuletzt im Gespräch verwendeten Anbieter beginnt, sonst mit dem unter „Vorausgewählter Anbieter“ in den Optionen. Die Liste bietet dieselben Anbieter an wie für eine Vorbereitung.
- Es kommt ohne den Leitfaden des Labs aus, darum genügt jedes Modell; die Untergrenze von 32.000 Token gilt nur für die Schritte.
- Das Lab bewahrt ein solches Gespräch auf, ebenfalls im Ordner `beyondFactsLab`. „Neu beginnen“ löscht es.

**Erfordert AI Studio v26.12.1 oder neuer.** Hat Ihre Organisation Vorgaben für öffentliche Auftritte festgelegt, zeigt ein dritter Bereich sie an, siehe [Vorgaben Ihrer Organisation](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#vorgaben-ihrer-organisation).

## Vorbereitungen

Das Lab bewahrt für jede Veranstaltung eine Vorbereitung auf. „Ihre Vorbereitungen“ listet sie mit dem Zeitpunkt ihrer letzten Änderung auf und kennzeichnet die, bei denen „Angaben fehlen“:

- „Neue Vorbereitung“ fragt nach einem Namen, etwa dem Titel einer Podiumsdiskussion.
- „Umbenennen“ und „Löschen“ gelten für die geöffnete Vorbereitung. Löschen entfernt die Vorbereitung mit allem, was sie enthält, endgültig.
- „Die Veranstaltung hat stattgefunden“ kennzeichnet die Veranstaltung als vorbei. Das Lab zeigt das Datum, an dem Sie den Schalter eingeschaltet haben.

AI Studio speichert jede Änderung sofort, im Ordner `beyondFactsLab` seines Datenordners. Sicherungen von AI Studio schließen ihn ein; siehe [[Sicherung und Wiederherstellung|Sicherung-und-Wiederherstellung]].

Kann AI Studio eine Vorbereitung nicht lesen, etwa weil eine neuere Version von AI Studio sie gespeichert hat, zeigt die Liste sie als nicht verfügbar. AI Studio lässt ihre Dateien unverändert, und Sie können sie löschen.

## Die sieben Schritte

Eine Vorbereitung hat sieben Schritte, die Sie in beliebiger Reihenfolge öffnen können:

| Schritt | Worum es geht |
|---|---|
| „Rahmendaten“ | Worum es bei der Veranstaltung geht, für wen sie gedacht ist und was Sie beitragen sollen |
| „Ziele und Rollen“ | Was Sie erreichen möchten und in welchen Rollen Sie sprechen |
| „Wissen und Unsicherheit“ | Was Sie sicher wissen, was unsicher ist und wo Ihre Expertise endet |
| „Werte und Perspektiven“ | Was Ihnen wichtig ist, was Sie berührt und was andere bewegt |
| „Strategie“ | Wie Sie Evidenz, Wertabwägungen und offene Fragen vermitteln; bei einer öffentlichen Veranstaltung mit Recherche im Web |
| „Testsituation“ | Kritische Nachfragen und Gegenpositionen, die Sie durchspielen, mit generischen Gegenübern oder mit Teilnehmenden, die das Lab genauer recherchiert hat |
| „Ergebnisse und Materialien“ | Was Sie aus Ihrer Vorbereitung mitnehmen |

Unter „Ihre Angaben“ fragt jeder Schritt, was er braucht, meist in Textfeldern; manche Schritte bieten Vorschläge oder eine Auswahl, etwa die „Art der Fragen“ in der Testsituation. Sie können jedes Feld leer lassen. Mit * markierte Felder sind wichtige Angaben: Solange eines davon leer ist, zeigt der Schritt „Angaben fehlen“.

Sobald Sie den Arbeitsstand eines Schritts bestätigen, markieren die Schritte oben ihn als erledigt; „Veraltet“ oder „Angaben geändert“ bittet Sie, ihn erneut zu prüfen, siehe [Der Arbeitsstand](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#der-arbeitsstand). **Erfordert AI Studio v26.12.1 oder neuer.**

## Die Werte-Sortierung

**Erfordert AI Studio v26.12.1 oder neuer.** In „Werte und Perspektiven“ gliedern sich „Ihre Angaben“ in drei Abschnitte: „Was mir wichtig ist“, „Was mich berührt“ und „Was andere bewegt“. Der erste bietet eine Werte-Sortierung mit zwölf Werten an, die auf dem Personal Values Card Sort von Miller et al. (2001) beruht. Sie ist freiwillig, und Sie können den Schritt auch ohne sie abschließen:

- „Runde 1“ bis „Runde 3“ zeigen je vier Werte mit ihrer Bedeutung. Ordnen Sie jeden Wert mit einer Schaltfläche ein: „Besonders wichtig“, „Auch wichtig“, „Weniger wichtig für diesen Anlass“ oder „Unklar“. Ein erneuter Klick auf die gewählte Schaltfläche lässt den Wert wieder offen; ein offener Wert gilt nicht als weniger wichtig. Eine Runde, deren Werte Sie alle eingeordnet haben, zeigt ein Häkchen.
- „Eigene Werte“ nimmt bis zu zehn Werte auf, die in der Sortierung fehlen, jeden mit dem, was er für Sie bedeutet. „Hinzufügen“ ergänzt einen Wert, der Papierkorb entfernt ihn.
- Unter „Genauer betrachten“ wählen Sie zwei oder drei Werte aus, aus der Sortierung oder eigene, die das Gespräch mit Ihnen erkundet: was sie für Ihren Beitrag bedeuten und wo sie unterschiedliche Handlungen nahelegen könnten. Ihre Auswahl ist keine Rangfolge.

Die Werte-Sortierung ist kein validierter Werte- oder Persönlichkeitstest. AI Studio speichert sie mit Ihren Angaben. Das Gespräch von „Werte und Perspektiven“ kennt sie ab Ihrer nächsten Nachricht und baut darauf auf. Sie können Werte auch im Gespräch in eigenen Worten einordnen; da das Lab die Schaltflächen nicht ändern kann, erinnert es Sie daran, die Werte-Sortierung selbst anzupassen. Die späteren Schritte erfahren, was Sie aus der Werte-Sortierung mitnehmen, nur über den bestätigten Arbeitsstand von „Werte und Perspektiven“. Ändern Sie die Werte-Sortierung, nachdem Sie diesen Arbeitsstand bestätigt haben, zeigt der Schritt „Angaben geändert“. Eine Sitzung, die Sie mit dem Forschungsteam teilen, enthält Ihre Werte-Sortierung, sobald Sie einen Wert eingeordnet, ergänzt oder ausgewählt haben.

## Eine andere Lebenswirklichkeit

**Erfordert AI Studio v26.12.1 oder neuer.** In „Werte und Perspektiven“ endet der Abschnitt „Was andere bewegt“ von „Ihre Angaben“ mit dem Fenster „Eine andere Lebenswirklichkeit“. Dort lesen Sie eine kurze Geschichte aus der Perspektive von Menschen, die Sie bisher kaum bedacht haben, und denken darüber nach, was ihnen wichtig ist und wo Werte in Konflikt geraten. Das Fenster ist zunächst zugeklappt, und sein Kopf zählt die Geschichten, die Sie gelesen haben. Wie der ganze Schritt ist es freiwillig:

- Unter „Perspektive“ tragen Sie ein, wessen Alltag Sie besser verstehen möchten, etwa Angehörige, die auf dem Land einen Elternteil pflegen, mit höchstens 200 Zeichen. „Andere Perspektive“ lässt das Lab eine vorschlagen, die Ihre Geschichten noch nicht abdecken, und klappt die Geschichten zu, damit Sie die neue Perspektive sehen; dafür sucht es nichts. Öffnen Sie das Fenster, während das Feld leer ist, schlägt das Lab sofort eine vor.
- „Geschichte lesen“ lässt das Lab einen veröffentlichten Text aus dieser Perspektive suchen, etwa einen Bericht oder einen Essay, und ihn zusammenfassen. Findet es keinen, dessen Quelle es prüfen kann, oder kann es nicht im Web suchen, schreibt es stattdessen eine fiktive Szene. Währenddessen zeigt das Fenster, was das Lab tut, und „Stoppen“ beendet es.
- „Ohne Geschichte weiter“ klappt das Fenster zu und schreibt „Ich möchte ohne Geschichte über die Perspektive ‚…‘ nachdenken.“ in das Gespräch des Schritts, oder „Ich möchte ohne Geschichte weitermachen.“, solange das Feld leer ist. „Überspringen“ klappt das Fenster nur zu.

**Die Geschichten.** Jede Geschichte hat ein eigenes Panel mit ihrer Perspektive und dem Tag, an dem das Lab sie erzählt hat, und die neueste ist aufgeklappt. Jede Geschichte zeigt, welche von zwei Arten sie ist:

| Art | Was das Fenster zeigt |
|---|---|
| „Zusammenfassung eines veröffentlichten Textes“ | „Quelle geprüft“, Autor*in und Werk mit „Text öffnen“, eine Zusammenfassung mit 100 bis 150 Wörtern in den Worten des Labs und höchstens einen Satz, wörtlich von der Seite zitiert. Das Lab behält eine solche Zusammenfassung nur, wenn die Adresse der Seite aus der Websuche stammt und das Lab die Seite selbst gelesen hat, und es streicht ein Zitat, das nicht genau so auf dieser Seite steht. |
| „Fiktive, KI-generierte Szene“ | Eine Szene mit 100 bis 150 Wörtern über eine erfundene Person, mit dem Hinweis „Diese Szene ist erfunden. Sie zeigt eine mögliche Sicht und ist kein Bericht über reale Menschen. Überprüfen Sie Ihre Annahmen mit tatsächlich Betroffenen.“ Hat die Websuche keinen Text gefunden, dessen Quelle das Lab prüfen konnte, sagt die Szene das. |

Unter einer Geschichte, für die das Lab im Web gesucht hat, nennt das Fenster, was die Suche erhalten hat, und zeigt unter „Suchanfragen an die Websuche“ und „Geöffnete Webseiten“, wonach sie gesucht und welche Seiten sie geöffnet hat. „Im Gespräch darüber nachdenken“ schreibt „Ich habe die Geschichte aus der Perspektive ‚…‘ gelesen und möchte darüber nachdenken.“ in das Gespräch des Schritts, und „Löschen“ entfernt die Geschichte, nachdem es Sie gefragt hat. Das Fenster schreibt nur in das Gespräch, solange es antworten kann; sonst sagt es „Die Nachricht hat das Gespräch nicht erreicht. Warten Sie, bis die Antwort im Gespräch fertig ist, und versuchen Sie es erneut.“

**Was das Lab sendet.** Die Suche nach einem Text erhält nur die Perspektive und das „Thema der Veranstaltung“, das Thema nur, solange Sie unter „Ist die Veranstaltung öffentlich?“ nicht „Nicht öffentlich“ gewählt haben; das Fenster sagt Ihnen, was davon. Für eine Szene erhält das Modell der Vorbereitung die Perspektive, das Thema der Veranstaltung sowie Thema und Kurzbeschreibung Ihres Beitrags; für den Vorschlag einer Perspektive erhält es außerdem Ihre Notizen unter „Andere Perspektiven“ und die Perspektiven Ihrer früheren Geschichten. Was Sie unter „Was mich berührt“ geschrieben haben, Ihr Material, Ihre Arbeitsstände und Ihre Gespräche erreichen nie eine Geschichte. Die Suche braucht, was die Recherche im Web braucht, siehe [Recherche im Web](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#recherche-im-web). Sonst sagt das Fenster „Mit dem ausgewählten Anbieter und Ihren Werkzeugeinstellungen kann das Lab nicht im Web suchen. Daher schreibt es eine fiktive Szene, und nichts geht ins Web.“

**Grenzen.** Das Lab fasst nur öffentliche Seiten zusammen, einen Text je Geschichte, und nie Beiträge privater Personen in sozialen Netzwerken oder Foren oder Seiten hinter einer Anmeldung oder Bezahlschranke. Eine Szene nennt keine realen Personen und erfindet keine Fakten, die nach Belegen klingen, etwa Zahlen oder Studien. Keine der beiden Arten stellt Gewalt oder Selbstverletzung drastisch dar. Keine Geschichte zeigt, was Betroffene tatsächlich denken.

**Im Gespräch.** Das Gespräch von „Werte und Perspektiven“ liest Ihre zehn neuesten Geschichten, jede mit ihrer Art. Nachdem Sie eine Geschichte gelesen haben, fragt es Sie, was dieser Person wichtig ist und woran Sie das in der Geschichte erkennen, und welche Annahmen Sie mit tatsächlich Betroffenen überprüfen müssten, eine Frage je Nachricht; ohne Geschichte fragt es nur nach den Annahmen. Wo es passt, verbindet es Ihre Antworten mit den Werten, die Sie für den Anlass gewählt haben. Beginnt ein Knopf des Fensters das Gespräch, sagt das Gespräch zuerst kurz, was der Schritt bietet, und greift Ihre Angaben auf, etwa Ihre Werte-Sortierung; dann geht es direkt auf Ihre Nachricht ein. Es erzählt selbst keine Geschichten, sondern verweist Sie auf das Fenster, damit jede Geschichte zeigt, was sie ist. Die späteren Schritte erfahren, was Sie aus den Geschichten mitnehmen, nur über den bestätigten Arbeitsstand von „Werte und Perspektiven“, der zu jeder Perspektive festhält, ob sie auf Aussagen Betroffener beruht, auf der Zusammenfassung eines veröffentlichten Textes, auf einer fiktiven Szene oder auf Vermutungen.

Das Lab bewahrt Ihre Geschichten und die Perspektive, die Sie eingetragen haben, in der Vorbereitung auf. „Neu beginnen“ im Gespräch lässt sie unverändert, und wenn Sie die Vorbereitung löschen, löschen Sie auch sie. Kann AI Studio sie nicht lesen, etwa weil eine neuere Version von AI Studio sie gespeichert hat, sagt das Fenster „AI Studio kann die Geschichten dieser Vorbereitung nicht öffnen.“ und lässt ihre Datei unverändert.

## Der Anbieter

Über den Schritten wählen Sie unter „Anbieter“ die KI, die die Gespräche der Vorbereitung führt. Das Lab merkt sich Ihre Wahl für jede Vorbereitung. Die Liste bietet nur Anbieter mit mindestens dem Vertrauensniveau „Mittel“ an; siehe „Wählen Sie ein minimales Vertrauensniveau aus“ unter [Optionen](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#optionen).

Das Modell braucht außerdem ein Kontextfenster von mindestens 32.000 Token, weil allein der Leitfaden des Labs etwa 20.000 umfasst. Ein kleineres Modell lehnt das Lab ab und bittet Sie, einen anderen Anbieter auszuwählen. Ein Modell, dessen Kontextfenster AI Studio nicht kennt, akzeptiert es; Sie können sein Fenster unter „Modellbeschränkungen überschreiben“ eintragen, siehe [[Anbieter und Modelle|Anbieter-und-Modelle]].

## Material

Neben den Schritten nimmt der Bereich „Material“ Dateien für Ihre Vorbereitung auf: Dokumente wie Notizen, einen Vortragstext, ein Paper oder die Einladung, Aufnahmen wie ein Interview und Bilder wie ein Poster. Er bleibt sichtbar, während Sie durch ein Gespräch scrollen; in einem schmalen Fenster steht er unter dem Schritt. Material gilt für alle Schritte: Das Lab liest es in jedem Gespräch der Vorbereitung mit und stellt Ihnen Fragen dazu.

- Ziehen Sie Dateien an eine beliebige Stelle der Seite des Labs, oder klicken Sie im Bereich auf die Büroklammer und wählen Sie sie aus. Das Lab nimmt Dokumente wie PDF-, Word-, Excel-, PowerPoint-, OpenDocument-, Markdown- und Textdateien an, Audio- und Videodateien sowie Bilder in den Formaten JPEG, PNG, WebP, GIF, BMP und TIFF.
- Das Lab liest jede Datei einmal, wenn Sie sie hinzufügen, und bewahrt ihren Text in der Vorbereitung auf, von einem Bild eine Kopie. Ändern Sie die Datei auf Ihrem Rechner später, erfährt das Lab davon nichts: Entfernen Sie das Material, und fügen Sie die Datei erneut hinzu. Eine Datei, deren Inhalt das Material schon enthält, fügt das Lab nicht doppelt hinzu.
- Von jedem Material behält das Lab höchstens etwa 100.000 Token Text, mehr, als ein Gespräch je von einem Material aufnimmt. Die Größe der Datei spielt keine Rolle: Eine große Präsentation voller Bilder enthält vielleicht nur wenige Seiten Text. Von einem längeren Text behält das Lab den Anfang und sagt „Das Lab behält nur den Anfang von ‚…‘: Mehr von einem Material nimmt ein Gespräch nie auf.“
- Unter jedem Material zeigt die Liste seine Größe und den Tag, an dem Sie es hinzugefügt haben; unter einem Bild zeigt sie statt der Größe die Pixel der Kopie. „Einige Teile davon konnten nicht gelesen werden.“ bedeutet, dass das Lab nur einen Teil seines Texts erhalten hat, und „Nur sein Anfang wurde übernommen.“, dass es von einem langen Text nur den Anfang behalten hat.
- AI Studio entfernt versteckte Anweisungen aus dem Text, bevor das Lab ihn liest, auch aus dem Transkript einer Aufnahme, wie bei Anhängen, siehe [Schutz vor Prompt Injection](https://github.com/MindWorkAI/AI-Studio/wiki/Datenschutz-und-Sicherheit#schutz-vor-prompt-injection). „Verdächtige Passagen entfernt: …“ sagt, wie viele Passagen es entfernt hat. Bilder erreichen das Modell unverändert, wie im Chat.
- „Material entfernen“ entfernt ein Material nach einer Rückfrage. Die Datei auf Ihrem Rechner bleibt unverändert.

**Aufnahmen.** Audio- und Videodateien lässt das Lab vom Transkriptionsanbieter von AI Studio verschriftlichen, siehe [Anbieter für Transkriptionen](https://github.com/MindWorkAI/AI-Studio/wiki/Anbieter-und-Modelle#anbieter-für-transkriptionen), und behält nur das Transkript. Dieser Anbieter braucht mindestens das Vertrauensniveau, welches das Lab vom Anbieter einer Vorbereitung verlangt; sonst sagt das Lab „Aufnahmen brauchen einen Transkriptionsanbieter mit mindestens dem Vertrauensniveau ‚…‘. Bitte wählen Sie einen in den Transkriptionseinstellungen von AI Studio aus.“

- Bevor es etwas hochlädt, nennt das Lab in „Aufnahmen transkribieren“ den Anbieter und fragt Sie.
- Es bereitet die Tonspur auf Ihrem Rechner vor und lädt sie in einem Stück hoch. Ein Anbieter, der Dateien nur bis zu einer bestimmten Größe annimmt, lehnt eine lange Aufnahme darum womöglich ab; das Lab sagt dann „AI Studio konnte die Aufnahme ‚…‘ nicht transkribieren: …“ mit dem Grund.
- Während die Transkription läuft, zeigt der Bereich „‚…‘ wird transkribiert; bei einer langen Aufnahme dauert das eine Weile“. Das Lab sagt dem Modell, dass ein Transkript Fehler enthalten kann.

**Bilder.** Das Lab bewahrt von jedem Bild eine Kopie auf, verkleinert auf höchstens 2.560 Pixel an der längsten Seite und neu gespeichert als JPEG oder PNG. Beim neuen Speichern fallen die Metadaten der Datei weg, etwa der Ort, an dem ein Foto aufgenommen wurde. HEIC-, AVIF- und SVG-Dateien können zu keinem Modell gehen, darum nimmt das Lab sie nicht an.

- Nimmt das Modell der Vorbereitung Bilder an, gehen sie mit der ersten Nachricht jedes Gesprächs mit, so viele, wie das Modell auf einmal annimmt, in der Reihenfolge, in der Sie sie hinzugefügt haben.
- Sonst steht unter einem Bild „Das ausgewählte Modell kann keine Bilder sehen; es erfährt nur den Namen dieses Bildes.“ oder „Das ausgewählte Modell nimmt nicht so viele Bilder auf einmal an; es erfährt nur den Namen dieses Bildes.“ Das Bild bleibt im Material: Mit einem Anbieter, dessen Modell es annimmt, geht es wieder mit.

Unter „Hinweise zur Nutzung Ihrer Materialien“ im Schritt „Wissen und Unsicherheit“ können Sie dem Lab sagen, wie es Ihr Material nutzen soll, etwa, dass ein bestimmtes Paper die inhaltliche Grundlage ist. Stützt sich das Lab auf ein Material, nennt es dieses. Was das Material über leere Felder unter „Ihre Angaben“ sagt, bietet Ihnen das Lab als Vorschläge an, siehe [Vorschläge für Ihre Angaben](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#vorschläge-für-ihre-angaben).

**Welcher Anbieter es sieht.** Jede Nachricht eines Schritts sendet Ihr Material an den Anbieter der Vorbereitung, und jede Aufnahme lädt das Lab einmal zum Transkriptionsanbieter von AI Studio hoch, wenn Sie sie hinzufügen. Fügen Sie darum nur hinzu, was Sie mit diesen Anbietern verarbeiten dürfen.

**Wie viel das Modell liest.** Jede Nachricht eines Schritts enthält Ihr Material, zusammen mit dem Leitfaden und Ihren Angaben. Jedes Bild, das mitgeht, nimmt zuerst etwa 1.600 Token vom Kontextfenster des Modells. Vom Rest, der frei bleibt, erhält der Text Ihres Materials höchstens die Hälfte, damit Platz für das Gespräch bleibt, und höchstens etwa 100.000 Token; kennt AI Studio das Kontextfenster nicht, erhält er etwa 10.000 Token. Ist Ihr Material länger, teilt das Lab den Platz gleichmäßig auf: Ein kurzes Material kommt vollständig mit, von den langen sendet das Lab nur den Anfang und sagt das dem Modell. Unter einem solchen Material steht dann „Nur die ersten … % davon passen in das Kontextfenster des ausgewählten Modells.“ oder „Nichts davon passt in das Kontextfenster des ausgewählten Modells; das Modell erfährt nur seinen Namen.“ Kennt AI Studio das Kontextfenster nicht, steht dort stattdessen „AI Studio kennt das Kontextfenster des ausgewählten Modells nicht, darum sendet das Lab nur die ersten … % davon. Sie können das Fenster in den Einstellungen des Anbieters unter ‚Modellbeschränkungen überschreiben‘ eintragen.“, siehe [[Anbieter und Modelle|Anbieter-und-Modelle]]. Ein Anbieter, dessen Modell mehr auf einmal verarbeitet, erhält mehr von Ihrem Material.

Kann AI Studio ein Material nicht lesen, etwa weil eine neuere Version von AI Studio es gespeichert hat, zeigt die Liste „Material, das nicht geöffnet werden kann“. AI Studio lässt seine Dateien unverändert, und Sie können es entfernen.

## Vorschläge für Ihre Angaben

Unter dem Formular „Ihre Angaben“ schlägt das Lab Werte für leere Felder vor, die Sie übernehmen oder verwerfen. Bis Sie einen Vorschlag übernehmen, bleiben Ihre Angaben unverändert.

- In den „Rahmendaten“, in „Ziele und Rollen“ und in „Wissen und Unsicherheit“ durchsucht das Lab Ihr Material nach solchen Werten, sobald Sie auf „Gespräch beginnen“ klicken, während es seine erste Antwort schreibt. „Aus dem Material vorschlagen“ unter dem Formular lässt es erneut suchen, etwa nachdem Sie Material hinzugefügt haben. Währenddessen zeigt das Formular „Das Lab durchsucht das Material nach Werten für Ihre Angaben“, und „Stoppen“ beendet die Suche. Ohne Material, oder sobald jedes Feld, das einen Vorschlag annimmt, einen Wert hat, ist der Button nicht verfügbar. Gibt das Material für Ihre leeren Felder nichts her, sagt das Lab „Das Lab hat im Material nichts für die leeren Felder Ihrer Angaben im Schritt ‚…‘ gefunden.“
- Auch „Arbeitsstand erstellen“ schlägt Werte vor, aus dem Gespräch, Ihren Angaben und Ihrem Material, siehe [Der Arbeitsstand](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#der-arbeitsstand).
- Die Vorschläge erscheinen unter „Vorschläge für Ihre Angaben“: „Übernehmen“ trägt einen Wert in sein Feld ein, und „Verwerfen“ entfernt den Vorschlag. Ab zwei Vorschlägen übernimmt „Alle übernehmen“ alle auf einmal. Ein neuer Vorschlag für ein Feld ersetzt einen früheren; die Vorschläge für die übrigen Felder bleiben.

**Was das Lab vorschlägt.** Aus Ihrem Material soll das Lab Sachangaben wie Termin, Ort oder Format nur vorschlagen, wo das Material sie nennt, und Inhalte wie die Kurzbeschreibung Ihres Beitrags, Kernthesen oder Unsicherheiten daraus verdichten und dabei das Material nennen, auf das es sich stützt. Ziele soll es nur aus einem Auftrag im Material vorschlagen, etwa einer Einladung, als solchen gekennzeichnet, und nichts für Ihre „Hinweise zur Nutzung Ihrer Materialien“. Prüfen Sie jeden Vorschlag trotzdem. Für ein Feld mit einer Auswahl, etwa „Ist die Veranstaltung öffentlich?“ oder die „Vorschläge“ in „Ziele und Rollen“, schlägt das Lab Optionen des Felds vor. Für Ihre „Persönliche Betroffenheit“ schlägt es nie etwas vor.

Das Gespräch des Schritts kennt die Vorschläge, die warten: Statt erneut nach einer solchen Angabe zu fragen, soll es Sie auf den Vorschlag verweisen.

## Das Gespräch

Unter „Ihre Angaben“ hat jeder Schritt ein „Gespräch“ mit dem Lab. Es fragt Sie entlang des Leitfadens „(Geistes-)Wissenschaft im öffentlichen Diskurs“ von Lara Wüster zu Ihrer Vorbereitung:

- Mit „Gespräch beginnen“ eröffnet das Lab: Es greift auf, was Ihre Angaben schon sagen, und fragt nach dem, was fehlt. In den „Rahmendaten“, in „Ziele und Rollen“ und in „Wissen und Unsicherheit“ fasst es außerdem zusammen, was Ihr Material zum Schritt sagt, und durchsucht das Material zugleich nach Werten für Ihre leeren Felder, siehe [Vorschläge für Ihre Angaben](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#vorschläge-für-ihre-angaben). Sie können auch zuerst schreiben, unter „Ihre Nachricht“, und wie im Chat senden: mit dem Pfeil am Ende des Felds oder mit der „Tastenkombination zum Senden der Eingabe“ aus den „Chat-Optionen“.
- „Stoppen“ beendet die Antwort, die das Lab gerade schreibt.
- „Neu beginnen“ löscht nach einer Rückfrage das Gespräch des Schritts. Ihre Angaben bleiben unverändert.
- Sie können jede Nachricht kopieren und jede Antwort des Labs exportieren („Nachricht exportieren“).

Jeder Schritt bewahrt sein Gespräch auf, sodass Sie es später fortsetzen können. Wenn Sie die Vorbereitung löschen, löschen Sie auch ihre Gespräche.

**Was das Lab weiß.** Mit jeder Nachricht liest das Lab Ihre Angaben aus allen Schritten und Ihr Material; eine Änderung unter „Ihre Angaben“ oder an Ihrem Material zählt also ab Ihrer nächsten Nachricht. Ihre „Persönliche Betroffenheit“ in „Werte und Perspektiven“ erreicht nur das Gespräch dieses Schritts, ab AI Studio v26.12.1 ebenso Ihre Werte-Sortierung und Ihre Geschichten aus anderen Perspektiven, siehe [Die Werte-Sortierung](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#die-werte-sortierung) und [Eine andere Lebenswirklichkeit](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#eine-andere-lebenswirklichkeit). Ab AI Studio v26.12.1 liest das Lab außerdem die Arbeitsstände, die Sie bestätigt haben, nie einen Entwurf; auch der Abschnitt „Persönliche Betroffenheit“ eines Arbeitsstands erreicht nur das Gespräch von „Werte und Perspektiven“. Die Gespräche suchen selbst nie im Web, lesen nie Ihre Datenquellen und verwenden kein Profil. Ab AI Studio v26.12.1 können sie Webseiten lesen, deren Adressen im Gespräch stehen, etwa Ihren „Link zur Veranstaltung“ oder einen Link, den Sie schreiben, sofern das Modell Werkzeuge verwenden kann und das Werkzeug „Webseite lesen“ verfügbar ist; die Websuche bleibt der Recherche des Labs und dem Fenster „Eine andere Lebenswirklichkeit“ vorbehalten, siehe [Recherche im Web](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#recherche-im-web). Was es nicht wissen kann, etwa die aktuellen Positionen anderer Teilnehmender, hält es als offenen Punkt fest, den Sie recherchieren können.

**Sprache.** Das Lab antwortet in der Sprache von AI Studio oder in der Sprache, in der Sie schreiben. Auf Deutsch spricht es Sie so an, wie es die „Anrede“ in den App-Einstellungen festlegt, siehe [App-Einstellungen](https://github.com/MindWorkAI/AI-Studio/wiki/Einstellungen#app-einstellungen).

**Länge.** Unter dem Gespräch zeigt das Lab, wie viele Token des Kontextfensters des Modells es belegt. Belegt es den größten Teil, kündigt das Lab an, dass es anbieten wird, das Gespräch zu komprimieren. Kennt AI Studio das Kontextfenster des Modells nicht, zeigt das Lab nur die Token des Gesprächs und fragt nie nach.

**Erfordert AI Studio v26.12.1 oder neuer.** Sobald das Gespräch mit Ihrer Nachricht 95 Prozent des Fensters oder mehr belegen oder der Antwort keinen Platz mehr lassen würde, fragt das Lab vor dem Senden nach:

- Mit „Chat komprimieren“ fasst die KI das Gespräch des Schritts zusammen, und die Zusammenfassung ersetzt die bisherigen Nachrichten. Ihre letzte Nachricht und die letzte Antwort des Labs bleiben unverändert, ebenso die Nachricht, die Sie gerade senden wollten: Sie bleibt im Feld stehen, und Sie senden sie anschließend. Im Dialog „Gespräch komprimieren“ können Sie der Zusammenfassung einen Schwerpunkt geben. Das Lab bewahrt keine Kopie der bisherigen Nachrichten auf. Der Dialog bietet das nur an, wenn das Komprimieren genug Platz für Ihre Nachricht schafft; andernfalls nennt er den Grund.
- „Trotzdem senden“ sendet Ihre Nachricht unverändert. Das Lab bietet es nur an, solange die Antwort noch Platz hat: Es sendet keine Nachricht, nach der das Modell zuerst den Anfang des Gesprächs und den Leitfaden des Labs verlieren würde.
- „Abbrechen“ lässt Ihre Nachricht im Feld stehen. Sie können das Gespräch auch neu beginnen oder einen Anbieter wählen, dessen Modell mehr auf einmal verarbeitet.

Die [Einstellungen zum Komprimieren](https://github.com/MindWorkAI/AI-Studio/wiki/Den-Chat-nutzen#einstellungen-zum-komprimieren) gelten auch für das Lab, und das Zahnrad oben im Hinweis öffnet sie. Bei beiden Arten des automatischen Komprimierens komprimiert das Lab das Gespräch ohne Rückfrage und sendet danach Ihre Nachricht. Bei „Nachricht ohne Rückfrage senden“ sendet es Ihre Nachricht, solange die Antwort noch Platz hat. Auch der Anteil des Fensters, ab dem das Lab nachfragt, das Modell, das die Zusammenfassung schreibt, und der Schwerpunkt kommen aus diesen Einstellungen.

## Der Arbeitsstand

**Erfordert AI Studio v26.12.1 oder neuer.** Unter dem Gespräch hat jeder Schritt einen „Arbeitsstand“: was in dem Schritt herausgekommen ist, in Abschnitten, die zum Schritt passen, etwa „Gesicherte Erkenntnisse“ und „Unsicherheiten und Grenzen“ in „Wissen und Unsicherheit“. Die späteren Schritte bauen auf den Arbeitsständen auf, die Sie bestätigt haben.

- Mit „Arbeitsstand erstellen“ schreibt das Lab einen Entwurf aus dem Gespräch, Ihren Angaben und Ihrem Material; „Stoppen“ beendet das Schreiben. Das Lab soll nur festhalten, was Sie gesagt, angegeben oder bestätigt haben, und einen Abschnitt leer lassen, solange das Gespräch ihn nicht geklärt hat; prüfen Sie den Entwurf trotzdem.
- Sie prüfen und bearbeiten jeden Abschnitt des Entwurfs. „Bestätigen“ macht ihn zu dem Arbeitsstand, auf dem die späteren Schritte aufbauen; „Entwurf verwerfen“ entfernt den Entwurf.
- Ein bestätigter Arbeitsstand bleibt änderbar: „Bearbeiten“ macht ihn wieder zum Entwurf, und „Zurückziehen“ nimmt ihn zurück, sodass die späteren Schritte nicht mehr darauf aufbauen; sein Text bleibt als Entwurf erhalten.
- Mit „Neu erstellen“ schreibt das Lab einen neuen Entwurf, der einen früheren Entwurf ersetzt. Ein bestätigter Arbeitsstand bleibt, bis Sie den neuen Entwurf bestätigen.

**Vorschläge für Ihre Angaben.** Beim Schreiben des Entwurfs schlägt das Lab außerdem Werte für leere Felder in „Ihre Angaben“ vor, wo das Gespräch oder Ihr Material sie eindeutig nennt. Der Arbeitsstand sagt dann „Das Lab schlägt Werte für leere Felder Ihrer Angaben vor. Sie finden die Vorschläge unter dem Formular ‚Ihre Angaben‘, wo Sie sie übernehmen.“, siehe [Vorschläge für Ihre Angaben](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#vorschläge-für-ihre-angaben).

**Veraltete Arbeitsstände.** Bestätigen Sie den Arbeitsstand eines früheren Schritts zum ersten Mal oder erneut, oder ziehen Sie ihn zurück, gilt jeder Arbeitsstand eines späteren Schritts, den Sie zuvor bestätigt haben, als veraltet: Der Schritt zeigt „Veraltet“, und das Lab bittet Sie, seinen Arbeitsstand zu prüfen. „Erneut bestätigen“ bestätigt ihn, wie er ist. Ändern Sie „Ihre Angaben“ eines Schritts, nachdem Sie seinen Arbeitsstand bestätigt haben, zeigt der Schritt den schwächeren Hinweis „Angaben geändert“.

Neben den Schritten, unter dem Material, listet „Von Ihnen bestätigte Arbeitsstände“ Ihre bestätigten Arbeitsstände auf und markiert die veralteten. Wenn Sie die Vorbereitung löschen, löschen Sie auch ihre Arbeitsstände.

## Recherche im Web

**Erfordert AI Studio v26.12.1 oder neuer.** Im Schritt „Strategie“ recherchieren Agenten des Labs unter „Recherche“ im Web zu Ihrer Veranstaltung. Jedes Thema hat einen eigenen Agenten, weil eine Antwort eines Modells Werkzeuge nur begrenzt oft aufrufen kann:

| Thema | Wonach der Agent sucht |
|---|---|
| „Die Veranstaltung“ | Veranstalter, Format und Zeitplan, Moderation sowie frühere Ausgaben der Veranstaltung |
| „Teilnehmende“ | Wer sonst noch spricht oder moderiert und in welcher Rolle: eine Liste mit der Institution und einer Quelle zu jeder Person, aus der das Lab einzelne Teilnehmende genauer recherchieren kann |
| „Debatte und Framing“ | Wie die Öffentlichkeit das Thema diskutiert: Positionen, Streitpunkte und das Framing anderer |

**Was die Agenten erhalten.** Die Agenten erhalten nur die öffentlichen Angaben zur Veranstaltung, die das Formular der „Rahmendaten“ mit einem Symbol kennzeichnet: „Format der Veranstaltung“, „Thema der Veranstaltung“, „Datum und Uhrzeit“, „Ort“, „Weitere Teilnehmende“ und „Link zur Veranstaltung“. Ihre übrigen Angaben, Ihr Material, Ihre Arbeitsstände und Ihre Gespräche bleiben in Ihrer Vorbereitung und erreichen nie eine Suche. Über der Recherche listet der Schritt die Angaben auf, die die Agenten erhalten. Tragen Sie in diese Felder darum nur ein, was ohnehin öffentlich ist. Die Suche nach einer Geschichte im Fenster „Eine andere Lebenswirklichkeit“ erhält nur die Perspektive, die Sie dort eintragen, und, außer bei einer nicht öffentlichen Veranstaltung, das „Thema der Veranstaltung“, siehe [Eine andere Lebenswirklichkeit](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#eine-andere-lebenswirklichkeit).

**Veranstaltungen, die nicht öffentlich sind.** Unter „Ist die Veranstaltung öffentlich?“ in den „Rahmendaten“ geben Sie an, ob die Veranstaltung öffentlich ist. Lassen Ihre Angaben und Ihr Material das offen, fragt das Lab im Gespräch danach. Wählen Sie „Nicht öffentlich“, etwa für eine interne Besprechung oder eine nicht öffentliche Prüfung, recherchiert das Lab nie zur Veranstaltung, weil auch ihre Angaben nicht öffentlich sind:

- Das Formular sagt „Die Veranstaltung ist nicht öffentlich. Daher recherchiert das Lab nicht im Web zu ihr, und keine Ihrer Angaben erreicht eine Suche, auch nicht die mit einem Symbol gekennzeichneten.“
- Statt der Recherche sagt der Schritt „Strategie“ „Die Veranstaltung ist nicht öffentlich. Daher recherchiert das Lab nicht im Web zu ihr, und keine Ihrer Angaben erreicht eine Suche. Ist die Veranstaltung doch öffentlich, ändern Sie das im Schritt ‚Rahmendaten‘.“ Er zeigt auch keine frühere Recherche, und sein Gespräch liest sie nicht mehr. Wählen Sie wieder „Öffentlich“, ist die frühere Recherche zurück.
- Schlägt das Lab vor, ob die Veranstaltung öffentlich ist, aus Ihrem Material oder mit dem Arbeitsstand der „Rahmendaten“, startet die Recherche nicht von selbst, bevor Sie entschieden haben: Übernehmen Sie den Vorschlag und bestätigen Sie danach den Arbeitsstand der „Rahmendaten“, oder verwerfen Sie ihn und starten Sie die Recherche in „Strategie“.

Solange das Feld leer ist, recherchiert das Lab wie unten beschrieben.

**Die Recherche starten.** Die Agenten starten von selbst, sobald Sie den Arbeitsstand der „Rahmendaten“ bestätigen, sofern Sie eine öffentliche Angabe eingetragen und nicht „Nicht öffentlich“ gewählt haben und das Lab recherchieren kann; das Lab sagt dann „Das Lab recherchiert jetzt im Web zur Veranstaltung, nur mit den öffentlichen Angaben dazu. Das Ergebnis finden Sie im Schritt ‚Strategie‘.“ Sie recherchieren jedes Thema, zu dem es noch keine Recherche gibt oder dessen öffentliche Angaben sich seither geändert haben. Sie können die Agenten auch selbst starten:

- „Recherche starten“, oder „Alle Themen erneut recherchieren“, sobald es eine Recherche gibt, lässt die drei Agenten gleichzeitig recherchieren.
- Jedes Thema hat ein eigenes Panel, und es ist immer nur eines offen. Sein Kopf zeigt „Noch nicht recherchiert“, „Recherche läuft“, „Recherchiert am …“ oder „Veraltet“. „Dieses Thema recherchieren“ oder „Dieses Thema erneut recherchieren“ lässt den Agenten dieses Themas neu recherchieren; „Stoppen“ beendet seine Recherche.
- Ein Panel zeigt, was der Agent gefunden hat, mit seinen Quellen als Links. Darunter listet „Suchanfragen an die Websuche“ jede Suchanfrage auf, die AI Studio verlassen hat, und „Geöffnete Webseiten“ jede Seite, die der Agent gelesen hat. Während der Agent neu recherchiert, zeigt das Panel nur seinen Fortschritt; die frühere Recherche bleibt gespeichert und kehrt zurück, wenn die neue kein Ergebnis bringt. Während „Teilnehmende“ neu recherchiert wird, wartet die Recherche zu einzelnen Teilnehmenden auf die neue Liste.
- Eine abgeschlossene Recherche ersetzt die frühere ihres Themas. Ändern Sie danach eine öffentliche Angabe, zeigt das Panel „Die öffentlichen Angaben haben sich seit dieser Recherche geändert. Sie können dieses Thema erneut recherchieren.“
- Jede Suche liefert die Texte ihrer Trefferseiten, und alle Ergebnisse eines Agenten teilen sich ein begrenztes Budget an Text; deshalb fordern die Agenten je Suche nur wenige Treffer an. Hat ein Agent seine Suchanfragen und Seiten aufgebraucht, bevor er ein Ergebnis geschrieben hat, bleibt die frühere Recherche erhalten, und das Lab sagt „Der Recherche-Agent hat seine Suchanfragen und Seiten aufgebraucht, bevor er ein Ergebnis geschrieben hat. Bitte versuchen Sie es erneut oder wählen Sie einen anderen Anbieter.“

**Die Liste der Teilnehmenden.** Der Agent von „Teilnehmende“ beginnt mit „Weitere Teilnehmende“. Tragen Sie dort nur eine Funktion ein, etwa die Chefredaktion einer Zeitung, sucht er heraus, wer diese Funktion derzeit innehat, und nennt die Seite, die das belegt. Veranstaltet eine Institution die Veranstaltung selbst, etwa eine Pressekonferenz einer Hochschule, kann die Liste bis zu drei Personen ihrer Leitung enthalten, gekennzeichnet als vermutlich beteiligt, aber nicht bestätigt; ihre Recherche behauptet nicht, dass sie teilnehmen, und das Gespräch der „Strategie“ fragt Sie, ob sie dabei sind.

**Recherche zu einzelnen Teilnehmenden.** Unter den Themen wählen Sie in „Recherche zu einzelnen Teilnehmenden“, wen aus der Liste der Teilnehmenden das Lab genauer recherchiert. Diese Recherche startet nie von selbst; Sie starten sie für die Personen, die Sie wählen:

- Klicken Sie die Namen der Liste an, um sie zu wählen; darunter zählt der Schritt, wie viele Sie gewählt haben. Steht Ihr eigener Name in der Liste, wählen Sie ihn nicht. Eine Liste mit bis zu fünf Personen gilt als ganz gewählt.
- Bei einer längeren Liste ist zunächst niemand gewählt, und das Lab schlägt bis zu fünf Personen vor, sobald die Liste da ist; „Auswahl vorschlagen“ fragt erneut. Für diesen Vorschlag liest das Modell der Vorbereitung Ihre Angaben der ersten drei Schritte, sucht aber nichts, und das Lab übernimmt nur Namen aus der Liste. Prüfen Sie den Vorschlag, und ändern Sie ihn, wie Sie möchten.
- „Gewählte Personen recherchieren“ startet die Recherche zu jeder gewählten Person, zu der es noch keine vollständige und aktuelle Recherche gibt. Für jede Person arbeiten drei Agenten nacheinander, und jeder baut auf dem auf, was die früheren gefunden haben: „Profil“ (wer die Person ist: ihre Funktion, ihr beruflicher Werdegang und ihre Ausbildung), „Positionen“ (was die Person öffentlich zum Thema der Veranstaltung gesagt hat) und „Öffentliche Auftritte“ (wie die Person in Reden, Interviews und Diskussionen argumentiert). Höchstens drei Agenten arbeiten gleichzeitig; die übrigen warten.
- Jede Person, die Sie gewählt haben oder zu der es eine Recherche gibt, hat ein eigenes Panel, und es ist immer nur eines offen. Sein Kopf zeigt „Noch nicht recherchiert“, „Wartet auf einen freien Agenten“, „Recherche läuft: …“, „Recherchiert am …“, „Veraltet“ oder „Unvollständig“. Das Panel zeigt den Eintrag der Person in der Liste und was jede Stufe gefunden hat, mit ihren Quellen als Links und, wie bei einem Thema, ihren Suchanfragen und den Webseiten, die sie geöffnet hat. „Diese Person recherchieren“ oder „Diese Person erneut recherchieren“ lässt die Agenten diese Person neu recherchieren; „Stoppen“ beendet die Recherche. Während die Agenten eine Person neu recherchieren, zeigt das Panel nur die Stufen der neuen Recherche. Endet eine Recherche vorzeitig, bleiben die fertigen Stufen erhalten.

Die Agenten einer Person erhalten nur den Namen und den Listeneintrag der Person, die öffentlichen Angaben zur Veranstaltung und die Ergebnisse der früheren Stufen. Sie suchen nur öffentliche, berufliche Angaben und öffentliche Aussagen zum Thema, fassen in eigenen Worten mit einer Quelle zu jeder Aussage zusammen und zitieren höchstens einzelne kurze Sätze. Sie halten nichts Privates fest, erstellen keine Persönlichkeitsprofile und bewerten niemanden; können sie nicht sicher sagen, ob sie die richtige Person gefunden haben, sagen sie das. Das Lab speichert diese Zusammenfassungen mit ihren Quellen, aber keine vollständigen Texte, Transkripte oder Videos. Findet die Recherche zu „Teilnehmende“ eine neue Liste, gilt die frühere Auswahl nicht mehr, und bei einer langen Liste schlägt das Lab erneut vor; die Recherche zu einer Person, die nicht mehr in der Liste steht, bleibt aus dem Gespräch heraus.

**Was die Agenten brauchen.** Sie verwenden den Anbieter der Vorbereitung und die Werkzeuge „Websuche“ und „Webseite lesen“ von AI Studio, siehe [Werkzeuge einrichten](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#werkzeuge-einrichten). Die „Websuche“ muss eingerichtet und eingeschaltet sein, das Modell muss Werkzeuge verwenden können, und der Anbieter braucht das Mindestvertrauen des Werkzeugs. Sonst nennt der Schritt den Grund, etwa „Das Werkzeug ‚Websuche‘ ist noch nicht eingerichtet. Daher kann das Lab nicht im Web zur Veranstaltung recherchieren. Damit das Lab recherchieren kann, richten Sie das Werkzeug in den Werkzeugeinstellungen ein.“ Ihre Organisation kann die Werkzeuge ausschalten.

**Ihre Zustimmung.** Bevor die Agenten das Web durchsuchen, fragt das Lab Sie einmal, im Dialog „Werkzeuge für die Arbeit im Hintergrund erlauben“. Er nennt die Werkzeuge, wiederholt, was die Agenten erhalten, und sagt, dass Ihre übrigen Angaben, Ihr Material, Ihre Arbeitsstände und Ihre Gespräche nie in eine Suche gelangen. Ohne Ihre Zustimmung startet keine Recherche. Das Lab fragt überall dort, wo eine Suche startet: wenn Sie den Arbeitsstand der „Rahmendaten“ bestätigen, unter „Recherche“, für die gewählten Personen und für eine Geschichte in „Eine andere Lebenswirklichkeit“. Ihre Entscheidung gilt für die Vorbereitung, bis Sie AI Studio beenden. Das Lab fragt nur, wenn Ihre Einstellungen Sie eine Websuche bestätigen ließen; siehe [Werkzeugaufrufe bestätigen](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#werkzeugaufrufe-bestätigen). Ist die Option „Ein Werkzeug für den restlichen Chat bzw. den Assistenten erlauben?“ aus, ob Sie oder Ihre Organisation sie ausgeschaltet haben, kann niemand diese Zustimmung geben, und das Lab kann nicht recherchieren.

**Ein Suchdienst in wenigen Minuten.** Haben Sie noch keinen Suchdienst, ist Tavily der schnellste Weg: In den Einstellungen der „Websuche“ öffnet „Konto erstellen“ die Website des Dienstes, das Konto braucht keine Kreditkarte, und Sie kopieren seinen API-Schlüssel in „Tavily-API-Schlüssel“; siehe [Websuche](https://github.com/MindWorkAI/AI-Studio/wiki/Werkzeuge-im-Chat#websuche). Die 1.000 kostenlosen Anfragen pro Monat reichen für das Lab: Jeder Agent ruft seine Werkzeuge höchstens 15-mal auf, sodass selbst eine vollständige Recherche zur Veranstaltung und zu fünf Teilnehmenden darunter bleibt.

**Was das Gespräch damit macht.** Das Gespräch der „Strategie“ liest die Recherche, zusammen mit ihrem Datum, und es sagt Ihnen, wenn die Recherche veraltet ist oder fehlt. Es liest auch die Recherche zu einzelnen Teilnehmenden, die noch in der Liste stehen, und erfährt, welche davon veraltet oder unvollständig ist. Das Gespräch der „Testsituation“ liest nur die Recherche zu den Personen, die Sie dort für die Simulation wählen, siehe [Simulierte Teilnehmende](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#simulierte-teilnehmende); die übrigen Gespräche lesen die Recherche nicht. Verstehen Sie die Recherche als Ausgangspunkt: Prüfen Sie ihre Quellen, bevor Sie sich darauf verlassen. Wenn Sie die Vorbereitung löschen, löschen Sie auch ihre Recherche.

## Simulierte Teilnehmende

**Erfordert AI Studio v26.12.1 oder neuer.** Im Schritt „Testsituation“ spielt das Lab mit Ihnen kritische Nachfragen und Gegenpositionen durch. Unter „Ihre Angaben“ wählen Sie im Abschnitt „Simulation“ mit „Wen das Lab simuliert“, ob das Lab generische Gegenüber simuliert oder Teilnehmende Ihrer Veranstaltung, die es genauer recherchiert hat:

| Auswahl | Was das Lab tut |
|---|---|
| „Generische Gegenüber, keine konkrete Person“ | Es stellt kritische Fragen, wie sie bei der Veranstaltung fallen könnten, ohne eine bestimmte Person zu simulieren. Eine neue Vorbereitung beginnt mit dieser Auswahl. |
| „Eine Person aus der Recherche“ | Es simuliert eine teilnehmende Person in ihrer Rolle bei der Veranstaltung, auf Grundlage der Recherche zu ihr. |
| „Podiumsdiskussion mit bis zu drei Personen“ | Es simuliert eine Podiumsdiskussion mit bis zu drei Teilnehmenden, jeweils in ihrer Rolle bei der Veranstaltung, und ergänzt eine Moderation, falls niemand von ihnen moderiert. |
| „Pressekonferenz mit bis zu fünf Personen“ | Es simuliert eine Pressekonferenz zu Ihrem Beitrag mit bis zu fünf Teilnehmenden, jeweils in ihrer Rolle bei der Veranstaltung, und ergänzt Fragen der Presse, falls niemand von ihnen welche stellt. |

**Wen Sie wählen können.** Das Lab simuliert nur Teilnehmende, die es im Schritt „Strategie“ genauer recherchiert hat und deren öffentliche Positionen die Recherche belegt, siehe [Recherche im Web](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#recherche-im-web). Bei einer der letzten drei Auswahlen listet der Abschnitt sie auf; klicken Sie ihre Namen an, um sie zu wählen. Bei „Eine Person aus der Recherche“ zählt Ihr letzter Klick; bei einer Podiumsdiskussion oder einer Pressekonferenz wählen Sie bis zu drei oder fünf Personen. Solange Sie niemanden gewählt haben, solange noch niemand simuliert werden kann oder wenn die Veranstaltung nicht öffentlich ist, sagt der Abschnitt das, und das Lab simuliert generische Gegenüber. Eine Änderung Ihrer Auswahl zählt ab Ihrer nächsten Nachricht, wie jede Änderung unter „Ihre Angaben“.

**Wie das Lab sie simuliert.** Die simulierten Personen argumentieren nur mit den Positionen, die ihre Recherche belegt, in eigenen Worten des Labs. Das Lab erfindet keine Zitate und keine privaten Angaben; fragen Sie nach etwas, das ihre Recherche nicht abdeckt, sagt das Lab das außerhalb der Rolle, statt eine Position zu erfinden. Es kennzeichnet jeden Beitrag einer simulierten Person als Simulation und eine Rolle, die keine Recherche abdeckt, etwa die Moderation oder die Presse, als keine reale Person. Der Abschnitt nennt, wen das Lab simuliert, und dass diese Personen nie gesagt haben, was das Lab sie sagen lässt. Ist die Recherche zu einer Person veraltet oder unvollständig, oder führt die Liste sie als vermutlich beteiligt, aber nicht bestätigt, weist das Lab in seiner ersten Nachricht darauf hin.

**Antworten per Stimme.** Bei der Veranstaltung antworten Sie mündlich und haben keine Zeit, Ihre Worte zu feilen. Diktieren Sie Ihre Antworten in der Simulation darum, statt sie zu tippen: So üben Sie, eine Antwort aus dem Stegreif zu formulieren, und das Lab wertet aus, was Sie tatsächlich sagen würden. Mit einem Tastaturkurzbefehl starten und beenden Sie die Aufnahme, während Ihr Cursor in „Ihre Nachricht“ bleibt; fügen Sie den Text dann mit Strg+V oder Cmd+V ein und senden Sie ihn, siehe [[Spracheingabe]]. Ihre Aufnahme geht an den Transkriptionsanbieter von AI Studio, nicht an den Anbieter der Vorbereitung; wählen Sie darum einen, der von Ihrer unveröffentlichten Forschung erfahren darf, etwa einen auf Ihrem eigenen Computer.

**Feedback und Ende.** Mit generischen Gegenübern gibt Ihnen das Lab nach jeder Antwort Feedback. Eine Simulation recherchierter Personen läuft ohne Feedback, bis Sie sie beenden; schreiben Sie „Pause“, um zwischendurch kurzes Feedback zu erhalten. Sobald das Lab geantwortet hat, beendet „Übung beenden und auswerten“ unter „Ihre Nachricht“ die Übung, bei jeder Auswahl, und das Lab wertet sie aus: was schon gelingt, die schwierigsten Fragen mit Ansätzen für Ihre Antworten und wo Sie weiter üben sollten. Sie können auch mit eigenen Worten darum bitten.

**Kontextfenster.** Die Recherche zu den simulierten Personen geht mit jeder Nachricht mit und belegt Platz im Kontextfenster des Modells. Der Abschnitt zeigt, wie viele Token sie etwa umfasst. Kennt AI Studio das Kontextfenster und ist es wahrscheinlich zu klein für den Leitfaden des Labs, Ihr Material und das Gespräch dazu, zeigt der Abschnitt einen Fehler, und das Gespräch sendet nichts, bis Sie weniger Personen oder einen anderen Anbieter wählen. Kennt AI Studio das Kontextfenster nicht, warnt der Abschnitt nur; unter dem Gespräch sehen Sie dann, wie viele Token das Gespräch belegt, die Recherche eingeschlossen, siehe [Das Gespräch](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#das-gespräch).

## Ihre Materialien

**Erfordert AI Studio v26.12.1 oder neuer.** Der letzte Schritt, „Ergebnisse und Materialien“, bietet unter seinem Arbeitsstand fünf Materialien an, unter „Was möchten Sie mitnehmen?“. Jedes Material hat ein eigenes Panel, und es ist immer nur eines offen. Der Kopf eines Panels zeigt, wo das Material steht, etwa „Entwurf“, „Bestätigt“ oder „Veraltet“, und das Info-Symbol neben seinem Namen sagt, was es enthält:

| Material | Was es enthält |
|---|---|
| „Reflexionsmappe“ | Alle Ihre bestätigten Arbeitsstände, Ihr Material, die offenen Fragen und Ihre Überarbeitungen, wörtlich; auf Wunsch mit den Gesprächen als Anhang |
| „Positionsblatt“ | Eine Seite dazu, was Sie vertreten und warum: Ihre zentralen Aussagen, Ihre Begründungen, die Abwägungen zwischen Werten und die Grenzen Ihrer Expertise |
| „Gesprächsleitfaden“ | Der Einstieg, Ihre zentralen Botschaften, Fragen an andere und Formulierungen für Unsicherheit oder Meinungsverschiedenheiten, für einen Vortrag, einen Pitch, eine Anhörung oder ein Podium |
| „Fragen und Antwortansätze“ | Kritische Nachfragen aus der Testsituation, Ihre Ansätze, sie zu beantworten, und die Punkte, auf die Sie keine belastbare Antwort haben |
| „Offene Punkte und nächste Schritte“ | Was Sie vor Ihrem Auftritt noch recherchieren, mit anderen klären oder selbst entscheiden müssen |

- „Alle Materialien parallel erstellen“ über den Panels erstellt alle fünf auf einmal, und das Modell schreibt vier davon gleichzeitig. Hat ein Material schon einen Entwurf, fragt das Lab, bevor es ihn ersetzt.
- „Erstellen“ in einem Panel schreibt einen Entwurf dieses Materials. Die Reflexionsmappe setzt AI Studio wörtlich aus Ihren bestätigten Arbeitsständen zusammen, ohne Modell. Die anderen vier schreibt das Modell der Vorbereitung aus Ihren bestätigten Arbeitsständen, Ihren Angaben, Ihrem Material und dem Gespräch des letzten Schritts; „Stoppen“ beendet das Schreiben.
- Der Entwurf erscheint als Vorschau. Mit „Bearbeiten“ ändern Sie seinen Text, „Vorschau anzeigen“ zeigt ihn wieder an. „Bestätigen“ macht ihn zu der Fassung, die Sie exportieren; „Entwurf verwerfen“ entfernt den Entwurf.
- Ein bestätigtes Material bietet „Exportieren“ an, dessen Menü die Formate aufführt: Word, OpenDocument und LaTeX sowie Markdown und HTML. Alle außer Markdown brauchen Pandoc, siehe [[Pandoc und Dateiformate|Pandoc-und-Dateiformate]]. Word bietet zudem Ihre Word-Vorlagen an, die kein Pandoc brauchen; siehe [[Dokumentvorlagen]]. Mit „KI-generierte Inhalte kennzeichnen?“ in den [[Einstellungen]] endet das Dokument mit dem Hinweis, dass KI es erstellt hat.
- „Bearbeiten“ macht aus einem bestätigten Material wieder einen Entwurf. „Neu erstellen“ schreibt einen neuen Entwurf, der einen früheren Entwurf ersetzt; die bestätigte Fassung bleibt, bis Sie den neuen Entwurf bestätigen.

**Worauf die Materialien aufbauen.** Es zählen nur bestätigte Arbeitsstände, nie Entwürfe. Solange ein Schritt keinen bestätigten Arbeitsstand hat, nennt ihn ein Hinweis über den Materialien: Das Lab schreibt die Materialien trotzdem, lässt die Themen dieses Schritts offen, statt zu raten, und führt den Schritt unter den offenen Punkten auf. Bestätigen Sie einen Arbeitsstand zum ersten Mal oder erneut, oder ziehen Sie ihn zurück, nachdem das Lab ein Material geschrieben hat, sagt das Material, dass sich ein Arbeitsstand geändert hat: Erstellen Sie es neu, oder prüfen Sie, ob es noch passt.

**Persönliche Angaben.** Die Reflexionsmappe lässt Ihre „Persönliche Betroffenheit“ weg, es sei denn, Sie schalten in ihrem Panel „Persönliche Angaben aufnehmen?“ ein, bevor Sie sie erstellen; auch „Alle Materialien parallel erstellen“ folgt diesen Schaltern. Derselbe Schalter entscheidet über Ihre Geschichten aus dem Fenster „Eine andere Lebenswirklichkeit“: Mit ihm enthält die Mappe jede Geschichte mit ihrer Art, ihrer Perspektive und bei einer Zusammenfassung mit Autor*in und Werk; ohne ihn zählt die Mappe nur die Geschichten jeder Art. Ihre Links und was ihre Suche erhalten oder geöffnet hat, enthält sie nie. „Gespräche als Anhang aufnehmen?“ fügt die Gespräche der Schritte an; ohne „Persönliche Angaben aufnehmen?“ lässt es das Gespräch von „Werte und Perspektiven“ weg, das persönliche Angaben enthalten kann. Das Modell, das die anderen vier Materialien schreibt, bekommt Ihre „Persönliche Betroffenheit“ nicht.

Wenn Sie die Vorbereitung löschen, löschen Sie auch ihre Materialien.

## Teilen mit dem Forschungsteam

**Erfordert AI Studio v26.12.1 oder neuer.** Sie können eine Vorbereitung mit dem Forschungsteam des Labs um Lara Wüster (TUM) teilen, damit es das Lab weiterentwickeln kann. Das Teilen ist freiwillig. „Mit dem Forschungsteam teilen“ über der Vorbereitung öffnet den Dialog jederzeit. Das Lab öffnet ihn auch von selbst, sobald Sie den Arbeitsstand von „Ergebnisse und Materialien“ zum ersten Mal bestätigen, und bedankt sich dann zuerst.

**Was die Datei enthält.** Ihre Angaben, Ihre bestätigten Arbeitsstände und die Gespräche aller Schritte, wie Sie sie gesehen haben, außerdem die vier Materialien, die das Modell geschrieben und Sie bestätigt haben. Einige Zeilen beschreiben die Sitzung: die Version von AI Studio, das Datum, wie viele Dokumente, Aufnahmen und Bilder Sie hinzugefügt haben, zu welchen Themen das Lab recherchiert hat, wie viele Personen es genauer recherchiert hat und welche Simulation die Testsituation verwendet hat, mit der Zahl der simulierten Personen, aber ohne ihre Namen. Der Schritt „Werte und Perspektiven“ zählt die Geschichten jeder Art, die Sie im Fenster „Eine andere Lebenswirklichkeit“ gelesen haben. Die Datei enthält nie den Namen der Vorbereitung, Ihr Material oder seine Dateinamen, die Recherche im Web, Entwürfe, die Reflexionsmappe, Termin, Ort und Webseite der Veranstaltung, die Links Ihrer Geschichten und was ihre Suche erhalten oder geöffnet hat, oder die Vorgaben Ihrer Organisation. Ihre „Persönliche Betroffenheit“, Ihre Geschichten und das Gespräch von „Werte und Perspektiven“ bleiben draußen, es sei denn, Sie schalten „Persönliche Angaben aufnehmen?“ ein; dann enthält die Datei jede Geschichte mit ihrer Art, ihrer Perspektive und bei einer Zusammenfassung mit Autor*in und Werk.

**Was AI Studio entfernt.** Bevor Sie teilen, ersetzt AI Studio, was seine Regeln erkennen, durch Platzhalter wie „[Person 1]“ oder „[Link]“: Links, E-Mail-Adressen, Pfade von Dateien und Ordnern, Telefonnummern sowie die Namen und Begriffe, die Sie im Dialog eintragen:

- „Ihr Name“ und „Namen weiterer Personen, einer pro Zeile“: Das Lab schlägt die Namen anderer Teilnehmender vor, die es kennt, aus „Weitere Teilnehmende“, aus der Recherche zu den Teilnehmenden und aus den bestätigten Arbeitsständen. Prüfen Sie sie, und ergänzen Sie Ihren eigenen Namen. Ein Name wird mit seinen Titeln ersetzt, im Genitiv, mit ausgeschriebenen oder weggelassenen Umlauten und so, wie er in Webadressen steht, etwa `anna-mueller`; Vor- und Nachname werden auch einzeln ersetzt, sofern sie mit einem Großbuchstaben beginnen. Ein Teil, den sich mehrere Personen teilen, wird zu „[Person]“.
- „Weitere Begriffe, einer pro Zeile“: alles andere, was auf Sie oder die Veranstaltung hinweist, etwa Ihre Institution, der Name der Veranstaltung oder ein Ort.

Die Regeln können etwas übersehen, etwa einen Namen, den Sie nicht eingetragen haben, eine Beschreibung, die Sie verrät, oder eine ungewöhnlich geschriebene Telefonnummer. Deshalb zeigt „Vorschau erstellen“ das Ergebnis in einem Feld, das Sie bearbeiten können; sobald Sie das Feld verlassen, anonymisiert AI Studio Ihre Änderungen erneut. „Was AI Studio ersetzt hat“ listet jeden Platzhalter mit dem auf, was er ersetzt. Der Dialog speichert nichts, weder die Namen noch die Vorschau.

**Versenden.** „Export erstellen“ speichert die Vorschau als Markdown-Datei, einen reinen Text, den jeder Texteditor öffnet; so erhält das Forschungsteam jede Sitzung im selben Format. „E-Mail an das Forschungsteam vorbereiten“ öffnet Ihr E-Mail-Programm mit der Adresse des Forschungsteams, einem Betreff und einem kurzen Text; hängen Sie dort die Datei an, und senden Sie die E-Mail. Ihr E-Mail-Programm sendet sie von Ihrer eigenen Adresse, sodass das Forschungsteam sieht, wer sie sendet: AI Studio anonymisiert nur den Inhalt der Datei. Die Forschungseinrichtung speichert Ihre pseudonymisierten Daten so, dass kein Zusammenhang mit Ihnen und Ihrer Absenderadresse möglich ist.

## Vorgaben Ihrer Organisation

**Erfordert AI Studio v26.12.1 oder neuer.** Ihre Organisation kann Vorgaben für öffentliche Auftritte festlegen, etwa vor jeder öffentlichen Veranstaltung die Pressestelle zu kontaktieren. Nur Ihre IT-Abteilung legt sie fest, über eine Konfiguration von AI Studio; die Optionen des Labs haben dafür kein Feld. Ohne solche Vorgaben erscheint nichts aus diesem Abschnitt.

- „Vorgaben Ihrer Organisation“ über „Ihre Vorbereitungen“ zeigt sie wortgleich. Der Bereich ist bei jedem Öffnen des Labs aufgeklappt, und Sie können ihn zuklappen.
- Die Gespräche der Schritte kennen sie zur Information: Mit der ersten Nachricht jedes Gesprächs gibt das Lab sie dem Modell, gekennzeichnet als Vorgaben Ihrer Organisation, und das Gespräch weist auf sie hin, wo sie wichtig sind, etwa bei der Strategie. Sie ergänzen die Regeln des Labs: Widersprechen sie ihnen, gelten die Regeln des Labs, und das Gespräch weist auf den Widerspruch hin. Das Gespräch „Passt das Lab zu meiner Aufgabe?“ und die Recherche im Web erhalten sie nicht.
- Das Material „Offene Punkte und nächste Schritte“ endet mit ihnen, wortgleich, in seiner Vorschau und im Export.
- Das Teilen mit dem Forschungsteam lässt sie weg, da sie Ihre Organisation verraten würden.

Ändert Ihre Organisation ihre Vorgaben, zeigt das Lab die neuen sofort, und die Gespräche der Schritte kennen sie ab ihrer nächsten Nachricht.

## Optionen

Das Zahnrad auf der Kachel oder auf der Seite öffnet „Assistent: Optionen für das BeyondFacts Lab“:

- „Wählen Sie ein minimales Vertrauensniveau aus“: Ihre Vorbereitungen enthalten meist unveröffentlichte Forschung, darum akzeptiert das Lab nur Anbieter mit mindestens dem Vertrauensniveau „Mittel“, gleich, was Sie hier wählen. Sie können die Untergrenze anheben, etwa um nur selbst gehostete Modelle zu verwenden; siehe [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]].
- „Vorausgewählter Anbieter“: der Anbieter, mit dem neue Vorbereitungen und das Gespräch „Passt das Lab zu meiner Aufgabe?“ beginnen. Eine Vorbereitung behält den Anbieter, den Sie für sie auswählen, solange sein Vertrauensniveau ausreicht.
- „Experten-Einstellungen anzeigen“: Einstellungen für alle, die das Lab weiterentwickeln, siehe [Geänderte Prompts testen](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-BeyondFacts-Lab#geänderte-prompts-testen). Zur Vorbereitung eines Auftritts brauchen Sie sie nicht. **Erfordert AI Studio v26.12.1 oder neuer.**

Ihre Organisation kann diese Optionen für Sie festlegen.

## Geänderte Prompts testen

**Erfordert AI Studio v26.12.1 oder neuer.** Das Lab folgt Anweisungen an das Modell, seinen Prompts, die mit AI Studio kommen. Wer das Lab weiterentwickelt, etwa das Forschungsteam dahinter, kann geänderte Prompts ohne neue Version von AI Studio ausprobieren:

1. Öffnen Sie die Optionen des Labs und klicken Sie auf „Experten-Einstellungen anzeigen“.
2. Klicken Sie auf „Mitgelieferte Prompts in den Testordner kopieren“. AI Studio kopiert die Prompts Ihrer Version in den Ordner `beyondFactsLab/promptOverrides` seines Datenordners; eine Datei, die schon dort liegt, bleibt unverändert. „Testordner öffnen“ zeigt den Ordner.
3. Ändern Sie eine Datei. `Prompts/core.md` enthält, was alle Schritte gemeinsam haben, `Prompts/steps` eine Datei je Schritt, benannt nach seinem Thema, etwa `goals.md`, `Prompts/onboarding.md` das Gespräch „Passt das Lab zu meiner Aufgabe?“, `Prompts/work-state.md` die Anfrage für einen Arbeitsstand, `Prompts/field-suggestions.md` die Anfrage für die Vorschläge aus dem Material, `Prompts/results` die Anfragen für die vier Materialien, die das Modell schreibt, `Prompts/research` die Anfrage an die Recherche-Agenten mit einer Datei je Thema, in `person.md` die Anfrage für die Recherche zu einzelnen Teilnehmenden mit einer Datei je Stufe und in `participant-selection.md` die Anfrage für den Vorschlag, wen das Lab recherchiert, `Prompts/simulation` in `persona.md` die Regeln für die Simulation recherchierter Teilnehmender und eine Datei je Auswahl, die Personen simuliert, `Prompts/stories` die Anfragen des Fensters „Eine andere Lebenswirklichkeit“, `perspective.md` für den Vorschlag einer Perspektive, `scene.md` für eine fiktive Szene und `literature.md` für die Suche nach einem veröffentlichten Text, `Prompts/snippets` die Anweisung zur Anrede und die zu den Vorgaben Ihrer Organisation, die das Lab nur mitschickt, wenn Ihre Organisation Vorgaben festgelegt hat, und `Knowledge/beyondfacts-paper.md` den Leitfaden.
4. Schalten Sie „Prompts aus dem Testordner verwenden?“ ein.

Ab Ihrer nächsten Nachricht ersetzt eine Datei im Testordner den gleichnamigen Prompt; alle anderen Prompts kommen aus AI Studio. Eine leere Datei ersetzt nichts, und Dateien mit anderen Namen übergeht das Lab; die Markdown-Dateien darunter nennt es in einem weiteren Hinweis, etwa die Kopie eines Prompts, der in einer neueren Version anders heißt. Die Werte der Werte-Sortierung kommen immer aus AI Studio. Solange sich eine Datei vom Prompt unterscheidet, den sie ersetzt, zeigen jeder Schritt und das Gespräch „Passt das Lab zu meiner Aufgabe?“ den Hinweis „Das Lab verwendet derzeit experimentelle Anweisungen aus seinem Testordner.“ Schalten Sie die Option aus, um zu den Prompts von AI Studio zurückzukehren; Ihre Dateien bleiben erhalten.

Platzhalter wie `{{DETAILS}}` wirken nur dort, wo das Lab sie ausfüllt: in `Prompts/core.md`, `Prompts/onboarding.md`, `Prompts/work-state.md`, `Prompts/field-suggestions.md`, `Prompts/research/research.md`, `Prompts/research/person.md`, `Prompts/research/participant-selection.md` und den Dateien in `Prompts/results` und `Prompts/stories`, dieselben wie in den mitgelieferten Prompts. Enthält eine Datei einen Platzhalter, den das Lab dort nicht ausfüllt, sendet das Lab nichts und nennt Datei und Platzhalter.

Ihre Kopien folgen keinen Updates von AI Studio. Um mit den Prompts einer neuen Version zu beginnen, kopieren Sie sie in einen leeren Testordner. Sicherungen von AI Studio schließen den Testordner ein. Ihre Organisation kann die Option ausschalten.

## Wie es weitergeht

- [[Assistenten]]
- [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]]
- [[Werkzeuge im Chat|Werkzeuge-im-Chat]]
- [[Spracheingabe]]