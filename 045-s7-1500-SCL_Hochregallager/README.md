# 🏭 Projekt 045 – SCL-Hochregallagerverwaltung (S7-1500)

## 📌 Projektübersicht

Dieses Projekt beschäftigt sich mit der **digitalen Lagerverwaltung eines Hochregallagers mit 50 Lagerfächern**. Die Steuerungslogik wurde in **SCL (Structured Control Language)** mit Siemens **TIA Portal V17** für eine **SIMATIC S7-1500 (CPU 1516F-3 PN/DP)** entwickelt. Eine Visualisierung mit **SIMATIC WinCC Runtime Advanced** ermöglicht die Bedienung und Beobachtung der Lagerplätze.

Das Lagersystem verwaltet **Materialnummern von 1 bis 99**. Jedes Fach kann genau ein Material aufnehmen. Die Materialnummer `0` kennzeichnet ein freies Lagerfach. Für belegte Fächer werden die Materialnummer und ein Datum-/Uhrzeitwert im Datenbaustein abgelegt.

**Schwerpunkte:** SCL-Programmierung, Datenbausteine, Arrays, Schleifen, Multiinstanzen, Flankenerkennung (`R_TRIG`), Datum/Uhrzeit (`DTL`) und HMI-Anbindung.

---

## 🖼️ Projektansichten

### Aufgabenstellung und Lagerlayout

![Hochregallager – Aufgabenstellung](docs/images/Lager_Aufgabe.png)

*Prinzipdarstellung mit 50 Lagerfächern, Palettierer und Transportband.*

### WinCC Runtime Advanced – Lagerverwaltung

![Hochregallager – WinCC Runtime Advanced](docs/images/WinCC_Lagerverwaltung.png)

*Die gezeigte HMI-Ansicht visualisiert die Lagerfächer 1–25 sowie Materialnummern, Zeitangaben und die Bedienfunktionen.*

---

## ⚙️ Funktionen

| Funktion | Beschreibung | Status im dokumentierten Programm |
|---|---|---|
| Einlagern | Ein Material im ersten freien Lagerfach speichern | Implementiert in `FB2` |
| Auslagern | Lagerfach anhand der eingegebenen Materialnummer suchen und freigeben | Implementiert in `FB3` |
| Lagerdaten löschen | Materialnummern und Datumsfelder aller 50 Lagerfächer zurücksetzen | Implementiert in `FB4` |
| Materialnummer zählen | Vorkommen einer Materialnummer im Lager ermitteln | Implementiert in `FB5`; Initialisierung des Zählers prüfen |
| Zeitstempel erfassen | Aktuelle lokale SPS-Zeit mit `RD_LOC_T` lesen | Implementiert in `FB1` |
| Lagerstatus ermitteln | `Voll`, `Leer` und Anzahl freier Fächer berechnen | Im Datenbaustein vorgesehen; `FB6` noch ohne Logik |
| Fachbelegung ausgeben | Fächer 1–8 jeweils einer Belegungsanzeige zuordnen | Schnittstellen vorhanden; `FB7` noch ohne Logik |
| HMI-Bedienung | Materialnummerneingabe, Ein-/Auslagern, Löschen, Zählen und Lagerplatzanzeige | In WinCC projektiert |

> **Hinweis zum Umsetzungsstand:** Die ursprüngliche Aufgabenstellung fordert sämtliche Funktionen. Im TIA-Portal-Programmausdruck sind die Bausteine `FB6` und `FB7` angelegt, aber ohne Programmanweisungen. Sie sind daher hier bewusst als offene Erweiterungen gekennzeichnet.

---

## 🧱 Hardware und Software

| Komponente | Spezifikation |
|---|---|
| Steuerung | SIMATIC S7-1500 – CPU 1516F-3 PN/DP |
| Artikelnummer der CPU | `6ES7 516-3FN01-0AB0` |
| Engineering | Siemens TIA Portal V17 / STEP 7 |
| SPS-Programmiersprachen | SCL für die Funktionsbausteine, KOP für `OB1` |
| Visualisierung | SIMATIC WinCC Runtime Advanced V17 |
| Simulation | S7-PLCSIM V17 als verfügbare Projektumgebung |
| Projektarchiv | `LagerAufgabe_20261005_20261006_1257.zap17` |

Die CPU ist zwar fehlersicher ausgeführt; eine sicherheitsgerichtete F-Programmierung ist in dieser Aufgabe nicht dokumentiert.

---

## 🧩 SPS-Programmstruktur

