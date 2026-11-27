# 05 – S7-GRAPH Bohrmaschine: Meldungen und Störungsdiagnose

**Projekt:** `026-graph-bohrmaschine`  
**Version:** `05_Bohrmaschine_Meldungen`  
**TIA-Projekt:** `Graph_Bohrmaschine_Meldungen_20260907`  
**Umgebung:** Siemens TIA Portal V17 · STEP 7 / S7-GRAPH · WinCC Runtime Advanced V17  
**Steuerung:** SIMATIC S7-1500 – CPU 1516F-3 PN/DP  
**Visualisierung:** SIMATIC PC Station mit WinCC RT Advanced

## 1. Projektbeschreibung

Dieses Projekt demonstriert die **Meldungsverarbeitung und Störungsdiagnose einer automatisierten Bohrmaschine** mit Siemens **S7-GRAPH** und **WinCC Runtime Advanced**.

Die fünfte Version erweitert den bestehenden Aufbau mit GRAPH-Ablaufsteuerung, Betriebsartenwahl und Handbedienung um eine Meldekonfiguration. Der Bediener kann Meldungen aus der Schrittkette im HMI erkennen, ihren Zustand verfolgen und quittierpflichtige Meldungen bedienen.

Im Mittelpunkt stehen **Interlock-Meldungen**, **Supervision-/Überwachungsmeldungen**, **Schrittzeitmeldungen** sowie deren Darstellung im **Meldepuffer** und im **globalen Meldefenster**.

![WinCC-Startbild der Bohrmaschine](docs/images/01-wincc-startbild.png)

## 2. Projektziele

- GRAPH-Meldungen für Verriegelungen und Überwachungen konfigurieren.
- Störungen mit Bezug zum GRAPH-Baustein und zum betroffenen Schritt ausgeben.
- Meldeklassen und deren Quittierverhalten unterscheiden.
- Meldungen im WinCC-Meldepuffer übersichtlich anzeigen.
- Über das globale Meldefenster auf anstehende und nicht quittierte Meldungen hinweisen.
- Die bereits vorhandenen Automatik-, Halbautomatik- und Handbedienungsfunktionen beibehalten.

## 3. Hardware und Software

| Komponente | Projektierte Ausführung |
| --- | --- |
| SPS | Siemens SIMATIC S7-1500, CPU 1516F-3 PN/DP, Firmware V2.9 |
| CPU-Bestellnummer | `6ES7 516-3FN01-0AB0` |
| Digitale Eingänge | DI 32×24 V DC HF |
| Digitale Ausgänge | DQ 32×24 V DC / 0,5 A HF |
| Analoge Eingänge | AI 8×U/I/RTD/TC ST |
| Analoge Ausgänge | AQ 4×U/I ST |
| Engineering | TIA Portal V17 |
| Ablaufsteuerung | S7-GRAPH (FB1), Netzwerkdarstellung in FUP |
| Bedienoberfläche | WinCC Runtime Advanced V17 (SIMATIC PC Station) |
| CPU PROFINET X1 | `172.16.0.1 / 255.255.255.0` (Projektkonfiguration) |

> **Hinweis:** Die verwendete CPU ist zwar eine F-CPU, in der Projektdokumentation ist jedoch die F-Aktivierung mit `0` angegeben. Aus der CPU-Bezeichnung darf daher keine realisierte Sicherheitsfunktion abgeleitet werden.

## 4. Aufbau des SPS-Programms

| Baustein | Funktion |
| --- | --- |
| `Main [OB1]` | Zyklischer Programmablauf und Aufruf der Funktionsbausteine |
| `Ablauf_Bohrmaschine [FB1]` | GRAPH-Schrittkette einschließlich Interlocks, Supervisionen und Meldungen |
| `Ablauf_Bohrmaschine_DB [DB1]` | Instanzdaten des GRAPH-Bausteins |
| `Handbedienung [FB2]` / `Handbedienung_DB [DB2]` | Manuelle Bedienanforderungen |
| `Aktorzuweisung [FB85]` / `Aktorzuweisung_DB [DB85]` | Zuordnung der Aktoranforderungen zu den Ausgängen |
| `VISU_Austausch [DB1000]` | Datenaustausch mit der WinCC-Bedienoberfläche |

