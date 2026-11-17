English: [[Provider Confidence|Provider-Confidence]]

Nicht jeder Anbieter verdient dasselbe Vertrauen. Manche verarbeiten Ihre Daten in Ihrem Land unter strengen Datenschutzgesetzen, andere anderswo; ein Modell auf Ihrem eigenen Computer behält alles bei Ihnen. Mit dem **Vertrauen in die Anbieter** bewerten Sie Ihre Anbieter, sehen die Bewertung während der Arbeit und halten heikle Aufgaben von Anbietern fern, denen Sie weniger vertrauen.

Diese Einstellungen finden Sie unter „Einstellungen“ → „Vertrauen in die Anbieter“.

## Die Stufen

Von der niedrigsten zur höchsten: „Nicht vertrauenswürdig“, „Unbekannt“, „Sehr niedrig“, „Niedrig“, „Mäßig“, „Mittel“, „Hoch“.

In den vorgegebenen Schemata unten haben Anbieter, die auf Ihrem eigenen Computer oder Server laufen („Selbst gehostet“), immer die Stufe „Hoch“. Ein Anbieter, den Ihre Organisation verboten hat, ist immer „Nicht vertrauenswürdig“.

## Ein Schema wählen

Statt jeden Anbieter selbst zu bewerten, wählen Sie unter „Wählen Sie ein Vertrauensschema aus“ ein Schema:

| Schema | Was es bewirkt |
|---|---|
| Allen LLM-Anbietern vertrauen | Jeder Cloud-Anbieter erhält „Mittel“. Das ist die Voreinstellung. |
| LLM-Anbietern aus den USA und Europa vertrauen | Anbieter aus anderen Regionen erhalten „Niedrig“. |
| LLM-Anbietern aus den USA vertrauen | Anbieter aus anderen Regionen erhalten „Niedrig“. |
| LLM-Anbietern aus Europa vertrauen | Anbieter aus anderen Regionen erhalten „Niedrig“. |
| LLM-Anbietern aus Asien vertrauen | Anbieter aus anderen Regionen erhalten „Niedrig“. |
| Nur selbst gehosteten LLM-Anbietern vertrauen | Jeder Cloud-Anbieter erhält „Sehr niedrig“. |
| Konfigurieren Sie Ihr eigenes Vertrauensschema | Sie legen die Stufe jedes Dienstes selbst fest. |

Die Stufe gilt für alle Ihre Anbieter desselben Dienstes, ob Sie sie für Chats, Transkriptionen oder Einbettungen nutzen.

## Ihr eigenes Schema

Mit „Konfigurieren Sie Ihr eigenes Vertrauensschema“ listet eine Tabelle jeden Dienst mit einer „Beschreibung“: wo er Ihre Daten verarbeitet und was er zusagt, zum Beispiel, dass er Ihre Daten nicht zum Training nutzt. Mit dem Knopf in der Spalte „Vertrauensniveau“ legen Sie die Stufe fest. Ein Dienst, den Sie noch nicht bewertet haben, gilt als „Unbekannt“; das betrifft auch „Selbst gehostet“.

## Die Stufe während der Arbeit sehen

Ist „Vertrauensniveau des Anbieters anzeigen?“ eingeschaltet, was die Voreinstellung ist, zeigt ein Schild neben der Anbieterauswahl die Stufe des gewählten Anbieters in einer Farbe, von Rot für niedrig bis Grün für hoch. Sie sehen es im Chat und in jedem Assistenten. Ein Klick auf das Schild öffnet die „Vertrauenskarte“ mit der Beschreibung des Anbieters, seinen Quellen, seiner Region und seiner Stufe.

Das Schema und Ihre eigenen Stufen erscheinen in den Einstellungen nur, solange dieser Schalter an ist. Wirksam sind sie in jedem Fall.

## Eine Mindeststufe verlangen

Eine Mindeststufe hält Anbieter unterhalb einer bestimmten Stufe von Ihrer Arbeit fern. Sie erscheinen dann nicht mehr in der Anbieterauswahl. Eine Mindeststufe können Sie an mehreren Stellen festlegen:

- **Für ganz AI Studio:** Schalten Sie „Möchten Sie ein globales Mindestvertrauensniveau festlegen?“ ein und wählen Sie die Stufe unter „Wählen Sie ein minimales Vertrauensniveau aus“.
- **Für einen Assistenten:** Öffnen Sie mit dem Zahnrad die Optionen des Assistenten, schalten Sie die Vorauswahl ein, zum Beispiel „Übersetzeroptionen vorauswählen?“, und wählen Sie unter „Wählen Sie ein minimales Vertrauensniveau aus“ die Stufe. Die Mindeststufe gilt nur, solange die Vorauswahl an ist. Der Assistent [[Dokumentenanalyse|Assistent-Dokumentenanalyse]] nimmt seine Mindeststufe stattdessen aus jedem Regelwerk.
- **Für ein Werkzeug:** unter „Einstellungen“ → „Werkzeugeinstellungen“, Spalte „Minimales Vertrauensniveau für Anbieter“. Ein Werkzeug läuft dann nur mit Anbietern dieser Stufe oder höher.
- **Für eine Datenquelle (Beta):** „Erforderliches Vertrauensniveau des Anbieters“ in den Einstellungen der Datenquelle. Nur Anbieter dieser Stufe oder höher sehen ihren Inhalt.
- **Für ein Postfach (Prototyp):** „Erforderliches Vertrauensniveau des Anbieters“ in den Einstellungen des Postfachs. Sie müssen eine Stufe von „Sehr niedrig“ bis „Hoch“ wählen, und sowohl der Anbieter des Chats als auch der Anbieter für Einbettungen müssen sie erfüllen; siehe [[Postfächer]].

Weichen die globale Mindeststufe und die eines Assistenten voneinander ab, zählt die höhere. Erfüllt kein Anbieter die Mindeststufe, sagt die Anbieterauswahl das, und Sie müssen in den Einstellungen einen Anbieter mit höherer Stufe einrichten.

## Wenn Ihre Organisation AI Studio betreut

Ihre IT-Abteilung kann das Schema für Sie wählen, eine Mindeststufe festlegen oder Anbieter verbieten. Diese Einstellungen können Sie dann nicht ändern, und ein Schloss zeigt den Grund.

## Wie es weitergeht

- [[Anbieter und Modelle|Anbieter-und-Modelle]]: Anbieter einrichten und festlegen, welcher vorausgewählt ist.
