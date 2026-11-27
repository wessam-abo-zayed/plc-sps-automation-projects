# 051 – S7-1500 | SCL-Mischanlage mit paralleler Schrittkette und WinCC HMI

## 📌 Projektübersicht

Dieses Projekt realisiert die Ablaufsteuerung einer **automatisierten Mischanlage mit drei Vorratsbehältern und drei Prozessbehältern**. Die Steuerungslogik wurde in **Siemens TIA Portal V17** für eine **SIMATIC S7-1500 (CPU 1516F-3 PN/DP)** entwickelt. Die Prozessschritte sind in **SCL (Structured Control Language)** als Schrittkette mit **parallelen Ablaufzweigen** programmiert. Eine **WinCC Runtime Advanced**-Oberfläche dient zur Bedienung und Visualisierung.

Die beiden Vorbereitungsprozesse laufen parallel ab. Anschließend werden ihre Inhalte im dritten Behälter zusammengeführt, weiter erwärmt und zum Abschluss entleert.

> **Hinweis:** Das Projekt ist eine Automatisierungs-/Schulungsanwendung. Die Dokumentation zeigt die projektierte Logik und die HMI-Visualisierung, nicht den Nachweis einer sicherheitstechnischen Abnahme.

## 🖥️ Visualisierung (WinCC Runtime Advanced)

![WinCC Runtime Advanced – Mischanlage und Schrittkette](docs/images/WinCC_Mischanlage.png)

Die HMI-Ansicht zeigt links die Ablauf- und Betriebsartensteuerung und rechts das Anlagenbild mit Behältern, Ventilen, Rührwerken, Heizungen sowie Füllstands- und Temperaturanzeigen.

## ⚙️ Verwendete Technologien

| Komponente | Beschreibung |
|---|---|
| Steuerung | SIMATIC S7-1500, CPU 1516F-3 PN/DP (6ES7 516-3FN01-0AB0) |
| Engineering | Siemens TIA Portal V17 |
| SPS-Programmierung | SCL für Hauptprogramm, Schritt- und Transitionslogik; FUP für Analogwertskalierung |
| Visualisierung | Siemens WinCC Runtime Advanced |
| Struktur | OB, FC, FB, Instanz-DB und benutzerdefinierter Datentyp (UDT) |
| Prozess | Parallel geführte Teilprozesse, Füllstandserfassung, Mischen, Heizen und Entleeren |

## 🎯 Aufgabenstellung und Prozessablauf

Nach Einschalten des Hauptschalters **S0** und Betätigung von **S1 Start** beginnen zwei Teilprozesse gleichzeitig.

**Teilprozess A – Behälter 1**

1. Vorratsbehälter 1 gibt Material über **1Y1** in Behälter 1 ab, bis der Füllstand **4.000** erreicht.
2. Anschließend füllt Vorratsbehälter 2 über **2Y1** Behälter 1 bis **10.000** auf.
3. Das Rührwerk **M1** und die **Heizung 1** werden aktiviert.
4. Behälter 1 wird auf **60 °C** erwärmt.

**Teilprozess B – Behälter 2 (parallel)**

1. Vorratsbehälter 3 befüllt Behälter 2 über **3Y1** bis zum Füllstand **10.000**.
2. Danach wird das Rührwerk **M2** aktiviert.
3. Die parallele Teilstrecke wartet auf die Zusammenführung mit dem ersten Prozess.

**Gemeinsamer Folgeprozess – Behälter 3**

1. Nach Freigabe beider Teilprozesse öffnen **4Y1** und **5Y1**; beide Behälter werden in Behälter 3 entleert.
2. Die Aufgabenstellung sieht in Behälter 3 einen Füllstand von **20.000** vor; die im SCL-Code dokumentierte Weiterschaltung zum Heizschritt prüft dagegen, ob **Behälter 1 und 2 leer** sind.
3. **M3** und **Heizung 2** werden eingeschaltet.
4. Bei **90 °C** werden Heizung 2 und M3 deaktiviert; über **6Y1** wird das Fertigprodukt abgelassen.
5. Sobald Behälter 3 leer ist, kehrt die Schrittkette in die Grundstellung zurück.

## 🔁 SCL-Schrittkette

Die Schrittkette ist im Funktionsbaustein `Schrittkette_Mischanlage` realisiert. Eine separate parallele Verzweigung verarbeitet das Befüllen und Mischen des zweiten Behälters.

