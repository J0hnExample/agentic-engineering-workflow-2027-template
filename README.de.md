# Agentic Engineering Workflow 2027 Template

[English](README.md)

Du benennst ein Dokument um, schließt den Editor und öffnest es erneut. Wieder steht der alte Titel da. Gib deinem Coding-Agenten genau diesen Ablauf als Abnahmeprüfung. In der Übergabe soll stehen, welchen Titel der Editor angezeigt hat und was noch jemand ausprobieren muss.

Das funktioniert für eine kleine Reparatur und für eine Ticketserie. Die dauerhaften Regeln gehören in die vorhandenen Projektanweisungen, die nächste Prüfung aufs Board, das ihr bereits nutzt. Bei Bedarf gibt es eine [einzeln nutzbare Ticketvorlage](templates/ticket.de.md).

## Schnellstart

Öffne dein Projekt oder einen leeren Ordner in einem Coding-Agenten, der die Vorlage und deine Projektdateien lesen kann. Schick ihm diesen Prompt.

```text
Lies https://raw.githubusercontent.com/J0hnExample/agentic-engineering-workflow-2027-template/main/README.de.md und schau dir mein Projekt an. Arbeite auf Deutsch. Folge den Links für meine Projektart. Nutze vorhandene Anweisungen, das Board und den üblichen Startbefehl. Frag nur nach Entscheidungen, die die Einrichtung verändern würden. Zeig mir, welche Dateien oder Tickets du ändern würdest und warum. Richte nach meiner Bestätigung diese Teile ein. Wenn du Vorlagentext übernimmst, füge die Quellenangabe und den Lizenzhinweis bei. Die ganze Vorlage übernimmst du nur, wenn ich darum bitte.
```

Offline kannst du die URL durch den Pfad zur heruntergeladenen README ersetzen. Für ein neues Repository mit der vollständigen Vorlage wähle auf GitHub **Use this template**.

## Welcher Einstieg passt?

| Projekt | Erste Entscheidung oder Prüfung |
| --- | --- |
| [Spiel](templates/project-starts.de.md#spiel) | Welche Spielerhandlung soll sich verändern? Gib der Person am Controller eine wiederholbare Szene zum Ausprobieren. |
| [Simulator](templates/project-starts.de.md#simulator) | Welche Beobachtung soll das Modell mit welcher Toleranz wiedergeben? |
| [Pipeline](templates/project-starts.de.md#pipeline) | Welche Eingabe, geprüfte Version und welcher Laufumfang sind für den Betrieb freigegeben? |
| [Web- oder Mobil-App](templates/web-profiles.de.md) | Wähle den Einstieg für einen [lokalen Prototyp](templates/web-profiles.de.md#local), eine [gehostete Webanwendung](templates/web-profiles.de.md#hosted) oder ein [Store-Release](templates/web-profiles.de.md#store). Für wissenschaftliche Arbeit ergänze die [Forschungsprüfungen](templates/web-profiles.de.md#research) und für die Weitergabe von Ergebnissen oder Software die [Prüfungen zur Veröffentlichung](templates/web-profiles.de.md#public-research). |

## Mit einem Ticket arbeiten

Für eine kleine Korrektur genügt ein Beispiel wie „Nach dem Umbenennen von Entwurf in Bericht soll beim erneuten Öffnen Bericht erscheinen.“ Prüfe das direkt und notiere den angezeigten Titel.

Verteilen sich Speichern und Anzeigen auf zwei Tickets, vereinbart eine gemeinsame Abnahme. Sobald der Speichertest bestanden ist, kann das zweite Ticket beginnen, sofern keine Entscheidung mehr aussteht. Braucht die Dokumentliste jetzt ebenfalls den Titel, halte fest, dass der Speicher ihn an die Liste liefert. Prüfe beide Ansichten nach dem Neustart.

Zeigt die Liste „Bericht“, der Editor aber „Entwurf“, bleibt der ursprüngliche Fehler offen. Ein Bildschirmfoto vor dem Neustart belegt das Ergebnis nicht. Hinterlasse im Ticket den geprüften Stand und als nächsten Schritt „Öffne Bericht aus der Liste und vergleiche beide Titel.“ Erst nach der Korrektur und erneuten Prüfung beider Ansichten steht die gemeinsame Abnahme an. Integration und Veröffentlichung folgen den jeweiligen Projektregeln.

Prüfe eine Regel erneut, wenn sich Modell, Werkzeuge oder Projekt ändern. Behalte die Prüfungen, die weiterhin etwas für die Nutzer Wesentliches belegen. Für Projekte mit Public-Key-Kryptografie legt die Vorlage eine eigene [Post-Quanten-Freigaberegel](templates/project-starts.de.md#cryptography) fest.

[Prompts für Planung und Umsetzung](templates/project-starts.de.md) · [Versionshinweise](CHANGELOG.md)

## Quellenangabe bei Weitergabe

Wenn du die Vorlage oder wesentliche Teile davon weitergibst, füge den Copyright- und Erlaubnisvermerk aus der [MIT-Lizenz](LICENSE) bei. Nenne das ursprüngliche Repository bitte auch in deiner README oder Dokumentation. Dafür kannst du diese Zeile übernehmen:

> Der Workflow basiert auf dem [Agentic Engineering Workflow 2027 Template](https://github.com/J0hnExample/agentic-engineering-workflow-2027-template) von J0hnExample und Mitwirkenden.
