# Codex Audit 2026-08-16

## A. Kurzfazit

Der aktuelle Stand ist ein funktionsfähiger Streamlit-Prototyp für Haushalts-/Vermögenssimulation, aber noch keine tragfähige Architektur für den beschriebenen langfristigen Finanzcockpit-Anspruch. Für exploratives Rechnen ist er auf dem Weg; für nachvollziehbare, testbare, versionierte persönliche Finanzplanung braucht er vor weiterer Fachlogik zuerst Struktur, Datenmodell und Tests.

## B. Projektbrief-Zugriff

Vollständig verfügbar: nein.

Quelle/Pfad im Repository: Es gibt nur `README.md`, aber keinen `PROJECT_BRIEF.md`, kein `docs/PROJECT_BRIEF.md`, kein `AGENTS.md` und keine sonstige Anforderungs-/Architekturdoku im Git-Stand.

Zugängliche Projektinformationen:

- Repository-Dateien: `app.py`, `README.md`, `requirements.txt`, `.devcontainer/devcontainer.json`, `.gitignore`
- Eingefügter Auftrag mit Auszug der Soll-Bereiche, Architekturprinzipien und Referenzfälle

Fehlender Kontext: Der vollständige Projektbrief "Persönliches Finanz-Cockpit - Projektbrief", Stand 16.08.2026, ist nicht im Repository und nicht vollständig im aktuellen Kontext lesbar. Daher ist nur ein Abgleich gegen den eingefügten Auszug möglich.

## C. Technischer Ist-Stand

- Tech-Stack: Python, Streamlit, pandas, Altair, xlsxwriter, openpyxl.
- Struktur: Single-File-App mit ca. 833 logischen Zeilen in `app.py`.
- Frontend/Backend: keine Trennung; UI, Session-State, Import/Export und Simulation liegen gemeinsam in `app.py`.
- Datenmodell/Persistenz: `st.session_state` mit Defaults; Excel Upload/Download als Profil-/Historienpersistenz.
- Features vorhanden: Status quo/Karriere, Familienereignisse, Immobilienplanung, Cash-Sweep, Depot/Tagesgeld-Simulation, FIFO-Depotverkauf mit pauschaler Kapitalertragsteuer, Excel-Profilimport/-export.
- Tests: keine Testdateien, keine Testkonfiguration.
- Build/Lint/Typecheck: keine Skripte oder Konfigurationsdateien.
- Checks ausgeführt: `py_compile app.py` erfolgreich; Importcheck der installierten Pakete erfolgreich. Kein Lint/Test möglich, weil nicht konfiguriert.
- Abhängigkeiten: `requirements.txt` ist unversioniert/unpinned (`streamlit`, `pandas`, ... ohne Versionen), daher nicht reproduzierbar.
- Lokale Arbeitskopie: enthält unversionierte Setup-Artefakte aus der Umgebungserstellung (`.python-packages/`, `start.ps1`, `work/`); diese sind nicht Teil des Git-Repository-Standes und wurden im Audit getrennt betrachtet.

## D. Soll-Ist-Abgleich

- Dashboard: teilweise vorhanden. Es gibt eine Analyse-/Chart-Ansicht, aber kein fachlich strukturiertes Dashboard mit Datenherkunft.
- Konten & Vermögensbilanz: teilweise vorhanden. Tagesgeld, Depot, Immobilie, Restschuld werden simuliert; echte Konten, Transaktionen, Stichtage und Herkunft fehlen.
- Einkommen: teilweise vorhanden. Netto-Gehälter P1/P2, Pausen und pauschale Rentenlogik vorhanden; TVöD/EG 9c, Brutto-Netto, Honorare separat fehlen.
- Steuer: abweichend/fehlt fachlich. Nur pauschal `26,375%` auf Depotgewinne; keine Steuerjahre, Freibeträge, Regelversionen.
- Investments/Depots: teilweise vorhanden. Ein Depotwert und FIFO-Pakete existieren; keine echten Depots, ISINs, Alt-/Kerndepot-Trennung, Sparpläne oder Kosten.
- FIRE & Ziele: teilweise vorhanden. Planungshorizont und Rendite existieren; Zielalter, Entnahmerate, variable Ausgaben und FIRE-Status fehlen.
- Altersvorsorge: fehlt. Riester, Generali Tarif 8RG, Effektivkosten und Zulagen-/Steuerlogik fehlen.
- Immobilien: teilweise vorhanden. Wohneigentum/Kreditlogik vorhanden; konkrete Immobilie Pfullendorf, Ist-Miete, Miet-Szenario und Objektmodell fehlen.
- Kredite & Bausparen: teilweise vorhanden für einen Immobilienkredit; Bausparen und mehrere Kredite fehlen.
- Versicherungen: fehlt.
- Berater-/Produktkosten: fehlt.
- Szenarien: fehlt/abweichend. Es gibt nur einen aktiven Session-State; Szenarien sind nicht isoliert und könnten Ist-Daten nicht sauber schützen.
- Dokumentenmanagement: fehlt.
- Entscheidungsjournal: fehlt.
- Versionierte Steuer-/Förder-/Regelwerke: fehlt.