Die **Ablaufsteuerung** bleibt in `FB1`, während der Automatik-/Handbedienungswechsel und die Ausgangszuweisung über separate Bausteine organisiert sind. Die neue Meldungsfunktionalität ist mit der GRAPH-Schrittkette und den WinCC-Meldeobjekten verknüpft.

## 5. GRAPH-Schrittkette

Die Schrittkette besitzt **12 Schritte und 13 Transitionen mit einem Kühlmittelzweig**.

| Schritt | Bezeichnung | Funktion |
| --- | --- | --- |
| S1 | `Grundstellung` | Warten auf Werkstück und Startanforderung |
| S2 | `Spannen` | Werkstück spannen |
| S3 | `Bohrmotor_Ein` | Bohrmotor einschalten |
| S4 | `Senken` | Bohrvorrichtung absenken, ohne Kühlmittelzweig |
| S5 | `Warten` | Bearbeitungs- bzw. Wartephase |
| S6 | `Heben` | Bohrvorrichtung anheben |
| S7 | `Motoren_Aus` | Motoren ausschalten |
| S8 | `Entspannen` | Werkstück entspannen |
| S9 | `Kühlmittel_an` | Kühlmittel einschalten |
| S10 | `Senken_KM` | Absenken im Kühlmittelzweig |
| S11 | `Warten_KM` | Warten im Kühlmittelzweig |
| S12 | `Heben_KM` | Anheben im Kühlmittelzweig |

**Interlock** prüft die Freigabebedingung eines Schritts; **Supervision** überwacht den Ablauf während des Schritts. Durch die Meldungserweiterung lassen sich beide Ereignistypen im Bedienbild unterscheiden.

## 6. GRAPH-Meldungen in der SPS

In den Eigenschaften von `Ablauf_Bohrmaschine [FB1]` ist **`Meldungen aktivieren = True`** eingestellt. Die Kategorien `Interlock`, `Supervision` und `Warnung` sind vorhanden. Für die Meldungen gibt es separate Ausgabefunktionen.

| PLC-Meldung | ID im Instanzdaten-Kontext | Meldeklasse | Quittierung |
| --- | ---: | --- | --- |
| `IL_ALARM_INST` | `53` | `Graph_Interlock` | Nein |
| `SUP_ALARM_INST` | `54` | `Graph_Supervision` | Ja |
| `STEP_TIME_ALARM_INST` | `55` | `No Acknowledgement` | Nein |

Die Meldetexte werden teilweise über dynamische Platzhalter zusammengesetzt und enthalten u. a. **CPU-/Bausteinbezug, GRAPH-Schritt und schrittspezifische Meldung**. Die endgültigen Texte entstehen erst im jeweiligen Meldungskontext.

### Zuordnung der Meldungskategorien

In der GRAPH-Konfiguration sind folgende Kategoriekennungen hinterlegt:

| Parameter | Wert | Bedeutung |
| --- | ---: | --- |
| `IL_CAT` | `2` | Interlockfehler |
| `REACT_CAT` | `1` | Reaktionsfehler |
| `WARN_CAT` | `3` | GRAPH-Warnungen |

Für die generischen Schrittstrukturen sind beispielsweise **`T_WARN = T#7s`** und **`T_MAX = T#10s`** als Standardwerte dokumentiert. Die tatsächliche Reaktion auf Zeitüberschreitungen richtet sich nach der Konfiguration der einzelnen GRAPH-Schritte.

## 7. WinCC-Meldesystem

### 7.1 Meldeklassen

| Meldeklasse | ID | Anzeige | Quittierung |
| --- | ---: | --- | --- |
| `Graph_Supervision` | 35 | `G_S` | Einfachquittierung |
| `Graph_Interlock` | 36 | `G_I` | Ohne Quittierung |
| `Acknowledgement` | 33 | `A` | Einfachquittierung |
| `No Acknowledgement` | 34 | `NA` | Ohne Quittierung |

Zusätzlich sind die WinCC-Klassen `Errors`, `Warnings`, `System` und `Diagnosis events` vorhanden.

### 7.2 Meldepuffer

