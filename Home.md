# Order Management Service

## Funktionsbeschreibung

Dieser Service ist für das Mieten, Reservieren und die Auftragsverwaltung zuständig. Er bietet folgende Funktionen an:
- Auto mieten
- Auto zurück geben
- Auftragsübersicht (nach Auto, Kunde, etc.) 
  - Statistiken
  - Historie
- Stornierung von Mietaufträgen
- Reservierungen ändern (z.B. verlängern)

*Weiterführende Gedanken:*
- Ggf. aufsplitten nach Verwaltung der Aufträge und Analyse
- Nach zurück geben des Autos von Mietaufträgen wird über den "Accounting" Service eine Rechnung erstellt

## Schnittstellen

Befindet sich in der Subdomäne *Business-Logik* und kommuniziert mit den Subdomänen *Zahlungsverkehr* und *Stammdaten*.

**#TODO: Welche Schnittstellen sollen beschrieben werden??**
- zwischen den Services
- zu Nutzergruppen (Kunde, Mitarbeiter, Admin, ...)
- REST Schnittstelle?

## #TODO: Datenmodell