| Baustein | Bezeichnung | Aufgabe |
|---|---|---|
| `OB1` | `Main` | Zyklischer Aufruf der Lagersteuerung |
| `FB1` | `Lager` | Hauptbaustein, Multiinstanzen, Zeitstempel |
| `FB2` | `Einlagern` | Erstes freies Fach suchen und belegen |
| `FB3` | `Auslagern` | Materialnummer suchen und Fach leeren |
| `FB4` | `DB_löschen` | Lagerfachdaten zurücksetzen |
| `FB5` | `Materialnummer_zählen` | Vorkommen der Artikelnummer zählen |
| `FB6` | `Lagerinhalt` | Vorgesehene Berechnung des Belegungsstatus (noch leer) |
| `FB7` | `Ausgang_Fachnummer` | Vorgesehene Belegungsmeldung für Fächer 1–8 (noch leer) |
| `DB1` | `Lager_DB` | Instanz-DB für `FB1` und seine Multiinstanzen |
| `DB2` | `HochregallagerDB` | Speicherung der Material- und Lagerdaten |
| `DB3` | `HMI_DB` | Steuerbefehle der Visualisierung |
| UDT | `Datenspeicher` | Struktur mit `Materialnummer` und `DatumUhrzeit` |

In der bereitgestellten Programmversion ruft `FB1` die Multiinstanzen `FB2` bis `FB5` auf. Die Bausteine `FB6` und `FB7` sind zwar vorhanden, werden aber im dokumentierten Hauptbaustein noch nicht aufgerufen.

### Vereinfachter Programmablauf

```text
OB1 (Main)
  └── FB1 (Lager)  [Instanz-DB: Lager_DB]
       ├── RD_LOC_T          → aktuelle lokale Zeit
       ├── FB2 Einlagern     → freies Fach suchen
       ├── FB3 Auslagern     → Materialnummer suchen
       ├── FB4 DB_löschen    → Lagerfachdaten löschen
       └── FB5 Materialnummer_zählen

DB2 HochregallagerDB ↔ SCL-Bausteine ↔ WinCC Runtime Advanced
```

---

## 🗃️ Datenstruktur

Die Lagerdaten werden im globalen DB `HochregallagerDB [DB2]` verwaltet. Das zentrale Array umfasst 50 Einträge:

```scl
Lagerfach : Array[1..50] of "Datenspeicher";
```

Der UDT `Datenspeicher` enthält die Felder:

| Feld | Datentyp | Bedeutung |
|---|---|---|
| `Materialnummer` | `Int` | Artikelnummer; `0` = freies Fach |
| `DatumUhrzeit` | `DTL` | Zuletzt zugeordneter Datum-/Uhrzeitwert |

Weitere Variablen in `DB2`:

| Variable | Funktion |
|---|---|
| `MaterialnummerEingeben` | Such-/Zählwert für die eingegebene Materialnummer |
| `MaterialnummerVorhanden` | Status der Materialsuche |
| `Aktuelle Daten.Materialnummer` | Materialnummer für eine neue Einlagerung |
| `Aktuelle Daten.DatumUhrzeit` | Aktuell eingelesener Zeitstempel |
| `SummeMaterialnummer` | Ergebnis der Artikelzählung |
| `LagerVoll`, `LagerLeer` | Vorgesehene Lagerstatussignale |
| `LagerFreiePlätze` | Vorgesehene Anzahl freier Lagerplätze |

Die Lagerfachnummer wird durch den **Array-Index** repräsentiert, zum Beispiel `Lagerfach[3]` für Fach 3.

---

## 🔁 Funktionsbeschreibung

### 1. Einlagern – `FB2`

1. Die gewünschte Materialnummer wird in `HochregallagerDB."Aktuelle Daten".Materialnummer` bereitgestellt.
2. Nach einer positiven Flanke am Einlagerbefehl sucht eine `FOR`-Schleife die Plätze `1` bis `50` ab.
3. Das **erste Fach mit `Materialnummer = 0`** wird ausgewählt.
4. Materialnummer und aktueller Datum-/Uhrzeitwert werden dort gespeichert.
5. Ist kein freier Platz vorhanden, endet die Funktion ohne Eintrag.

Auszug aus der dokumentierten SCL-Logik:

```scl
FOR #T_Index := 1 TO 50 DO
    IF "HochregallagerDB".Lagerfach[#T_Index].Materialnummer = 0 THEN
        GOTO SP01;
    END_IF;
END_FOR;
RETURN;

SP01:
"HochregallagerDB".Lagerfach[#T_Index].Materialnummer :=
    "HochregallagerDB"."Aktuelle Daten".Materialnummer;
"HochregallagerDB".Lagerfach[#T_Index].DatumUhrzeit :=
    "HochregallagerDB"."Aktuelle Daten".DatumUhrzeit;
```

### 2. Auslagern – `FB3`

Die Steuerung durchsucht die Fächer `1` bis `50` nach `MaterialnummerEingeben`. Bei einem Treffer wird `MaterialnummerVorhanden` gesetzt. Nach positiver Flanke des Auslagerbefehls wird die Materialnummer des ersten gefundenen Faches auf `0` gesetzt. Das gespeicherte Datumsfeld wird mit dem im Baustein verwendeten Rücksetzwert überschrieben.

**Wichtig:** Bei mehrfach vorhandenen gleichen Materialnummern wird pro Auslagerbefehl der zuerst gefundene Eintrag bearbeitet.

### 3. Lagerdaten löschen – `FB4`

Eine positive Flanke am Löschbefehl löst eine `FOR`-Schleife über alle 50 Lagerfächer aus. Die Materialnummern werden auf `0` gesetzt und die zugehörigen Datumsfelder überschrieben. Andere DB-Felder, etwa gespeicherte Zählergebnisse, werden im gezeigten Code nicht ausdrücklich zurückgesetzt.

