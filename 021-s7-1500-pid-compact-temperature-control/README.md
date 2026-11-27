# 🚀 Projekt 021 – Temperaturregelung mit PID_Compact (Siemens S7-1500)

**Automatische PI-/PID-Regelung, Inbetriebnahme, Nachoptimierung und Prozessvisualisierung in TIA Portal V17**

Dieses Projekt demonstriert die Konfiguration und Anwendung des Siemens-Technologieobjekts **`PID_Compact`** auf einer **SIMATIC S7-1500 (CPU 1516F-3 PN/DP)**. Im Mittelpunkt stehen die Verarbeitung analoger Soll- und Istwerte, die zyklische Reglerbearbeitung in `OB30`, die analoge Stellgrößenausgabe sowie die Analyse des Regelverhaltens bei der Inbetriebnahme.

> **Projektbasis:** `08_PID_Compact_1500_260819_MEINE` – dokumentiert mit TIA Portal V17. Die mitgelieferten Screenshots zeigen Online-Verläufe und Optimierungszustände. Sie belegen **nicht**, dass die automatische Optimierung vollständig und fehlerfrei abgeschlossen wurde.

---

## 📌 Projektübersicht

| Merkmal | Beschreibung |
| --- | --- |
| Projekt | `08_PID_Compact_1500_260819_MEINE` |
| SPS | Siemens SIMATIC S7-1500, **CPU 1516F-3 PN/DP** |
| Artikelnummer CPU | `6ES7 516-3FN01-0AB0` |
| Firmware (Projektkonfiguration) | V2.9 |
| Engineering-Software | **TIA Portal V17** |
| Programmiersprache des Anwenderprogramms | **FUP (Funktionsplan)** |
| Reglerbaustein | `PID_Compact (FB1130)`, Version 2.4 |
| Technologieobjekt / Instanz-DB | `PID_Compact_1 (DB1)` |
| Zyklischer Programmaufruf | `Cyclic interrupt (OB30)` |
| Sollwertskalierung | `SCALE (FC105)` |
| Analoge Soll-/Istwerterfassung | `%EW8` / `%EW6` |
| Analoge Stellgrößenausgabe | `%AW4` |

## 🎯 Projektziele

- Einrichten einer **geschlossenen Regelung** mit dem Technologieobjekt `PID_Compact`.
- Einlesen und Skalieren eines analogen Sollwertsignals.
- Verarbeiten eines analogen Istwertsignals im Peripherieformat.
- Ausgeben einer Reglerstellgröße an einen analogen Ausgang.
- Beobachten der Signale **Sollwert**, **Istwert** und **Ausgang** im Online-Trend.
- Untersuchen der **Erstoptimierung (SUT)** und **Nachoptimierung (TIR)** sowie ihrer Diagnosestatus.
- Kennenlernen der Reglerzustände, Parameter, Grenzwerte und Fehlerbehandlung.

## ⚙️ Hardware und Software

### Steuerung und E/A-Baugruppen

| Baugruppe | Funktion |
| --- | --- |
| `CPU 1516F-3 PN/DP` | SPS-Steuerung und Reglerbearbeitung |
| `DI 32x24VDC HF` | Digitale Eingänge (im Projekt konfiguriert) |
| `DQ 32x24VDC/0.5A ST` | Digitale Ausgänge (im Projekt konfiguriert) |
| `AI 8xU/I/RTD/TC ST` | Analoge Eingangssignale |
| `AQ 4xU/I ST` | Analoge Ausgabe der Stellgröße |
| `PM 190W 120/230VAC` | Stromversorgung im projektierten Rack |

**Hinweis:** Die Hardwareliste beschreibt die im TIA-Projekt konfigurierte Station. Ein vollständiger Hardwarefunktionstest ist durch die Dokumentation allein nicht belegt.

## 🧱 SPS-Programmstruktur

| Baustein | Typ | Aufgabe |
| --- | --- | --- |
| `Main (OB1)` | Organisationsbaustein | Zyklischer Hauptprogrammrahmen |
| `Cyclic interrupt (OB30)` | Organisationsbaustein | Zyklische Sollwertaufbereitung und Aufruf des Reglers |
| `SCALE (FC105)` | Systemfunktion | Umwandlung des Rohwerts in einen skalierten `REAL`-Wert |
| `PID_Compact (FB1130)` | Siemens-Funktionsbaustein | PI-/PID-Regelung mit Diagnose und Selbstoptimierung |
| `PID_Compact_1 (DB1)` | Technologieobjekt / Instanz-DB | Konfigurations-, Betriebs- und Reglerparameter |

### OB30 – Ablauf der Signalverarbeitung

Die Projektdokumentation zeigt in `OB30` zwei FUP-Netzwerke:

1. **Netzwerk 1 – Sollwert:** Der Analogwert `Tag_2` an `%EW8` wird mit `SCALE` auf den Bereich **0,0 bis 100,0** skaliert und als `Sollwert_Real` (`%MD44`) gespeichert.
2. **Netzwerk 2 – PID_Compact:** `Sollwert_Real` wird an `Setpoint` übergeben. Der Istwert `Istwert_PEW` (`%EW6`) wird an `Input_PER` verarbeitet. Der Ausgang `Output_PER` liefert die analoge Stellgröße an `Stellwert_PAW` (`%AW4`).

```text
Temperaturmodell / Analoge Signale
               │
     ┌─────────┴──────────┐
     │                    │
  %EW8 (Sollwert)      %EW6 (Istwert)
     │                    │
 SCALE (FC105)           │
  0 ... 100               │
     │                    │
 %MD44 (REAL)             │
     │                    │
  Setpoint             Input_PER
     └────────┬───────────┘
              ▼
      PID_Compact (FB1130)
       PID_Compact_1 (DB1)
              │
          Output_PER
              ▼
        %AW4 (Stellwert)
```

![FUP-Programmstruktur in OB30](docs/images/03_ob30_fup_auszug.png)

*Abbildung: Auszug aus der TIA-Portal-Projektdokumentation, Seite 14 – Skalierung und PID_Compact-Aufruf.*

## 📊 Wichtige PLC-Variablen

| Symbol | Adresse | Datentyp | Bedeutung |
| --- | --- | --- | --- |
| `Tag_2` | `%EW8` | `INT` | Rohwert Sollwert aus dem Temperaturmodell |
| `Sollwert_Real` | `%MD44` | `REAL` | Skalierter Sollwert |
| `Istwert_PEW` | `%EW6` | `INT` | Rohwert der Regelgröße |
| `Stellwert_PAW` | `%AW4` | `INT` | Analog ausgegebene Stellgröße |
| `Fehler_SCALE` | `%MW80` | `WORD` | Status der Skalierung |

Weitere Variablen sind in der mitgelieferten Projekt-PDF aufgelistet. Nicht jede dort deklarierte Variable wird im gezeigten `OB30` unmittelbar verwendet.

## 🧠 Reglerprinzip und Betriebsarten

`PID_Compact` berechnet aus der Abweichung zwischen Sollwert und Istwert einen Stellwert. Der Baustein unterstützt **P-, PI- und PID-Verhalten**, je nach Parametrierung, sowie die integrierte automatische Regleroptimierung.

| Zustand `State` | Bedeutung |
| --- | --- |
| `0` | Inaktiv |
| `1` | Erstoptimierung (SUT) |
| `2` | Nachoptimierung (TIR) |
| `3` | Automatikbetrieb |
| `4` | Handbetrieb |
| `5` | Ersatz-Ausgangswert |

Wichtige Ein- und Ausgänge sind `Setpoint`, `Input_PER`, `ScaledInput`, `Output`, `Output_PER`, `Output_PWM`, `State`, `Error` und `ErrorBits`.

**PWM-Abgrenzung:** Der Baustein verfügt über den Ausgang `Output_PWM`. Im dokumentierten FUP-Netzwerk ist jedoch **`Output_PER` mit `%AW4` verschaltet**; eine physikalische Verdrahtung des PWM-Ausgangs ist dort nicht nachgewiesen.

### Dokumentierte Parametrierung

Die folgende Tabelle enthält **Startwerte aus dem Technologieobjekt**, keine separat gemessenen oder nach einer Optimierung bestätigten Live-Parameter:

