# Aufgaben-Generator Mathematik (Mittelschule Bayern)

[![Lizenz: GPL v3](https://img.shields.io/badge/Lizenz-GPL%20v3-blue.svg)](LICENSE)
![Offline nutzbar](https://img.shields.io/badge/offline-ohne%20Installation-2e7d5b.svg)
![Klassen 5–10](https://img.shields.io/badge/Klassen-5%E2%80%9310-orange.svg)

Ein freier Generator für Mathe-Arbeitsblätter mit Lösungsblatt. Die Aufgaben folgen dem
**LehrplanPLUS der bayerischen Mittelschule** (Klassen 5 bis 9 und Klasse 10 im M-Zug).
Er wird entwickelt von einer Lehrkraft für Lehrkräfte.

- **Über 180 Aufgabentypen**, getrennt nach Regelklasse und M-Zug, jeweils in drei Niveaustufen
- **Zufallszahlen**: Jedes Blatt ist neu. Mit Gruppe A/B ist es für Proben geeignet.
- **Vollständige Lösungswege** mit Zwischenschritten auf dem Lösungsblatt
- **Skizzen und Diagramme** (Figuren, Körper, Kreis- und Säulendiagramme, Zahlenstrahl), die auch in Word und OneNote erscheinen
- **Word-Datei zum Weiterbearbeiten**, kein starres PDF
- **Quali-Training** im Stil der Abschlussprüfungen 2021–2025
- **Übungsmodus für Schüler** am Bildschirm, mit Tipps und automatischer Kontrolle
- **Datenschutzfreundlich**: eine einzige HTML-Datei, läuft offline im Browser, ohne Konto und ohne Datenübertragung

## Warum?

Passende Übungsblätter mit Lösungswegen kosten Lehrkräfte viel Zeit. Kommerzielle Generatoren sind oft
nicht auf den bayerischen Lehrplan abgestimmt, brauchen ein Konto oder verlangen ein Abo.
Dieses Projekt ist kostenlos und quelloffen. Jede Schule kann es ohne Installation und ohne IT-Freigabe nutzen.

## Ansehen

![Aufgaben-Generator: links die Auswahl, rechts die Vorschau des Arbeitsblatts](docs/screenshot-generator.png)

![Übungsmodus für Schüler: Auswahl der Themen](docs/screenshot-ueben.png)

**Direkt im Browser ausprobieren:**

- [Aufgaben-Generator für Lehrkräfte](https://tobilamm-ctrl.github.io/mathe-generator-mittelschule/dist/aufgaben-generator.html)
- [Übungsmodus für Schüler](https://tobilamm-ctrl.github.io/mathe-generator-mittelschule/dist/ueben.html)

Für die Nutzung ohne Internet [`dist/aufgaben-generator.html`](dist/aufgaben-generator.html) herunterladen
(auf der Dateiseite „Download raw file“) und per Doppelklick öffnen.

## Benutzen

1. `dist/aufgaben-generator.html` herunterladen und per Doppelklick öffnen (Chrome, Edge oder Firefox).
2. Links Klasse, Thema und Niveau wählen. Unter „Teile“ die Anzahl der Teile festlegen (auto oder 1 bis 6,
   je nachdem, wie viele Aufgabentypen der Lernbereich hat). Jeder Teil lässt sich einzeln anpassen:
   Aufgabentyp, Sterne (★ bis ★★★) und Anzahl der Aufgaben. Die Vorbelegung passt auf 2 Seiten
   (bei 5–6 Teilen auf 3); „Seiten ganz ausfüllen“ verteilt den Restplatz als Rechenplatz.
3. In der Vorschau mit der Maus über eine Aufgabe fahren und auf den Würfel klicken,
   um nur diese Aufgabe neu zu würfeln.
4. „Word-Datei herunterladen“ liefert Arbeitsblatt und Lösungsblatt in einer Datei
   (mit Gruppe B auf Wunsch zwei Arbeitsblätter und zwei Lösungsblätter).

**Blatt-Code:** Unten auf jedem Blatt steht ein Code. Wer ihn links unter
„Blatt-Code zum Wiederherstellen“ einfügt und auf „Laden“ klickt, bekommt genau dieses Blatt wieder.

**Speichern:** Die letzte Einstellung merkt sich der Browser automatisch.

## Übungsmodus für Schüler (Entwurf)

`dist/ueben.html` ist eine eigene Datei für Schüler: Themen und Schwierigkeit wählen,
dann eine Aufgabe nach der anderen am Bildschirm lösen – mit Tipp, schrittweiser Lösung
und wahlweise Selbstkontrolle oder Eingabe des Ergebnisses mit automatischer Prüfung.

- **Code für die Klasse:** Unten auf der Startseite „Für Lehrkräfte“ öffnen, Auswahl treffen,
  Code an die Klasse geben. Die Schüler tippen ihn oben ein.
- **Prüfcode:** Am Ende zeigt die Datei einen Prüfcode mit Datum und Ergebnis. Im Lehrkraft-Bereich
  (gleiche Auswahl einstellen) lässt er sich kontrollieren.
- Alles läuft offline, es werden keine Daten übertragen.

## Stand

**Klasse 5 vollständig** (33 Aufgabentypen, für alle gleich): große Zahlen (Wortform, Stellenwerttafel, ordnen,
Zahlenfolgen, runden, Zahlenstrahl, Diagramme), Kopfrechnen und Überschlag, schriftliches Rechnen, Rechenregeln,
Fachbegriffe, Sachaufgaben, ganze Zahlen (Thermometer, Zahlengerade), Koordinaten, Winkelarten, Umfang, Flächeninhalt
von Rechtecken, Längen-, Flächen- und Größeneinheiten, Brüche bei Größen, Kommaschreibweise, Strichliste,
Platzhalteraufgaben und Formeln.
**Klasse 6 vollständig** (32 Aufgabentypen, für alle gleich): Bruchteile an Figuren und am Zahlenstrahl,
erweitern/kürzen, vergleichen, gemischte Zahlen, Bruchteile von Größen, Bruch–Dezimal–Prozent, Rechnen mit Brüchen
(Bruch : natürliche Zahl) und Dezimalzahlen, Rechengesetze, Sachaufgaben, rationale Zahlen mit Pfeildarstellung,
Viereckarten, Koordinaten in vier Quadranten, Körper, Würfelnetze, Oberfläche und Volumen von Quadern, Würfelbauten,
Volumeneinheiten, Mittelwert, Diagramme mit Zu- und Abnahme.
**Klasse 7 vollständig** (M-Zug 34 Aufgabentypen, Regelklasse 31) – alle Lernbereiche des LehrplanPLUS:
Prozentrechnung (auch Diagramme), rationale Zahlen (auch Sachaufgaben, Überschlag), Winkel und Dreiecke,
Maßstab, Flächeninhalt (Parallelogramm, Dreieck, Trapez, Drachen, Raute, zusammengesetzte Figuren),
Prismen (Oberfläche, Volumen), Diagramme und Kennwerte, Terme und Gleichungen, Proportionalität (auch Graphen).
**Klasse 8** (M-Zug 30 Aufgabentypen, Regelklasse 24, vollständig): Prozentrechnung (Rabatt, Skonto, Umsatzsteuer, Tara,
Kalkulation, Promille, Schaubilder mit Halbkreis- und Plus-Minus-Diagramm, M: Wachstumsfaktor), Quadratzahlen und Wurzeln, Kreis (Umfang, Fläche, zusammengesetzte
Figuren, M: Bogen, Ring, Sektor), Zylinder und Prismen (M: Hohlzylinder), Zufallsexperimente, Gleichungen
(Klammern, Ausgangsgleichung, Fehler finden, Textgleichungen), funktionale Zusammenhänge (M: y = mx + t).
Kreisrechnungen mit π ≈ 3,14.
**Klasse 9 vollständig** (M-Zug 29 Aufgabentypen, Regelklasse 24): Zehnerpotenzen
und Vorsilben, Zinsrechnung (Jahres-, Monats-, Tageszinsen, Zinseszins, Ratenkauf), Wahrscheinlichkeit, Satz des Pythagoras,
regelmäßige Vielecke, zusammengesetzte Flächen, Prismen, Pyramide und Kegel, Gleichungen (Brüche, Bruchgleichungen,
Formeln umstellen, Mischungsaufgaben, M: Gleichungssysteme, reinquadratische Gleichungen), Zuordnungen und Graphen
(M: Funktionsgleichung, Schnittpunkt).
**Klasse 10 (M-Zug)** (27 Aufgabentypen): Potenzgesetze, negative Hochzahlen, Wurzeln und Logarithmus, exponentielles
Wachstum und Zerfall, zentrische Streckung, Strahlensätze, Katheten- und Höhensatz, Trigonometrie, Kugel,
Baumdiagramme und Pfadregeln, Permutationen, Geraden und Parabeln, binomische Formeln, quadratische Gleichungen
und Bruchgleichungen.
**Quali-Training** (Klasse 9, Thema „Quali-Training“): Teil A ohne Taschenrechner und Teil B mit Taschenrechner.
Die Aufgaben stammen aus den Typen der Klassen 5 bis 9, abgestimmt auf die Quali-Prüfungen 2021–2025.
Dazu kommen eigene Prüfungsformate für Teil A: realistische Größen ankreuzen, Symbolrätsel und magisches Quadrat,
Klammern setzen, Sachverhalte Graphen zuordnen, Gleichungsumformungen ergänzen oder berichtigen.
Geometrie- und Diagrammaufgaben haben Skizzen, die auch in Word und OneNote erscheinen.
Die Themenliste aller Klassen steht in `konzept/lehrplan-abgleich.md`.

## Für die Entwicklung

- `src/core/` Zufall, Bruchrechnung, Blatt-Erzeugung, Word-Ausgabe, Vorschau
- `src/types/` ein Aufgabentyp pro Datei bzw. Themenbereich, Anleitung in `tools/AUFGABENTYPEN.md`
- `src/ui/` Oberfläche
- `python3 tools/build.py` baut `dist/aufgaben-generator.html`
- `node tools/test-types.js [typ]` prüft alle Aufgabentypen
- `node tools/sample-docx.js beispiel.docx typ1,typ2` erzeugt eine Beispiel-Word-Datei

## Mitmachen

Rückmeldungen aus dem Unterricht sind sehr willkommen, gerne als
[Issue](../../issues), zum Beispiel:

- eine Aufgabe ist fachlich falsch oder der Sachkontext ist unrealistisch,
- ein Lösungsschritt fehlt oder ist für Schüler schwer nachvollziehbar,
- ein Thema aus dem Lehrplan fehlt,
- Ideen für neue Aufgabentypen.

Für Code-Beiträge beschreibt `tools/AUFGABENTYPEN.md`, wie ein Aufgabentyp aufgebaut ist.
Vor einem Pull Request bitte die Prüfungen laufen lassen:

```
node tools/test-types.js --samples 0
node tools/test-check.js
node tools/audit-steps.js
python3 tools/build.py
```

## Lizenz

© 2026 tobilamm-ctrl

Dieses Programm ist freie Software unter der [GNU General Public License, Version 3](LICENSE).
Du darfst es nutzen, weitergeben und verändern, auch an Schulen, in der Fortbildung und auf Schulservern.
Wer eine veränderte Fassung weitergibt, muss sie ebenfalls unter der GPL v3 mit Quelltext veröffentlichen.

Die mit dem Generator erstellten Arbeitsblätter fallen nicht unter die GPL. Du kannst sie frei verwenden, weitergeben und veröffentlichen.

Die eingebettete Schrift Familjen Grotesk steht unter der SIL Open Font License.
