# Bewerbungen mit Codex

Eine deutschsprachige Vorlage für den gesamten Bewerbungsablauf, vom belegbaren Lebenslauf bis zum Gesprächsbriefing.

Das [ausführliche Handbuch](HANDBUCH.md) erklärt die Einrichtung, führt eine fiktive Bewerbung durch den gesamten Ablauf und hilft bei typischen Problemen mit Excel, E-Mail und Dateizugriff.

## In fünf Minuten starten

1. ZIP entpacken oder das GitHub-Repository herunterladen. Den entpackten Ordner als lokales Projekt in Codex öffnen.
2. Die Platzhalter in [PROMPTS.md](PROMPTS.md) beim Kopieren durch eigene Angaben ersetzen. Beim ersten Start Prompt 1 verwenden.
3. Lebenslauf, Zeugnisse und Zertifikate in die vorgesehenen Ordner legen. Originale als Referenz behalten.
4. Eine Stellenanzeige ablegen und Prompt 3 verwenden. Die leere Excel-Übersicht liegt bereits im Projekt.
5. Für Posteingang und Gesprächsvorbereitung die Prompts 5 bis 7 verwenden.

```text
Codex-Bewerbungsstarter/
├── README.md
├── AGENTS.md
├── PROMPTS.md
├── Bewerbungsuebersicht.xlsx
├── Lebenslauf/
├── Arbeitszeugnisse/
├── Zertifikate/
├── Stellenausschreibungen/
├── Anschreiben/
├── Antwortentwuerfe/
├── Interviewbriefings/
└── Vorlagen/
    └── Interviewbriefing.md
```

## Werkzeuge

Der Dokumente-Skill hilft bei Word und beim Layout des Lebenslaufs. Der PDF-Skill liest Nachweise und prüft das fertige Anschreiben visuell. Der Tabellen-Skill pflegt die lokale Excel-Datei. Die Gesprächsvorbereitung nutzt Webrecherche, bevorzugt die Unternehmenswebsite und die ursprüngliche Ausschreibung.

Verbinde für die Posteingangsprüfung Gmail oder Outlook, falls in deiner Umgebung verfügbar. Alternativ kannst du die relevanten Nachrichten im Chat bereitstellen. Für eine tägliche Ausführung muss eine geplante Codex-Aufgabe ausdrücklich eingerichtet werden. Verwende einen manuellen Testlauf, um den Zugriff auf Postfach und Projektordner zu prüfen. Falls die geplante Aufgabe nur das Postfach erreicht, lass dir die eindeutig zugeordneten Änderungen melden und übertrage sie in einer lokalen Codex-Aufgabe.

## Arbeitsablauf

1. **Lebenslauf.** Aufgaben, Ergebnisse, Technologien und Qualifikationen aus Lebenslauf, Arbeitszeugnissen und Zertifikaten abgleichen. Offene Angaben klären. Eine bearbeitbare Fassung und eine geprüfte PDF ablegen.
2. **Anschreiben.** Pro Stelle die wichtigsten Anforderungen mit belegten Beispielen verknüpfen. Die fertige PDF visuell prüfen und unter Arbeitgeber, Position und Bewerbername ablegen.
3. **Excel.** Pro Bewerbung eine Zeile mit Position, Firma, Erstellungsdatum des Anschreibens und Rückmeldung führen. Das Feld „Beworben am“ verwendet in dieser Vorlage bewusst das Erstellungsdatum. Einen tatsächlichen Versand bei Bedarf separat dokumentieren.
4. **Posteingang.** Nachrichten zuordnen, bestätigte Rückmeldungen in derselben Zeile erfassen und bei Handlungsbedarf eine Antwort vorbereiten. Empfänger, Termin und Anhänge vor dem Versand prüfen.
5. **Einladung.** Termin und Format festhalten. Ein kompaktes Briefing mit Firmenprofil, Stellenanforderungen und den stärksten Argumenten des verwendeten Anschreibens erstellen.

## Teilen und Datenschutz

Gib die unveränderte, leere Vorlage als ZIP oder über GitHub weiter. Bewahre deinen persönlichen Arbeitsordner lokal auf. Die mitgelieferte Git-Ausschlussliste deckt die Arbeitsordner und die später befüllte Excel-Datei ab. Prüfe vor einem Upload auch bereits von Git erfasste Dateien und die Historie. Die leere Excel-Datei ist im Vorlagen-Repository enthalten. Dadurch bleibt sie dort auch bei Änderungen grundsätzlich von Git erfasst. Lege für die persönliche Nutzung eine entpackte Kopie ohne Git-Verbindung an.
