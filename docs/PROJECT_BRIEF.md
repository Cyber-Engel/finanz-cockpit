# Persönliches Finanz-Cockpit – Projektbrief

Status: Platzhalter.

Der vollständige Projektbrief liegt Codex in diesem Arbeitskontext nicht vollständig vor und muss noch aus der ursprünglichen Quelle übertragen werden.

## Bekannte Anforderungen aus bisherigem Kontext

- Dashboard
- Konten & Vermögensbilanz
- Einkommen
- Steuer
- Investments / Depots
- FIRE & Ziele
- Altersvorsorge
- Immobilien
- Kredite & Bausparen
- Versicherungen
- Berater-/Produktkosten
- Szenarien
- Dokumentenmanagement
- Entscheidungsjournal
- versionierte Steuer-/Förder-/Regelwerke

## Architekturprinzipien

- zentraler gemeinsamer Datenbestand statt isolierter Rechner
- Datenherkunft je kritischer Zahl
- zeitlich versionierte Regeln
- reproduzierbare Berechnungen
- Ist-Werte, Annahmen, Ziele und Rechtsregeln klar trennen
- Szenarien dürfen Ist-Daten nicht verändern
- historische Daten und Entscheidungen nicht überschreiben
- fachliche Berechnungen nachvollziehbar und testbar halten
- langfristiges FIRE-Vermögen und kurzfristige Liquiditäts-/Immobilienreserve getrennt modellieren

## Referenzfälle

### Riester

- RV-pflichtiges Brutto Vorjahr: 54.748,04 €
- Eigenbeitrag: 160,42 €/Monat
- Generali Tarif 8RG
- Effektivkosten: 3,08 Prozentpunkte

### Depot

- Altdepot: 6.670,22 €
- keine neue Sparrate
- neues FIRE-Kerndepot
- ETF ISIN `IE00B3YLTY66`
- mindestens 1.000 €/Monat

### Immobilie

- Pfullendorf
- Kaufpreis: 92.000 €
- Ist-Kaltmiete: 380 €/Monat
- mögliche +20 % Miete ausschließlich als Szenario, nicht als Ist-Wert

### FIRE

- Zielalter ungefähr 40
- variable monatliche Ausgaben
- 3,25 % Entnahmerate als Beispielannahme

### Einkommen

- EG 9c Stufe 3
- Tarifwert ab 10/2026: 4.128,82 € brutto
- letztes Netto ungefähr 3.766 €
- Honorare als separate Einkommensquelle
