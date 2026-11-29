# Handbuch für den Codex-Bewerbungsstarter

Dieses Handbuch führt dich von der ersten lokalen Einrichtung bis zum Gesprächsbriefing. Die mitgelieferte Excel-Datei ist leer. Du ergänzt deine Unterlagen in deiner eigenen Arbeitskopie.

## 1. Vorlage herunterladen und in Codex öffnen

1. Lade auf GitHub über **Code → Download ZIP** die Vorlage herunter oder verwende das weitergegebene ZIP-Paket.
2. Entpacke die Datei in einen privaten Ordner, beispielsweise `Dokumente/Bewerbungen`. Öffne in Codex den Ordner, in dem `AGENTS.md`, `README.md` und `Bewerbungsuebersicht.xlsx` direkt liegen.
3. Starte eine neue Unterhaltung im Projekt und verwende den Einrichtungs-Prompt aus [PROMPTS.md](PROMPTS.md). Prüfe, ob Codex die Excel-Datei und die vorhandenen Ordner findet.
4. Lege deine Originale in `Lebenslauf/`, `Arbeitszeugnisse/` und `Zertifikate/` ab. Speichere pro Stelle die Ausschreibung in `Stellenausschreibungen/`, am besten inklusive Kennziffer und ursprünglicher URL.

`AGENTS.md` hält den Ablauf für neue Unterhaltungen in diesem Ordner fest. Die Datei startet keine Hintergrundaufgabe. Projektregeln kannst du lokal anpassen, etwa um Statusbezeichnungen oder zusätzliche Excel-Spalten zu vereinbaren.

## 2. Werkzeuge und Zugriffe prüfen

| Aufgabe | Werkzeug oder Skill | Alternative |
|---|---|---|
| Lebenslauf bearbeiten | Dokumente-Skill für Word | Textentwurf im Chat zur manuellen Übernahme |
| Nachweise lesen und Anschreiben prüfen | PDF-Skill | Relevante Auszüge bereitstellen, fertige PDF selbst kontrollieren |
| Bewerbungsübersicht pflegen | Tabellen-Skill für lokale Excel-Dateien | Vorgeschlagene Zeilenänderung in Excel übernehmen |
| Posteingang prüfen | Gmail- oder Outlook-Verbindung | Relevante Nachricht im Chat bereitstellen |
| Gespräch vorbereiten | Webrecherche und gespeicherte Unterlagen | Offizielle Unternehmensquellen selbst bereitstellen |

Die verfügbaren Werkzeuge hängen von deiner Codex-Umgebung ab. Prüfe vor der Einrichtung einer täglichen Aufgabe mit einem manuellen Lauf, ob das Postfach erreichbar ist und Änderungen im richtigen lokalen Projektordner gespeichert werden können.

## 3. Lebenslauf aus belegten Angaben aufbauen

Nutze Prompt 2 für einen vollständigen Basislebenslauf. Gib Codex deine gewünschte Zielrolle und benenne die aktuelle Lebenslauffassung. Lass Aufgaben, Verantwortlichkeiten, Technologien, Zeiträume und Zertifikate mit den Nachweisen abgleichen. Prüfe bei jeder neu formulierten Leistung, ob sie sich aus deinen Unterlagen oder aus deiner bestätigten Erfahrung ableiten lässt. Für unklare Zeiträume oder abweichende Berufsbezeichnungen gibst du die korrekte Angabe vor.

Speichere die freigegebene Fassung als bearbeitbares Word-Dokument und als PDF. Eine zielgerichtete Variante kann einschlägige Erfahrungen weiter oben platzieren. Überprüfe vor der Freigabe, ob Daten und Zertifizierungsstände mit dem Basislebenslauf übereinstimmen und der Text auf jeder Seite vollständig sichtbar ist.

## 4. Eine Stelle bearbeiten

Als fiktives Beispiel dient die Stelle „IT-Systemadministrator (m/w/d), Kennziffer IT-2026-017“ bei der Musterbetrieb GmbH.

1. Speichere die Anzeige etwa als `Musterbetrieb_IT-Systemadministrator_IT-2026-017.pdf`.
2. Verwende Prompt 3. Nenne die Anzeige und die freigegebene Lebenslauffassung. Ergänze Gehaltswunsch, Eintrittstermin oder Ansprechpartner, falls diese Angaben für die Bewerbung erforderlich und bereits bestätigt sind.
3. Prüfe, ob das Schreiben die wichtigsten Anforderungen mit konkreten Beispielen verknüpft. Kontrolliere Empfänger, Kennziffer, Datum, Rechtschreibung und Layout. Lege die fertige PDF in `Anschreiben/` ab.
4. Kontrolliere danach die neue Excel-Zeile. Lässt du das Schreiben für dieselbe Ausschreibung überarbeiten, soll die Zeile wiederverwendet werden. Eine andere Kennziffer kann auf eine eigenständige Bewerbung hinweisen.

| Position in der Ausschreibung | Firma | Beworben am | Rückmeldung |
|---|---|---|---|
| IT-Systemadministrator (m/w/d), IT-2026-017 | Musterbetrieb GmbH | 29.11.2026 | Ausstehend |

