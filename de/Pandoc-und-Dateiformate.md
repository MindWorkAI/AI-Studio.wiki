English: [[Pandoc and File Formats|Pandoc-and-File-Formats]]

AI Studio liest die meisten Dateien selbst: Sie hängen sie an einen Chat an, nutzen sie in Assistenten oder fügen sie Datenquellen hinzu. Nur HTML-Dateien und einige Exporte brauchen Pandoc, ein kostenloses Programm zum Umwandeln von Dokumenten.

## Dateien, die AI Studio selbst liest

| Art | Formate |
|---|---|
| Text | TXT, Markdown, RTF und andere Dateien mit reinem Text |
| Tabellen | CSV, TSV |
| Textverarbeitung | DOCX, ODT |
| Tabellenkalkulation | XLSX, XLSM, XLSB, XLS, ODS und Excel-Add-ins |
| Präsentationen | PPTX, ODP |
| Notizen | OneNote-Abschnitte (ONE) |
| PDF | PDF |
| LaTeX | TEX, BIB, STY, CLS |
| Quellcode und Konfiguration | zum Beispiel C#, Java, Python, JavaScript, TypeScript, C, C++, Go, Rust, Lua, PHP, Shell-Skripte, JSON, XML, YAML, TOML und INI |

„HTML“ (HTML, HTM) braucht Pandoc.

Einen OneNote-Abschnitt liest AI Studio Seite für Seite, samt dem Text, den OneNote in Bildern und Handschrift erkannt hat. In einem Ordner lässt es den Papierkorb des Notizbuchs aus, der Ihre gelöschten Seiten enthält. **Erfordert AI Studio v26.11.1 oder neuer.**

Manche Dateien weist AI Studio zurück:

- **Alte Word-Dateien (DOC):** Wandeln Sie sie zuerst in DOCX um, zum Beispiel mit Microsoft Word oder LibreOffice.
- **Alte PowerPoint-Dateien (PPT):** Wandeln Sie sie zuerst in PPTX um.
- **OneNote-Pakete (ONEPKG) und Inhaltsverzeichnisse (ONETOC2):** Öffnen Sie ein Paket in OneNote für Windows, das es in einen Ordner mit einer ONE-Datei je Abschnitt entpackt, und nutzen Sie diese Dateien. Ein Inhaltsverzeichnis enthält keine Seiten; fügen Sie stattdessen den Ordner des Notizbuchs hinzu.
- **Kennwortgeschützte OneNote-Abschnitte:** Entfernen Sie zuerst den Kennwortschutz in OneNote.
- **Programme:** Ausführbare Dateien hängt AI Studio nie an. Auch Installationsprogramme und App-Pakete zählen dazu, etwa MSI-, DEB-, RPM-, APK-, AppImage-, MSIX- oder JAR-Dateien, gleich wie die Datei heißt (erfordert AI Studio v26.12.1 oder neuer).
- **Sehr große Office-Dateien:** Eine Word-, PowerPoint-, Excel- oder OpenDocument-Datei mit mehr als 10.000 Teilen, etwa Folien, Layouts und Bildern, oder eine, deren Inhalt beim Entpacken um mehr als 1 GB wachsen würde. AI Studio meldet dann, die Datei „würde beim Entpacken zu viel Arbeitsspeicher belegen“. Teilen Sie sie in kleinere Dateien auf. **Erfordert AI Studio v26.12.1 oder neuer.**

## Bilder

Sie können Bilder im Format JPG, PNG, WebP, GIF, BMP und TIFF anhängen, sofern das gewählte Modell Bilder annimmt. Wandeln Sie HEIC-, AVIF- und SVG-Bilder zuerst in JPG oder PNG um.

Bevor AI Studio ein Bild sendet, richtet es das Bild auf, verkleinert es auf höchstens 2.560 Pixel an der längsten Seite und speichert es neu. Dabei verschwinden auch Metadaten, etwa der Ort, an dem ein Foto aufgenommen wurde. Ist ein Bild für den Anbieter dann noch zu groß, verringert AI Studio Qualität und Größe weiter oder lässt das Bild weg und sagt es Ihnen.

## Audio und Video

Mit einem Anbieter für Transkriptionen macht AI Studio aus Audio- und Videodateien Text: Audio etwa im Format MP3, WAV, AAC, FLAC, OGG, Opus, M4A, AIFF und CAF, Video etwa im Format MP4, MOV, MKV und WebM. AI Studio bereitet die Datei auf Ihrem Computer vor und lädt nur ihre Tonspur zu Ihrem Anbieter für Transkriptionen hoch. Vorher fragt es Sie.

