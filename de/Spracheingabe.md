English: [[Voice Input|Voice-Input]]

Statt zu tippen, können Sie diktieren: AI Studio nimmt Ihre Stimme auf, lässt sie transkribieren und legt den Text in Ihre Zwischenablage. Sie fügen ihn dann ein, wo Sie ihn brauchen, im Chat, in einem Assistenten oder in jedem anderen Programm. AI Studio kann auch Audio- und Videodateien transkribieren, die Sie anhängen.

## Was Sie brauchen

Einen **Anbieter für Transkriptionen**, der Sprache in Text verwandelt:

1. Fügen Sie unter **Einstellungen** → **Anbieter für Transkriptionen konfigurieren** mit **Anbieter für Transkriptionen hinzufügen** einen hinzu. Er kann in der Cloud oder auf Ihrem eigenen Computer laufen; siehe [[Anbieter und Modelle|Anbieter-und-Modelle]].
2. Wählen Sie ihn unter **Einstellungen** → **App-Einstellungen** → **Wählen Sie einen Transkriptionsanbieter aus**.

Sobald ein Anbieter für Transkriptionen gewählt ist, erscheint unten in der Navigationsleiste ein Mikrofon.

## Diktieren

1. Klicken Sie auf das Mikrofon, **Beginnen Sie mit der Aufnahme Ihrer Stimme für eine Transkription**. Ein kurzer Ton zeigt an, dass die Aufnahme läuft, und das Mikrofon wird zu einem roten Stopp-Knopf.
2. Sprechen Sie.
3. Klicken Sie auf den Stopp-Knopf, **Aufnahme beenden und Transkription starten**. Ein zweiter Ton folgt.
4. AI Studio sendet die Aufnahme an Ihren Anbieter für Transkriptionen. Ist der Text fertig, ertönt ein dritter Ton, und AI Studio kopiert den Text in Ihre Zwischenablage.
5. Fügen Sie den Text ein, zum Beispiel mit Strg+V oder Cmd+V.

AI Studio löscht die Aufnahme, sobald die Transkription fertig ist.

Unter macOS fragt das System einmal nach dem Zugriff auf Ihr Mikrofon. Erlauben Sie ihn, sonst kann AI Studio nicht aufnehmen.

## Ein Tastaturkurzbefehl

Mit einem Tastaturkurzbefehl starten und beenden Sie die Aufnahme von überall, auch wenn AI Studio nicht im Vordergrund ist:

1. Öffnen Sie **Einstellungen** → **App-Einstellungen** → **Tastaturkurzbefehl für Sprachaufnahme** und klicken Sie auf **Tastaturkurzbefehl ändern**.
2. Drücken Sie die gewünschte Tastenkombination. Sie muss Strg oder Cmd, Umschalt oder Alt enthalten.
3. Klicken Sie auf **Speichern**.

Um den Kurzbefehl zu entfernen, klicken Sie auf **Tastaturkurzbefehl löschen** und dann auf **Speichern**. Unter Linux fragt die Desktopumgebung womöglich nach einer Bestätigung. Kann sie den Kurzbefehl nicht einrichten, funktioniert er nur, solange AI Studio im Vordergrund ist.

## Audioqualität

**Audioqualität der Transkription** legt fest, wie stark AI Studio die Aufnahme vor dem Hochladen komprimiert. Eine höhere Qualität kann die Transkription leiser oder verrauschter Aufnahmen verbessern, der Upload wird aber größer. **128 kbit/s (empfohlen)** ist die Voreinstellung.

## Dateien transkribieren

Sie können einem Chat auch Aufnahmen, Audio- und Videodateien anhängen. AI Studio transkribiert sie und hängt den Text an; siehe [[Anhänge]].

## Wenn etwas schiefgeht

- **Das Ergebnis der Transkription ist leer.**: Die Aufnahme enthielt keine Sprache, oder das Mikrofon hat nichts aufgenommen. Prüfen Sie Ihr Mikrofon in den Einstellungen Ihres Betriebssystems.
- **Audioaufnahme konnte nicht gestartet werden.**: AI Studio konnte das Mikrofon nicht nutzen, zum Beispiel weil der Zugriff verweigert wurde.
- Der Anbieter konnte die Aufnahme nicht lesen: AI Studio sendet Audio im Format WebM/Opus, das manche Anbieter womöglich nicht annehmen. Wählen Sie einen anderen Anbieter für Transkriptionen.

## Wie es weitergeht

- [[Anhänge]]: Aufnahmen und Videos im Chat transkribieren.
