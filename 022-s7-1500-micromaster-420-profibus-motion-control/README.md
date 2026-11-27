# 🚀 Projekt 022 – Motion Control mit Siemens S7-1500 und MICROMASTER 420

### Drehzahl- und Antriebssteuerung über PROFIBUS DP mit WinCC-Visualisierung

![TIA Portal V17](https://img.shields.io/badge/TIA%20Portal-V17-0078D4)
![PLC](https://img.shields.io/badge/PLC-S7--1500-087E8B)
![Kommunikation](https://img.shields.io/badge/Kommunikation-PROFIBUS%20DP-7952B3)
![HMI](https://img.shields.io/badge/HMI-WinCC%20Advanced-486C9D)
![Simulation](https://img.shields.io/badge/Testumgebung-S7--PLCSIM-orange)

## 📌 Projektübersicht

Dieses Automatisierungsprojekt behandelt die **Ansteuerung und Simulation eines Siemens MICROMASTER 420 (MM420) Frequenzumrichters** mit einer **SIMATIC S7-1500**. Der Antrieb ist als PROFIBUS-DP-Slave projektiert; die Prozessdatenkommunikation verwendet das **PPO3-Telegramm mit zwei PZD-Wörtern je Richtung**.

Die SPS verarbeitet die Antriebsbefehle, Frequenzsollwerte und Zustandsinformationen. Eine **WinCC Runtime Advanced**-Visualisierung für ein projektiertes **TP700 Comfort** stellt Antriebsdaten, Bedienfunktionen, Parameter sowie Steuer- und Zustandswörter dar. Die Projektdateien enthalten außerdem einen bereitgestellten Simulationsbaustein, mit dem grundlegende MM420-Funktionen ohne realen Frequenzumrichter nachvollzogen werden können.

> **Projektumfang:** Das Repository dokumentiert eine TIA-Portal-Projektierung und eine PLCSIM-/HMI-Simulationsumgebung. Die Screenshots belegen die Simulationsoberfläche, nicht die Inbetriebnahme eines realen Motors oder einen sicherheitstechnischen Nachweis.

---

## ⚙️ Funktionen

- **Antrieb EIN/AUS** und Verarbeitung von Start-/Stoppbedingungen
- **Rechts-/Linkslauf** bzw. Drehrichtungsumkehr
- **JOG-Betrieb** mit parametrierbaren Jog-Frequenzen
- Frequenzsollwertvorgabe sowie Erfassung der simulierten Istfrequenz und Drehzahl
- Anlauf- und Rücklaufverhalten mit parametrierbaren Rampen
- Unterscheidung von Betriebsarten und Stopparten im Simulationsmodell
- Datenaustausch über **Steuerwort (STW)** und **Zustandswort (ZSW)**
- Bitweise Darstellung der 16-Bit-Wörter auf dem HMI
- Anzeige und Anpassung ausgewählter MM420-Parameter innerhalb der Simulation
- HMI-Visualisierung einschließlich Frequenzverlauf und Diagnoseansichten

## 🧱 Hardware und Software

| Komponente | Beschreibung |
|---|---|
| SPS | Siemens SIMATIC S7-1500, **CPU 1516F-3 PN/DP** |
| Frequenzumrichter | Siemens **MICROMASTER 420** (projektiert als **MICROMASTER 4**-PROFIBUS-Slave) |
| PROFIBUS | DP-Master an der S7-1500 / `Slave_1` als DP-Slave |
| PROFIBUS-Profil | **PPO3 – 0 PKW, 2 PZD** |
| HMI | **TP700 Comfort** (`TP700_SIMU`) |
| Engineering | **TIA Portal V17** |
| Visualisierung | **SIMATIC WinCC Runtime Advanced** |
| SPS-Simulation | **S7-PLCSIM V17** |
| Programmiersprachen | **FUP** (Antriebslogik) und **SCL** (Simulationsbaustein) |

Die CPU ist eine fehlersichere Hardwarevariante. Die im Projekt dokumentierten Standardbausteine allein sind jedoch **kein Nachweis einer F-Sicherheitsfunktion**.

## 🔌 Netzwerktopologie

```text
                  SIMATIC S7-1500
                CPU 1516F-3 PN/DP
                 PLC_1 / DP-Master
                    |          \
                    |           \\  Industrial Ethernet (PN/IE_2)
            PROFIBUS DP          \\---- TP700 Comfort / TP700_SIMU
                    |
             Slave_1: MM420
             PROFIBUS-Adresse 10
             PPO3 / 2 PZD
```

**Konfiguration laut Projektbericht:** PROFIBUS-DP-Masteradresse **2**, Übertragungsrate **1,5 Mbit/s**, Slave-Adresse **10**. Für den zyklischen Datenaustausch sind im dokumentierten SPS-Programm die E/A-Adressen **256 bis 259** verwendet. Einzelne Screenshots zeigen alternative Moduladressierungen; vor dem Laden sind daher die tatsächlich konfigurierten Adressen zu prüfen.

![Netzübersicht mit PROFIBUS und HMI](docs/images/04_geraete_und_netze.png)

## 🧩 SPS-Programmstruktur

| Baustein | Sprache | Aufgabe |
|---|---|---|
| `Main [OB1]` | FUP | Zyklischer Programmablauf; im dokumentierten Netzwerk Aufruf der Simulation `FB100` |
| `Antrieb_MM_420 [FB10]` | FUP | Beispielhafte Antriebslogik für EIN/AUS, NOT-Halt-Signal und Sollfrequenz |
| `MM420_Simulation_1500 [FB100]` | SCL | Simulationsmodell für MM420, Frequenzrampen, BOP-Funktionen und Zustandswörter |
| `MM420_Simulation_DB_1500 [DB100]` | DB | Instanzdaten des Simulationsbausteins; Variablenbasis der Visualisierung |

**Wichtig:** `FB10` ist im Projekt vorhanden. Der dargestellte `OB1`-Auszug ruft ausdrücklich `FB100` auf. Ein zyklischer Aufruf von `FB10` ist anhand dieses Auszugs nicht belegt. Für eigene Erweiterungen muss die tatsächliche Aufrufstruktur in TIA Portal geprüft werden. Der bereitgestellte Simulationsbaustein `FB100` sollte nicht ohne Kenntnis seiner HMI-Abhängigkeiten verändert werden.

### Ablauf der Antriebssteuerung

1. Die SPS liest Bedienbefehle und bildet ein **Steuerwort**.
2. Ein **Frequenzsollwert** wird als zweites PZD-Wort an den Antrieb bzw. das Simulationsmodell übergeben.
3. `FB100` verarbeitet Betriebsart, Startbedingungen, Richtungsanforderung und Rampenparameter.
4. Das Modell liefert **Zustandswort** und **Istfrequenz** zurück.
5. WinCC zeigt die Prozessdaten und die zugehörigen Statusbits an.

## 📊 PROFIBUS-Prozessdaten (PPO3)

Das PPO3-Profil enthält **zwei 16-Bit-Prozessdatenwörter pro Richtung** und keine PKW-Parameterdaten innerhalb dieses Telegramms.

| Richtung | Adresse | Variable | Funktion |
|---|---|---|---|
| SPS → Antrieb | `%AW256` | `Steuer_Word` | Steuerwort (STW), WORD |
| SPS → Antrieb | `%AW258` | `Soll_Frequenz_INT` | Frequenzsollwert, INT |
| Antrieb → SPS | `%EW256` | `Zustands_Word` | Zustandswort (ZSW), WORD |
| Antrieb → SPS | `%EW258` | `Ist_Frequenz_INT` | Istfrequenz, INT |

Im dokumentierten Simulationsbaustein entspricht der normierte Wert **16384** einer Frequenz von **50 Hz**. Die Umsetzung ist dort sinngemäß:

```text
Frequenz [Hz] = Frequenz_INT × 50 / 16384
```

Das ist die im vorliegenden Modell verwendete Skalierung und keine pauschale Aussage für jede mögliche MM420-Parametrierung.

## 🎛️ Steuerwort (STW) und Zustandswort (ZSW)

Das **Steuerwort** überträgt Befehle wie EIN/AUS1, AUS2, AUS3, Freigaben, Reversieren und JOG. Das **Zustandswort** liefert Rückmeldungen zum Antriebszustand, beispielsweise Einschaltbereitschaft, Antriebslauf, Warnungen und Betriebszustand.

Der Baustein `FB10` verwendet exemplarisch die Steuerwörter:

| Wert | Verwendung im dokumentierten Beispiel |
|---|---|
| `16#047E` | Grundwert bei Motor AUS |
| `16#047F` | Steuerwort bei Motor EIN |
| `16#047B` | Auswahl beim nicht anstehenden `NOT_Halt_OK`-Signal |

Auf einem Simulations-Screenshot sind **Steuerwort `047F`** und **Zustandswort `A930`** zu sehen. Diese Werte sind **Momentaufnahmen** und kein pauschaler Funktions- oder Sicherheitsnachweis.

![Steuerwort – Bitbelegung](docs/images/07_steuerwort_bitbelegung.png)

![Zustandswort – Bitbelegung](docs/images/06_zustandswort_bitbelegung.png)

> **Sicherheitshinweis:** Die im FUP-Beispiel verwendete `NOT_Halt_OK`-Signalverknüpfung beschreibt eine logische Reaktion im Steuerprogramm. Sie ersetzt **keine sicherheitsgerichtete Not-Halt-/STO-Funktion**, keine Risikobeurteilung und keine Validierung der Antriebssicherheit.

## 🖥️ WinCC-HMI-Visualisierung

Die Visualisierung stellt eine Bedienoberfläche mit Antriebsdarstellung, virtueller MM420-Bedieneinheit (BOP), Frequenz- und Drehzahlanzeigen sowie Navigationsseiten bereit:

- **Übersicht:** Betriebsansicht mit simuliertem Motor, Soll-/Istwerten und Statusanzeige
- **Steuerwort / Zustandswort:** bitweise Interpretation von STW und ZSW
- **Parameter:** Anzeige der für das Modell relevanten Antriebsparameter
- **Kurve:** Soll- und Istfrequenz als Verlauf; zusätzliche Archivdarstellung ist projektiert

Laut HMI-Projekttext ist für das Variablenarchiv ein **1-Sekunden-Erfassungsintervall** und ein CSV-Ablagepfad unter `C:\Storage Card SD\Logs` vorgesehen. Die konkrete Verfügbarkeit hängt von der verwendeten Runtime und ihrem Speicherpfad ab.

![WinCC Runtime Advanced – Antriebsübersicht und S7-PLCSIM](docs/images/05_wincc_antriebsuebersicht_plcsim.png)

### Beispielhafte Parameter der HMI-Anzeige

| Parameter | Bedeutung | Wert in der gezeigten HMI-Ansicht |
|---|---|---:|
| `P0304` | Motornennspannung | 230 V |
| `P0305` | Motornennstrom | 0,7 A |
| `P0307` | Motornennleistung | 0,12 kW |
| `P0308` | Leistungsfaktor cos φ | 0,75 |
| `P0310` | Motornennfrequenz | 50 Hz |
| `P0311` | Motornenndrehzahl | 4000 U/min |
| `P0700` | Auswahl der Befehlsquelle | 1 (BOP) |
| `P1000` | Auswahl der Sollwertquelle | 1 (BOP) |
| `P1058` / `P1059` | JOG-Frequenz rechts / links | 10 / 15 Hz |
| `P1082` | Maximale Ausgangsfrequenz | 50 Hz |
| `P1120` / `P1121` | Hochlauf-/Rücklaufzeit | 10 / 10 s |
| `P1135` | Rücklaufzeit für AUS3 | 1 s |

Diese Werte stammen **aus der abgebildeten HMI-Parameterseite**. Der bereitgestellte Simulationsbaustein enthält teilweise andere Defaultwerte. Die konkreten Online-/Ladewerte sind daher im geöffneten Projekt zu kontrollieren.

![MM420 – Parameterseite](docs/images/08_mm420_parameter.png)

## ▶️ Projekt öffnen und simulieren

1. **TIA Portal V17** öffnen und die `.zap17`-Projektdatei über **Projekt → Dearchivieren** einlesen.
2. Hardware- und Netzkonfiguration prüfen, insbesondere DP-Adresse **10**, PPO3 und Prozessdatenadressen **256–259**.
3. Die Aufrufstruktur in `OB1` sowie `FB100` und `DB100` kontrollieren. Der HMI-Zugriff verwendet die Daten des Simulations-DBs.
4. Die konfigurierte S7-1500 mit **S7-PLCSIM** starten und das SPS-Programm in die Simulation laden.
5. Die Visualisierung `TP700_SIMU` in **WinCC Runtime Advanced** simulieren und die SPS-Verbindung herstellen.
6. Bedienung, Frequenzsollwerte, Statuswörter, Richtungswechsel und HMI-Anzeigen beobachten.
7. Für den realen Betrieb wären eine geeignete Hardwareverschaltung, passende Antriebsparametrierung und eine separate Sicherheitsprüfung erforderlich.

## 📸 Projekteinblicke

| Projektierung | Ansicht |
|---|---|
| PROFIBUS-Slave und PPO3 | ![PROFIBUS-Slave](docs/images/01_mm420_profibus_slave_konfiguration.png) |
| PROFIBUS-Adressen | ![PROFIBUS-Adressierung](docs/images/02_mm420_profibus_adressierung.png) |
| SPS-Hardwareaufbau | ![S7-1500-Hardware](docs/images/03_s7_1500_hardwareaufbau.png) |
---

## 👨‍💻 Autor

<div align="center">

**Wessam Abo Zayed**

**Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst**

</div>

## 📬 Kontakt

| Plattform | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |
