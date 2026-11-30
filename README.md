# Gebäudedaten München Hbf (Übungs-Repository)

<!-- practice-repo-template: 4dcitygml Demo-Repo sample-munich-station README.
LOD2-CityGML rund um den Münchner Hauptbahnhof als bei Bedarf manuell zurückgesetzte
Übungsumgebung. Kein Produktivbetrieb einer Stadt, sondern Lernumgebung für
Werkzeuge, den Ablauf eines Vorschlags und kollaborative Datenpflege. -->

Gebäudedaten (CityGML, LOD2) rund um den Münchner Hauptbahnhof, gemeinschaftlich
gepflegt: Alle können mit den Bearbeitungswerkzeugen Änderungen vorschlagen, und die
Personen der Stadt sehen sich jeden Vorschlag an, bevor er übernommen wird. **Dieses Repository ist eine
Übungsumgebung, die bei Bedarf manuell zurückgesetzt wird** — hier lernen Sie die
Bearbeitungswerkzeuge und den Ablauf eines Vorschlags kennen, bevor Sie zu produktiven
Stadtdaten beitragen.

- **Loslegen (Übung):** ein Terminal öffnen (wie:
  [Erste Schritte, Abschnitt 1](docs/de/getting-started.md#1-schnellstart-ein-befehl)) und eine Zeile einfügen.
  macOS (Terminal):
  ```
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/4dcitygml/tools/install-v1/install/citygml.sh)" -- 4dcitygml/sample-munich-station
  ```
  Windows (PowerShell):
  ```
  & ([scriptblock]::Create((irm https://raw.githubusercontent.com/4dcitygml/tools/install-v1/install/citygml.ps1))) 4dcitygml/sample-munich-station
  ```
  Die gemeinsamen Bearbeitungswerkzeuge werden aus `4dcitygml/tools` heruntergeladen,
  geprüft und mit dieser Stadt verbunden; sie holen die Daten auf Ihren Computer und
  senden Ihren Vorschlag an die Stadt. Wie Sie die Werkzeuge
  beim nächsten Mal öffnen, mit oder ohne Desktop-Symbol:
  [Erste Schritte, Abschnitt 7](docs/de/getting-started.md#7-beim-nächsten-mal). Diese Zeile installiert und startet; sie erneut
  auszuführen ist immer sicher. Neue Versionen werden in den Werkzeugen selbst
  angeboten. Wer vor September 2026 mit dem Starter-Kit installiert hat, führt die
  Zeile einmal erneut aus (die alte Installation bleibt liegen und kann gelöscht werden).
  Schritt für Schritt, auch für die direkte Arbeit mit Git: [Erste Schritte](docs/de/getting-started.md).
- **Übungsfotos:** `docs/practice-photos/` enthält vier Fassadenfotos aus diesem Gebiet
  (CC0 / gemeinfrei) zum Üben des Textureditors; Quellen in
  [CREDITS.md](docs/practice-photos/CREDITS.md).
- **Datenquelle & Lizenz:** siehe `4dcitygml.json` (`attribution` / `license`).
- **Gebäude-ID:** Die Gebäude-ID dieser Daten ist die `gml:id` (`building_id` in
  `4dcitygml.json`); die amtliche Kennung steht in `externalReference` (ALKIS).
  Datenquelle: Bayerische Vermessungsverwaltung – www.geodaten.bayern.de — CC BY 4.0.

## Die Daten direkt in einem Viewer ansehen

Wer die CityGML-Daten nur ansehen möchte, ohne mitzuarbeiten, kann die
GML-Dateien in `lod2_citygml/` direkt mit dem kostenlosen Windows-Viewer
**[KITModelViewer](https://www.iai.kit.edu/english/4561.php)** des KIT
(Nachfolger des FZKViewer) öffnen. Auch der ältere
[FZKViewer](https://www.iai.kit.edu/english/1648.php) (Entwicklung mit 6.3
eingestellt) zeigt die Daten an. Die LoD2-Modelle enthalten keine Texturen;
einzelne Dateien können daher direkt heruntergeladen und geöffnet werden.

Zum Bearbeiten und Senden von Änderungen dient das gemeinsame
Bearbeitungswerkzeug (siehe „Loslegen“ oben).

## Die Übungsumgebung

Die Übungsumgebung dient dazu, die Werkzeuge und den Ablauf eines Vorschlags zu üben, ohne
Produktivdaten zu berühren.

- **Jeder Vorschlag wird angesehen:** Automatische Prüfungen laufen für jeden
  Vorschlag, und die Personen der Stadt sehen ihn sich an, bevor er in die Daten
  übernommen wird.
- **Manueller Reset:** Bei Bedarf setzt ein Maintainer die Daten auf den Ausgangsstand
  (`baseline`) zurück; die Historie bleibt erhalten. Übernommene Vorschläge werden durch
  den Reset wieder rückgängig gemacht.

## Hinweis zur Aufzeichnung

Übungsvorschläge (Issues), Pull Requests und Kommentare der automatischen Prüfungen bleiben als normale
öffentliche GitHub-Historie erhalten. Eine zusätzliche Sammlung in einem separaten
Übungsprotokoll-Repository ist derzeit nicht aktiviert. Bitte veröffentlichen
Sie in Vorschlägen, Pull Requests und Kommentaren nur Informationen, die öffentlich sein dürfen.

---

CityGML ist ein Standard des Open Geospatial Consortium (OGC). Dieses Projekt
ist nicht mit dem OGC verbunden und wird von ihm nicht unterstützt.
