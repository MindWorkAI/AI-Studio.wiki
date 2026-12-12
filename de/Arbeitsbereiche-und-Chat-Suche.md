English: [[Workspaces and Chat Search|Workspaces-and-Chat-Search]]

**Arbeitsbereiche** halten Ihre Chats in Ordnung, zum Beispiel ein Arbeitsbereich je Projekt. Chats außerhalb eines Arbeitsbereichs sind **selbstlöschende Chats**: AI Studio löscht sie nach einer Weile. Die Suche findet Chats nach ihrem Namen oder Inhalt.

## Die Liste der Arbeitsbereiche

Die Chat-Seite zeigt Ihre Arbeitsbereiche in einer Liste neben dem Chat, unter „Ihre Arbeitsbereiche“. Sie hat zwei Teile:

- „Arbeitsbereiche“: Ihre Arbeitsbereiche mit ihren Chats, der zuletzt geänderte Chat zuerst.
- „Selbstlöschende Chats“: Chats, die zu keinem Arbeitsbereich gehören.

Die Knöpfe oben in der Liste:

- „Arbeitsbereiche ausblenden“ und „Arbeitsbereiche anzeigen“ klappen die Liste weg und wieder her. Sie können auch die Grenze zwischen Liste und Chat verschieben.
- „Arbeitsbereiche durchsuchen“ öffnet die Suche.
- „Arbeitsbereiche neu laden“ liest die Liste erneut von Ihrem Computer.
- „Arbeitsbereiche konfigurieren“ öffnet die Einstellungen der Arbeitsbereiche.

## Arbeitsbereiche und Chats ordnen

- „Arbeitsbereich hinzufügen“ legt einen neuen Arbeitsbereich an. Jeder Arbeitsbereich hat „Chat hinzufügen“, „Umbenennen“ und „Löschen“. Mit einem Arbeitsbereich löschen Sie auch alle seine Chats.
- Jeder Chat in der Liste hat „In einen Arbeitsbereich verschieben“, „Chat kopieren“, „Umbenennen“ und „Löschen“.
- Ein Klick öffnet einen Chat. Der geöffnete Chat erscheint fett.

Einen gelöschten Chat können Sie nicht wiederherstellen. Ein Chat kann in einen Arbeitsbereich oder von einem Arbeitsbereich in einen anderen wandern, aber nicht zurück zu den selbstlöschenden Chats.

Im Chat selbst finden Sie dieselben Funktionen in der Werkzeugleiste, siehe [[Den Chat nutzen|Den-Chat-nutzen]]. Auch eine Chat-Vorlage kann ihre Chats in einen eigenen Arbeitsbereich legen.

## Selbstlöschende Chats

„Neuen selbstlöschenden Chat starten“ beginnt einen Chat außerhalb der Arbeitsbereiche. Sein Titel lautet „Selbstlöschender Chat“. AI Studio löscht solche Chats, sobald sie sich eine Weile nicht geändert haben, standardmäßig nach 90 Tagen. Um einen Chat zu behalten, verschieben Sie ihn in einen Arbeitsbereich.

## Einstellungen der Arbeitsbereiche

„Arbeitsbereiche konfigurieren“ öffnet „Konfiguration Ihrer Arbeitsbereiche“:

- „Arbeitsbereich-Verhalten“: „Chats automatisch speichern“, die Voreinstellung, speichert einen Chat, sobald Sie seine erste Nachricht senden. Mit „Chats manuell speichern“ speichern Sie mit „Chat speichern“, und AI Studio fragt nach, bevor Sie ungespeicherte Änderungen verlassen. „Arbeitsbereiche deaktivieren“ blendet die Liste der Arbeitsbereiche aus und speichert keine Chats: Ein Chat ist weg, sobald Sie ihn verlassen. In beiden Modi fragt AI Studio auch nach, bevor Sie einen Chat verlassen, dessen Antwort noch geschrieben wird, und stoppt diese Antwort. **Erfordert AI Studio v26.11.1 oder neuer.** Ältere Versionen speicherten Chats in beiden Modi trotzdem; sobald Sie wieder Arbeitsbereiche nutzen, erscheinen so gespeicherte Chats außerhalb eines Arbeitsbereichs unter Ihren selbstlöschenden Chats. Beim Verlassen der Chat-Seite stellt AI Studio keine dieser Fragen, solange „Beim Zurückkehren zur Chat-Seite“ in den „Chat-Optionen“ Ihren letzten Chat wieder öffnet, wie es die Voreinstellung tut: Der Chat wartet dort auf Sie, bis AI Studio geschlossen wird, auch mit einer Antwort, die noch geschrieben wird; siehe [Chat-Optionen](https://github.com/MindWorkAI/AI-Studio/wiki/Den-Chat-nutzen#chat-optionen). **Erfordert AI Studio v26.12.1 oder neuer.**
- „Arbeitsbereich-Wartung“: wann AI Studio selbstlöschende Chats löscht, nach 7 Tagen bis zu einem Jahr oder nie.
- „Verhalten der Arbeitsbereichs-Anzeige“: ob die Liste als Overlay über dem Chat erscheint, als Seitenleiste, die Sie ausblenden können, was die Voreinstellung ist, oder als Seitenleiste, die immer sichtbar ist.

Diese Einstellungen finden Sie nur auf der Chat-Seite, nicht unter „Einstellungen“.

## Chats durchsuchen

1. Klicken Sie oben in der Liste auf „Arbeitsbereiche durchsuchen“.
2. Tippen Sie ein oder mehrere Wörter. AI Studio zeigt nur die Chats, die alle davon enthalten. Groß- und Kleinschreibung spielen keine Rolle, und auch Teile von Wörtern passen.
3. Schalten Sie „Chat-Inhalte durchsuchen“ ein, um auch die Nachrichten zu durchsuchen. Sonst durchsucht AI Studio nur die Namen der Chats.

Die Suche umfasst Ihre Arbeitsbereiche und Ihre selbstlöschenden Chats. Die Namen von Arbeitsbereichen und den Inhalt angehängter Dateien durchsucht sie nicht. Ein Klick auf einen Treffer öffnet den Chat. „Suche zurücksetzen“ leert das Feld; „Suche ausblenden“ schließt es.

## Wo Ihre Chats liegen

AI Studio bewahrt Ihre Chats in seinem Datenordner auf Ihrem Computer auf. Die Seite „Information“ zeigt unter „Ihre Datenordner“, wo das ist.

## Wie es weitergeht

- [[Den Chat nutzen|Den-Chat-nutzen]]
- [[Anhänge]]