| Interne Schrittnummer | Funktion | Übergangsbedingung |
|---|---|---|
| `0` | Start-/Resetzustand; Ausgänge zurücksetzen | Hauptschalter S0 aktiv |
| `10` | Grundstellung und Startfreigabe | S1 betätigt und alle drei Behälter leer |
| `20` | Behälter 1 über 1Y1 teilweise füllen | Füllstand 1 ≥ 4.000 |
| `30` | Behälter 1 über 2Y1 fertigfüllen | Füllstand 1 ≥ 10.000 |
| `40` | M1 und Heizung 1 einschalten | Temperatur 1 ≥ 60 °C **und** paralleler Mischschritt aktiv |
| `50` | Behälter 1 und 2 über 4Y1/5Y1 entleeren | Beide Behälter leer |
| `60` | Behälter 3 mit M3 und Heizung 2 verarbeiten | Temperatur 3 ≥ 90 °C |
| `70` | Behälter 3 über 6Y1 entleeren | Behälter 3 leer |
| `110` (parallel) | Behälter 2 über 3Y1 befüllen | Füllstand 2 ≥ 10.000 |
| `120` (parallel) | M2 einschalten | Zusammenführung über die Bedingung in Schritt 40 |

Im TIA-Portal-Programm entsprechen die **internen Schrittnummern** nicht unmittelbar der Nummerierung der grafischen Schrittboxen auf dem HMI-Bild.

### Betriebsarten

- **Automatik:** Der nächste Schritt wird ausgeführt, sobald seine Übergangsbedingung erfüllt ist.
- **Tippen:** Die Weiterschaltung benötigt zusätzlich eine positive Flanke am HMI-Befehl `Push`.
- **Reset:** Die Schrittzeiger werden auf den Startzustand zurückgesetzt; der Startschritt setzt die Stellglieder und Rührwerke zurück.

Die Betriebsartenwahl erfolgt im FB über Flankenerkennung (`Wahl_Auto`, `Wahl_Tippen`, `Push`). Der Standardwert von `Auto_ON` ist im Instanz-DB auf `TRUE` eingestellt.

## 🧩 SPS-Programmstruktur

| Baustein | Typ | Funktion |
|---|---|---|
| `Main_SCL` | `OB1`, SCL | Zyklischer Aufruf der Analogwertskalierung und des Schrittketten-FB |
| `Schrittkette_Mischanlage` | `FB1`, SCL | Hauptschrittkette, Simultanverzweigung, Aktoren und Betriebsarten |
| `Schrittkette_Mischanlage_DB` | `DB1` | Instanzdaten, Schrittzustände und Betriebsartenstatus |
| `Transitionsbearbeitung` | `FC2`, SCL | Ermittlung des nächsten Schrittes abhängig von Betriebsart und Übergangsbedingung |
| `Skalieung Analogeingänge` | `FC300`, FUP | Skalierung der Temperatur-Rohwerte (Originalname im Projekt) |
| `HMI_VIS` | `DB2` | HMI-Kommandos und Rohwerte zur Visualisierung/Bedienung |
| `Schrittstruktur` | UDT | Einheitliche Datengrundlage für jeden Schrittkettenschritt |

Die UDT `Schrittstruktur` enthält `Schrittnummer (UInt)`, `Schritt_aktiv (Bool)`, `Schrittlaufzeit (Time)` und `Startzeitpunkt (LDT)`.

### Übergangslogik

Der Baustein `Transitionsbearbeitung` ermittelt die Folgeschrittnummer anhand der Übergangsbedingung und der gewählten Betriebsart:

- **Automatik:** Weiter, wenn `Auto gewählt` und `Transitionsbedingung` wahr sind.
- **Tippen:** Weiter nur, wenn zusätzlich `Tippfreigabe` vorliegt.
- **Sonst:** Aktuelle Schrittnummer beibehalten.

## 🌡️ Temperaturerfassung und Analogwertskalierung

In `FC300` werden für Behälter 1 und 3 die Temperatur-Rohwerte mit `NORM_X` und `SCALE_X` umgerechnet:

- Rohbereich: **0 bis 27.648**
- Skalierter Bereich: **0 bis 100 °C**
- Zielvariablen: `%MW26` (Behälter 1) und `%MW28` (Behälter 3), Typ `Int`

Die HMI-Schnittstelle enthält hierfür `Temperaturwert_Beh1_roh_HMI` und `Temperaturwert_Beh3_roh_HMI` im DB `HMI_VIS`.

## 🔌 Wichtige PLC-Adressen

### Aktoren (Ausgänge)

| Adresse | Signal | Funktion |
|---|---|---|
| `%A0.0` | `1Y1` | Ablassventil Vorratsbehälter 1 |
| `%A0.1` | `2Y1` | Ablassventil Vorratsbehälter 2 |
| `%A0.2` | `3Y1` | Ablassventil Vorratsbehälter 3 |
| `%A0.3` | `4Y1` | Ablassventil Behälter 1 |
| `%A0.4` | `5Y1` | Ablassventil Behälter 2 |
| `%A0.5` | `6Y1` | Ablassventil Behälter 3 |
| `%A0.6` | `M1` | Rührwerk Behälter 1 |
| `%A0.7` | `M2` | Rührwerk Behälter 2 |
| `%A1.0` | `M3` | Rührwerk Behälter 3 |
| `%A1.1` | `Heizung1` | Heizung Behälter 1 |
| `%A1.2` | `Heizung2` | Heizung Behälter 3 |

