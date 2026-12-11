English: [[Assistant Model Comparison|Assistant-Model-Comparison]]

**Erfordert AI Studio v26.12.1 oder neuer.** Der Assistent „Modellvergleich“ vergleicht zwei Modelle blind: Sie beurteilen, was sie schreiben, ohne zu wissen, welches Modell es geschrieben hat. Öffnen Sie „Assistenten“ → „Modellvergleich“ und wählen Sie, was Sie herausfinden möchten:

- „Antwortvarianz“: Beide Modelle beantworten dieselbe Anfrage, einmal oder viele Male hintereinander. Sie erfahren, welches Modell besser antwortet und wie stark seine Antworten schwanken.
- „Alltagsaufgaben“: Sie bearbeiten eine eigene Aufgabe mit einem Modell und danach mit dem anderen. Sie erfahren, welches Modell Ihnen bei Ihrer täglichen Arbeit mehr hilft.

„Modus wechseln“ oben im Assistenten führt zurück zu dieser Wahl. Schon die Wahl selbst zeigt oben „Ergebnisse aller Vergleiche“ und das Zahnrad der Optionen.

## Antwortvarianz

### Voreinstellungen

Im Modus „Antwortvarianz“ arbeiten Sie immer in einer Voreinstellung. Sie behält die Modelle, den Richter mit Ihren Erwartungen, Ihre Anfrage, das Material und die Anzahl der Durchläufe, damit Sie denselben Vergleich später wiederholen können, etwa sobald ein neues Modell verfügbar ist. AI Studio speichert Ihre Änderungen von selbst. Wenn Sie diesen Modus zum ersten Mal öffnen, legt AI Studio eine Voreinstellung für Sie an.

- Die Liste oben wechselt zwischen Ihren Voreinstellungen, und „Voreinstellung hinzufügen“ legt eine weitere an.
- Unter „Name der Voreinstellung“ benennen Sie die gewählte Voreinstellung um. Ein Name hat 6 bis 60 Zeichen, und keine zwei Voreinstellungen teilen sich einen.
- „Diese Voreinstellung löschen“ entfernt die gewählte Voreinstellung.

### Einen Vergleich durchführen

