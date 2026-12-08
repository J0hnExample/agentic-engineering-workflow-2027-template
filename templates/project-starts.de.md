# Vom Projektziel zum ersten Ticket

[English](project-starts.md) · [Auswahl](../README.de.md)

Wähle für den nächsten nutzbaren Stand einen Ablauf. Ein Simulator kann eine Weboberfläche haben und eine Pipeline eine App ausliefern. Beim jeweiligen Arbeitsschritt entscheidet der Zweck über die nötigen Prüfungen.

## Planung und Anforderungen

> Ich beginne [Projekt] für [Nutzerkreis]. Eine Person soll [Handlung] ausführen und [Ergebnis] beobachten können. Beginne mit der Planung. Prüfe den Bestand, geeignete Beispiele und das Zielsystem. Probiere bei einem bestehenden Produkt den üblichen Einstieg aus. Halte die kleinste durchgängige Funktion, ihre Anforderungen, Randbedingungen und offenen Entscheidungen fest. Welche Annahmen kann ein Prototyp prüfen? Welche Entscheidung liegt bei mir? Skizziere die Abhängigkeiten und konkretisiere das erste Ticket. Lege mir den Plan vor der Implementierung zur Durchsicht vor.

Gib zu jeder Anforderung ein beobachtbares Beispiel an. Für eine wesentliche Architekturentscheidung gehören die betrachteten Alternativen, die Begründung und ein Anlass zur Neubewertung in den Projektstand. Verknüpfe anschließend Anforderung, betroffene Schnittstelle, Ticket und Abnahme. Halte Umsetzung, beobachteten Testbefund und ein noch ausstehendes menschliches Urteil einzeln fest.

> Setze die vereinbarten Anforderungen aus [Plan] für [Ticket oder freigegebene Folge] um. Protokolliere an jeder Ticketgrenze so viel, dass eine neue Sitzung den Befund wiederholen kann. Übergib an der ersten offenen Entscheidung, für die eine andere Rolle zuständig ist.

<a id="cryptography"></a>

## Post-Quanten-Kryptografie für alle Projektarten

Kläre beim Einstieg, über welche Verbindungen schutzbedürftige Daten fließen, wer gespeicherte Kopien entschlüsseln kann und welchen Signaturen ein Client vertraut. Die Vorgabe gilt für Spiele, Simulatoren, Pipelines und Apps gleichermaßen. Ein Offline-Werkzeug ohne solche Schnittstellen braucht dafür keinen zusätzlichen Dienst. Erfasse bei bestehenden Projekten auch ausgelieferte Clients, ältere Sicherungen und externe Anbieter.

| Einsatz | Was das Ticket belegen muss |
| --- | --- |
| Verbindungen | Schütze jede Netzstrecke, über die vertrauliche Daten fließen, auch hinter einem Proxy. Nutze eine gepflegte Protokollimplementierung mit standardisierter Post-Quanten-Schlüsselvereinbarung. Nutze bei TLS die Version 1.3 mit einer standardisierten hybriden Gruppe wie `X25519MLKEM768`. Prüfe auf jeder verschlüsselten Teilstrecke bei einem neuen Handshake die Identität der Gegenstelle, erfasse die ausgehandelte Gruppe und führe eine normale Anwendungsaktion aus. Bietet die Gegenstelle nur klassische Verfahren an, muss die Verbindung vor dem Austausch von Anwendungsdaten scheitern. An einem TLS-terminierenden Proxy sind beide Teilstrecken zu prüfen. |
| Speicherung und Wiederherstellung | Nutze für vertrauliche Dateien, Datenbanken und Sicherungen die gepflegte Verschlüsselung der Plattform. Die Daten selbst werden weiterhin symmetrisch verschlüsselt. Wo öffentliche Schlüssel die Datenschlüssel schützen oder verteilen, ist auch dafür Post-Quanten-Schutz erforderlich. Stelle eine Testsicherung über den vorgesehenen Wiederherstellungsweg wieder her. Erfasse aufbewahrte Kopien, deren Datenschlüssel allein durch ein quantenanfälliges Public-Key-Verfahren wie RSA geschützt sind. |
| Identitäten und Signaturen | Prüfe, wie der tatsächliche Client Gegenstellen, Releases und Updates authentisiert. Sind digitale Signaturen erforderlich, verwende ein unterstütztes, standardisiertes Post-Quanten-Verfahren wie ML-DSA. Prüfe die Vertrauenskette auf dem vorgesehenen Client. Er muss eine gültige Signatur akzeptieren und eine ungültige zurückweisen. Kann der Client eine Zertifikatskette oder ein Store-Update allein anhand klassischer Signaturen akzeptieren, bleibt das auch bei hybrider Schlüsselvereinbarung eine offene Anforderung. |

