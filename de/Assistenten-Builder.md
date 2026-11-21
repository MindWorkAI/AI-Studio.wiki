English: [[Assistant Builder|Assistant-Builder]]

Mit dem „Assistenten-Builder“ erstellen Sie eigene Assistenten: Sie beschreiben, was der Assistent tun soll, und AI Studio schreibt ihn als Assistenten-Plugin, prüft ihn auf Sicherheitsrisiken und installiert ihn. Ihr Assistent erscheint dann auf der Seite „Assistenten“ wie die eingebauten.

Der Assistenten-Builder ist eine Beta-Funktion. Schalten Sie ihn unter „Einstellungen“ → „App-Einstellungen“ ein: Wählen Sie unter „Sichtbarkeit der Vorschaufunktionen“ die Option „Auch Beta-Funktionen anzeigen: Diese sind fast fertig zur Veröffentlichung; es können jedoch noch Fehler auftreten“ und dann unter „Vorschaufunktionen auswählen“ die Funktion „Assistenten-Builder: Assistenten-Plugins generieren und installieren“.

## Zwei Arten von Assistenten

Unter „Was für eine Art von Assistent soll dies sein?“ wählen Sie:

- „Ein vollständiger Assistent mit eigenem Eingabeformular“: Er fragt die Eingaben über ein Formular ab und baut daraus seinen Prompt, wie die eingebauten Assistenten.
- „Eine Kachel für einen Chat-Schnellstart, die sofort einen vorkonfigurierten Chat öffnet“: eine Kachel ohne Formular. Sie öffnet einen neuen Chat mit dem Anbieter, dem Profil, der Chat-Vorlage, den Datenquellen und den Werkzeugen Ihrer Wahl, in einem Arbeitsbereich Ihrer Wahl oder als selbstlöschenden Chat.

## Schritt 1: Den Assistenten beschreiben

1. Öffnen Sie „Assistenten“ → „Assistenten-Builder“.
2. Beschreiben Sie unter „Beschreiben Sie Ihren Assistenten“ mit eigenen Worten die Aufgabe, die Eingaben und das Ergebnis, zum Beispiel: „Ich brauche einen Assistenten, der aus Besprechungsnotizen klare Aufgaben mit Verantwortlichen und Fristen macht.“
3. Optional: Legen Sie unter „Erweiterte Optionen“ den Namen, die Kategorie, typische Eingaben, das erwartete Ergebnis, die Art der Felder, die Ausgabesprache, die Nutzung von Profilen, zusätzliche Regeln und einen Beispiel-Prompt fest. Was Sie offenlassen, entscheidet das Modell.
4. Wählen Sie einen Anbieter und klicken Sie auf „Entwurf für Assistenten erstellen“. Nutzen Sie dafür ein leistungsfähiges Modell.

Die Kategorie entscheidet, unter welcher Überschrift die Seite „Assistenten“ Ihren Assistenten zeigt. Wählen Sie unter „Kategorie (optional)“ eine der Kategorien von AI Studio oder „Sonstiges“ für eine eigene Kategorie, die Sie unter „Benutzerdefinierte Assistentenkategorie“ benennen. Mit „Das Modell entscheiden lassen“ wählt das Modell die passende Kategorie. Der Entwurf nennt die Kategorie, Sie können sie dort also noch ändern. Kategorien, die Ihre Organisation deaktiviert hat, stehen nicht zur Wahl. **Erfordert AI Studio v26.11.2 oder neuer;** ältere Versionen zeigen jeden Assistenten des Builders unter „Installierte Assistenten“.

## Schritt 2: Den Entwurf prüfen

AI Studio schreibt zuerst einen lesbaren Entwurf des Assistenten: seinen Namen, seine Eingaben, sein Ergebnis, seine Prompt-Strategie, seine Werkzeuge und Hinweise zur Sicherheit. Er öffnet sich im Dialog „Assistentenentwurf“:

- „Vorschau“ zeigt den Entwurf, „Bearbeiten“ lässt Sie ihn ändern.
- „Diesen Entwurf verwenden“ übernimmt ihn.

Unter „Zusätzliche Änderungen (optional)“ können Sie weitere Wünsche ergänzen. Klicken Sie dann auf „Assistenten generieren“. „Beschreibung ändern“ führt zurück zu Schritt 1.

## Schritt 3: Prüfen, installieren und öffnen

Ein Fortschrittsbalken führt Sie durch fünf Schritte:

1. „Plugin validieren“: AI Studio prüft, ob das erzeugte Plugin funktioniert.
2. „Assistenten installieren“: AI Studio installiert das Plugin.
3. „Sicherheitsaudit“: Ein KI-Modell prüft das Plugin auf Risiken, etwa versteckte Anweisungen, abfließende Daten oder Werkzeuge, die nicht zu seinem Zweck passen. Das Ergebnis ist „Sicher“, „Bedenklich“ oder „Gefährlich“.
4. „Assistenten aktivieren“: schaltet den Assistenten ein. Standardmäßig aktiviert AI Studio keinen Assistenten, der als „Gefährlich“ eingestuft ist.
5. „Assistenten öffnen“: öffnet Ihren neuen Assistenten oder den Chat einer Schnellstart-Kachel.

Nicht zufrieden? „Entwurf bearbeiten“ führt zurück zum Entwurf, und „Assistenten neu erstellen“ erzeugt das Plugin erneut. Die neue Fassung ersetzt die installierte.

## Ihren Assistenten später ändern

- Auf der Seite Ihres Assistenten können Sie mit „Assistenten überarbeiten“ beschreiben, was sich ändern soll. AI Studio überarbeitet das Plugin, und es bleibt derselbe Assistent.
- Auf der Seite „Plugins“ können Sie das Plugin bearbeiten, überarbeiten, ausschalten oder löschen; siehe [[Plugins verwalten|Plugins-verwalten]].

Jede Änderung am Plugin braucht ein neues Sicherheitsaudit.

## Einstellungen zur Sicherheit

Die Einstellungen des Sicherheitsaudits stehen unter „Einstellungen“ → „KI-Aufgabe: Sicherheitsprüfung für externe Assistenten“, vor v26.11.2 „Agent: Sicherheitsaudit für externe Assistenten“:

- „Vor dem Aktivieren externer Assistenten ein Sicherheitsaudit verlangen?“: standardmäßig an.
- „Vorausgewählter Anbieter“: das Modell, das die Audits durchführt. Standardmäßig der Anbieter, der für die ganze App vorausgewählt ist.
- „Minimale erforderliche Audit-Stufe“: standardmäßig „Bedenklich“.
- „Aktivierung unterhalb der Mindest-Audit-Stufe blockieren?“: standardmäßig an.
- „Neue oder aktualisierte Plugins automatisch im Hintergrund prüfen?“: standardmäßig aus. Das braucht ein Modell, siehe [Die Sicherheitsprüfung von Assistenten-Plugins](https://github.com/MindWorkAI/AI-Studio/wiki/Plugins-verwalten#die-sicherheitsprüfung-von-assistenten-plugins).

Diese Einstellungen gelten auch für Assistenten-Plugins aus anderen Quellen. Ihre Organisation kann sie für Sie festlegen.

## Optionen

In „Assistent: Standardwerte für den Assistenten-Builder“ legen Sie den Anbieter und die Ausgabesprache fest, mit denen der Builder beginnt.

## Wie es weitergeht

- [[Assistenten]]