1. Wählen Sie unter „Modelle“ je ein Modell für „Erstes Modell“ und „Zweites Modell“. Sie können auch zweimal dasselbe Modell wählen, um zu sehen, wie stark seine Antworten schwanken. Ist „Vertrauensniveau des Anbieters anzeigen?“ eingeschaltet, öffnet das Schild neben jedem Modell die „Vertrauenskarte“ seines Anbieters.
2. Wählen Sie die „Anzahl der Durchläufe“. Jeder Durchlauf schickt Ihre Anfrage erneut an beide Modelle; mehr Durchläufe zeigen also, wie beständig sie antworten.
3. Geben Sie unter „Ihre Anfrage“ „Ihre Frage oder Aufgabe“ ein. Unter „Material (optional)“ ergänzen Sie einen Text, mit dem beide Modelle arbeiten, etwa ein Dokument zum Zusammenfassen; „Material aus einer Datei laden“ liest ihn aus einer Datei.
4. Optional: Öffnen Sie „Richter (optional)“, schalten Sie „Einen Richter fragen?“ ein und wählen Sie ein „Richtermodell“. Ein drittes Modell vergleicht dann beide Antworten jedes Durchlaufs. Unter „Ihre Erwartungen, Werte und Ziele“ beschreiben Sie, was für Sie eine gute Antwort ist; siehe [Ihre Erwartungen an den Richter](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Modellvergleich#ihre-erwartungen-an-den-richter).
5. Klicken Sie auf „Vergleichen“.

Beide Modelle erhalten Ihre Anfrage und das Material und sonst nichts: keine Werkzeuge, keine Datenquellen, keine Postfächer und keine Webseiten. Um zu vergleichen, wie gut Ihnen zwei Modelle damit helfen, nutzen Sie den Modus „Alltagsaufgaben“.

Jeder Durchlauf zeigt beide Antworten nebeneinander als „Antwort A“ und „Antwort B“, in zufälliger Reihenfolge. Darunter wählen Sie unter „Welche Antwort ist besser?“ „Antwort A ist besser“ unter der ersten Spalte, „Antwort B ist besser“ unter der zweiten oder „Beide sind gleich gut“ dazwischen. „Diesen Durchlauf überspringen“ und „Verbleibende Stimmen überspringen“ machen ohne Ihre Stimme weiter; sie erscheinen nur, wenn der Vergleich mehr als einen Durchlauf hat. In einem schmalen Fenster stehen die Antworten untereinander, jede gefolgt von ihrem Button.

Sobald alle Durchläufe fertig sind, zeigt AI Studio, welches Modell welche Antwort geschrieben hat: Ihre Stimmen, die Urteile des Richters und jeden Durchlauf mit beiden Antworten und ihren Zeiten. Der Richter erfährt nie, welches Modell welche Antwort geschrieben hat, und seine Urteile sehen Sie erst am Ende, damit sie Ihre Stimmen nicht beeinflussen.

## Alltagsaufgaben

Ein Benchmark kann Ihnen nicht sagen, welches Modell Ihnen bei Ihrer eigenen Arbeit am besten hilft. Im Modus „Alltagsaufgaben“ bearbeiten Sie echte Aufgaben mit beiden Modellen, mit Rückfragen, Werkzeugen und Datenquellen, und entscheiden, welcher Chat Ihnen mehr geholfen hat. Eine Vergleichsreihe sammelt diese Aufgaben über Tage oder Wochen, bis Sie das Ergebnis sehen möchten.

### Eine Vergleichsreihe beginnen

1. Klicken Sie auf „Neue Vergleichsreihe“.
2. Geben Sie unter „Name der Vergleichsreihe“ einen Namen ein, den keine andere Vergleichsreihe hat, und wählen Sie zwei unterschiedliche Modelle für „Erstes Modell“ und „Zweites Modell“. Wie im Modus „Antwortvarianz“ öffnet das Schild neben jedem Modell die „Vertrauenskarte“ seines Anbieters.
3. Optional: Öffnen Sie „Richter (optional)“, schalten Sie „Einen Richter fragen?“ ein und wählen Sie ein „Richtermodell“. Nach Ihrer eigenen Entscheidung liest es beide Chats einer Aufgabe und gibt sein eigenes Urteil ab. Unter „Ihre Erwartungen, Werte und Ziele“ beschreiben Sie, was für Sie eine gute Antwort ist; siehe [Ihre Erwartungen an den Richter](https://github.com/MindWorkAI/AI-Studio/wiki/Assistent-Modellvergleich#ihre-erwartungen-an-den-richter).
4. Wählen Sie unter „Profil, Werkzeuge und Datenquellen“ ein Profil, die Werkzeuge und, wenn Sie Datenquellen nutzen, die Datenquellen. Beide Modelle arbeiten mit derselben Auswahl, daher bietet AI Studio nur an, was beide verwenden dürfen: Das Modell mit dem geringeren Vertrauensniveau entscheidet, und die Werkzeugauswahl führt die übrigen Werkzeuge mit Begründung auf.
5. Klicken Sie auf „Vergleichsreihe erstellen“.

Können beide Modelle die Datenquellen selbst durchsuchen, tun sie das, sobald eine Frage es verlangt („Semantische Suche“). Andernfalls durchsucht AI Studio die Datenquellen bei jeder Nachricht, für beide Modelle gleich. So erhält keines der Modelle Textstellen, nach denen das andere selbst suchen muss.

### Eine Vergleichsreihe aus einer bestehenden beginnen

„Neue Vergleichsreihe mit diesen Einstellungen starten“, neben einer Vergleichsreihe in der Liste oder oben in einer geöffneten Vergleichsreihe, öffnet denselben Dialog mit den Modellen, dem Richter samt Ihren Erwartungen, dem Profil, den Werkzeugen und den Datenquellen dieser Vergleichsreihe. Ihr Name erhält eine Nummer, etwa Wochenberichte (2), da jede Vergleichsreihe einen eigenen Namen braucht. Ändern Sie, was Sie möchten, etwa ein Modell gegen ein neues, und klicken Sie auf „Vergleichsreihe erstellen“. Die Aufgaben bleiben in ihrer Vergleichsreihe. Was nicht mehr verfügbar ist, etwa ein gelöschtes Profil oder ein Anbieter, der inzwischen ein anderes Modell verwendet, fällt weg, und der Dialog nennt es Ihnen.

### Eine Vergleichsreihe umbenennen

„Vergleichsreihe umbenennen“, neben einer Vergleichsreihe in der Liste oder neben dem Namen einer geöffneten Vergleichsreihe, gibt der Vergleichsreihe einen neuen Namen. Wie bei einer neuen Vergleichsreihe darf keine andere Vergleichsreihe ihn tragen.

### Eine Aufgabe bearbeiten

Der Bereich „So läuft eine Aufgabe ab“ oben in einer Vergleichsreihe fasst diese Schritte zusammen. Er bleibt geöffnet, bis Sie Ihre erste Aufgabe entschieden haben.

„Einstellungen dieser Vergleichsreihe“ zeigt das Profil, die Werkzeuge und die Datenquellen der Vergleichsreihe, und ob die Modelle die Datenquellen selbst durchsuchen („Semantische Suche“) oder AI Studio sie bei jeder Nachricht durchsucht („klassisches RAG“). Während Sie eine Aufgabe bearbeiten, bleibt diese Zeile zusammen mit der Überschrift der Aufgabe, die den aktuellen Chat nennt, etwa „Aufgabe 1: Chat 2“, und „Aufgabe verwerfen“ oben auf der Seite stehen, auch wenn Sie durch einen langen Chat scrollen. Denken Sie bei Ihrer Entscheidung daran: Zitiert eine Antwort Quellen, die sie nicht braucht, kann das klassische RAG sie eingebracht haben statt des Modells.

1. Öffnen Sie die Vergleichsreihe und klicken Sie auf „Aufgabe starten“. AI Studio wählt zufällig, mit welchem Modell Sie zuerst arbeiten.
2. Bearbeiten Sie Ihre Aufgabe wie in einem Chat: Stellen Sie Rückfragen, hängen Sie Dateien an und lassen Sie das Modell seine Werkzeuge nutzen. Bilder können Sie nur anhängen, wenn beide Modelle sie lesen können.
3. Klicken Sie auf „Ich bin mit diesem Modell fertig“. Das andere Modell erhält sofort Ihre erste Nachricht samt Dateien, und Sie bearbeiten dieselbe Aufgabe mit ihm.
4. Klicken Sie erneut auf „Ich bin mit diesem Modell fertig“. Beide Chats erscheinen nebeneinander als „Chat 1“ und „Chat 2“, in einem schmalen Fenster untereinander. Wählen Sie „Chat 1 war hilfreicher“ unter dem ersten Chat, „Chat 2 war hilfreicher“ unter dem zweiten oder „Beide haben gleich gut geholfen“ dazwischen.
5. Hat die Vergleichsreihe einen Richter, liest er jetzt beide Chats. Hat er kein brauchbares Urteil abgegeben oder haben Sie die Vergleichsreihe verlassen, bevor er fertig war, fragt „Richter fragen“ ihn erneut.

Der Chat einer Aufgabe zeigt nicht, wie viel des Kontextfensters des Modells er belegt, denn das würde die Modelle unterscheidbar machen. Füllt das Gespräch das Fenster, schaltet sich das Eingabefeld aus, und darunter steht: „Dieses Gespräch füllt das Kontextfenster des Modells. Beenden Sie diesen Chat mit „Ich bin mit diesem Modell fertig“, und testen Sie den Rest in einer neuen Aufgabe.“ Eine Nachricht, die zusammen mit dem Gespräch nicht mehr hineinpasst, wird nicht gesendet; kürzen Sie sie, oder entfernen Sie einige ihrer Dateien.

Wählen Sie danach „Weitere Aufgabe testen“ oder „Ergebnis anzeigen“. Sie können auch aufhören und an einem anderen Tag weitermachen: „Zurück zu allen Vergleichsreihen“ führt zur Liste Ihrer Vergleichsreihen, und „Öffnen“ bringt Sie dorthin zurück, wo Sie aufgehört haben. „Aufgabe verwerfen“ entfernt eine Aufgabe mit beiden Chats, und sie zählt nicht zum Ergebnis.

Wird der Anbieter eines der beiden Modelle gelöscht oder verwendet er ein anderes Modell als zu Beginn der Vergleichsreihe, können Sie in dieser Vergleichsreihe keine weitere Aufgabe beginnen. Beginnen Sie stattdessen eine neue Vergleichsreihe mit ihren Einstellungen und wählen Sie das Modell neu.

### Das Ergebnis

„Ergebnis anzeigen“ verrät Ihnen, welches Modell in welchem Chat geantwortet hat, und zeigt:

- wie oft jedes Modell gewonnen hat, als Diagramm und als Tabelle, und ob eines davon schon eindeutig besser ist;
- wie oft das Modell im ersten Chat gewonnen hat und wie oft das im zweiten: Im zweiten Chat kennen Sie die Aufgabe besser, was diesem Modell helfen kann;
- wie oft der Richter dasselbe gewählt hat wie Sie;
- „Ihr Aufwand je Modell“: wie viele Nachrichten Sie im Durchschnitt geschrieben haben und wie lange Sie mit ihm gearbeitet haben, jeweils als Diagramm und zusammen in einer Tabelle. Für die Zeit nimmt AI Studio den Median, damit ein über Nacht offener Chat sie nicht verzerrt.

Sobald Sie das Ergebnis gesehen haben, vergleichen Sie nicht mehr blind. Aufgaben, die Sie danach entscheiden, zeigt das Ergebnis getrennt an, und sie zählen weder für das Ergebnis der Vergleichsreihe noch für die Ergebnisse aller Vergleiche. Deshalb fragt „Weitere Aufgabe testen“ Sie jedes Mal, ob Sie in dieser Vergleichsreihe trotzdem weitermachen möchten. Um wieder blind zu vergleichen, beginnen Sie eine neue Vergleichsreihe mit den Einstellungen dieser Reihe. „Ergebnis ausblenden“ blendet das Ergebnis wieder aus.

## Ihre Erwartungen an den Richter

Was eine gute Antwort ist, entscheiden Sie, nicht eine KI. Ohne Ihre Vorgaben urteilt ein Richter nach dem, was er im Training gelernt hat: nach den Werten, Vorlieben und dem Bias derer, die ihn trainiert haben, etwa eines Anbieters in den USA oder in China. Ist eine lange, ausführliche Antwort besser als eine kurze? Soll eine Antwort ihre Quellen nennen? Das können nur Sie sagen. Beschreiben Sie dem Richter deshalb in beiden Modi unter „Ihre Erwartungen, Werte und Ziele“, was Sie erwarten, was Ihnen wichtig ist und was Sie erreichen möchten, etwa: Ich bevorzuge kurze Antworten, die auf den Punkt kommen. Der Richter legt Ihre Beschreibung an jeden Durchlauf und jede Aufgabe gleich an, vor allen eigenen Vorlieben.

Lassen Sie „Beschreiben Sie dem Richter Ihre Erwartungen, Werte und Ziele“ leer, warnt Sie AI Studio, dass der Richter dann nach seinen eigenen Maßstäben urteilt. Um trotzdem zu vergleichen, schalten Sie „Ich bestätige, dass ich das oben Genannte gelesen und verstanden habe“ ein; der Schalter zeigt dann „Ja, eine KI darf für mich entscheiden, was gut und richtig ist“. Ohne eines von beiden beginnen weder „Vergleichen“ noch „Vergleichsreihe erstellen“, und AI Studio öffnet „Richter (optional)“ für Sie.

Eine Voreinstellung behält Ihre Beschreibung zusammen mit dem Richter. Eine Vergleichsreihe legt sie wie ihre Modelle fest, damit alle Urteile einer Vergleichsreihe denselben Maßstäben folgen, und „Neue Vergleichsreihe mit diesen Einstellungen starten“ übernimmt sie. Ihre Bestätigung gilt nur, bis Sie AI Studio schließen, und jede neue Vergleichsreihe fragt erneut danach.

## Ergebnisse aller Vergleiche

„Ergebnisse aller Vergleiche“ oben in der Moduswahl und in beiden Modi zeigt, was all Ihre Vergleiche über die Modelle sagen. Wählen Sie, ob „Alle Ergebnisse“ zählen oder nur „Antwortvarianz“ oder „Alltagsaufgaben“. Eine Vergleichsreihe zählt erst, wenn Sie ihr Ergebnis gesehen haben, und nur mit den Aufgaben, die Sie davor entschieden haben.

- „Ihre Stimmen“: wie oft jedes Modell nach Ihren Stimmen gewonnen hat. Unter „Einschätzung“ ist ein Modell „Eindeutig besser“, „Eindeutig schlechter“ oder „Noch nicht eindeutig“. Bei wenigen Vergleichen spielt der Zufall eine große Rolle, daher gilt ein Modell erst dann als eindeutig besser, wenn die Spanne unter „Wahrscheinlicher Bereich“ für seinen „Anteil der Siege“ ganz über der Hälfte liegt.
- „Paare“: wie zwei Modelle gegeneinander abgeschnitten haben, nach Ihren Stimmen und nach den Urteilen der Richter, als Diagramm und als Tabelle.
- „Richter“: wie oft jeder Richter dasselbe gewählt hat wie Sie und wie die Richter die Modelle reihen.
- „Geschwindigkeit“: wie lange jedes Modell bis zum ersten Token und bis zur vollständigen Antwort gebraucht hat. Das misst nur der Modus „Antwortvarianz“.

Unten im Dialog löschen Sie, was Sie zählen lassen. AI Studio fragt vorher nach:

- „Alle Ergebnisse“: „Alle Ergebnisse und Vergleichsreihen löschen“ löscht die gespeicherten Ergebnisse des Modus „Antwortvarianz“ und alle Ihre Vergleichsreihen samt Chats, auch die, deren Ergebnis Sie noch nicht gesehen haben. So beginnen Sie von vorn.
- „Antwortvarianz“: „Ergebnisse der „Antwortvarianz“ löschen“ löscht nur die gespeicherten Ergebnisse dieses Modus.
- „Alltagsaufgaben“: „Alle Vergleichsreihen löschen“ löscht alle Ihre Vergleichsreihen samt Chats, auch die, deren Ergebnis Sie noch nicht gesehen haben, denn die Ergebnisse dieses Modus stammen aus den Vergleichsreihen selbst.

Ihre Voreinstellungen bleiben in jedem Fall. Eine einzelne Vergleichsreihe löschen Sie in der Liste Ihrer Vergleichsreihen.

## Optionen

Das Zahnrad oben in der Moduswahl und in beiden Modi öffnet „Assistent: Optionen für den Modellvergleich“. Die Optionen gelten, solange „Optionen für den Modellvergleich vorauswählen?“ eingeschaltet ist:

- „Wählen Sie ein minimales Vertrauensniveau aus“: das Vertrauensniveau, das jedes verglichene Modell und jeder Richter braucht.
- „Vorausgewähltes Modell“: Jede neue Voreinstellung und jede neue Vergleichsreihe beginnt mit diesem Modell als erstem Modell, etwa mit dem Modell, mit dem Sie täglich arbeiten und gegen das Sie neue Modelle testen möchten. „Kein Modell vorausgewählt“ überlässt die Wahl Ihnen, und „App-Standard verwenden“ nimmt den Anbieter, der für die ganze App vorausgewählt ist.
- „Vorausgewähltes Richtermodell“: dasselbe für den Richter. Ein vorausgewähltes Richtermodell schaltet den Richter auch ein; ohne eines bleibt der Richter aus, bis Sie ihn einschalten.
- „Vorausgewählte Voreinstellung“: Der Modus „Antwortvarianz“ öffnet sich mit dieser Voreinstellung.

## Was AI Studio speichert

AI Studio speichert Ihre Voreinstellungen, die Ergebnisse des Modus „Antwortvarianz“ und Ihre Vergleichsreihen mit ihren Chats. Diese Ergebnisse behalten nur einen kurzen Anfang Ihrer Frage, nicht die Antworten. All das ist Teil Ihrer Datensicherungen; siehe [[Sicherung und Wiederherstellung|Sicherung-und-Wiederherstellung]].

## Tipps

- Vergleichen Sie die Modelle an mehreren verschiedenen Anfragen und Aufgaben: Viele Durchläufe derselben Anfrage sagen viel über diese Anfrage, aber wenig über andere.
- Beide Modelle einer Vergleichsreihe erhalten dieselbe Anweisung, sich nicht zu nennen, und AI Studio lässt den Anbieter in seinen Meldungen weg. Meldet ein Anbieter einen Fehler in eigenen Worten, kann dieser Text ihn trotzdem nennen.
- Wählen Sie ein Richtermodell, das lange Texte liest, da es beide Chats einer Aufgabe auf einmal liest.

## Wie es weitergeht

- [[Assistenten]]
- [[Anbieter und Modelle|Anbieter-und-Modelle]]
- [[Sicherung und Wiederherstellung|Sicherung-und-Wiederherstellung]]