| Parameter | Startwert | Funktion |
| --- | ---: | --- |
| `Retain.CtrlParams.Gain` | `25,0` | Proportionalverstärkung |
| `Retain.CtrlParams.Ti` | `40,0` | Nachstellzeit |
| `Retain.CtrlParams.Td` | `0,0` | Vorhaltezeit / D-Anteil bei diesem Startwert nicht wirksam |
| `Config.InputLowerLimit` | `0,0` | Untere Begrenzung des Istwerts |
| `Config.InputUpperLimit` | `120,0` | Obere Begrenzung des Istwerts |
| `Config.OutputLowerLimit` | `0,0` | Untere Begrenzung der Ausgangsgröße |
| `Config.OutputUpperLimit` | `100,0` | Obere Begrenzung der Ausgangsgröße |
| `Config.InputPerOn` | `TRUE` | Istwert über `Input_PER` aktiv |

Der dokumentierte Ausgangsmodus arbeitet somit mit der **analogen Stellgrößenausgabe**. Mit `Td = 0,0` entspricht die gespeicherte Startparametrierung einem **PI-Reglerverhalten**. Andere Parametersätze können sich durch die Online-Optimierung ergeben.

## 🔧 Inbetriebnahme und Regleroptimierung

Das Technologieobjekt unterstützt zwei Optimierungsarten:

- **Erstoptimierung (SUT):** Ermittlung geeigneter Regelparameter während der Inbetriebnahme.
- **Nachoptimierung (TIR):** Anpassung der Parameter am Betriebspunkt.

In TIA Portal werden dafür Regelkurven und aktuelle Signale angezeigt. Der dokumentierte Verlauf enthält **`CurrentSetpoint`**, **`ScaledInput`** und **`Output`**.

### Online-Aufzeichnung: Nachoptimierung

![PID Compact – Online-Kurven und Nachoptimierung](docs/images/01_pid_compact_nachoptimierung.png)

*Abbildung 1: Aufnahme vom 19.08.2026 – Verlauf von Sollwert, Istwert und Stellgröße; im Statusfeld steht „Nachoptimierung läuft“.*

Zu sehen sind deutliche Stellgrößenänderungen sowie die Reaktion des Istwertes auf Sollwertänderungen. Die Grafik dokumentiert das laufende Optimierungsverfahren, erlaubt jedoch allein keine quantitative Aussage über eine erreichte Regelgüte.

### Diagnose: Fehler beim Start der Erstoptimierung

![PID Compact – Status und Optimierungsfehler](docs/images/02_pid_compact_optimierungsfehler.png)

*Abbildung 2: Zweite Online-Aufnahme – im Diagnosefeld ist „Fehler beim Starten der Erstoptimierung“ sichtbar; die Reglerzustandsanzeige steht auf Nachoptimierung.*

Der Fehlerhinweis sollte bei einer erneuten Inbetriebnahme anhand der **Reglerdiagnose**, der **Status-/Fehlerbits**, der Skalierung und der Optimierungsvoraussetzungen analysiert werden. Aus dem Screenshot allein kann die Ursache nicht sicher abgeleitet werden.

## 🔍 Prüfung und Diagnose

Für eine nachvollziehbare Inbetriebnahme eignen sich folgende Prüfschritte:

1. Hardwarekonfiguration und Analogkanäle kontrollieren.
2. Rohwerte `%EW8` und `%EW6` in einer Beobachtungstabelle vergleichen.
3. Skalierung des Sollwerts (`0 ... 100`) und Istwertskalierung im Technologieobjekt prüfen.
4. Den periodischen Aufruf von `PID_Compact` in `OB30` mit der projektierten Abtastzeit abgleichen.
5. Setpoint, ScaledInput, Output sowie `State`, `Error` und `ErrorBits` online beobachten.
6. Voraussetzungen für Erst- und Nachoptimierung prüfen; Optimierungsprotokolle dokumentieren.
7. Analogausgang `%AW4` und die Reaktion der Temperaturstrecke testen.

> Die Screenshots zeigen tatsächliche Online-Anzeigen aus TIA Portal. Ein erfolgreicher, fehlerfreier Abschluss der Selbstoptimierung sowie ein vollständiger Hardware-Abnahmetest sind damit **nicht** belegt.

---

## 👨‍💻 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

## 📬 Kontakt

| Plattform | Kontakt |
| --- | --- |
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://www.github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

*Lern- und Demonstrationsprojekt zur industriellen Regelungstechnik mit Siemens TIA Portal V17.*
