English: [[First Steps|First-Steps]]

Diese Seite führt Sie von der frischen Installation zur ersten Antwort eines KI-Modells. Sie haben AI Studio noch nicht installiert? Dann beginnen Sie mit [[AI Studio installieren|AI-Studio-installieren]].

## 1. Zugang zu einem KI-Modell besorgen

AI Studio bringt kein eigenes KI-Modell mit. Sie verbinden die App mit einem Anbieter, der die Modelle betreibt, ähnlich wie Sie ein E-Mail-Programm mit Ihrem Postfach verbinden. Sie haben drei Möglichkeiten:

- **Ein Cloud-Anbieter** wie OpenAI, Anthropic, Google oder Mistral. Sie legen beim Anbieter ein Konto an, laden ein kleines Guthaben auf und erstellen dort einen API-Schlüssel: einen langen, geheimen Text, mit dem AI Studio Ihr Konto nutzt. Der Anbieter rechnet ab, was Sie verbrauchen.
- **Der KI-Dienst einer Forschungseinrichtung** wie Helmholtz Blablador oder GWDG SAIA, wenn Ihre Einrichtung Ihnen Zugang gibt.
- **Ein Modell auf Ihrem eigenen Computer oder Server**, zum Beispiel mit ollama oder LM Studio. Ihre Texte bleiben dann auf Ihrem Computer, Sie brauchen aber einen schnellen Rechner, am besten mit einer starken Grafikkarte.

Behandeln Sie einen API-Schlüssel wie ein Passwort: Wer ihn hat, kann den Anbieter auf Ihre Kosten nutzen. Bewahren Sie ihn in einem Passwortmanager auf und geben Sie ihn nicht weiter.

Betreut Ihre Organisation AI Studio für Sie? Dann hat Ihre IT-Abteilung womöglich schon Anbieter eingerichtet, und Sie können direkt mit Schritt 3 weitermachen.

## 2. Den Anbieter hinzufügen

1. Öffnen Sie in der Navigationsleiste links **Einstellungen** und klappen Sie **Anbieter für LLMs konfigurieren** auf.
2. Klicken Sie auf **Anbieter hinzufügen**.
3. Wählen Sie unter **Anbieter** Ihren Anbieter. Sie haben noch kein Konto? **Konto erstellen** öffnet die Anmeldeseite des Anbieters.
4. Fügen Sie Ihren Schlüssel in **API-Schlüssel** ein.
5. Klicken Sie auf **Modelle laden** und wählen Sie ein **Modell**. Kann AI Studio die Modelle eines Anbieters nicht abrufen, tippen Sie den Namen des Modells stattdessen ein.
6. Geben Sie unter **Instanzname** einen Namen Ihrer Wahl für diese Kombination aus Anbieter und Modell ein, etwa „Arbeit“ oder „Schnelles Modell“.
7. Klicken Sie auf **Hinzufügen**.

**Ein Modell auf Ihrem eigenen Computer:** Wählen Sie in Schritt 3 **Selbst gehostet**. Wählen Sie dann unter **Host** das Programm, das Ihr Modell betreibt, etwa ollama, und geben Sie unter **Hostname** seine Adresse ein, zum Beispiel `http://localhost:11434` für ollama. Die meisten lokalen Programme brauchen keinen API-Schlüssel.

AI Studio legt Ihre API-Schlüssel im Anmeldedaten-Speicher Ihres Betriebssystems ab, nicht in eigenen Dateien. Je nach System fragt es dabei nach Ihrem Passwort.

Sie können beliebig viele Anbieter hinzufügen, zum Beispiel ein schnelles Modell für alltägliche Fragen und ein stärkeres für schwierige Aufgaben.

## 3. Den ersten Chat beginnen

1. Öffnen Sie **Chat**.
2. Wählen Sie unter **Anbieter** Ihren Anbieter, falls AI Studio ihn nicht schon ausgewählt hat.
3. Tippen Sie Ihre Frage in das Eingabefeld und drücken Sie die Eingabetaste. Für eine neue Zeile drücken Sie stattdessen Umschalt+Eingabe.

Die Antwort erscheint, während das Modell sie schreibt. Um sie vorzeitig zu beenden, klicken Sie auf **Generierung stoppen**.

## 4. Einen Assistenten ausprobieren

Assistenten erledigen häufige Aufgaben, ohne dass Sie einen Prompt schreiben; siehe [[Assistenten]]. Öffnen Sie **Assistenten** und wählen Sie zum Beispiel **Übersetzung**:

1. Fügen Sie einen Text in **Ihre Eingabe** ein.
2. Wählen Sie die **Zielsprache**.
3. Wählen Sie einen Anbieter und klicken Sie auf **Übersetzen**.

## 5. AI Studio nach Ihren Wünschen einstellen

Unter **Einstellungen** → **App-Einstellungen** finden Sie unter anderem:

- **Sprachverhalten** und **Sprache**: Standardmäßig nutzt AI Studio die Sprache Ihres Betriebssystems. Sie können die Sprache auch selbst wählen.
- **Farbschema**: hell, dunkel oder passend zu Ihrem Betriebssystem.
- **Nach Updates suchen**: wie oft AI Studio nach einer neuen Version sucht.

Unter **Einstellungen** → **Vertrauen in die Anbieter** können Sie sich anzeigen lassen, wie sehr Sie jedem Anbieter vertrauen, und für heikle Aufgaben eine Mindeststufe verlangen.

## Wie es weitergeht

- [[Was AI Studio bietet|Was-AI-Studio-bietet]]: ein Überblick über den Chat, die Assistenten und alles Weitere.
- [[Anbieter und Modelle|Anbieter-und-Modelle]]: alles zum Einrichten von Anbietern.
- [[Vertrauen in Anbieter|Vertrauen-in-Anbieter]]: wie sehr Sie jedem Anbieter vertrauen.
- [[Den Chat nutzen|Den-Chat-nutzen]]: alles über den Chat.
