<!-- Copyright (c) 2026 4dcitygml -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Erste Schritte: vom Klonen bis zum ersten Vorschlag

Diese Anleitung führt einmal komplett durch den Übungsablauf: dieses Repository auf
den eigenen Computer holen, die gemeinsamen Bearbeitungswerkzeuge starten, sie mit dem
eigenen GitHub-Konto verbinden und den ersten Vorschlag (ein Issue, das Ihre
Änderung trägt) senden. Beim ersten Mal dauert das etwa 15 Minuten. Nichts davon ändert die
Stadtdaten direkt: Jede Bearbeitung wird ein Vorschlag, der automatisch geprüft und von den
Personen der Stadt angesehen wird.

Nach dem Senden: Die automatischen Prüfungen laufen im Issue Ihres Vorschlags, und die
Personen der Stadt sehen ihn sich dort an. Sie müssen nur handeln, wenn jemand Sie im
Issue etwas fragt oder wenn der Vorschlag zurückgegeben wird; dann senden Sie ihn erneut als
neuen Vorschlag. Für die Regeln, denen Vorschläge
folgen müssen, siehe die [PR-Anleitung](../pr-operations.md) (englisch)
und die [Regeln zur Quellenerfassung](../provenance-rules.md) (englisch). Was beigetragen werden darf, siehe die
[Richtlinie für Datenbeiträge](data-contribution-policy.md).

## 1. Schnellstart: ein Befehl

Sie müssen vorab nichts installieren oder vorbereiten. Was fehlt, wird unterwegs
eingerichtet: Unter Windows sind Git und Python im Download enthalten; unter macOS nehmen
Sie Apples Kommandozeilenwerkzeuge an, wenn macOS sie anbietet; ein kostenloses
GitHub-Konto können Sie im Schritt *Verbinden* anlegen; und Ihre Kopie der Stadtdaten
legen die Werkzeuge an. Git selbst bedienen müssen Sie nicht. Die folgende Zeile ist
die gesamte Installation; sie ist auf jedem Computer gleich und veraltet nie.

- **macOS**: öffnen Sie *Terminal* (Spotlight → „Terminal“), fügen Sie die Zeile aus dem README dieses
  Repositorys (*Loslegen*) ein, drücken Sie Return:

  ```
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/4dcitygml/tools/install-v1/install/citygml.sh)" -- 4dcitygml/sample-munich-station
  ```
  Bietet macOS an, die *Kommandozeilenwerkzeuge* zu installieren, nehmen Sie das an und führen Sie
  die Zeile danach erneut aus. Fragt es, ob das Terminal auf Ihren Ordner „Dokumente“
  zugreifen darf, erlauben Sie es.
- **Windows**: öffnen Sie *PowerShell* (Start → „PowerShell“), fügen Sie die Zeile aus dem README
  ein, drücken Sie Enter. Git und Python reisen im Download mit; nichts anderes wird installiert.

Was der Reihe nach passiert:

1. Der Befehl holt die neueste Veröffentlichung der Bearbeitungswerkzeuge von
   `4dcitygml/tools` und prüft sie gegen die SHA-256-Prüfsumme, die GitHub
   für diese Datei veröffentlicht. Stimmt die Prüfsumme nicht, wird nichts installiert und der Befehl bricht ab.
2. Die Werkzeuge werden nach `~/Documents/citygml-tools/citygml-hub/<version>/` gelegt, und eine
   Kopie des Launcher-Skripts bleibt in `~/Documents/citygml-tools/`.
3. Der Hub öffnet sich im Browser, bereits mit dieser Stadt verbunden. Lassen Sie das Terminalfenster
   während der Arbeit offen; schließen beendet die Werkzeuge.
