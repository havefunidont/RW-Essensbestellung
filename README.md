# RW – Digitale Essenswunscherfassung

Interne Webanwendung für die **Ruhesitz Wetterstein gGmbH** zur Erfassung, Verwaltung und Küchenübersicht der täglichen Essenswünsche von Bewohnerinnen und Bewohnern.

## Funktionsumfang
- **Für Pflegekräfte**: Strukturierte und intuitive Erfassung der Essenswünsche, mit detaillierten Auswahl- und Zusatzoptionen sowie separaten Hinweisfeldern.
- **Für die Küche**: Automatische Berechnung der gesamten Essenswünsche für das gewählte Datum nach Menü und Mahlzeit. Übersichtliche Liste mit Bewohnername, Essenswunsch und Zimmer mit direkter Druckfunktion.
- **Für die Verwaltung**: Einfaches Eintragen und Löschen von Bewohnern. Relationales Datenmodell, inklusive einfacher Backup-Möglichkeit.

## Benutzerhandbuch
[Benutzerhandbuch herunterladen](Benutzerhandbuch-Essenswunscherfassung-1.4.0.pdf)

## Einblicke in die Anwendung
<img width="3040" height="1756" alt="grafik" src="https://github.com/user-attachments/assets/9e126523-9a8a-4db9-8268-fb31594a38ba" />
<img width="3040" height="1756" alt="grafik" src="https://github.com/user-attachments/assets/40083af0-035a-48ea-8079-dae96cdfa094" />
<img width="3040" height="1756" alt="grafik" src="https://github.com/user-attachments/assets/f8756885-6979-45a7-b740-ccb3b79b9ec4" />
<img width="3040" height="1756" alt="grafik" src="https://github.com/user-attachments/assets/b590cbed-9c9d-4a79-ba8f-7142d22322af" />

## Technologie
| Eigenschaft | Details |
|---|---|
| **Framework** | Flask |
| **Datenbank** | SQLite3 |
| **Host/Port** | 127.0.0.1:5000 |

## Installation
### Voraussetzungen
- **Python 3.8+** installiert
- Terminal/Kommandozeile

### Schritt-für-Schritt Anleitung
#### 1. Abhängigkeiten installieren
```bash
pip install -r requirements.txt
```
#### 2. Bestehende .db Datei kopieren
Kopieren Sie die vorhandene .db-Datei aus dem bisherigen Anwendungsordner in das neue Projektverzeichnis in den Unterordner database, damit alle gespeicherten Bewohner- und Bestelldaten erhalten bleiben. (Bei einer kompletten Neuinstallation entfällt dieser Schritt natürlich, die Datenbank wird automatisch angelegt.)
#### 3. Anwendung starten
```bash
python app.py
```

Die Anwendung ist anschließend im Browser erreichbar unter:
```
http://127.0.0.1:5000
```

## Datenbankarchitektur
<img width="762" height="392" alt="rw-essensbestellung-db-schema" src="https://github.com/user-attachments/assets/ed4b7f77-d569-4772-8312-2f00d4b90f64" />

## Changelog

### Version 1.5.0 - *Dezember 2026*
* **Fortschrittsanzeige bei der Essenswunscherfassung:** Im Kopfbereich der Bewohnerübersicht zeigt ein Fortschrittsbalken inklusive Prozentwert an, wie viele Essenswünsche für die gewählte Woche und Station bereits erfasst wurden.
* **Integriertes Benutzerhandbuch:** Das aktuelle Benutzerhandbuch (PDF) kann ab sofort direkt über die neue Kachel Hilfe auf der Startseite heruntergeladen werden.
* **Sicherheitsabfrage beim Löschen von Bewohnern:** In der Bewohnerverwaltung (/administration) erscheint vor dem Entfernen eines Bewohners nun ein Bestätigungs-Popup mit dem Hinweis, dass alle zugehörigen Essensbestellungen ebenfalls unwiderruflich gelöscht werden.

### Version 1.4.0 - *Dezember 2026*
- **Trennung von Mittag- und Abendessen:** Separate Hinweisfelder und Zusatzoptionen (z. B. „halbe Portion“) für Mittag- und Abendessen. Bewohner ohne ausgewählte Mahlzeit erscheinen an diesem Tag nicht mehr in der jeweiligen Küchenübersicht.
- **Versionsanzeige:** Die aktuelle Version (`v1.4.0`) wird direkt auf der Startseite angezeigt.
- **Datenbank- und Code-Architektur:** Auslagerung der SQL-Queries in `database/sql/queries/` sowie Einführung des `database/`-Pakets für Verbindungsverwaltung und Schema-Initialisierung.
- **Repository:** `.gitignore` hinzugefügt (lokale Datenbanken und Cache ausgeschlossen) sowie das alte `migration.py`-Skript entfernt.

---
**Version**: 1.5.0<br>
**Letzte Aktualisierung**: 12. Dezember 2026<br>
**Entwicklung und Wartung**: Cosmo Caruso