## E. Kritische Probleme

### P0 = blockierend

- Kein vollständiger Projektbrief im Repository. Ohne Source of Truth drohen zufällige Fachentscheidungen.
- Keine fachliche Testbasis. Die genannten Referenzfälle Riester, Depot, Immobilie, FIRE und Einkommen sind weder dokumentiert noch testbar.

### P1 = vor weiterer Entwicklung beheben

- Architekturrisiko: Alles steckt in `app.py`. UI, Zustand, Import/Export und Berechnung sind eng gekoppelt.
- Kein zentrales Datenmodell mit Trennung von Ist-Werten, Annahmen, Zielen, Regeln und Szenarien.
- Keine versionierten Regeln für Steuer/Förderung/Rente.
- Abhängigkeiten sind nicht gepinnt; reproduzierbare Berechnungen sind dadurch nicht gewährleistet.

### P2 = wichtig, aber nicht unmittelbar blockierend

- Excel-Profilimport/-export ist praktisch, aber kein robustes Persistenzmodell mit Historie, Provenance oder Migrationsschema.
- Sensible Finanzdaten könnten später leicht in Profil-Exports oder Beispiel-Dateien geraten; `.gitignore` ist gut allgemein, aber nicht projektspezifisch für Finanzprofile.
- Berechnungslogik ist nicht isoliert und dadurch kaum unit-testbar.

### P3 = spätere Verbesserung

- README ist praktisch leer.
- Devcontainer installiert zusätzlich `streamlit`, obwohl es schon in `requirements.txt` steht.
- TODO-Suche fand nur einen lokalen Fix-Kommentar, keine gepflegte technische Roadmap.

## F. Bereits gut gelöste Punkte

- Der Prototyp hat einen klaren ersten Nutzwert: langfristige Cash-/Depot-/Immobilien-Simulation.
- Excel-Import/-Export erleichtert erste Profilpersistenz.
- Cash-Sweep, Engpasshinweise und FIFO-Idee zeigen schon die richtige Richtung für nachvollziehbare Simulation.
- `.gitignore` enthält solide Python-/Env-Standardeinträge.
- Im aktuellen Git-Stand und in der Git-Historie wurden keine offensichtlichen Secrets, API Keys, IBANs oder Zugangsdaten gefunden.

## G. Empfohlene nächsten 5 Entwicklungsschritte

1. `PROJECT_BRIEF.md` als verbindliche Source of Truth einchecken, inklusive Referenzfällen und Nicht-Zielen.
2. Fachlogik aus `app.py` in testbare Module extrahieren: Modelle, Regeln, Simulation, Import/Export, UI.
3. Ein zentrales Datenmodell entwerfen: Ist-Daten, Annahmen, Ziele, Szenarien, Regeln, Provenance, Historie.
4. Referenztests anlegen: Riester, Depot/ISIN, Pfullendorf-Immobilie, FIRE, EG-9c-Einkommen.
5. Reproduzierbarkeit herstellen: gepinnte Dependencies, Test-/Lint-Skripte, einfache CI, projektspezifische `.gitignore`-Einträge für Finanzprofile.

## H. Als Nächstes zu ändern/anzulegen

- `PROJECT_BRIEF.md`
- `docs/architecture.md`
- `src/finanz_cockpit/models.py`
- `src/finanz_cockpit/simulation.py`
- `src/finanz_cockpit/rules/`
- `tests/test_reference_cases.py`
- `pyproject.toml`
- `requirements.lock` oder ein sauberer Paketmanager-Lock
- `.gitignore` Ergänzungen für lokale Profile, Exporte und Echtdaten, z. B. `Finanz_Profil*.xlsx`, `data/private/`, `exports/`