Den Anbieter für Transkriptionen wählen Sie unter „Einstellungen“ → „App-Einstellungen“ → „Wählen Sie einen Transkriptionsanbieter aus“; siehe [[Anbieter und Modelle|Anbieter-und-Modelle]].

## Antworten exportieren

Jede Antwort der KI hat ein Export-Symbol, „KI-Antwort exportieren“; in Assistenten heißt es „Ergebnis exportieren“. Sie können die Antwort so speichern:

| Format | Braucht Pandoc |
|---|---|
| Microsoft Word (.docx) | ja, außer beim Export in eine Dokumentvorlage |
| OpenDocument-Text (.odt), z. B. LibreOffice | ja |
| LaTeX (.tex) | ja |
| Markdown (.md) | nein |
| Webseite (.html) | ja |

Microsoft Word hat ein eigenes Menü: Es führt Ihre Word-Vorlagen auf, und „Ohne Vorlage exportieren“ lässt Pandoc das Dokument schreiben. Ein Export in eine Vorlage braucht kein Pandoc; siehe [[Dokumentvorlagen]]. **Erfordert AI Studio v26.12.1 oder neuer.**

Enthält die Antwort Code-Blöcke oder Tabellen, können Sie jeden davon auch einzeln speichern, Tabellen als CSV oder TSV. Dafür brauchen Sie kein Pandoc. In einer so gespeicherten Tabelle, gleich ob das Modell sie als Tabelle oder als Code-Block in CSV oder TSV geschrieben hat, setzt AI Studio vor jedes Feld, das mit `=`, `+`, `-`, `@`, einem Tabulator oder einem Wagenrücklauf beginnt, ein Apostroph, etwa `'=1+1`, damit Tabellenkalkulationen wie Excel es als Text zeigen, statt es als Formel zu berechnen (erfordert AI Studio v26.12.1 oder neuer). Zahlen mit Vorzeichen wie `-5` bleiben, wie sie sind. In einem Code-Block wählt das Modell das Trennzeichen, daher prüft AI Studio die Felder für Komma, Semikolon und Tabulator gleichermaßen: Eine Zeile, die mit einer Zahl mit Vorzeichen beginnt und mit Text weitergeht, etwa `-5,Verlust`, bekommt das Apostroph ebenfalls, und ihre Zahl wird zu Text.

## Warum AI Studio Pandoc nicht mitbringt

Wie AI Studio ist Pandoc kostenlos. Es ist Open Source unter der GNU General Public License (GPL), und diese Lizenz ist nicht mit der Lizenz von AI Studio kompatibel. Darum liefert AI Studio Pandoc nicht mit und installiert es nie, ohne Sie zu fragen: Um Pandoc zu nutzen, akzeptieren Sie die GPL.

Bei der Arbeit kann es sein, dass Ihre Organisation die Lizenz für alle Beschäftigten akzeptiert und Pandoc auf Ihrem Computer installiert hat. AI Studio findet es dann und fragt nicht.

## Pandoc installieren

Nutzen Sie eine Funktion, die Pandoc braucht, und fehlt es, bietet AI Studio an, es zu installieren. Sie können es auch jederzeit installieren oder aktualisieren: Öffnen Sie „Information“ und klicken Sie im Abschnitt „Versionen“ auf „Pandoc installieren“ oder „Pandoc aktualisieren“. Die Zeile „Installierte Pandoc-Version“ zeigt, was Sie haben.

Der Dialog zeigt die GPL, und Sie wählen:

- „Automatische Installation“: Sobald Sie die GPL akzeptieren, lädt AI Studio die aktuelle Version von Pandoc herunter und bewahrt sie in einem eigenen Ordner auf. Ihr System bleibt unverändert.
- „Manuelle Installation“: Sie akzeptieren die GPL, laden den Installer oder das Archiv herunter und installieren Pandoc selbst. Sie können Pandoc auch über den Paketmanager Ihres Betriebssystems installieren.

AI Studio braucht Pandoc 3.7.0.2 oder neuer. Ein Pandoc, das Ihr System schon mitbringt, funktioniert ebenfalls, wenn es neu genug ist.

Unter Linux mit Flatpak bieten wir Pandoc stattdessen als Erweiterung an. Akzeptieren Sie die GPL, laden Sie sie von unserer [Release-Seite](https://github.com/MindWorkAI/AI-Studio/releases/latest) herunter und installieren Sie sie, wie unter [AI Studio installieren](https://github.com/MindWorkAI/AI-Studio/wiki/AI-Studio-installieren#erweiterung-für-pandoc-empfohlen) beschrieben.

## Wie es weitergeht

- [[Chat-Vorlagen]]: Dateien an jeden Chat einer Vorlage anhängen.
