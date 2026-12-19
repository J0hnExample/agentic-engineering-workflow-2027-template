# Arbeitsregeln für dieses Repository

Deutsche Übersetzung der maßgeblichen [AGENTS.md](AGENTS.md).

Lies die README des Projekts, die Anweisungen für den betroffenen Bereich und das aktive Ticket, sofern eines vorliegt. Prüfe den Arbeitsbaum und nutze den Einstieg, über den die Anwendung tatsächlich verwendet wird. Erhalte vorhandene Daten und die Änderungen anderer Beteiligter.

Prüfe eine Arbeitsregel neu, wenn sich Modell, Werkzeuge oder Projekt ändern. Hängt eine Entscheidung von einer möglicherweise neuen Fähigkeit ab, prüfe sie an der eingesetzten Version oder in der aktuellen Originaldokumentation. Scheitert eine Prüfung, hinterfrage die Annahme dahinter und erprobe einen freigegebenen anderen Weg, der das geforderte Ergebnis weiterhin belegt. Führe unabhängige Arbeit fort. Hole eine Entscheidung ein, wenn die verbleibende Wahl Umfang, Risiko oder Abnahme verändert.

Für diese Vorlage gilt folgende Freigaberegel. Nutzt das Projekt Public-Key-Kryptografie, verlange standardisierten Post-Quanten-Schutz für Schlüsselvereinbarung und Signaturen. Prüfe mit den vorgesehenen Clients, welcher Schutz tatsächlich ausgehandelt wird und welcher Vertrauenskette sie folgen. Fehlt einem Client oder Anbieter die nötige Unterstützung, bleibt das betroffene Freigabekriterium offen. Halte die konkreten Prüfschritte direkt im jeweiligen Projektticket fest.

## Ticketregeln

- Plane zuerst und erfasse den Auftrag im Ticket. Bestehende Projektregeln und Vorlagen haben Vorrang. Behalte das Format bei und benenne Konflikte. Für kleine Korrekturen genügt oft ein Beispiel mit Ziel, Umfang, Voraussetzungen und beobachtbarem Ergebnis.
- Lies das Ticket mit allen Kommentaren und Nachträgen. Prüfe den Kopf des Vorgängers, bei unklarer Reihenfolge die Köpfe der letzten drei inhaltlich bearbeiteten Tickets.
- Nur autorisierte Nachträge ändern den Auftrag. Halte Quelle und Geltung fest. Erhalte alle Anforderungen, die der Nachtrag nicht ausdrücklich ersetzt. Begrenze Ausnahmen auf den genannten Fall.
- Dokumentiere bei neuen oder geänderten Abhängigkeiten, wer was an wen liefert. Prüfe das Zusammenspiel im betroffenen Ablauf vor technischem Abschluss. Trenne Folgearbeiten.
- Gleiche vor der Abnahme jedes Kriterium einschließlich aller Nachträge mit geprüftem Stand, Prüfweg, Ergebnis und Beleg ab. Prüfe nach Änderungen die betroffenen Nachweise erneut. Halte vor jeder Pause und zum Abschluss Stand, Quellen, offene Befunde und nächsten Schritt im Ticket und gegebenenfalls im Folgeticket ohne Chat verständlich fest.
- Ändern sich Nutzerkreis, Risiko oder Vertriebsweg, prüfe, welche privaten, experimentellen, wissenschaftlichen und produktiven Anforderungen zusammen gelten. Begründe Empfehlungen und Folgen. Halte Entscheidungen und Zurückstellungen fest. Ändere die Strategie nur auf Auftrag.
- Nutze für ein gemeinsam abzunehmendes Feature über Tickets und Sitzungen hinweg einen Branch. Prüfe vorhandene Branches und Arbeitskopien. Lege weitere Worktrees nur für parallele Arbeit im Projektordner an. Prüfe am Ende den Bedarf. Verschiebe oder lösche sie nur mit Zustimmung.
- Halte Feature, Branch, Prüfstand mit Voraussetzungen, Integrationsziel, Abnahmeweg und letzten bestätigten Sicherungsstand getrennt fest. Prüfe auf dem Arbeitszweig, soweit möglich. Nach technischer Prüfung kann das nächste beauftragte Ticket beginnen, wenn alle Voraussetzungen und nötigen Entscheidungen vorliegen.
- Sichere eigene geprüfte Zwischenstände regelmäßig per Commit und autorisiertem Push auf den Feature-Branch. Prüfe vorher Ziel, mitgehende Commits und Automatisierungen, danach den Remote-Stand. Sende keine Tags mit. Bei ungeklärten Folgen sichere lokal und benenne die Lücke.
- Standard ist die persönliche Gesamtabnahme. Technische Abnahme genügt nur nach Vereinbarung. Vereinfache die Freigabe für gemeinsame Komponenten, Fachlogik, Abhängigkeiten oder Datenstrukturen nicht.
- Prüfe vor Merge-Empfehlung und Integration Nachträge, tatsächliche Voraussetzungen und Freigabe. Kläre Widersprüche vor der betroffenen Entscheidung. Integriere den geprüften Stand erst nach Abnahme per Merge-Commit in `main`, ohne Squash oder Fast-Forward. Übernimm Prototypen nur auf ausdrückliche Entscheidung. Versionsfreigabe, Release, Tag, Testverteilung, Veröffentlichung und Deployment brauchen jeweils einen eigenen Auftrag.

