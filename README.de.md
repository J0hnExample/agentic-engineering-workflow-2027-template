# Agentic Engineering Workflow 2027 Template

[English](README.md)

Mit dieser Vorlage vereinbarst du mit deinem Coding-Agenten, was er umsetzen soll und wie du das Ergebnis prüfst. Ein [Ticket](templates/ticket.de.md) hält den einzelnen Auftrag und den nächsten Schritt fest.

**Dieser Workflow gilt nur für das Repository, in dem du ihn einrichtest.** Deine globale `AGENTS.md` bleibt unverändert.

Der Workflow ist vor allem für **ChatGPT und Codex** mit **GPT-6.3 Astra** und **allen Varianten von GPT-6.2** gedacht.

Die Arbeitsregeln gibt es auf [Deutsch](AGENTS.de.md) und [Englisch](AGENTS.md). Nutzt du einen anderen Agenten, lass ihn vor der Einrichtung prüfen, welche Regeln er übernehmen kann und was er anpassen muss.

Deine bestehenden Projektregeln haben Vorrang vor den [Ticketregeln](AGENTS.de.md#ticketregeln) dieser Vorlage.

Für Codex empfehlen wir, in `~/.codex/AGENTS.md` nur allgemeine Verhaltensregeln und systemspezifische Anweisungen festzuhalten. Projektspezifische Regeln einschließlich dieses Workflows gehören in die `AGENTS.md` im Stammverzeichnis des Repositorys.

## Schnellstart

Öffne dein Projekt oder einen leeren Ordner in deinem Coding-Agenten. In einem Chat ohne Schreibzugriff erhältst du die vereinbarten Texte zum Einfügen.

Passe den ersten Absatz des Prompts an. Was möchtest du für wen entwickeln? Woran erkennst du, dass es funktioniert? Bei einem bestehenden Projekt genügt die erste gewünschte Änderung.

```text
Ich möchte für meine Küche einen Rezeptrechner im Browser.
Wenn ich für 2 Portionen 200 g brauche, soll er für 3 Portionen 300 g anzeigen.

Falls ich die Sprache für den Workflow noch nicht festgelegt habe,
frag mich „Soll ich den Workflow auf Deutsch oder Englisch einrichten?“
und warte auf meine Antwort.

Lies https://raw.githubusercontent.com/J0hnExample/agentic-engineering-workflow-2027-template/main/README.de.md
und wechsle bei Bedarf zur verlinkten englischen Fassung. Lies die Regeln
und Hinweise für meine Projektart in der gewählten Sprache.

Der Workflow ist vor allem für ChatGPT und Codex mit GPT-6.3 Astra und
allen Varianten von GPT-6.2 gedacht. Prüfe im Projekt oder anhand meiner
Angaben, welche Regeln gelten und welche Vorrang haben. Verwende für Codex
AGENTS.md. Wenn du ein anderer Agent bist, prüfe, wo und in welchem Format
du Projektregeln lädst. Schlage mir vor, wie du die Regeln übernimmst,
und nenne nötige Anpassungen und Grenzen.

Alle nötigen Workflow-Regeln gehören ins Projekt. Lass globale Dateien
unverändert. Behalte bestehende Projektregeln bei und schlage nur vor,
was fehlt. Nutze vorhandene Ticketvorlagen, das Board und den üblichen
Startbefehl. Fehlt ein Ticketformat, schlage vor, die verlinkte Ticketvorlage
im Projekt abzulegen und in den Projektregeln darauf zu verweisen.

Schlage mir das erste Ticket vor. Zeige mir, welche Dateien oder Board-Einträge
du ändern oder anlegen würdest und warum. Frage nur nach Entscheidungen,
die die Einrichtung verändern.
Warte auf meine Bestätigung. Richte dann nur die vereinbarten Regeln,
Projektprofile und Tickets in der gewählten Sprache ein. Übernimm keine
zweite Sprachfassung. Ohne Schreibzugriff gib mir die bestätigten Texte
zum Einfügen. Zeige mir den nächsten Schritt. Beginne noch nicht mit
der Umsetzung.
Füge bei übernommenem Text Quellenangabe und Lizenzhinweis bei.
```

**Offline oder mit einer bestimmten Version** — Entpacke das vollständige Archiv außerhalb des Zielprojekts. Ersetze die URL im Prompt durch den Pfad zur `README.de.md` im entpackten Ordner. Lass die übrigen Dateien dort, damit der Agent den Links folgen kann. Die [Ticketvorlage](templates/ticket.de.md) kannst du auch einzeln kopieren.

**Neues Repository** — Starte mit dem Prompt in einem leeren Repository. GitHubs **Use this template** kopiert beide Sprachfassungen.

## Vom leeren Ordner zur ersten Abnahme

In diesem Beispiel nutzt du Codex und bestätigst den Vorschlag, die Regeln in `AGENTS.md` und das erste Ticket in `portionen.md` abzulegen. So könnte das Ticket aussehen.

```text
# Portionen umrechnen

Ich möchte eine Menge in Gramm umrechnen, ohne Rezepte zu speichern.
Die Seite soll sich lokal über index.html im Browser öffnen lassen.
Ich prüfe selbst beide Fälle.

- [ ] 200 g für 2 Portionen auf 3 umrechnen. Erwartet sind 300 g.
- [ ] Ändere die ursprüngliche Portionszahl von 2 auf 0. Ein Hinweis erscheint.
      Setze sie wieder auf 2. Die Seite zeigt wieder 300 g an.

Bisher ist nur die Einrichtung bestätigt. Die Seite gibt es noch nicht.
Lege mir als Nächstes den Plan für die Seite vor und warte auf meine Entscheidung.
```

**Im nächsten Chat** kannst du mit diesem Prompt weiterarbeiten. Ersetze bei Bedarf den Dateinamen durch die Ticketnummer auf deinem Board.

```text
Lies die Projektregeln und portionen.md. Fasse den Stand und offene Punkte kurz
zusammen. Führe den nächsten beauftragten Schritt aus. Wenn du dafür meine
Entscheidung brauchst, frag mich zuerst. Aktualisiere das Ticket.
```

Der Agent schlägt drei Felder für Gramm, bisherige und gewünschte Portionszahl vor. Du antwortest „Setze den Plan um und prüfe beide Fälle.“ Im Beispiel ergänzt der Agent das Ticket.

> **Erste Fassung geprüft** — Die Seite zeigt 300 g an, warnt bei 0 und zeigt nach der Korrektur wieder 300 g an. Deine Abnahme steht noch aus.

Öffne nun selbst `index.html` und probiere beide Fälle aus. Wenn alles passt, kannst du sagen „Ich habe beide Fälle geprüft und nehme diese Fassung ab.“ Der Agent trägt deine Entscheidung getrennt vom Prüfergebnis ein. Über Integration und Veröffentlichung entscheidest du gesondert.

## Welcher Einstieg passt?

| Projekt | Erste Entscheidung oder Prüfung |
| --- | --- |
| [Spiel](templates/project-starts.de.md#spiel) | Welche Spielerhandlung soll sich verändern? Gib der Person am Controller eine wiederholbare Szene zum Ausprobieren. |
| [Simulator](templates/project-starts.de.md#simulator) | Welche Beobachtung soll das Modell mit welcher Toleranz wiedergeben? |
| [Pipeline](templates/project-starts.de.md#pipeline) | Welche Eingabe, geprüfte Version und welcher Laufumfang sind für den Betrieb freigegeben? |
| [Web- oder Mobil-App](templates/web-profiles.de.md) | Wähle den Einstieg für einen [lokalen Prototyp](templates/web-profiles.de.md#local), eine [gehostete Webanwendung](templates/web-profiles.de.md#hosted) oder ein [Store-Release](templates/web-profiles.de.md#store). Für wissenschaftliche Arbeit ergänze die [Forschungsprüfungen](templates/web-profiles.de.md#research) und für die Weitergabe von Ergebnissen oder Software die [Prüfungen zur Veröffentlichung](templates/web-profiles.de.md#public-research). |

## Mit einem Ticket arbeiten

Für eine kleine Korrektur genügt ein Satz wie „Wenn ich das Dokument von Entwurf in Bericht umbenenne und erneut öffne, soll der Editor Bericht anzeigen.“ Prüfe das direkt und notiere den angezeigten Titel.

Verteilen sich Speichern und Anzeigen auf zwei Tickets, vereinbart eine gemeinsame Abnahme. Sobald der Speichertest bestanden ist, kann das zweite Ticket beginnen, sofern keine Entscheidung mehr aussteht. Braucht die Dokumentliste jetzt ebenfalls den Titel, halte fest, dass der Speicher ihn an die Liste liefert. Prüfe beide Ansichten nach dem Neustart.

Zeigt die Liste „Bericht“, der Editor aber „Entwurf“, bleibt der ursprüngliche Fehler offen. Ein Bildschirmfoto vor dem Neustart belegt das Ergebnis nicht. Hinterlasse im Ticket den geprüften Stand und als nächsten Schritt „Öffne Bericht aus der Liste und vergleiche beide Titel.“ Erst nach der Korrektur und erneuten Prüfung beider Ansichten steht die gemeinsame Abnahme an. Integration und Veröffentlichung folgen den jeweiligen Projektregeln.

Prüfe eine Regel erneut, wenn sich Modell, Werkzeuge oder Projekt ändern. Behalte die Prüfungen, die weiterhin etwas für die Nutzer Wesentliches belegen. Für Projekte mit Public-Key-Kryptografie legt die Vorlage eine eigene [Post-Quanten-Freigaberegel](templates/project-starts.de.md#cryptography) fest.

[Prompts für Planung und Umsetzung](templates/project-starts.de.md) · [Versionshinweise](CHANGELOG.md)

## Quellenangabe bei Weitergabe

Wenn du die Vorlage oder wesentliche Teile davon weitergibst, füge den Copyright- und Erlaubnisvermerk aus der [MIT-Lizenz](LICENSE) bei. Nenne das ursprüngliche Repository bitte auch in deiner README oder Dokumentation. Dafür kannst du diese Zeile übernehmen:

> Der Workflow basiert auf dem [Agentic Engineering Workflow 2027 Template](https://github.com/J0hnExample/agentic-engineering-workflow-2027-template) von J0hnExample und Mitwirkenden.