Das WinCC-Bild **`Meldepuffer`** enthält das Objekt `Meldeanzeige_1`. Es verwendet die Quelle **`AlarmBuffer`** und zeigt unter anderem die Klassen `Errors`, `Warnings`, `System`, `Graph_Supervision` und `Graph_Interlock`.


### 7.3 Globales Meldefenster und Meldeindikator

Im **globalen Bild** sind `Meldefenster_1` und `Meldeindikator_1` projektiert.

- `Meldefenster_1` überwacht anstehende und nicht quittierte Meldungen der Klassen `Errors`, `Graph_Supervision` und `Graph_Interlock`; die automatische Anzeige ist aktiviert.
- Für quittierbare Meldungen ist im Meldefenster die **Schaltfläche „Quittieren“** aktiviert.
- `Meldeindikator_1` weist auf anstehende bzw. nicht quittierte Meldungen hin. Bei einem Klick kann das Meldefenster angezeigt werden.



**Wichtig:** In der dokumentierten Meldeklassen-Konfiguration ist als **Meldearchiv jeweils `<Kein Archiv>`** hinterlegt. Der Meldepuffer ist damit **keine nachgewiesene dauerhafte Meldungsarchivierung**.

## 8. Bedienung und Signalfluss

```text
                  Sensoren / HMI-Befehle
                           |
              +------------+-------------+
              |                          |
              v                          v
     GRAPH-Schrittkette (FB1)    Handbedienung (FB2)
              |                          |
              +------------+-------------+
                           v
                  Aktorzuweisung (FB85)
                           |
                           v
                       SPS-Ausgänge

     GRAPH-Schrittkette (FB1)
              |
              v
      GRAPH-PLC-Meldungen
              |
              v
      WinCC-Meldeverwaltung
              |
              v
     Meldepuffer / Meldefenster
```

Im Startbild stehen die Betriebsarten `Automatik`, `TAP`, `TOP` und `MAN` sowie Funktionen für die Handbedienung und die Anzeige bzw. Auswahl des aktuellen Schritts zur Verfügung. Mit der Schaltfläche **`=> Meldepuffer`** kann die Meldetabelle geöffnet werden.

## 9. Prüfung und Inbetriebnahme

Für eine Funktionsprüfung in einer geeigneten Simulation oder am abgesicherten Schulungsaufbau bieten sich folgende Prüfungen an:

1. Projektarchiv in **TIA Portal V17** öffnen bzw. dearchivieren und Hardware-/Softwarekonfiguration kontrollieren.
2. PLC und WinCC Runtime gemäß den vorhandenen Schnittstellen konfigurieren und übersetzen.
3. In den GRAPH-Eigenschaften prüfen, ob **Meldungen aktiviert** sind.
4. Einen kontrollierten Interlock-Fall auslösen und die Meldung in `Graph_Interlock` beobachten.
5. Einen überwachten Schritt mit einem definierten Fehlerzustand testen und die Meldung der Klasse `Graph_Supervision` prüfen.
6. Das Quittierverhalten der Klassen vergleichen und das globale Meldefenster sowie den Meldepuffer kontrollieren.
7. Nach Behebung einer Störung den korrekten Meldungszustand und den weiteren Kettenablauf verifizieren.

Dies ist eine **Prüfempfehlung**. Die TIA-Projektdokumentation belegt die Projektierung, jedoch keine erfolgreich abgeschlossene reale Maschinenabnahme oder vollständige Testserie.
---

## 11. Versionshistorie

| Version | Entwicklungsschwerpunkt |
| --- | --- |
| `01_Graph_Bohrmaschine_FUP` | Grundlegende GRAPH-Schrittkette für die Bohrmaschine |
| `02_Graph_Bohrmaschine_MIT_Interlock_Supervision` | Interlock- und Supervisionsfunktionen |
| `03_Graph_Bohrmaschine_Betriebsarten` | GRAPH-Betriebsarten und HMI-Bedienung |
| `04_Graph_Bohrmaschine_Handbedienung` | Separate Handbedienung und Aktorzuweisung |
| **`05_Bohrmaschine_Meldungen`** | **GRAPH-PLC-Meldungen, WinCC-Meldeklassen, Meldepuffer und Meldefenster** |

---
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

**Projekt erstellt / bearbeitet:** `wabozayed` · **TIA Portal V17**