### 4. Materialnummer zählen – `FB5`

`FB5` durchläuft alle Lagerfächer und vergleicht die hinterlegte Artikelnummer mit `MaterialnummerEingeben`. Das Ergebnis wird in `HochregallagerDB.SummeMaterialnummer` abgelegt.

Im vorliegenden Code wird der temporäre Summenwert `T_Summe` nicht ausdrücklich auf `0` initialisiert. Für ein zuverlässig reproduzierbares Zählergebnis sollte dies vor der Schleife ergänzt und getestet werden.

### 5. Datum und Uhrzeit – `FB1`

Die lokale CPU-Zeit wird mit `RD_LOC_T` in eine `DTL`-Variable gelesen und anschließend im Datenbaustein als aktueller Zeitwert bereitgestellt. Dadurch kann der Einlagerbaustein beim Speichern den Zeitstempel übernehmen.

---

## 🖥️ HMI-Bedienung (WinCC Runtime Advanced)

Die Visualisierung stellt im gezeigten Bild **25 nummerierte Lagerfächer (1–25)** als Kacheln dar. Die gesamte Datenstruktur enthält 50 Plätze. Pro Kachel sind eine Materialnummer und eine Zeitangabe zu sehen; der Zustand wird zusätzlich farblich visualisiert.

| Bedienelement | Bedeutung |
|---|---|
| `Einlagern (E0_0)` | Einlagerbefehl auslösen |
| `Auslagern (E0_1)` | Gewählte Materialnummer auslagern |
| `ZählenMaterialnummer` | Anzahl der gesuchten Materialnummer ermitteln |
| `LöschenDB (E0_2)` | Lagerfachdaten zurücksetzen |
| `Aktuelle Materialnummer` | Anzeige der aktuellen Materialnummer |
| `Aktuelle MaterialnummerEingeben` | Eingabe einer Such-/Zählmaterialnummer |
| Zahlenfeld neben `ZählenMaterialnummer` | Anzeige des ermittelten Zählergebnisses |

**Signalzuordnung:** Die Aufgabenstellung verwendet `E0.0` bis `E0.3` für vier Bedienaktionen. Im dokumentierten `OB1` werden die vier Befehle jedoch über die Variablen `HMI_DB.E_Einlagern`, `E_Auslagern`, `E_LöschenDB` und `E_ZählenMaterialnummer` an `FB1` weitergegeben.

---

## ✅ Testfälle zur Überprüfung

| Test | Erwartetes Ergebnis |
|---|---|
| Materialnummer `5` in ein leeres Lager einlagern | Nummer `5` erscheint im ersten freien Fach |
| Dieselbe Materialnummer erneut einlagern | Ein weiteres freies Fach wird verwendet |
| Materialnummer `5` zählen | Anzahl der Vorkommen wird ausgegeben |
| Materialnummer `5` auslagern | Der erste gefundene Eintrag wird auf `0` gesetzt |
| Nicht vorhandene Materialnummer auslagern | Kein Lagerfach wird verändert |
| Einlagern bei 50 belegten Fächern | Kein weiterer Eintrag wird geschrieben |
| Lagerdaten löschen | Materialnummern in allen 50 Fächern werden `0` |

Diese Tabelle beschreibt **Prüfschritte mit Sollverhalten**; sie ist kein Nachweis dafür, dass sämtliche Tests bereits erfolgreich abgeschlossen wurden.

---

## 🔧 Offene Punkte und technische Hinweise

- **`FB6 Lagerinhalt`**: Berechnung von `LagerVoll`, `LagerLeer` und `LagerFreiePlätze` ergänzen.
- **`FB7 Ausgang_Fachnummer`**: Fachbelegung der Plätze 1–8 auf die vorgesehenen Ausgänge abbilden.
- **Zählvariable**: `T_Summe` zu Beginn von `FB5` auf `0` setzen und anschließend die Zählergebnisse prüfen.
- **Wertebereich**: Die Vorgabe `1..99` für Materialnummern soll vor Einlagerung vollständig geprüft werden; der gezeigte Code verhindert zunächst nur die Materialnummer `0`.
- **Flankenerkennung**: Die Befehlsauswertung mit `R_TRIG` auch bei ungültigen Eingaben und erfolgloser Suche auf ein konsistentes Flankenverhalten testen.
- **Speicherverhalten**: Die Lagerdaten sind laut DB-Ausdruck nicht remanent projektiert. Für eine produktive Lagerverwaltung wären ein definiertes Wiederanlauf- und Datensicherungskonzept erforderlich.
- **Praxisabgrenzung**: Die Palettierer- und Transportbanddarstellung in der Aufgabenstellung bedeutet nicht automatisch, dass eine reale Materialförderung und Positionierung programmiert wurde.

---


## 👨‍💻 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

## 📬 Kontakt

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

*Dieses Repository dokumentiert ein Lern- und Übungsprojekt zur SPS-Programmierung und HMI-Visualisierung mit Siemens TIA Portal.*