### Mess- und Prozesswerte

| Adresse | Signal | Datentyp |
|---|---|---|
| `%MW20` | `Inhalt Behälter 1` | `Int` |
| `%MW22` | `Inhalt Behälter 2` | `Int` |
| `%MW24` | `Inhalt Behälter 3` | `Int` |
| `%MW26` | `Temperaturwert Beh 1` | `Int` |
| `%MW28` | `Temperaturwert Beh 3` | `Int` |
| `%EW4` | `Temperaturwert_Beh1_roh` | `Int` |
| `%EW6` | `Temperaturwert_Beh3_roh` | `Int` |

**Achtung – abweichende Dokumentationsstände bei S0/S1:** In der Aufgabenstellung und in `PLCTags.xlsx` sind S0/S1 als `%E0.0`/`%E0.1` angegeben. In der TIA-Projektdokumentation (`Variablen Mischanlage`) stehen dagegen `%E1.2` für `S0 Hauptschalter` und `%E1.3` für `S1 Start`. Der gezeigte SCL-Ablauf verwendet die symbolischen HMI-Signale `HMI_VIS.S0_Hauptschalter` und `HMI_VIS.S1_Start`. Vor einem Test am Gerät sollten die tatsächlich verwendeten E/A-Zuordnungen und HMI-Verknüpfungen geprüft werden.

## 🖱️ Funktionen der WinCC-Oberfläche

Die dargestellte HMI-Maske ermöglicht:

- Darstellung der Haupt- und Parallelschrittkette mit aktiven Prozessbedingungen.
- Umschalten zwischen **Auto** und **Tippen** sowie manuelle Schrittfreigabe mit **Push**.
- **Reset** der Schrittkette und Bedienung von Hauptschalter/Start.
- Visualisierung der Füllstände in den drei Prozessbehältern.
- Anzeige und Eingabe der simulierten Temperatur-Rohwerte mit skalierter Darstellung.
- Zustandsanzeige der sechs Ventile, drei Rührwerke und zwei Heizungen.

## 🧪 Nachvollziehbare Tests

Für die Prüfung der Steuerungslogik eignen sich folgende Testfälle:

1. **Startfreigabe:** Die Anlage startet erst nach S0/S1 und mit leeren Behältern.
2. **Parallele Abläufe:** Behälter 1 und Behälter 2 laufen nach dem Start gleichzeitig an.
3. **Füllstandsgrenzen:** Umschaltung bei 4.000 bzw. 10.000 Einheiten.
4. **Temperatur 1:** Aktivierung von M1/Heizung 1 und Weiterschaltung bei 60 °C.
5. **Synchronisation:** Der gemeinsame Ablauf beginnt erst, wenn der parallele Zweig entsprechend bereit ist.
6. **Temperatur 3:** Abschaltung von M3/Heizung 2 und Freigabe von 6Y1 bei 90 °C.
7. **Automatik/Tippen:** In der Tippbetriebsart findet eine Weiterschaltung nur mit zusätzlichem Push-Impuls statt.
8. **Reset:** Schrittzustände und Aktorenausgänge in den Grundzustand überführen.

Diese Punkte sind **Testvorschläge**. Der Screenshot alleine belegt keine vollständige Ausführung der Tests oder Freigabe für eine reale Produktionsanlage.

## 📂 Projektdateien

Die ursprünglichen Quelldateien tragen folgende Namen:

- `A01_SCLA_Mischanlage_261022_20261028_1449.zap17` – archiviertes TIA-Portal-Projekt.
- `SCLA_Mischanlage_261022.pdf` – aus TIA Portal exportierte Projektdokumentation.
- `PLCTags.xlsx` – exportierte PLC-Variablentabelle.
- `Mischanlage(1).pdf` – zugrunde liegende Aufgabenstellung.

Das vollständige TIA-Archiv kann in **TIA Portal V17** über *Projekt → Dearchivieren* wiederhergestellt werden. **Für die Veröffentlichung auf GitHub bitte die Nutzungsrechte der Aufgabenstellung und etwaiger fremder Projektbestandteile prüfen.**

---


## 👨‍💻 Autor

<div align="center">

### **Wessam Abo Zayed**

**Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst**

</div>

## 📬 Kontakt

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

**Kategorie:** Industrielle Automatisierung · Siemens S7-1500 · SCL · WinCC HMI · Prozesssteuerung