## Projektarbeit

- Beschränke Änderungen auf das vereinbarte Ziel. Vermeide ungefragte Refaktorierungen, spekulative Abstraktionen und zusätzliche Funktionen.
- Unterteile größere Vorhaben in einzeln überprüfbare Schritte. Arbeite den nächsten Schritt aus, sobald seine Voraussetzungen bekannt sind. Halte Entscheidungen, die spätere Schritte betreffen, im bestehenden Ticket oder Issue des Projekts fest.
- Triff reversible Entscheidungen innerhalb des Auftrags selbst. Liegt eine Entscheidung beim Nutzer, erläutere, was davon abhängt, und arbeite an den unabhängigen Teilen weiter.
- Sieht das Projekt mehrere Mitwirkende vor, gib jeder Person oder jedem Agenten eine abgegrenzte Aufgabe, die relevanten Dateien, die Abhängigkeiten und eine Abnahmeprüfung. Führe gleichzeitige Änderungen getrennt aus und prüfe das gemeinsame Ergebnis nach der Integration.

## Prüfen und übergeben

Wähle den kleinsten aussagekräftigen Nachweis für die vereinbarten Anforderungen. Ein Nachweis kann mehrere Kriterien abdecken. Setze keine pauschalen Coverage-Ziele und schreibe keine Tests auf Vorrat. Berücksichtige konkrete Risiken und verbindliche Projektvorgaben.

Nutze den üblichen Einstieg und repräsentative Daten. Probiere bei Änderungen an der Oberfläche die betroffene Bedienhandlung in der vorgesehenen Darstellungsgröße aus. Ergänze einen gezielten Regressionstest, wenn der Fehler durch die vorhandenen Tests unentdeckt bliebe. Verwende entbehrliche Testdaten für Vorgänge, die gespeicherte Daten verändern.

Gleiche vor der Abnahme den vorgelegten Stand mit dem gesamten Auftrag einschließlich aller Nachträge ab. Nenne Beobachtungen, offene Fehler und Prüflücken. Wiederhole betroffene Prüfungen, wenn ältere Nachweise den Stand nicht mehr zeigen. Vermerke die persönliche Abnahme erst, wenn die zuständige Person das Ergebnis ausprobiert und ausdrücklich angenommen hat. Halte technische Prüfung, persönliche Abnahme, Integration und Veröffentlichung getrennt fest.

Halte dich für Commits, Pushes und Releasefreigaben an die Projektregeln. Prüfe vor dem Teilen die zum Commit vorgemerkten Änderungen und ihre Dateiliste. Halte persönliche Kennungen, lokale Pfade, Zugangsdaten und unbearbeitete Nutzerdateien aus geteilten Änderungen heraus.
