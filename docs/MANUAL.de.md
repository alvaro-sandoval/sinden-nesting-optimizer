# SINDEN Nesting Optimizer — Benutzerhandbuch

> Vollständige Anleitung zum Schachteln von Freiform-DXF-Teilen auf Blechtafeln für das Laser- und Plasmaschneiden

SINDEN Nesting Optimizer ist eine Desktop-Anwendung zum Schachteln von Freiform-DXF-Teilen auf Blechtafeln für das CNC-Laser- oder Plasmaschneiden. Sie arbeitet zu 100 % offline, ohne Anmeldung oder Telemetrie, und erzeugt maschinenfertige DXF-Dateien, PDF-Werkstattberichte, Teilelisten mit Vorschaubildern, PNG/SVG-Bilder und QR-Etiketten.

## Inhaltsverzeichnis

1. [Erste Schritte und Aufbau des Arbeitsbereichs](#getting-started)
2. [DXF-Teile importieren und verwalten](#dxf-parts)
3. [Blechtafeln, Einheiten und Zoll in Brüchen](#sheets-units)
4. [Bereich „Schachtelungsoptionen“ (linke Spalte)](#nesting-options)
5. [Einstellungen — Registerkarten „Allgemein“ und „Leistung“](#settings-general)
6. [Einstellungen — Registerkarte „Optimierung“ (Regeln & Bestand)](#settings-optimization)
7. [Mikrostege und automatischer gemeinsamer Schnitt](#microjoints-common-line)
8. [Interaktiver Plan, Tafelsperren und Zusammenfassung](#diagram-summary)
9. [Exportieren von DXF, PDF-Berichten, Bildern und QR-Etiketten](#export-labels)
10. [Projekte, obere Leiste, Diagnose, Über, Updates und Unterstützung](#projects-settings)
11. [Tastenkürzel und Fehlerbehebung](#shortcuts-troubleshooting)

---

<a id="getting-started"></a>
## 1. Erste Schritte und Aufbau des Arbeitsbereichs

Lernen Sie den dreispaltigen Arbeitsbereich, die obere Werkzeugleiste und den kompletten Schachtelungsablauf kennen.

### Dreispaltiger Arbeitsbereich

Das Hauptfenster ist in drei verstellbare Spalten gegliedert. Sie können beide Seitenbereiche jederzeit einklappen, um dem Tafelplan maximalen Platz zu geben.

Ziehen Sie die vertikalen Trennlinien, um die Spaltenbreiten anzupassen, oder doppelklicken Sie auf eine Trennlinie, um die Standardbreite wiederherzustellen.

- Linke Spalte (Eingaben): einklappbare Bereiche für DXF-Teile, verfügbare Blechtafeln und Schachtelungsoptionen.
- Mittlere Spalte (Plan): maßstabsgetreue Tafelvorschau mit realen Außenkonturen, Innenausschnitten, in Ausschnitten geschachtelten Teilen, nutzbaren Reststücken, Rändern, Bemaßungen, Statusleisten, Live-Inspektor, Farblegende und Werkzeugleiste.
- Rechte Spalte (Zusammenfassung): grafischer Ausnutzungsbalken, Registerkarten „Gesamt“ und „Einstellungen“ sowie die Liste „Nicht platzierte Teile“ mit direkten Sprunglinks in die Teiletabelle.

### Anzeige für ungespeicherte Änderungen und schneller Ablauf

Neben dem Projektnamen oben links erscheint eine kleine Punktanzeige, sobald ungespeicherte Änderungen vorliegen, und verschwindet direkt nach dem Speichern. Ein typischer Werkstattauftrag erfolgt in vier Schritten:

- Laden Sie einzelne DXF-Dateien oder einen kompletten DXF-Ordner (oder klicken Sie auf „Beispielfall laden“, um das Programm mit Musterteilen auszuprobieren).
- Prüfen Sie Stückzahlen, Tafelmaße, Teileabstand, Randabstand und Drehregeln.
- Klicken Sie auf „Berechnen“. Während der Rechenkern sucht, erscheinen Zwischenbelegungen live auf dem Bildschirm; erfüllt eine Belegung bereits Ihr Ziel, klicken Sie auf „Dieses übernehmen“, um vorzeitig zu stoppen und sie beizubehalten.
- Exportieren Sie maschinenfertige DXF-Dateien sowie PDF-Werkstattberichte, Teilelisten mit Vorschaubildern, PNG/SVG-Bilder oder QR-Etiketten.

> **Tipp:** Jedes Projekt steht für eine einzelne Blechdicke. Verwenden Sie die optionale Tafelbezeichnung (z. B. S235 3,0 mm), um Material und Dicke auf dem Bildschirm und in PDF-Berichten eindeutig zu kennzeichnen.

---

<a id="dxf-parts"></a>
## 2. DXF-Teile importieren und verwalten

Laden Sie DXF-Dateien, Ordner oder Tabellenmengen, verstehen Sie Hinweise des DXF-Lesers und nutzen Sie Tabellen- und Zeilenmenüs.

### DXF-Dateien, Ordner und piezas.json hinzufügen

Klicken Sie auf „DXF hinzufügen“, um eine oder mehrere DXF-Dateien auszuwählen, oder auf das Ordnersymbol daneben, um einen gesamten Ordner auf einmal einzulesen. Beim Einlesen vieler Dateien zeigen die Schaltflächen eine Fortschrittsanzeige und eine Abbruchleiste für ein sauberes Beenden. Der Leser unterstützt LINE, ARC, CIRCLE, LWPOLYLINE, POLYLINE, ELLIPSE, SPLINE, INSERT (Blöcke) und HATCH.

Enthält Ihre Tabelle bereits Teile, fragt der Dialog „Zusammenführen oder ersetzen?“, ob die neuen Teile angehängt (mit automatischer Neunummerierung der IDs ohne Konflikte) oder die bestehende Liste ersetzt werden soll. Ein Ersetzen lässt sich jederzeit mit Ctrl+Z rückgängig machen.

- Kontrollkästchen „Vorschaubilder“: zeigt neben jedem Teilenamen eine maßstabsgetreue Miniaturkontur zur schnellen visuellen Erkennung.
- Suchfilter: filtert Zeilen bereits beim Tippen nach Namen, zeigt die Anzahl der Treffer an und bietet eine Schaltfläche zum schnellen Zurücksetzen.
- Hinweise des DXF-Lesers (gelbes Symbol): gültige Teile, bei denen die DXF-Datei lose Markierungen, offene Innenlinien oder mehrere getrennte Konturen enthielt, die als ein einzelnes starres Teil behandelt werden. Fahren Sie mit der Maus über das Symbol, um den genauen Hinweis zu lesen.
- Spezielle Geometrie-Kennzeichnungen: DXF-Dateien mit mehreren getrennten Formen, die gemeinsam bewegt werden, zeigen das Kennzeichen „Lose Formen“; DXF-Dateien, die bereits interne gemeinsame Schnittlinien enthalten, zeigen das Kennzeichen „Gemeinsamer Schnitt“.
- Ungültige Teile (rotes Symbol): Zeichnungen, deren Außenkontur nicht geschlossen ist oder sich selbst schneidet; sie bleiben mit der genauen Ursache sichtbar und werden von der Berechnung ausgeschlossen.
- Statusfarben der Platzierung (Grün / Gelb / Rot) und n/Gesamt: Nach der Berechnung zeigt jede aktive Zeile ein Statuskennzeichen – grün, wenn alle angeforderten Exemplare platziert wurden, gelb, wenn nur ein Teil passte (n/Gesamt), und rot, wenn keines passte. Diese Farben verschwinden automatisch, sobald Sie eine Eingabe ändern, damit alte Ergebnisse niemals mit neuen Daten verwechselt werden. Deaktivierte Teile erscheinen abgeblendet und werden bei der Berechnung übersprungen.

### Tabellenmenü (⋮) und Zeilensteuerung

Jedes Teil liegt auf einer kompakten Zeile mit direkten Bedienelementen und eigenem Zeilenmenü:

- Tabellenmenü (⋮): Aus Excel / CSV / Zwischenablage importieren, Alle aktivieren, Alle deaktivieren, Deaktivierte Zeilen löschen und Tabelle leeren (mit Sicherheitsabfrage).
- Zeilensteuerung: Aktiv-Kontrollkästchen, bearbeitbare Menge, optionale Bezeichnung (sichtbar bei aktivierter Option „Teilebezeichnungen“), Priorität 1–99 (sichtbar bei aktivierter Option „Teilepriorität“), individuelle Drehung, Spiegeln, individuelle Mikrostege und individueller gemeinsamer Schnitt.
- Zeilenmenü (⋮): Zeile duplizieren (erstellt eine saubere Kopie darunter), Zeile nach oben / nach unten verschieben und Zeile löschen.

### Automatische Menge aus dem Dateinamen

Endet ein DXF-Dateiname beim Hinzufügen auf Ihr Mengenkürzel gefolgt von einer Zahl (z. B. Flansch_C4.dxf, Platte_C.20.dxf oder Halter C 2.dxf), übernimmt die Anwendung diese genaue Stückzahl statt 1.

Zahlen mitten im Dateinamen – etwa Datumsangaben, Maße (32x120) oder Blechdicken – werden ignoriert. Das Kürzel (1 bis 3 Buchstaben, Standard C) lässt sich unter Einstellungen → Allgemein → Menge im Dateinamen anpassen.

### Importfenster (Excel, CSV oder eingefügte Zeilen)

Verwenden Sie das Importfenster, um bereits geladene DXF-Teile zu ergänzen oder neue Tafelzeilen aus Tabellendaten zu erstellen:

- Ziel: Teile (gleicht bereits geladene DXF-Teile über den Dateinamen ab – unabhängig von Groß-/Kleinschreibung, Ordnerpfaden und .dxf-Endung) oder Blechtafeln (erstellt neue Tafelzeilen).
- Einheit der Daten (Blechtafeln): Millimeter (mm), Zentimeter (cm) oder Zoll (in, inklusive Brüche).
- Quelle: Excel- (.xlsx) oder CSV-Datei hochladen – bei Excel-Dateien mit mehreren Blättern inklusive Arbeitsblattauswahl – oder Zeilen direkt aus einer Tabellenkalkulation einfügen.
- Überschriften und Spaltenzuordnung: Spaltenüberschriften werden in allen 6 Sprachen (EN, ES, PT, FR, DE, IT) automatisch erkannt; jede Spalte kann manuell neu zugeordnet oder ignoriert werden.
- Vorschau und Prüfung: zeigt vor dem Übernehmen zeilenweise Fehler, Zeilen ohne Zuordnung und Teile ohne passende Zeile an. Im Modus „Teile“ lassen leere Zellen bestehende Werte unverändert.

---

<a id="sheets-units"></a>
## 3. Blechtafeln, Einheiten und Zoll in Brüchen

Verwalten Sie Ihren Tafelbestand, wechseln Sie zwischen mm, cm und Zoll und geben oder importieren Sie Zollmaße als Brüche.

### Steuerung und Menüs der Tafeltabelle

Jede Zeile der Tafeltabelle steht für ein Lagerformat (Länge × Breite), die verfügbare Stückzahl und eine optionale freie Bezeichnung (z. B. S235 3,0 mm), die in der Vorschau und in PDF-Berichten erscheint.

- Tafel hinzufügen: fügt eine Zeile mit den Standardmaßen aus Einstellungen → Optimierung → Standardtafel hinzu.
- Zeilensteuerung: Aktiv-Kontrollkästchen, bearbeitbare Länge und Breite, Menge und optionale Bezeichnung.
- Zeilenmenü (⋮): Duplizieren, Länge und Breite tauschen, Zeile darunter einfügen, Nach oben / Nach unten und Löschen.
- Tabellenmenü (⋮): Aus Excel / CSV / Zwischenablage importieren, Alle aktivieren, Alle deaktivieren, Deaktivierte Zeilen löschen und Tabelle leeren.

### Einheiten, Maßreihenfolge, Nachkommastellen und Speicherung

Wählen Sie unter Einstellungen → Allgemein → Einheiten und Format zwischen Millimeter (mm), Zentimeter (cm) und Zoll (in). Intern bleiben alle Koordinaten und Berechnungen des Rechenkerns stets in exakten Millimetern, sodass ein Einheitenwechsel niemals Rundungsfehler verursacht.

Ihre zuletzt gewählte Einheit wird beim nächsten Start automatisch wiederhergestellt (Neuinstallationen starten in mm). Zusätzlich lassen sich die Maßreihenfolge (Länge × Breite oder Breite × Länge) und die sichtbaren Nachkommastellen (0, 1, 2 oder 3) festlegen. Bearbeitbare Eingabefelder behalten stets alle eingegebenen Nachkommastellen bei.

### Brüche in Zoll eingeben und importieren

Ist Zoll (in) aktiv, akzeptieren alle Längenfelder (Tafeln, Randabstände, Teileabstand, Besäumung, Reststücke) sowie der Tafelimport sowohl Dezimalwerte als auch übliche Zollbrüche:

- Gemischte Brüche mit Leerzeichen oder Bindestrich: 24 1/2, 24-1/2, 96 3/16.
- Einfache Brüche: 3/8, 5/16, 1/4.
- Optionales Zollzeichen oder Kürzel: 5/16" oder 24 1/2 in.
- Flächensummen in der Zusammenfassung, im PDF-Tafelbericht und in der PDF-Teileliste werden in in² zusammen mit der Entsprechung in ft² (Quadratfuß) angezeigt.

---

<a id="nesting-options"></a>
## 4. Bereich „Schachtelungsoptionen“ (linke Spalte)

Ausführliche Erklärung aller Abstände, Kontrollkästchen, Drehmodi und der Rechenzeit im Bereich „Schachtelungsoptionen“.

### Abstände und Ausschnittfüllung

Diese Felder legen fest, wie nah Teile beieinander und am Tafelrand liegen dürfen. Die zuletzt eingegebenen Werte werden für neue Projekte automatisch gemerkt:

- Teileabstand: Mindestabstand zwischen zwei benachbarten Teilen (Standard 3 mm).
- Randabstand: Sicherheitsrand rund um jede Blechtafel (Standard 5 mm). Ist unter Einstellungen → Optimierung zusätzlich eine Randbesäumung eingestellt, wird der Randabstand zur Besäumung addiert.
- Innenausschnitte füllen: Bei aktivierter Option schachtelt der Rechenkern kleinere Teile in große Innenausschnitte größerer Teile. Es erscheinen zwei Zusatzfelder: Abstand im Ausschnitt (Abstand zur Ausschnittwand) und Mindestfläche für Ausschnitt (kleinere Ausschnitte werden ignoriert).

### Projektweite Kontrollkästchen

Aktivieren oder deaktivieren Sie diese Funktionen für das gesamte Projekt:

- Spiegeln für alle Teile erlauben: erlaubt das horizontale Wenden von Teilen, sofern Geometrie und Blechoberfläche dies zulassen. Einzelne Teile können in der Teiletabelle weiterhin ausgeschlossen werden.
- Teilebezeichnungen: blendet die bearbeitbare Spalte „Bezeichnung“ in der Teile- und Tafeltabelle ein oder aus.
- Teilepriorität: blendet die Spalte „Priorität“ (1 = höchste, bis 99) ein, damit dringende Teile bei knappem Blechbestand zuerst platziert werden.
- Mikrostege: schaltet Mikrostege für alle geeigneten Teile ein oder aus. Bei Einzelausnahmen in der Tabelle zeigt das Kontrollkästchen einen gemischten (gestrichelten) Zustand an.
- Gemeinsamer Schnitt: aktiviert oder deaktiviert automatische rechteckige Blöcke mit gemeinsamem Schnitt projektweit (mit Ausnahmen pro Teil).
- Auf eine Tafel einpassen: beschränkt die Berechnung auf eine einzige Tafel und platziert nach Priorität so viele Teile wie möglich. Übrige Teile erscheinen unter „Nicht platzierte Teile“ mit der Ursache „Passt nicht auf eine einzelne Tafel“.

### Vier Drehmodi, „Einzeldrehungen entfernen“ und Rechenzeit

Legen Sie fest, wie Teile beim Schachteln gedreht werden dürfen und wie lange der Rechenkern nach der besten Lösung sucht:

- Keine Drehung (0°): belässt alle Teile exakt in ihrer DXF-Ausrichtung.
- 0° / 180° (Walzrichtung): ideal für gebürsteten Edelstahl, Holzmaserung oder richtungsgebundene Oberflächen.
- Alle 90° (empfohlen): bestes Verhältnis aus Geschwindigkeit und Materialausnutzung für die meisten Aufträge.
- Freie Drehung: erlaubt beliebige Drehwinkel – besonders hilfreich bei schrägen, dreieckigen oder gekrümmten Teilen. Der Rechenkern prüft zusätzlich eine 90°-Suche und übernimmt automatisch das bessere Ergebnis.
- Schaltfläche „Einzeldrehungen entfernen“: hebt individuelle Drehungsausnahmen auf, sodass alle Teile wieder der Projektvorgabe folgen.
- Rechenzeit (s): maximale Suchdauer (60 s sind für mittlere und große Aufträge empfehlenswert). Sie müssen nicht bis zum Ende warten: Klicken Sie auf „Beste verwenden“ (oder „Dieses übernehmen“, wenn die Anordnungen ausgeblendet sind), sobald eine Belegung überzeugt.

---

<a id="settings-general"></a>
## 5. Einstellungen — Registerkarten „Allgemein“ und „Leistung“

Alle Optionen unter Einstellungen → Allgemein (Einheiten, Sprache, Design, Mengenkürzel, Mikrostege, Schnittspalt) und Leistung (CPU-Kerne).

### Registerkarte „Allgemein“: Arbeitsplatz-Voreinstellungen

Einstellungen auf der Registerkarte „Allgemein“ werden auf diesem Computer gespeichert und verändern bereits geöffnete Projekte nicht, außer bei der Live-Darstellung:

- Einheiten und Format: wählen Sie Millimeter (mm), Zentimeter (cm) oder Zoll (in), die Maßreihenfolge (Länge × Breite oder Breite × Länge) sowie die sichtbaren Nachkommastellen (0 bis 3).
- Sprache: kompaktes Auswahlfeld mit allen 6 Sprachen (EN, ES, PT, FR, DE, IT). Änderungen wirken sofort.
- Darstellung: Hell, Dunkel oder Wie Windows (zeigt bei „Wie Windows“ an, welches Farbschema derzeit aktiv ist).
- Menge im Dateinamen: konfigurierbares Kürzel mit 1 bis 3 Buchstaben (Standard C). Als Trennzeichen vor dem Kürzel funktionieren Unterstrich (_), Leerzeichen, Bindestrich oder Punkt unabhängig von Groß-/Kleinschreibung. Live-Beispiele darunter zeigen, wie Dateinamen gelesen werden.
- Mikrostege: stellen Sie die ungeschnittene Steglänge von 0,05 bis 10 mm (Standard 0,5 mm) und die Anzahl pro Teil ein: 2 (an den Enden) oder 4 (einer pro Seite). Änderungen aktualisieren die Markierungen sofort ohne Neuberechnung.
- Gemeinsamer Schnitt: legen Sie den Laserschnittspalt (Kerf) von 0,01 bis 5 mm (Standard 0,2 mm) fest. Dies ist der exakte Abstand zwischen benachbarten Rechtecken in einem gemeinsamen Schnittblock.

### Registerkarte „Leistung“ und Schaltflächen Zurücksetzen / Schließen

Auf der Registerkarte „Leistung“ steuern Sie, wie stark der Rechenkern Ihren Prozessor auslasten darf:

- Prozessor und Kerne: zeigt die verfügbaren logischen Kerne Ihres PCs sowie die empfohlene Anzahl und bietet einen Schieberegler für die nutzbaren Kerne. Werden alle physischen Kerne gewählt, empfiehlt ein Hinweis, einen Kern freizulassen, damit Windows während der Berechnung flüssig bleibt. Für kleine Aufträge reichen meist 1 oder 2 Kerne.
- Anordnungen während der Berechnung anzeigen (standardmäßig an): Statt des Plans sehen Sie jede Anordnung, die die Engine fertigstellt, als „Versuch der Engine“ oder „Neue beste Anordnung“ gekennzeichnet, mit dem bisher besten Ergebnis. Die Berechnung bleibt unverändert. Zwischen zwei Versuchen können mehrere Sekunden vergehen, und mit nur einem Kern sieht man nur die Verbesserungen. Mit „Pro Reihe“ oben in dieser Ansicht legen Sie fest, wie viele Tafeln nebeneinander erscheinen (1 bis 10); die übrigen stehen darunter, mit Bildlaufleiste. Die Wahl wird für liegende und stehende Tafeln getrennt gespeichert.
- Maskottchen Octavio während der Berechnung anzeigen (standardmäßig an): Unten rechts erscheint ein animierter Krake und reagiert auf die Meldungen der Engine: eine bessere Anordnung, alle Teile platziert oder einige übrig. Er dient nur der Unterhaltung und ändert die Berechnung nicht. Sie können ihn auch mit dem × ausblenden, das beim Zeigen auf ihn erscheint.
- Schaltfläche „Zurücksetzen“ (unten links): setzt alle Einstellungen auf die Werksvorgaben zurück (mm, Länge × Breite, 2 Nachkommastellen, 60 s, Standardtafel 2400 × 1200 mm usw.).
- Schaltfläche „Schließen“ (oder Esc): schließt das Fenster; alle Änderungen werden automatisch sofort gespeichert.

---

<a id="settings-optimization"></a>
## 6. Einstellungen — Registerkarte „Optimierung“ (Regeln & Bestand)

Ausführliche Erklärung von Gleiche Tafeln bündeln (Automatisch / Ja / Nein), Teileanordnung, Mindestreststück, Randbesäumung pro Seite und Standardtafel.

### Tafeln mit gleicher Belegung bündeln (Automatisch / Ja / Nein)

Entstehen bei einem großen Auftrag mehrere Tafeln mit exakt identischen Teilepositionen, Drehungen und Spiegelungen (innerhalb von 0,01 mm), steuert diese Option deren Darstellung:

- Automatisch (Standard) und Ja: fassen identische Tafeln zu einer einzigen Belegung mit Multiplikator wie ×3 in der Planauswahl und im PDF-Bericht zusammen und vermeiden doppelte Seiten.
- Nein: zeigt jede physische Tafel einzeln an (Tafel 1, Tafel 2, Tafel 3…), auch bei identischer Belegung – hilfreich, wenn Sie jede physische Tafel separat prüfen oder beschriften möchten.
- Was sich niemals ändert: Gesamtwerte in der Zusammenfassung, Gesamtanzahl der Tafeln, QR-Etiketten und exportierte physische DXF-Tafeln zählen immer alle realen Tafeln. Das Sperren einer gebündelten Belegung (×3) sperrt alle 3 Kopien dieser Gruppe.

### Teileanordnung (Schmalseite / Längsseite)

Steuert, wie Teile auf der Tafel mit dem größten Rest zusammengeschoben werden, ohne die Gesamtzahl der verwendeten Tafeln zu erhöhen. Beim Überfahren der Schaltflächen erscheint eine interaktive Skizze:

- An der Schmalseite bündeln (Standard): schiebt die Teile an eine Schmalseite der Tafel, sodass das Reststück als großer rechteckiger Block am gegenüberliegenden Ende verbleibt.
- An der Längsseite bündeln: schiebt die Teile an eine Längsseite der Tafel, sodass das Reststück als durchgehender Streifen entlang der gegenüberliegenden Längsseite verbleibt.

### Mindestmaß für Reststücke, Randbesäumung und Standardtafel

Diese Einstellungen werden direkt in der Projektdatei gespeichert, sodass das Öffnen auf einem anderen PC genau dasselbe Ergebnis liefert:

- Mindestmaß für Reststücke: jeder Reststreifen oder -block unterhalb dieses Maßes zählt als Verschnitt statt als nutzbares Reststück (0 = kein Minimum, max. 5000 mm).
- Randbesäumung pro Seite (Oben, Unten, Links, Rechts): Streifen, die an jeder Tafelseite abgeschnitten und verworfen werden (bis 500 mm pro Seite), etwa bei beschädigten oder unebenen Blechkanten. Der Randabstand kommt zusätzlich hinzu.
- Standardtafel (für neue Projekte): Standardlänge und -breite für neue Projekte oder beim Klick auf „Tafel hinzufügen“ (auf diesem Computer gespeichert; ändert das geöffnete Projekt nicht).

---

<a id="microjoints-common-line"></a>
## 7. Mikrostege und automatischer gemeinsamer Schnitt

Wie Mikrostege und der gemeinsame Schnitt funktionieren, welche Teile geeignet sind und was vor dem Schneiden an der Maschine zu prüfen ist.

### Mikrostege

Mikrostege lassen winzige ungeschnittene Stege in der Schnittkontur stehen, damit kleine oder schmale Teile am Restgitter hängen bleiben und nicht kippen oder zwischen die Auflageleisten fallen.

Aktivieren Sie „Mikrostege“ in den Schachtelungsoptionen und legen Sie bei Bedarf Einzelausnahmen in der Teiletabelle fest. Da Mikrostege nachträglich auf die Konturen angewendet werden, aktualisieren Ein-/Ausschalten sowie Änderungen an Steglänge (0,05–10 mm) oder Anzahl (2 oder 4) die Vorschau und die DXF-Ausgabe sofort ohne Neuberechnung.

Platzierungsregeln: Die Stege werden ausgewogen um den Teilemittelpunkt auf geraden Abschnitten gesetzt und meiden Ecken sowie schmale Laschen. Wird ein kleines Teil in einem Innenausschnitt geschachtelt, erhält auch die Ausschnittkontur Mikrostege. Mikrostege gelten nicht für ungültige Teile, lose Konturen, Teile mit Innenlinien oder Blöcke mit gemeinsamem Schnitt.

### Automatischer gemeinsamer Schnitt

Ist „Gemeinsamer Schnitt“ in den Schachtelungsoptionen aktiviert, werden identische rechteckige Teile vor dem Schachteln zu kompakten Reihen oder Rastern gebündelt (bis zu 25 % der Tafelfläche pro Block), was Einstiche und Schnittmeter reduziert.

Eignung: gültige rechteckige Teile mit waagerechten und senkrechten Kanten, einschließlich kleiner Eckrundungen oder Fasen bis 5 mm (oder 20 % der kürzeren Seite). Teile mit langen Bögen, losen Konturen oder Innenlinien werden normal einzeln geschachtelt.

Weitere Formen: Teile, deren gegenüberliegende Seite zu mindestens 70 % gerade ist, werden ebenfalls Seite an Seite gebündelt (wo sie sich nicht berühren, wird eine kleine Lücke separat geschnitten), und Teile mit einer geraden Seite am Außenrand bilden Paare mit ihrer um 180° gedrehten Kopie (die 180°-Drehung muss erlaubt sein). Mit Mikrostegen ist jeder Block eine einzige Reihe und jedes Teil erhält seine Stege an seinem eigenen freien Rand; die Maße ändern sich nie. In den Einstellungen lässt sich begrenzen, wie viele Teile ein Block enthält.

Geometrie: Benachbarte Teile eines Blocks liegen exakt im Abstand des unter Einstellungen → Allgemein hinterlegten Laserschnittspalts (0,01–5 mm, Standard 0,2 mm) mit einer einzigen gemeinsamen Trennschnittlinie dazwischen, sodass jedes Teil sein exaktes Endmaß behält.

> **Tipp:** Schneiden Sie vor einer großen Serie mit gemeinsamem Schnitt eine Probetafel und prüfen Sie mit dem Messschieber, ob der reale Schnittspalt (Kerf) Ihrer Maschine mit dem Wert in den Einstellungen übereinstimmt.

---

<a id="diagram-summary"></a>
## 8. Interaktiver Plan, Tafelsperren und Zusammenfassung

Nutzen Sie jedes Werkzeug der Planleiste, fixieren Sie freigegebene Tafeln mit Sperren und lesen Sie alle Kennwerte der Zusammenfassung.

### Live-Inspektor, Tabellen-Hervorhebung und Farblegende

Wenn Sie im geschachtelten Tafelplan auf Elemente zeigen oder klicken, erhalten Sie sofortige Rückmeldung mit direkter Verknüpfung zur linken Tabelle:

- Geschachteltes Teil prüfen: Die Inspektorleiste zeigt Bezeichnung bzw. Dateinamen, Kennung und Exemplarnummer (z. B. [P1 #2]), Außenmaße in der aktiven Einheit, Nettofläche, Drehwinkel (und Spiegelstatus) sowie – falls es in einem Ausschnitt liegt – in welchem Trägerteil, Exemplar und Ausschnitt es sich befindet.
- Automatischer Abgleich mit der Teileliste: Sobald Sie im Plan auf ein Teil zeigen, wird die zugehörige Zeile in der linken Teiletabelle automatisch hervorgehoben und in den sichtbaren Bereich gescrollt, sodass Sie es sofort finden oder bearbeiten können.
- Nutzbares Reststück prüfen: Wenn Sie auf eine grün gestrichelte Reststückfläche zeigen, zeigt die Leiste „Reststück“ zusammen mit der exakten Länge × Breite in der aktiven Einheit an.
- Farblegende unter dem Plan: kennzeichnet normale Teile, in Ausschnitten geschachtelte Teile, Linien für gemeinsamen Schnitt, nutzbare Reststücke und den Tafel-Randabstand.
- Schaltflächen „Zurück“ / „Weiter“: unterhalb des Plans, um schnell zwischen Tafeln oder gebündelten Belegungen (×N) zu wechseln. Ist der Plan leer, können Sie die Anwendung über „Beispielfall laden“ sofort testen.

### Plan-Werkzeugleiste, Live-Fortschritt und Statusleisten

Über der Tafelzeichnung halten die Werkzeugleiste und Statusleisten alle wichtigen Bedienelemente und Hinweise jederzeit sichtbar:

- Tafelauswahl, Zoom-Anzeige (%) und Kennzeichen der aktiven Einheit (mm / cm / in): zeigen den aktuellen Ansichtsstatus auf einen Blick.
- Tafel sperren (Schloss): fixiert die aktive Tafel (oder gebündelte Gruppe). Wenn Sie übrige Teile oder Optionen ändern und auf „Neu berechnen“ klicken, bleiben gesperrte Tafeln unverändert und nur freie Tafeln werden neu berechnet.
- Ansicht sperren, Alle anzeigen, An Breite anpassen und Ansicht drehen (90°-Schritte): steuern Zoomen, Scrollen und Vorschauausrichtung, ohne den tatsächlichen Schnittwinkel zu verändern.
- Textgröße, Farbpalette, Bemaßungen und Bezeichnungen: passen die Lesbarkeit an und blenden Außenmaße ein oder aus – einschließlich der dritten Bemaßung für die genutzte Länge oder Höhe der letzten Tafel.
- Exportieren… und QR-Etiketten…: öffnen die Exportfenster direkt aus der Leiste (auf schmaleren Bildschirmen wandern zusätzliche Schaltflächen automatisch in ein sichtbares Menü „Mehr“). Halten Sie Ctrl + Mausrad zum Zoomen gedrückt, und scrollen oder ziehen Sie zum Verschieben.
- Mikrostege-Leiste: ein Hinweisstreifen über der Zeichnung, der anzeigt, ob Mikrostege für alle oder nur für einige Teile aktiv sind, zusammen mit der aktuellen Steglänge (mm) und Anzahl pro Teil.
- Live-Berechnungsleiste: zeigt während der Berechnung den Fortschritt und die aktiven Prozessorkerne an. Ist „Anordnungen während der Berechnung anzeigen“ aktiviert, beenden Sie mit „Beste verwenden“ vorzeitig und behalten die beste Anordnung, auch wenn gerade ein anderer Versuch zu sehen ist; sonst heißt die Schaltfläche „Dieses übernehmen“. „Abbrechen“ bricht ab und verwirft den Durchlauf.
- Hinweise zu veralteter Berechnung und nicht platzierten Teilen: Wenn Sie nach der Berechnung eine Eingabe ändern, warnt eine Statusleiste vor einem veralteten Ergebnis und deaktiviert Tafelsperren bis zur Neuberechnung; konnten Teile nicht platziert werden, meldet eine weitere Leiste die genaue Anzahl.

### Zusammenfassung lesen (Grafischer Balken, Gesamt, Einstellungen, Nicht platziert)

Die rechte Spalte fasst sowohl die rechnerische Effizienz der Schachtelung als auch die genauen Parameter zusammen, mit denen sie erzeugt wurde:

- Grafischer Ausnutzungsbalken: Oben auf der Registerkarte „Gesamt“ zeigt ein farbiger waagerechter Balken auf einen Blick das Verhältnis von platzierten Teilen, nutzbaren Reststücken und Verschnitt.
- Registerkarte „Gesamt“: Verwendete Tafeln, Gesamtausnutzung (Nettoteilefläche ÷ Gesamtfläche der verwendeten Tafeln), Nutzbare Ausnutzung (bezogen auf den tatsächlich genutzten Bereich der letzten Tafel), Genutzte Länge oder Höhe der letzten Tafel, Nutzbare Reststücke, Verschnitt, Entsprechende Fläche (m² metrisch oder ft² bei Zoll), Platzierte Teile (platziert / angefordert), Teile in Ausschnitten, Rechenzeit, Versuche (samt Prozessoranzahl) und Drehungen der Belegung (ob 90° oder Freie Drehung gewonnen hat).
- Registerkarte „Einstellungen“: schreibgeschützte Übersicht der aktiven Parameter des aktuellen Ergebnisses.
- Nicht platzierte Teile: listet jedes nicht untergebrachte Teil mit der genauen Ursache auf (Größer als die verfügbare Tafel, Keine weiteren Tafeln verfügbar oder Passt nicht auf eine einzelne Tafel). Ein Klick auf einen Eintrag scrollt die linke Teiletabelle direkt zur entsprechenden Zeile und hebt sie kurz visuell hervor.

---

<a id="export-labels"></a>
## 9. Exportieren von DXF, PDF-Berichten, Bildern und QR-Etiketten

Alle Registerkarten, Optionen und Druckerkalibrierungen in den Fenstern „Exportieren“ und „QR-Etiketten“.

### Exportfenster: DXF, PDF-Bericht, Teileliste, PNG und SVG

Öffnen Sie „Exportieren“ über die Plan-Werkzeugleiste oder das Hauptmenü (⋮). Ihre Exportvorgaben werden automatisch über Sitzungen hinweg gespeichert:

- DXF exportieren (Desktop-App): schreibt Schnittkonturen auf Ebene 0 und den Tafelrahmen auf eine nicht geschnittene Referenzebene. Kontrollkästchen: „Eine einzelne DXF-Datei“ (legt alle Tafeln nebeneinander in eine Datei statt einer DXF-Datei pro Tafel) und „Mit Teilebezeichnungen“ (fügt die nicht geschnittene Ebene ETIQUETAS hinzu). Vorhandene Dateien im Zielordner werden niemals überschrieben – neue Exporte werden automatisch durchnummeriert (_2, _3…).
- PDF-Tafelbericht: Deckblatt mit Gesamtübersicht sowie eine Seite pro Tafel (oder gebündelter Belegung ×N). Optionen: Dateiname mit Datum, Schriftgröße (Klein/Normal/Groß), bearbeitbarer Kopfzeilentext und Zusatztext, Zusammenfassung anzeigen, Tabellen je Tafel, Tafeln pro Seite, Seitenausrichtung (Automatisch/Querformat/Hochformat), Position der Zeichnung, Datum, Maße, Bezeichnungen, Farbpalette und optionales Firmenlogo (PNG/JPG, mit Logo entfernen).
- Teileliste (PDF): tabellarischer Katalog mit echten Vektor-Vorschaubildern jedes Teils (funktioniert auch schon vor einer Berechnung). Optionen: Vorschaugröße (Klein/Mittel/Groß), Zeilenreihenfolge (Tabelle/Name/Menge/Fläche), nur aktive Teile und Spaltenauswahl.
- PNG-Bild: aktive Tafel oder alle Tafeln, Auflösung Normal (1600 px) oder Hoch (2400 px), Farbpalette, Maße und Bezeichnungen.
- SVG-Vektorgrafik: bearbeitbare proportionale Vektorgrafik der aktiven Tafel oder aller Tafeln mit Farbpalette, Maßen und Bezeichnungen.

### QR-Etiketten-Fenster und Druckerkalibrierung

Öffnen Sie „QR-Etiketten“, um selbstklebende Kennzeichnungsetiketten mit QR-Code, Teilenamen, Abmessungen und Tafelnummer zu drucken:

- Bogenformat oder benutzerdefinierte Geometrie: wählen Sie einen handelsüblichen Avery-/Etikettenbogen oder definieren Sie Papierformat, Spalten, Zeilen, Ränder und Abstände selbst.
- Reihenfolge und „Starten bei Etikett Nr.“: sortiert nach Tafel oder nach Teil und überspringt bereits verbrauchte Felder auf angebrochenen Etikettenbögen.
- Etiketteninhalt: optionale Textzeile, Fertigungsauftragsnummer, Kontrollkästchen „QR-Code einfügen“ und „Hilfsrahmen zeichnen“.
- Drucker-Versatzkorrektur: feine horizontale und vertikale Korrektur in Millimetern (von −30 mm bis +30 mm) sowie die Schaltfläche „Testseite (100 %)“, um die exakte Ausrichtung vorab auf Normalpapier zu prüfen.

---

<a id="projects-settings"></a>
## 10. Projekte, obere Leiste, Diagnose, Über, Updates und Unterstützung

Speichern und öffnen Sie Projekte sicher, prüfen Sie auf Updates, exportieren Sie anonyme Diagnoseprotokolle und unterstützen Sie die Entwicklung.

### Projekte speichern und Schutz vor ungespeicherten Änderungen

Klicken Sie auf „Speichern“ (oder öffnen Sie das Auswahlmenü für „Speichern unter…“), um Ihr Projekt als kompakte .json-Datei mit allen Teilen, Tafeln und Projektoptionen (einschließlich Besäumung, Teileanordnung und Mindestreststück) zu sichern. Aktivieren Sie „Ergebnis beim Speichern einbeziehen“, wenn auch das zuletzt berechnete Schachtelungsergebnis in der Datei gespeichert werden soll.

Jede Änderung an Teilen, Tafeln oder Optionen lässt sich rückgängig machen (Ctrl+Z) oder wiederholen (Ctrl+Y). Beim Starten eines neuen Projekts, Öffnen einer anderen Datei oder Schließen des Fensters mit ungespeicherten Änderungen schützt eine Sicherheitsabfrage Ihre Arbeit.

### Diagnoseprotokoll, Über, Updates und freiwillige Unterstützung

Erreichbar über das Hauptmenü (⋮) oben rechts:

- Diagnoseprotokoll: erfasst anonyme technische Ereignisse zur Fehlerdiagnose mit Schaltflächen zum Kopieren und Exportieren. Dateipfade und Dateinamen werden niemals gespeichert.
- Fenster „Über“: zeigt die Anwendungsversion, Open-Source-Lizenzen von Drittanbietern, einen Link zur Projektunterstützung sowie „Nach Updates suchen“ (stellt nur beim Klick eine Internetverbindung her, zeigt den Downloadfortschritt und erinnert vor der Installation ans Speichern).
- Projekt unterstützen (PayPal): freiwilliges Spendenfenster über das Menü und „Über“ sowie eine freundliche Erinnerung alle 100 Programmstarts. Öffnet niemals selbstständig den Browser und blockiert Ihre Arbeit nicht.

---

<a id="shortcuts-troubleshooting"></a>
## 11. Tastenkürzel und Fehlerbehebung

Arbeiten Sie schneller mit Tastenkürzeln und lösen Sie die häufigsten Probleme rund um DXF, Schachtelung, Einheiten und Druck.

### Tastenkürzel

In der gesamten Anwendung verfügbar:

- F1: dieses Benutzerhandbuch öffnen.
- Ctrl + S / Ctrl + Shift + S: Projekt speichern / Projekt speichern unter…
- Ctrl + O: vorhandenes Projekt öffnen.
- Ctrl + Z / Ctrl + Y: Änderungen an Teilen, Tafeln und Optionen rückgängig machen oder wiederholen.
- Esc: aktiven Dialog, Menü oder Handbuchfenster schließen.
- Ctrl + Mausrad: Tafelplan vergrößern oder verkleinern.
- Doppelklick auf die Handbuch-Kopfzeile: Handbuchfenster maximieren oder wiederherstellen.

### Häufige Probleme und Lösungen

Prüfen Sie diese schnellen Lösungen, falls sich etwas unerwartet verhält:

- Teil als ungültig markiert: öffnen Sie die DXF-Datei in Ihrem CAD-Programm und prüfen Sie, ob die Außenkontur ohne Selbstüberschneidungen oder winzige Lücken geschlossen ist.
- Hinweis „Teil passt nicht“: prüfen Sie, ob das Teil nach Abzug der Randbesäumung (Einstellungen → Optimierung) und des Randabstands (Schachtelungsoptionen) noch auf die Tafel passt, oder aktivieren Sie „Alle 90°“ bzw. „Freie Drehung“.
- Langsame Berechnung bei freier Drehung: testen Sie zuerst „Alle 90°“ oder weisen Sie „Freie Drehung“ nur schrägen oder gekrümmten Teilen statt allen Teilen zu.
- Brüche werden nicht akzeptiert: stellen Sie sicher, dass unter Einstellungen → Allgemein (oder im Importfenster beim Tafelimport) Zoll (in) aktiviert ist.
- Verschobene QR-Etiketten: drucken Sie die „Testseite (100 %)“ aus dem QR-Etiketten-Fenster und justieren Sie den horizontalen/vertikalen Millimeterversatz, bis die Hilfsrahmen exakt mit Ihrem Etikettenbogen übereinstimmen.
