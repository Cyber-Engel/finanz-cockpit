# AGENTS.md – Finanz-Cockpit

## Source of Truth

- Vor fachlichen oder architektonischen Änderungen immer zuerst `docs/PROJECT_BRIEF.md` lesen.
- Wenn `docs/PROJECT_BRIEF.md` nur ein Platzhalter ist, keine fachliche Implementierung beginnen, bevor der vollständige Projektbrief übertragen wurde.
- `docs/CODEX_AUDIT_2026-08-16.md` als technische Bestandsaufnahme berücksichtigen.

## Arbeitsregeln

- Anwendungscode nur ändern, wenn der Auftrag das ausdrücklich verlangt.
- Keine echten persönlichen Finanzdaten, Zugangsdaten, IBANs, Steuer-IDs, Depotnummern oder Versicherungsnummern committen.
- Ist-Daten, Annahmen, Ziele, Szenarien und Rechts-/Steuerregeln strikt trennen.
- Szenarien dürfen Ist-Daten nie überschreiben.
- Historische Werte und Entscheidungen nicht stillschweigend überschreiben.
- Fachliche Berechnungen in testbare Module auslagern.
- Für jede neue Berechnungslogik passende Referenztests anlegen.
- UI-Code und Fachlogik nicht weiter in `app.py` vermischen.
- Keine neue große Fachlogik auf den aktuellen Single-File-Prototyp aufbauen, bevor Datenmodell und Teststruktur vorbereitet sind.

## Datenschutz

- Lokale Profile, Exporte, echte Dokumente und private Finanzdaten gehören nicht ins Repository.
- Beispiel-/Demodaten müssen klar als künstliche Daten gekennzeichnet sein.
