<a id="ein-profil-für-die-webanwendung-wählen"></a>

# Anwendungsprofile für lokale Software, Web, Forschung und App-Stores

[English](web-profiles.md) · [Projekteinstieg](../README.de.md)

Wer nutzt die Anwendung am Ende dieser Phase, wo läuft sie und was hängt von ihren Ergebnissen ab? Halte die Auswahl und die erste Prüfung im Ticket fest. Für eine Forschungsapp im Store kombiniere die Forschungs- und Store-Prüfungen. Auch auf einem einzelnen Rechner können sensible Daten Zugriffsbeschränkungen, Löschregeln und geschützte Sicherungen erfordern.

Für Formulare und APIs gelten die [Prüfungen für Eingaben, Antworten und Secrets](#api-checks). Für verschlüsselte Verbindungen, gespeicherte Daten oder Signaturen gelten die [Kryptografieregeln](project-starts.de.md#cryptography).

<a id="local"></a>

## Persönlicher lokaler Prototyp

**Plane** eine nützliche Handlung für eine Person auf einem Gerät. Braucht die Oberfläche einen Server, lasse ihn standardmäßig nur über Loopback lauschen. Trenne im Code Oberfläche, fachliche Regeln und Speicherung. Alle drei können im selben Prozess laufen.

**Prüfe** die eigentliche Handlung und eine ungültige Eingabe. Bei einem zustandslosen Rechner korrigiere die Eingabe und wiederhole die Berechnung. Speichert die Anwendung Daten, öffne einen gespeicherten Stand erneut und erprobe mit einer Wegwerfkopie einen fehlgeschlagenen Schreibvorgang. Die Person soll den Fehler erkennen und ihren letzten gespeicherten Wert wiederfinden. Sobald eine weitere Person oder ein Netzwerkclient zugreifen soll, prüfe die Vertrauensgrenze erneut.

<a id="hosted"></a>

## Gehostete Webanwendung

**Plane** den Betrieb des gemeinsamen Dienstes im internen Netz oder im Internet. Wer betreibt ihn und unter welcher Adresse ist er erreichbar? Lege für einen Teamkalender fest, wer welche Termine sehen oder ändern darf. Halte im ersten Ticket den Weg vom Browser über die API bis zum Speicher fest. Vereinbare mit dem Betrieb, wie sich Ausfälle erkennen und Daten wiederherstellen lassen. Wähle bei Bedarf konkrete Anforderungen aus einer benannten [OWASP-ASVS-Version](https://asvs.owasp.org/).

**Prüfe** in der Testumgebung eine alltägliche Handlung. Ändere mit einem Testkonto einen Termin und öffne ihn nach dem Neuladen erneut. Bei privaten Terminen prüfe mit einem zweiten Konto, dass es den Termin weder lesen noch ändern kann. Spiele eine Sicherung zurück, wenn Nutzer auf diese Daten angewiesen sind.

<a id="research"></a>

## Lokale wissenschaftliche Anwendung

**Plane** die Auswertung anhand der Forschungsfrage. Begründe fachlich, welches Ergebnis du erwartest. Halte Herkunft und zulässige Nutzung der Eingaben, Einheiten, Methode, Parameter, Softwarestand und Ausführungsumgebung fest. Vereinbare eine Toleranz, wenn die numerische Genauigkeit das Ergebnis beeinflusst. Bestimme, wen Erhebung, Auswertung und Veröffentlichung betreffen und welche Prüfung die Einrichtung dafür vorsieht. [Ethische Leitlinien der GI zu Forschung und Verantwortung](https://gi.de/ueber-uns/organisation/unsere-ethischen-leitlinien)

**Prüfe** einen kleinen Referenzdatensatz in einer frischen Umgebung vom Import bis zum Export. Vergleiche die Ausgabe mit einem unabhängig bestimmten Ergebnis. Dokumentiere Abweichung, Unsicherheit und den geprüften Gültigkeitsbereich der Methode. Nutze diese Angaben, um ein Ergebnis nach einer Softwareänderung zu reproduzieren. GI und de-RSE empfehlen eine Auswahl nach Einsatzzweck und angestrebter Reife. [GI/de-RSE-Musterleitlinie für Forschungssoftware, Abschnitte 3.2–3.4](https://dl.gi.de/handle/20.500.12116/45664) · [DFG-Prinzipien für Forschungssoftware](https://www.dfg.de/de/grundlagen-themen/digitale-themen/forschungssoftware/prinzipien)

<a id="public-research"></a>

## Wissenschaftliche Software oder Ergebnisse veröffentlichen

**Plane** zusätzlich zu den [Forschungsprüfungen](#research) eine zitierbare Version mit Lizenz, freigabefähigen Beispielen und einer Anleitung zur Reproduktion. Kläre die Rechte an den Daten. Läuft die Anwendung als Dienst, gelten auch die Prüfungen für eine [gehostete Webanwendung](#hosted).

**Prüfe** mit den zur Veröffentlichung vorgesehenen Dateien, ob sich das Beispiel allein nach der Anleitung reproduzieren lässt. Halte bei einem Dienst für Rechenaufträge auch im Ticket fest, wie er auf eine ungültige Eingabe und einen erneuten Versuch nach einer Unterbrechung reagiert.

<a id="store"></a>

## Dauerhaft gepflegte App im Store

**Plane** ab der ersten Veröffentlichung Signierung, Versionierung, Datenmigration, Aktualisierung der Abhängigkeiten und Zuständigkeit für den Support. Erfasse Berechtigungen, Datenflüsse und das Verhalten eingebundener SDKs. Prüfe vor der Einreichung die aktuellen Store-Regeln für Produkt, Zielgruppe, Veröffentlichungskanal und Entwicklerkonto. Google Play dient hier als Beispiel. Gleiche dort die Datenschutzerklärung und die Angaben zur Datensicherheit mit der ausgelieferten App ab. Geschlossene und offene Tests sowie die Produktion erfordern die Angaben in der Regel auch ohne Datenerhebung. Ein ausschließlich interner Test ist von diesem Formular ausgenommen. [Google Play zur Datensicherheit](https://support.google.com/googleplay/android-developer/answer/10787469?hl=de) · [Kontospezifische Testvorgaben](https://support.google.com/googleplay/android-developer/answer/14151465?hl=de)

**Prüfe** das signierte Release auf einem unterstützten Gerät. Prüfe zuerst eine Neuinstallation. Bei einem Update installiere es über die vorige Version mit repräsentativem Datenbestand und prüfe die Migration. Benenne die Zuständigen für Freigabe und Störungen. Übe für ein fehlerhaftes Update, die weitere Verteilung anzuhalten und betroffenen Geräten eine korrigierte, höhere Version auszuliefern. [Android-Signierung](https://developer.android.com/studio/publish/app-signing) · [Android-Versionierung](https://developer.android.com/studio/publish/versioning) · [Gestaffelte Updates bei Google Play](https://support.google.com/googleplay/android-developer/answer/6346149?hl=de)

<a id="api-checks"></a>

## Was darf die API annehmen und was darf sie zurückgeben?

Lege das für eine konkrete Handlung fest, etwa das Umbenennen eines gespeicherten Berichts. Welche Felder darf der Aufrufer senden? Welche Felder darf er zurückbekommen? Wähle die folgenden Prüfungen passend zu den Bestandteilen des Projekts.

| Übergang | Abnahme |
| --- | --- |
| Formular und API | Erlaubte Felder, Typen, Längen, Wertebereiche und Auswahlwerte festlegen. Das Formular prüft sie für eine sofortige Rückmeldung. Der Server prüft sie unabhängig davon vor einer Abfrage oder Datenänderung. Unbekannte Schreibfelder zurückweisen. Benennen URL und Anfrageinhalt verschiedene Berichte, die Anfrage ablehnen und beide ursprünglichen Titel prüfen. [Eingabevalidierung](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) |
| Datenbank und Anzeige | Werte als Parameter an Datenbankabfragen binden. Eine wählbare Sortierung auf festgelegte Spalten abbilden. Freitext bei der Ausgabe passend zum jeweiligen Kontext kodieren. Ein zulässiger Titel wie *Wie geht's weiter?* muss sich mit Apostroph speichern und unverändert wieder öffnen lassen. [Schutz vor SQL-Injektion](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) · [Sichere Textausgabe](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) |
| Sitzung und Berechtigung | Eine Änderung, die dem Eigentümer vorbehalten ist, mit dessen Konto, einem zweiten Konto und abgemeldet versuchen. Nur der erste Schreibzugriff gelingt. Nach jeder Ablehnung den Datensatz erneut lesen. Bei Anfragen mit Zugangsdaten über mehrere Origins hinweg nur benötigte Frontend-Origins freigeben. Jede geschützte Operation prüft die Berechtigung selbst. [Autorisierung](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) |
| Antwortinhalt und Header | Nur Felder ausgeben, die der Aufrufer sehen darf. Passwörter, Passworthashes, Dienstzugangsdaten, Stacktraces, Datenbankfehler, interne Hostnamen, Dateipfade und Versionsbanner aus öffentlichen Antworten heraushalten. Das gilt auch für Fehlerseiten und Header des Proxys. Eine zufällige Vorgangskennung kann dem Support den zugehörigen geschützten Diagnoseeintrag erschließen. [REST-Sicherheit](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) · [Fehlerdetails in HTTP-APIs](https://www.rfc-editor.org/rfc/rfc9457.html#section-5) |

**HTTP-Vertrag.** Im folgenden Beispiel erhält eine syntaktisch fehlerhafte Anfrage `400`, ein ungültiger Feldwert bei korrekter Syntax `422` mit einem Feldhinweis und ein Konflikt mit einem vorhandenen Titel `409`. Für bestehende APIs gilt der vereinbarte Vertrag. Fehlen für eine geschützte Ressource gültige Zugangsdaten, gehört zu `401` eine passende `WWW-Authenticate`-Challenge. Fehlt einem angemeldeten Nutzer die Berechtigung, passt `403`. Soll die Existenz eines Objekts vertraulich bleiben, erhalten fehlende und unzugängliche Objekte dieselbe öffentliche `404`-Antwort. Setze bei sensiblen Ablehnungen `Cache-Control: no-store`, auch in beiden Fällen einer solchen Abfrage. Nach erfolgreichem Umbenennen kann die API `204` ohne Antwortinhalt liefern. Bei einem unerwarteten Anwendungsfehler genügt ein neutraler Hinweis mit `500`. [HTTP-Semantik](https://www.rfc-editor.org/rfc/rfc9110.html#section-15) · [HTTP-Caching](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2.2.5)

**Ticketbeispiel · Bericht umbenennen.** Lege zwei Testberichte in einem Ordner an, in dem jeder Titel nur einmal vorkommen darf.

1. Gib im Formular einen zu langen Titel ein. Prüfe, dass der Hinweis am Titelfeld den eingegebenen Wert auslässt und beim Absenden keine Anfrage ausgelöst wird.
2. Sende denselben Titel als Eigentümer direkt an die laufende API. Prüfe auf `422` und einen Feldfehler für `title`, der den eingegebenen Wert auslässt. Sieht deine API dafür `400` vor, prüfe genau diesen Code. Ein Test auf beliebige `4xx` würde auch bei einer abgelaufenen Anmeldung bestehen. Lies den Bericht erneut und prüfe, ob er noch seinen ursprünglichen Titel trägt. [Antwortprüfungen mit RestMatcher](https://gitlab.bht-berlin.de/nodepackages/restmatcher/-/blob/main/README.md)
3. Gib im Formular den Titel des zweiten Berichts ein. Er besteht die lokalen Prüfungen. In diesem Beispiel meldet die API den Titelkonflikt mit `409`. Prüfe, dass das Formular den Serverhinweis am Titelfeld zeigt und zur Korrektur offen bleibt. Wähle einen freien Titel, warte auf die Speicherbestätigung der API und prüfe beim erneuten Öffnen, ob der Bericht den neuen Titel trägt. Mit einer simulierten Antwort lässt sich das Formular einzeln prüfen. Für die Ticketabnahme läuft der gesamte Weg über die echte API.

Gibt es einen öffentlichen Reverse-Proxy, wiederhole die Ablehnung über den Proxy der Testumgebung und prüfe dort auch eine vom Proxy erzeugte Fehlerantwort. Halte den empfangenen Status, die Header und den Inhalt ohne vertrauliche Daten im Ticket fest.

**Antworten auf Kontoänderungen.** Verwaltet die Anwendung Konten, lege über die API ein Testkonto an und ändere es anschließend. Gleiche die tatsächlich zurückgegebenen JSON-Felder einschließlich verschachtelter Objekte mit dem vereinbarten Antwortschema ab. Passwort- und Hashfelder wie `password` und `passwordHash` müssen ganz fehlen. Auch ein Feld mit `null` oder einem maskierten Wert lässt den Test scheitern. Prüfe bei `204` den leeren Antwortinhalt. Bietet die API auch eine Kontoansicht an, prüfe deren Felder bei einem berechtigten Abruf. Verwende ein Wegwerfpasswort und prüfe, dass sein Wert in Fehlermeldungen sowie in Anwendungs- und Proxy-Logs fehlt.

**Anmeldung.** Vergleiche mit synthetischen Zugangsdaten ein unbekanntes Konto und ein falsches Passwort. Öffentlicher Status und Meldung sollen gleich, Header und Verarbeitungszeit vergleichbar sein. Vermeide einen schnellen Abbruch bei unbekannten Konten. [Authentifizierung](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#authentication-and-error-messages)

**Anmeldeversuche begrenzen.** Begrenze bei gehosteten Diensten wiederholte Fehlversuche serverseitig, etwa durch zunehmende Wartezeiten. Prüfe in der Testumgebung, ob die Begrenzung greift und der rechtmäßige Nutzer nach der Wartezeit wieder Zugang erhält. Halte einen sicheren Weg zur Kontowiederherstellung offen. [OWASP zur Begrenzung von Anmeldeversuchen](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#login-throttling)

**Sitzungscookies und CSRF.** Prüfe am tatsächlich ausgegebenen Sitzungscookie `Secure`, `HttpOnly` und einen expliziten, zum Anmeldeablauf passenden `SameSite`-Wert. Nutze `Strict` oder `Lax`, soweit der Ablauf es erlaubt. Bei Cookie-Anmeldung prüfe den CSRF-Schutz für Änderungen zusätzlich. Verwendet das Framework CSRF-Tokens, muss es eine Änderung ohne gültiges Token ablehnen. Prüfe, dass der gespeicherte Wert unverändert bleibt und die reguläre Änderung gelingt. [Sitzungsverwaltung](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#samesite-attribute) · [CSRF-Schutz](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

**Secrets im Betrieb.** Dienstzugangsdaten zur Laufzeit aus einer geschützten Quelle bereitstellen, den Zugriff auf die benötigte Komponente beschränken und Verantwortliche für Wechsel und Widerruf benennen. Echte Secrets bleiben außerhalb von Git und ausgelieferten Dateien. Fehlt ein Signaturschlüssel, müssen geschützte Aktionen gesperrt bleiben. In einer Wegwerfumgebung einen synthetischen Wert als Server-Secret setzen. Prüfen, dass er in Client-Bundles, Erfolgs- und Fehlerantworten, Anwendungs- und Proxy-Logs, Chats und Tickets fehlt. Für dieses Ticket genügen in gewöhnlichen Fehlerprotokollen Ereignis, Ergebnis und Vorgangskennung. Prüft die Anwendung selbst Passwörter, speichert sie gesalzene Hashes aus einer dafür vorgesehenen Passwort-Hashfunktion. [Secrets-Verwaltung](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) · [Passwortspeicherung](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

## Prüfungen von der Anforderung bis zur Wartung

Vereinbare bei einem öffentlichen Dienst oder Store-Produkt schon in der Planung, welcher Nachweis den nächsten Schritt erlaubt. Halte den Befund am betroffenen Ticket fest. Bei einem kleinen Prototyp genügen die Prüfungen, die sein erster nutzbarer Ablauf erfordert.

| Zeitpunkt | Nachweis für den nächsten Schritt |
| --- | --- |
| Anforderungen und Entwurf | Datenflüsse, Vertrauensgrenzen, Rollen, Aufbewahrung, erwartete Fehler und Wiederherstellungsziele festlegen. Jede wesentliche Anforderung erhält ein Abnahmebeispiel. Oberfläche, Fachlogik, Speicher und externe Anbindungen so trennen, dass sich ihre Übergänge prüfen lassen. |
| Implementierung | Eingaben an der empfangenden Grenze validieren. Bei Schreibzugriffen ungültige Anfragen sowie Unterbrechung und Wiederholung prüfen. Externe Aufrufe zeitlich begrenzen. Wo es Rollen gibt, die Zugriffsverweigerung testen. Diagnosen ohne vertrauliche Daten und Zugangsdaten erfassen. |
| Integration | Ein versioniertes Artefakt bauen. Den regulären Ablauf in einer Testumgebung mit der tatsächlichen Speicheranbindung prüfen, einschließlich eines Updates bestehender Daten. Bei Fehlern in Datenintegrität oder Betriebsbereitschaft die Freigabe anhalten. Beim Dienst den Ausfall und die Rückkehr einer Abhängigkeit im Staging erproben. |
| Auslieferung und Wartung | Das geprüfte Artefakt nach der vorgesehenen Abnahme ausliefern. Berechtigungen, festgelegte Abhängigkeiten und den Ausschluss von Entwicklungsendpunkten am Release prüfen. Eine kompatible Vorgängerversion oder eine geprüfte Vorwärtskorrektur vorsehen, die Wartung zuordnen und den Anlass für die nächste Updateprüfung festhalten. |

## Vor der Veröffentlichung – Datenschutz und Lieferumfang

Prüfe den genauen Lieferumfang einschließlich aller Dateien, Archive, Testdaten, Dokumentation und Git-Objekte. Untersuche auch Autoren- und Committerfelder, Nachrichten, Dateihistorie und Tags auf persönliche Angaben und Zugangsdaten. Selbst ein neutraler letzter Commit kann frühere Commits mitveröffentlichen. Halte die geprüfte Revision fest und hole die vorgesehene Freigabe ein. Bewahre private Prüfunterlagen getrennt von der öffentlichen Lieferung auf.