Kann ein benötigter Client, ein Protokoll oder ein Anbieter die Vorgabe noch nicht erfüllen, bleibt das betroffene Freigabekriterium offen. Halte fest, wovon es abhängt, wer zuständig ist und wann eine erneute Prüfung sinnvoll ist. Ein stiller Rückfall auf rein klassische Verfahren und ein selbst entworfenes Ersatzprotokoll sind ausgeschlossen. Prüfe bei TLS-Signaturen sowohl das Zertifikatsformat als auch den Standardisierungsstand der Signatur im Handshake. Wiederhole die Prüfung bei einem Wechsel von Client, Bibliothek oder Anbieter.

[Hybride TLS-Gruppen der IETF](https://www.rfc-editor.org/rfc/rfc10024.html#section-7.1) · [NIST-Empfehlungen zur Schlüsselkapselung](https://csrc.nist.gov/pubs/sp/800/227/final) · [ML-DSA-Signaturen nach NIST](https://csrc.nist.gov/pubs/fips/204/final) · [IETF-Status für ML-DSA in TLS](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/)

## Webanwendung

> Wähle das [Einsatzprofil](web-profiles.de.md) für die vereinbarte Verteilung. Verfolge die erste Handlung von der Oberfläche durch die Fachlogik bis zum Speicher. Lege fest, wo welche Eingabe geprüft wird, welche Fehler die Oberfläche erreichen und wie sich der letzte gültige Zustand wiederherstellen lässt. Nutzt der Ablauf eine API, übernimm die passenden [Prüfungen für Eingaben und Antworten](web-profiles.de.md#api-checks) ins Ticket für den Endpunkt. Implementiere einen vollständigen Ablauf und prüfe ihn am üblichen Einstieg mit repräsentativen Daten und einem gezielten Fehlerfall. Dokumentiere die Nachweise des gewählten Profils.

## Spiel

> Benenne die zentrale Spielhandlung und die Frage, die der nächste spielbare Stand beantworten soll. Sammle neue Ideen im Backlog. Halte zu jedem Vorschlag fest, welchen Beitrag er leistet, welche Steuerung, Level, Spielstände oder Leistungsgrenzen betroffen sind und welche Arbeit dafür weichen müsste. Entscheide vor der Aufnahme in den Meilenstein, ob du ihn erprobst, zurückstellst oder verwirfst. Halte Versuche klein und rücknehmbar.

Zu jedem Gameplay-Ticket gehören ein spielbarer Stand oder Startbefehl, das Eingabegerät, eine wiederholbare Szene und eine Frage an die spielende Person. Kann sie nach der Änderung der Sprunghöhe verlässlich auf derselben Kante landen? Dokumentiere Kollisionstest und Spielerurteil einzeln. Überarbeite das Ticket oder nimm es ab, bevor abhängige Änderungen am Spielgefühl beginnen. Unabhängige technische Tickets mit eindeutigen Prüfungen können als vereinbarte Folge weiterlaufen.

## Simulator

> Beginne mit der fachlichen Frage und dem Einsatzbereich, in dem das Modell glaubwürdige Antworten liefern soll. Skizziere das konzeptionelle Modell vor der Aufteilung der Arbeit. Bestimme für jede Zustandsgröße das verantwortliche Teilsystem, seine Ein- und Ausgaben, Einheiten, Bezugssysteme, Zeitschritte, Ereignisreihenfolge und Rückkopplungen. Halte die Annahmen an den Kopplungen fest und wer sie prüfen kann. Ordne die Arbeit nach Abhängigkeiten und den größten fachlichen Unsicherheiten.

Ein Tank mit Pumpe, Sensor und Regler liefert ein Beispiel. Prüfe zuerst die Massenbilanz bei festem Zufluss. Ergänze danach den Sensor mit bekanntem Abtastintervall. Schließe den Regelkreis, sobald die Reaktion ohne Rückkopplung verstanden ist. Jeder Schritt läuft im selben Referenzszenario. Bei einer Änderung des Abtastintervalls sind auch Reglerreaktion und resultierender Füllstandsverlauf erneut zu prüfen.

| Entscheidung | Nachweis für den nächsten Schritt |
| --- | --- |
| Löst die Implementierung das spezifizierte Modell korrekt? | Vergleiche eine Komponente mit einer bekannten Lösung. Prüfe Erhaltung, Grenzen und Einheiten. Verkleinere bei relevantem numerischem Fehler versuchsweise den Zeitschritt. |
| Bildet das Modell das betrachtete System für den vorgesehenen Zweck ausreichend ab? | Vereinbare Referenzbeobachtung und Toleranz mit einer fachkundigen Person. Nutze verfügbare unabhängige Validierungsdaten. Halte Unsicherheit, Kalibrierbereich und offene Abweichungen fest. |
| Kann die gekoppelte Änderung in den Referenzstand? | Benenne betroffene vor- und nachgelagerte Schnittstellen. Führe die Referenzszenarien durchgängig aus und erkläre Abweichungen. Versioniere Modell, Löser, Eingaben und Konfiguration zusammen mit den Ergebnissen. |

Eine geänderte physikalische Annahme braucht die erneute Modellprüfung. Für eine korrigierte Beschriftung kann eine Bedienprüfung genügen. Wenn Forschungsergebnisse von der Simulation abhängen, ergänze die Reproduktionsprüfung aus dem [Forschungsprofil](web-profiles.de.md#research). [Fachreferenz zur Glaubwürdigkeit von Modellen und Simulationen](https://standards.nasa.gov/standard/nasa/nasa-std-7009)

## Pipeline

**Prompt für die Entwicklung**

> Entwickle [Pipeline], um [Eingabe] in [beobachtbares Ergebnis] zu überführen. Lege versionierte Eingaben, erlaubte Ressourcen und Aktionen, Ausgaben, Fehlerzustände, Wiederaufnahme und unabhängige Abnahme fest. Baue und prüfe mit Wegwerfdaten, einschließlich eines erwarteten Fehlers und einer Wiederholung. Übergib der Betriebsrolle einen eigenen Einstieg und eine Bedienanleitung zur geprüften Version. Halte fest, für welchen Echtbetrieb noch eine Freigabe aussteht.

**Prompt für den Betrieb**

> Betreibe [geprüfte Version] für [vereinbarte Eingaben und Laufumfang] nach [Bedienanleitung]. Prüfe Eingabe und Konfiguration, führe die freigegebenen Schritte aus und bewahre Zwischenstände auf. Berichte das beobachtete Ergebnis. Nutze die vereinbarten Abbruch- und Wiederholungsregeln. Erfordert ein Fehler eine Änderung an der Pipeline, übergib der Entwicklung den betroffenen Schritt, die Eingabereferenz und den Beleg. Steige nach der Prüfung der reparierten Version am dokumentierten Kontrollpunkt wieder ein.

Untersucht die Pipeline einen weiteren Agenten, erhält dieser seinen Auftrag und die erlaubten Werkzeuge. Erwartete Lösung und unabhängige Prüfdaten verbleiben bei der Auswertung. Erfasse, ob eine Antwort ankam, der Prozess endete und das Ergebnis die fachliche Prüfung bestand.

## Mehrere Implementierungstickets

> Bearbeite [benannte Tickets] in Abhängigkeitsreihenfolge. Halte für jedes Ticket Ausgangszustand, Einstieg, Abnahmeverantwortung und Stoppbedingung fest. Führe seine Einzelprüfung vor dem Übergang durch. Bei vereinbarten maschinellen Nachweisen darfst du automatisch fortfahren. Unterbrich die abhängige Folge bei fehlgeschlagener Prüfung, geändertem Vertrag, fehlender Voraussetzung oder ausstehender menschlicher Entscheidung. Melde das Ticket und führe unabhängige freigegebene Arbeit fort. Prüfe am integrierten Stand den durchgängigen Ablauf.

Eine Backend-Folge kann eine Migration, den API-Leseweg und das Wiederverbinden des Clients umfassen. Prüfe einen bestehenden Datensatz nach der Migration, einen gültigen und einen fehlenden Datensatz über die API sowie eine unterbrochene und wiederholte Clientanfrage. Öffne anschließend die Anwendung erneut und lies denselben Datensatz. Wähle Schutzmaßnahmen passend zur Operation. Bei einer wiederholten Buchung zählt die Vermeidung von Duplikaten, beim Lesen die Zugriffsprüfung, bei langen Aufträgen das sichere Unterbrechen und begrenzte Wiederholen.