„Beworben am“ bezeichnet hier das **Erstellungsdatum des Anschreibens**. Wenn du den Versand separat verfolgst, kannst du lokal „Gesendet am“ ergänzen. Bei späteren Rückmeldungen wird die Statuszelle derselben Zeile geändert. Prüfe anschließend, ob die Zeile im Filterbereich liegt und das Datum als Tag, Monat und Jahr dargestellt wird.

## 5. Posteingang und Antworten organisieren

Teste Prompt 5 zunächst manuell mit einer konkreten Nachricht oder einem begrenzten Zeitraum. Eine eindeutige Zuordnung gelingt am besten über Kennziffer und Position. Gibt es beim selben Unternehmen mehrere offene Bewerbungen, sollte Codex bei unklarem Betreff die Zuordnung zur Prüfung vorlegen. Ein neuer Hinweis sollte einen bereits bekannten Status nur dann ersetzen, wenn er den aktuellen Stand tatsächlich ändert.

Für einen täglichen Lauf richtest du in einer unterstützten Umgebung eine geplante Codex-Aufgabe ein. Wähle Uhrzeit und Zeitzone, etwa 08:30 Uhr in Europa/Berlin, und verwende den Ablauf aus Prompt 5. Prüfe beim ersten geplanten Lauf, ob die Aufgabe neue Nachrichten erkennen und auf die lokale Excel-Datei zugreifen kann. Fehlt der Dateizugriff, lass die Aufgabe die konkrete Änderung melden und wende sie in einer lokalen Unterhaltung mit Prompt 4 an. Bei einem fehlgeschlagenen Lauf sollte die nächste Prüfung wieder beim Zeitpunkt der letzten erfolgreichen Prüfung ansetzen.

Nutze Prompt 6 für Rückfragen, Terminbestätigungen und alternative Vorschläge. Prüfe den Empfänger, die tatsächliche Verfügbarkeit, die Zeitzone und zugesagte Anhänge. Du kannst den Text selbst übernehmen oder einen Entwurf im Mailprogramm speichern lassen. Der Versand erfolgt durch dich oder nach deiner ausdrücklichen Freigabe.

## 6. Einladung und Gesprächsbriefing

Sobald eine Einladung eindeutig zugeordnet ist, ändere die Excel-Rückmeldung auf „Einladung“. Prüfe, ob der Termin bereits feststeht oder bestätigt werden muss. Nutze dann Prompt 7 und die [Briefing-Vorlage](Vorlagen/Interviewbriefing.md).

- Halte Datum, Uhrzeit, Zeitzone, Ansprechpartner und den Teams-Link oder die Adresse aus der Einladung fest.
- Recherchiere das Firmenprofil anhand aktueller offizieller Quellen. Konzentriere dich auf die Geschäftsbereiche, Standorte oder Projekte, die für die Stelle relevant sind.
- Fasse die wichtigsten Aufgaben und Anforderungen aus der Ausschreibung zusammen.
- Greife die Schwerpunkte der tatsächlich verwendeten Fassung des Anschreibens auf. Bereite dazu zwei oder drei Beispiele vor, jeweils mit Ausgangslage, eigenem Beitrag und beobachtbarem Ergebnis.
- Notiere eigene Fragen, etwa zur Einarbeitung, zur Zusammenarbeit oder dazu, woran der Erfolg in den ersten Monaten gemessen wird.

Lege das Briefing mit eindeutigem Dateinamen in `Interviewbriefings/` ab. Prüfe vor dem Gespräch noch einmal die Termindaten und die Quellen.

## 7. Häufige Probleme

| Problem | Lösung |
|---|---|
| Codex findet die Projektregeln nicht | Öffne den Ordner mit der Datei `AGENTS.md` direkt als Projekt und starte dort eine neue Unterhaltung. |
| Excel kann nicht gespeichert werden | Schließe die Arbeitsmappe in Excel, prüfe den Schreibzugriff auf den Ordner und wiederhole nur die beabsichtigte Änderung. |
| Das Datum wird als Zahl dargestellt | Weise der betreffenden Zelle ein Datumsformat mit Tag, Monat und vierstelligem Jahr zu. Kontrolliere die Anzeige in der gespeicherten Arbeitsmappe. |
| Eine Nachricht passt zu mehreren Stellen | Prüfe Kennziffer, Ausschreibung und bisherigen Mailverlauf. Bestätige die richtige Zeile vor der Statusänderung. |
| Die tägliche Aufgabe erreicht nur das Postfach | Lass dir die bestätigten Änderungen melden und aktualisiere die Datei anschließend lokal. |
| Die Stellenausschreibung ist offline | Verwende die lokal gespeicherte Fassung. Kennzeichne fehlende Angaben im Briefing. |

## 8. Die Vorlage sicher weitergeben

Teile den GitHub-Link oder ein frisches ZIP der Vorlage. Verwende für deine echte Bewerbung eine separate, entpackte Arbeitskopie ohne Git-Verbindung. Das öffentliche Repository enthält eine leere Excel-Datei. Git verfolgt diese Datei bereits und würde Änderungen daran trotz `.gitignore` für einen Commit erkennen. Halte persönliche Bewerbungsunterlagen, E-Mails, Kontaktdaten und Einladungslinks in deiner privaten Arbeitskopie. Wenn du die öffentliche Vorlage weiterentwickelst, prüfe vor dem Push die vorgemerkten Änderungen und verwende ausschließlich fiktive Beispiele.
