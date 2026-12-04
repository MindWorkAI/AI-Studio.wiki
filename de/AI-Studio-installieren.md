English: [[Installing AI Studio|Installing-AI-Studio]]

AI Studio läuft auf 64-Bit-Versionen von Windows, macOS und Linux. Wählen Sie Ihr Betriebssystem:

- [Windows](https://github.com/MindWorkAI/AI-Studio/wiki/AI-Studio-installieren#windows)
- [macOS](https://github.com/MindWorkAI/AI-Studio/wiki/AI-Studio-installieren#macos)
- [Linux](https://github.com/MindWorkAI/AI-Studio/wiki/AI-Studio-installieren#linux)

Betreut Ihre Organisation AI Studio für Sie? Dann installiert und aktualisiert Ihre IT-Abteilung die App womöglich selbst, und einige der folgenden Schritte entfallen für Sie.

## Windows

AI Studio braucht ein aktuelles 64-Bit-Windows 10 oder 11. Finden Sie zuerst heraus, ob Ihr Computer einen ARM-Prozessor oder einen Prozessor von Intel/AMD hat:

- **Copilot+ PC:** Die meisten Copilot+ PCs haben einen ARM-Prozessor. Ein Aufkleber von Qualcomm am Gerät gibt Ihnen Gewissheit. [Laden Sie die ARM-Version herunter](https://github.com/MindWorkAI/AI-Studio/releases/latest/download/MindWork.AI.Studio_arm64-setup.exe).
- **Windows auf einem Mac:** Nutzen Sie Windows mit Parallels auf einem Mac mit Apple Silicon (M1 oder neuer)? Auch das ist ein ARM-System. [Laden Sie die ARM-Version herunter](https://github.com/MindWorkAI/AI-Studio/releases/latest/download/MindWork.AI.Studio_arm64-setup.exe).
- **Intel/AMD:** fast alle anderen Windows-Computer. [Laden Sie die Version für Intel/AMD herunter](https://github.com/MindWorkAI/AI-Studio/releases/latest/download/MindWork.AI.Studio_x64-setup.exe).

Starten Sie das heruntergeladene Setup. Es installiert AI Studio für Ihr Benutzerkonto.

Das Setup ist signiert, damit Windows anzeigen kann, wer es veröffentlicht hat. Weil unser Zertifikat noch neu ist, warnt Windows trotzdem eine Zeit lang:

1. Klicken Sie im blauen Fenster „Der Computer wurde durch Windows geschützt“ auf „Weitere Informationen“.
2. Prüfen Sie, dass der Herausgeber auf „Open Source Developer Thorsten Sommer“ endet.
3. Klicken Sie auf „Trotzdem ausführen“.

Lautet der Herausgeber „Unbekannter Herausgeber“ oder nennt er jemand anderen, starten Sie das Setup nicht. Laden Sie es stattdessen erneut von unserer [Release-Seite](https://github.com/MindWorkAI/AI-Studio/releases/latest) herunter. Dort finden Sie auch die Ergebnisse von VirusTotal für jedes Release.

## macOS

AI Studio läuft auf Macs mit Apple Silicon und auf Macs mit Intel-Prozessor. Wir empfehlen eine macOS-Version, die von Apple noch Sicherheitsupdates erhält. Finden Sie heraus, welchen Prozessor Ihr Mac hat:

- **Apple Silicon:** Klicken Sie oben links auf das Apple-Logo und dann auf „Über diesen Mac“. Steht dort ein Chip wie „Apple M1“ oder neuer, hat Ihr Mac Apple Silicon. Die meisten Macs, die ab 2021 gekauft wurden, haben ihn. [Laden Sie die Version für Apple Silicon herunter](https://github.com/MindWorkAI/AI-Studio/releases/latest/download/MindWork.AI.Studio_aarch64.dmg).
- **Intel:** Steht dort stattdessen ein Intel-Prozessor. [Laden Sie die Version für Intel herunter](https://github.com/MindWorkAI/AI-Studio/releases/latest/download/MindWork.AI.Studio_x64.dmg).

Öffnen Sie die heruntergeladene DMG-Datei und ziehen Sie AI Studio in den Ordner „Programme“. Beim ersten Öffnen fragt macOS, ob Sie eine aus dem Internet geladene App öffnen möchten. AI Studio ist signiert und von Apple geprüft, Sie können also mit „Öffnen“ bestätigen. Danach startet AI Studio wie jede andere App.

## Linux

AI Studio läuft auf aktuellen 64-Bit-Linux-Systemen. Wir testen es auf Ubuntu 24.04 und 26.04, Kubuntu 24.04, Fedora 43 oder neuer und openSUSE Leap 16 oder neuer; es sollte aber auch auf anderen Distributionen laufen. Wir empfehlen die Installation als Flatpak. Ein AppImage ist die Alternative.

Finden Sie zuerst heraus, ob Ihr Computer einen Prozessor von Intel/AMD oder einen ARM-Prozessor hat. Öffnen Sie ein Terminal und führen Sie aus:

```bash
uname -m
```

`x86_64` bedeutet Intel/AMD, `aarch64` bedeutet ARM.

### Empfohlen: Flatpak

Unter Ubuntu installieren Sie zuerst Flatpak:

```bash
sudo apt update
sudo apt install flatpak
```

Für andere Distributionen folgen Sie der [offiziellen Anleitung von Flatpak](https://flatpak.org/setup/).

Laden Sie dann aus dem [neuesten Release](https://github.com/MindWorkAI/AI-Studio/releases/latest) das Paket für Ihren Prozessor herunter:

- **Intel/AMD:** `MindWork.AI.Studio_x86_64.flatpak`
- **ARM:** `MindWork.AI.Studio_aarch64.flatpak`

Installieren Sie es für Ihr Benutzerkonto. Unter Intel/AMD führen Sie aus:

```bash
cd ~/Downloads
flatpak install --user ./MindWork.AI.Studio_x86_64.flatpak
```

Unter ARM nehmen Sie stattdessen `MindWork.AI.Studio_aarch64.flatpak`. Fragt Flatpak, ob es die nötige GNOME-Laufzeitumgebung von Flathub installieren soll, bestätigen Sie das.

#### Erweiterung für Pandoc (empfohlen)

Die meisten Dateitypen liest AI Studio selbst, darunter PDFs, Word- und OpenDocument-Dateien, Tabellen und Präsentationen. Einige Funktionen brauchen Pandoc, etwa das Lesen von HTML-Dateien und der Export von Antworten als Word-, OpenDocument-, LaTeX- oder HTML-Datei. Für das Flatpak bieten wir Pandoc als Erweiterung an. Pandoc nutzt die GPL, eine Lizenz, die nicht mit der von AI Studio kompatibel ist; installieren Sie die Erweiterung darum nur, wenn Sie die GPL akzeptieren, siehe [Pandoc und Dateiformate](https://github.com/MindWorkAI/AI-Studio/wiki/Pandoc-und-Dateiformate#warum-ai-studio-pandoc-nicht-mitbringt). Laden Sie aus demselben Release `MindWork.AI.Studio.Plugin.Pandoc_x86_64.flatpak` herunter (unter ARM `…_aarch64.flatpak`) und führen Sie aus:

```bash
cd ~/Downloads
flatpak install --user ./MindWork.AI.Studio.Plugin.Pandoc_x86_64.flatpak
```

#### Starten und aktualisieren

Starten Sie AI Studio über das Anwendungsmenü oder mit:

```bash
flatpak run org.mindworkai.AIStudio
```

Erscheint kein Eintrag im Menü, melden Sie sich von Ihrer Desktop-Sitzung ab und wieder an, oder starten Sie den Computer neu.

AI Studio ist noch nicht auf Flathub, deshalb aktualisiert sich ein Paket von GitHub nicht selbst. Laden Sie für jedes neue Release das neue Paket herunter und installieren Sie es erneut:

```bash
cd ~/Downloads
flatpak install --user --reinstall ./MindWork.AI.Studio_x86_64.flatpak
```

### Alternative: AppImage

- **Intel/AMD:** [AppImage für Intel/AMD herunterladen](https://github.com/MindWorkAI/AI-Studio/releases/latest/download/MindWork.AI.Studio_amd64.AppImage).
- **ARM:** [AppImage für ARM herunterladen](https://github.com/MindWorkAI/AI-Studio/releases/latest/download/MindWork.AI.Studio_aarch64.AppImage).

Bevor Sie ein AppImage starten können, müssen Sie erlauben, dass es als Programm läuft.

**Mit dem Dateimanager:**
1. Öffnen Sie den Ordner mit dem AppImage, zum Beispiel „Downloads“.
2. Klicken Sie mit der rechten Maustaste auf das AppImage und wählen Sie „Eigenschaften“.
3. Aktivieren Sie auf dem Reiter „Berechtigungen“ die Option, die Datei als Programm ausführen zu dürfen.
4. Schließen Sie das Fenster. Sie können das AppImage an einen bequemeren Ort verschieben, etwa in Ihren persönlichen Ordner.
5. Starten Sie AI Studio mit einem Doppelklick auf das AppImage.

„Mit dem Terminal“ (unter ARM mit `MindWork.AI.Studio_aarch64.AppImage`):

```bash
cd ~/Downloads
chmod +x MindWork.AI.Studio_amd64.AppImage
mv MindWork.AI.Studio_amd64.AppImage ~/
~/MindWork.AI.Studio_amd64.AppImage
```

### Sichere Ablage von API-Schlüsseln

Unter Linux legt AI Studio Ihre API-Schlüssel über den FreeDesktop Secret Service in einem Passwortmanager ab. Ein solcher Passwortmanager muss laufen und eine entsperrte Standard-Sammlung haben. AI Studio legt selbst nie eine Sammlung an, wählt keine aus und entsperrt keine. Geeignet sind:

- **GNOME Keyring**, das Sie mit einer App wie Seahorse verwalten. Legen Sie eine Passwortsammlung an, falls es keine gibt, entsperren Sie sie und wählen Sie „Als Standard setzen“.
- **KeePassXC** mit eingeschalteter Secret-Service-Integration und einer dafür freigegebenen Gruppe der Datenbank. Halten Sie Datenbank und Gruppe entsperrt, solange Sie AI Studio nutzen.

## Updates

AI Studio sucht jede Stunde nach Updates und fragt Sie, bevor es eines installiert. Beides ändern Sie unter „Einstellungen“ → „App-Einstellungen“ bei „Nach Updates suchen“ und „Installationsmethode für Updates“.

Manche Installationen aktualisieren sich nicht selbst. AI Studio erklärt den Grund unter „Nach Updates suchen“:

- ein Flatpak-Paket von GitHub, wie oben beschrieben;
- eine Installation, die Ihre Organisation verwaltet. Fragen Sie Ihre IT-Abteilung nach Updates;
- eine Installation in einem Ordner, in den AI Studio nicht schreiben darf.

## Pandoc unter Windows und macOS

Einige Funktionen für Dateien brauchen Pandoc, ein kostenloses Programm zum Umwandeln von Dokumenten. Nutzen Sie eine solche Funktion und fehlt Pandoc, bietet AI Studio an, es für Sie zu installieren. Sie können es auch jederzeit auf der Seite „Information“ installieren.

## Wie es weitergeht

- [[Erste Schritte|Erste-Schritte]]: von der Installation zum ersten Chat.