4. Nach der Einrichtung unten bietet der Hub ein **Desktop-Symbol** für diese Stadt an; ob Sie es
   ablegen, entscheiden Sie. Wie Sie die Werkzeuge beim nächsten Mal öffnen, mit oder ohne Symbol:
   [Beim nächsten Mal](#7-beim-nächsten-mal).

Dieses Repository enthält nur Daten, Dokumente und Einstellungen. Jedes Programm, das auf
Ihrem Computer läuft, kommt aus `4dcitygml/tools`-Veröffentlichungen — dasselbe für jede Stadt.

## 2. Voraussetzungen

- macOS 12 oder neuer, oder Windows 10 oder neuer.
- Nur macOS: Apples Kommandozeilenwerkzeuge (`git` und `python3`). Bietet macOS beim
  ersten Ausführen des Befehls die Installation an, nehmen Sie sie an. Windows braucht nichts:
  Git und Python reisen im Download mit.
- Ungefähr 400 MB freier Speicherplatz (Werkzeuge plus Ihre Kopie der Stadtdaten).
- Ein GitHub-Konto wird, falls Sie keines haben, im Schritt *Verbinden*
  unten angelegt (kostenlos; eine E-Mail-Adresse und ein Passwort).

## 3. Arbeiten Sie bereits mit Git oder GitHub? Siehe Ende dieser Anleitung

Der Befehl ist der einfachste Weg für alle, auch für Entwicklerinnen und Entwickler. Wer lieber
direkt mit Git und GitHub arbeitet, oder ein eigenes Werkzeug bauen möchte, liest nach dem Durchgang
[Fortgeschritten: Git, GitHub und eigene Werkzeuge](#fortgeschritten-git-github-und-eigene-werkzeuge).
Die Regeln, denen Vorschläge entsprechen müssen, sind in jedem Fall gleich.

## 4. Ersteinrichtung im Hub (zwei Schritte)

Bis Ihre Kopie der Stadtdaten existiert, zeigt der Hub einen Einrichtungsbildschirm in zwei Schritten.

1. **Verbinden.** Der Bildschirm nennt genau, was Sie erlauben: die Berechtigung
   `public_repo`, die die Werkzeuge nur dazu verwenden, Ihre Vorschläge an die Stadt zu
   senden und sie zu verfolgen. Drücken Sie „Code kopieren und GitHub
   öffnen“, fügen Sie den Code auf der GitHub-Seite ein und bestätigen Sie. Die
   Anmeldung hinterlässt keine öffentliche Spur; die Erlaubnis steht nur in Ihren
   eigenen GitHub-Einstellungen und lässt sich dort jederzeit widerrufen.
2. **Importieren.** Der Hub klont dieses Repository nach `~/Documents/CityGML Data/` (existiert
   der Ordner schon, wird ein nummerierter verwendet). Große Städte brauchen einige Minuten.
   Es wird kein Fork angelegt: Unter Ihrem GitHub-Konto entsteht nichts.

Drücken Sie „Loslegen“, wenn der zweite Schritt fertig ist. Schlägt ein Schritt fehl,
wird die Schaltfläche zu einem erneuten Versuch; meist liegt es an einer
Netzunterbrechung.

## 5. Der Hub-Bildschirm

Nach der Einrichtung listet der Hub die Werkzeuge und Ihre Vorschläge:

- **Attributeditor**: Gebäudeattribute auf der Karte ansehen, bearbeiten und einen
  Vorschlag senden.
- **Textureditor**: Fassadentexturen ersetzen oder ergänzen (nur wo die Stadt welche hat).
- **Meine Vorschläge** und **Meine Issues**: die gesendeten Vorschläge und Ihre übrigen Issues mit dem Ergebnis der
  automatischen Prüfungen.

Jedes Werkzeug öffnet sich in einem neuen Browser-Tab auf einem eigenen lokalen Port. Der
Hub zeigt auch, wo Ihre Kopie der Stadtdaten liegt.

## 6. Der erste Vorschlag

Im Attributeditor:

1. Klicken Sie auf der Karte auf ein blaues Quadrat (eine Kachel); die Gebäudegrundrisse der Kachel erscheinen.
2. Klicken Sie auf ein Gebäude. Eine 3D-Vorschau und eine Attributkarte öffnen sich.
3. Klicken Sie auf einen Wert, um ihn zu bearbeiten. Geänderte Werte werden gelb markiert.
4. Beim Bestätigen öffnet sich in derselben Zeile ein Quellenfeld: Wählen Sie das geprüfte
   Dokument. Solange ein geändertes Attribut ohne Quelle ist, lässt sich nichts senden.
5. Drücken Sie „Änderungen senden“, ergänzen Sie bei Bedarf Notiz oder URL und lassen Sie die
   Prüfungen vor dem Senden durchlaufen (ein Zielgebäude, gültiges XML, nur Gebäudedaten geändert,
   Quellen erfasst und die automatischen Prüfungen, die keinen Pull Request brauchen).
   Eine Prüfung, die etwas zu beheben findet, hält das Senden an; beheben Sie es und
   senden Sie erneut.
6. Der Vorschlag wird als Issue an dieses Repository gesendet, mit automatisch erzeugtem
   Titel und Beschreibung in der Arbeitssprache des Repositorys. Der Hub führt ihn unter
   „Meine Vorschläge“.

Die Personen der Stadt sehen sich den Vorschlag an; mit der Anzahl an OKs, die die
Stadt verlangt, wird er als Pull Request der Stadt veröffentlicht (im Hub „Veröffentlichte Kopie“), den GitHub von selbst
zusammenführt (die Prüfungen liefen bereits im Issue und werden nicht erneut ausgeführt). Die Seite des Vorschlags (das Issue auf GitHub) ist der
Ort, an dem Sie und die Stadt miteinander sprechen. Nach der Veröffentlichung können Sie den Vorschlag
nicht mehr ändern: Muss etwas behoben werden, korrigiert es die Stadt, oder Sie senden
einen neuen Vorschlag. Ihr Commit wird so übernommen, wie er ist; Ihr Name in der Historie
ist also Ihr GitHub-Konto.

## 7. Beim nächsten Mal

Doppelklicken Sie auf das Desktop-Symbol, falls Sie eines abgelegt haben. Ohne Symbol öffnen Sie das
Terminal wie im [Schnellstart](#1-schnellstart-ein-befehl) und führen denselben Befehl erneut aus (es ist
sicher zu wiederholen), oder das Launcher-Skript, das auf Ihrem Computer bleibt:

- macOS (Terminal): `~/Documents/citygml-tools/citygml.sh 4dcitygml/sample-munich-station`
- Windows (PowerShell): `powershell -NoProfile -ExecutionPolicy Bypass -File "$env:USERPROFILE\Documents\citygml-tools\citygml.ps1" 4dcitygml/sample-munich-station`

Das Terminalfenster des Hubs und der Einrichtungsbildschirm „Alles bereit“ zeigen diesen Befehl für die Stadt.
Die Einrichtung entfällt, der Hub öffnet sich direkt. Der Hub
bringt Ihre Kopie der Stadtdaten im Hintergrund auf den neuesten Stand und zeigt den Zustand
auf dem Bildschirm; senden Sie einen neuen Vorschlag, wenn der Hub „Die Stadtdaten sind aktuell“
oder „Stadtdaten auf den neuesten Stand gebracht“ zeigt.

Wenn eine neuere Version der Werkzeuge veröffentlicht wird, zeigt der Hub ein Banner. „Jetzt
holen“ lädt und prüft sie; die neue Version wird beim nächsten Start verwendet. Nichts wird
ohne Ihren Klick heruntergeladen oder neu gestartet.

## 8. Übungs-Repositorys

Die Beispielstädte sind Übungsumgebungen. Vorschläge und Kommentare dort sind
echte GitHub-Historie. Von Zeit zu Zeit setzt ein Maintainer die Daten mit einem
Reset-Pull-Request auf den Ausgangsstand zurück; die Historie bleibt erhalten. Ein
übernommener Übungsvorschlag muss nicht „richtig“ sein, er muss den
Regeln folgen. Nutzen Sie sie frei, bevor Sie an einer echten Stadt arbeiten.

## 9. Fehlerbehebung

- *Der Browser öffnete einen anderen Port als beim letzten Mal*: ein anderer Hub (eine andere Stadt)
  lief bereits auf dem üblichen Port, daher kam dieser zum nächsten freien Port. Beide
  laufen weiter; jede Stadt hat ihr eigenes Fenster.
- *SHA-256 stimmt nicht*: Der Download war beschädigt oder verändert. Führen Sie den Befehl erneut
  aus; bleibt es dabei, melden Sie es über die Wege in der
  [SUPPORT.md](https://github.com/4dcitygml/.github/blob/main/SUPPORT.md) der Organisation.
- *`python3` oder `git` nicht gefunden (macOS)*: Apples Kommandozeilenwerkzeuge mit
  `xcode-select --install` installieren, dann den Befehl erneut ausführen.
- *Der Einrichtungsbildschirm erscheint, obwohl die Einrichtung fertig war*: Ihre Kopie der Stadtdaten wurde
  verschoben oder gelöscht. Erneut importieren, oder in `~/.citygml_attr_editor.json`
  (`cities`) den Eintrag dieser Stadt auf den neuen Ort verweisen.
- *Die Werkzeuge können nicht aktualisiert werden (offline)*: der Hub führt die installierte
  Version weiter aus; das Banner kehrt zurück, wenn Sie online sind.

## 10. Wo alles liegt und wie man es entfernt

| Was | Wo |
|---|---|
| Die Werkzeuge (ein Ordner pro Version) und das Launcher-Skript | `~/Documents/citygml-tools/` |
| Das Desktop-Symbol | wo Sie es hingezogen haben (verweist nur auf das Launcher-Skript) |
| Ihre Kopie der Stadtdaten | `~/Documents/CityGML Data/` |
| Konten und Einstellungen | `~/.citygml/auth/` (eine Datei je verbundenem GitHub-Konto), `~/.citygml_attr_editor.json` |

Um alles zu entfernen, löschen Sie diese Einträge und widerrufen *4dcitygml hub* unter
*Settings → Applications → Authorized OAuth Apps* auf GitHub. Die gesendeten Vorschläge
bleiben auf GitHub. Ein Fork, den eine frühere Version der Werkzeuge angelegt hat, bleibt
unter Ihrem Konto, bis Sie ihn über seine Einstellungsseite löschen.

## Fortgeschritten: Git, GitHub und eigene Werkzeuge

Alles, was der Hub tut, ist gewöhnliches Git und GitHub; Sie können den Hub also ganz
weglassen.

- **Von Hand committen.** `git clone` dieses Repository, bearbeiten Sie das CityGML mit
  einem beliebigen Editor und committen Sie. Einen Pull Request können Sie hier nicht
  öffnen: Pull Requests öffnen die Personen der Stadt. Ein Vorschlag ist ein Issue,
  das Ihren eigenen Commit trägt, geschrieben, wie es der
  [Exchange Contract](https://github.com/4dcitygml/tools/blob/main/docs/exchange-contract.md)
  in A12 festlegt; die Bearbeitungswerkzeuge schreiben es für Sie. Um der Stadt etwas in
  Worten mitzuteilen, öffnen Sie ein Issue ohne Bilder.
- **Die Regeln sind dieselben, egal wie der Commit entstand.** Die automatischen Prüfungen
  beurteilen ihn vor dem Senden und erneut in seinem Issue, wo die Prüfungen der Stadt ihn
  mit den dreizehn Zeilen des Vertrags beurteilen; der Pull Request der Stadt dafür trägt
  eine einzige Prüfung: dass sein Head der Commit ist, den diese Prüfungen bestanden haben.
  Lesen Sie vor dem ersten manuellen Vorschlag die [PR-Anleitung](../pr-operations.md) (englisch) (eine
  Änderung = ein Gebäude, Commit-Trailer, Begründungsabschnitt, bytegenaue Bearbeitung),
  die [Regeln zur Quellenerfassung](../provenance-rules.md) (englisch) und den maschinenlesbaren
  [PR Exchange Contract](https://github.com/4dcitygml/tools/blob/main/docs/exchange-contract.md),
  der genau festhält, was die automatischen Prüfungen (CI) erzwingen, und einen lokalen Prüfer anbietet, der denselben
  Code wie diese Prüfungen ausführt.
- **Ein eigenes Werkzeug bauen.** Jedes Programm, das vertragskonforme Vorschläge sendet,
  ist willkommen, vom Skript bis zum vollständigen Editor oder QGIS-Plugin. Nutzen Sie
  die Übungs-Repositorys zum Üben und berichten Sie in einem Issue in
  `4dcitygml/tools` davon.
- **Wo die Kopie der Stadtdaten liegt.** Wenn Sie zusätzlich den Hub verwenden, ist seine
  Kopie der Stadtdaten der Klon unter `~/Documents/CityGML Data/`; der Hub liest die verbundene
  Stadt aus dem `origin` des Klons.
