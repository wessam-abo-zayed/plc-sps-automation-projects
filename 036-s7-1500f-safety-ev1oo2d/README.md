# S7-1500F – Zweikanalige Signalauswertung mit EV1oo2DI

## Projektübersicht

Dieses TIA-Portal-Projekt dokumentiert die **fehlersichere Auswertung zweier Sensorsignale mit dem Baustein `EV1oo2DI`** auf einer Siemens **SIMATIC S7-1500F**. Im Projekt werden zwei Schutztürkontakte ausgewertet und mit weiteren Sicherheitsbedingungen zu einer Schützfreigabe verknüpft.

Neben der Diskrepanzüberwachung enthält das Übungsprojekt Beispiele für Not-Halt, Schutztürüberwachung, Rückführkreisüberwachung, Zweihandbedienung, globale Quittierung und Muting. Die Logik ist in **FUP (Funktionsplan)** umgesetzt.

> **Wichtiger Hinweis:** Das Projekt dient der Dokumentation und dem Lernen der Projektierung sicherheitsgerichteter Steuerungsfunktionen. Ein konsistentes, übersetztes Sicherheitsprogramm ist **kein Nachweis einer validierten Sicherheitsfunktion**. Vor dem Einsatz an einer Maschine sind unter anderem Risikobeurteilung, Hardwareprüfung, Reaktionszeitbetrachtung, Sicherheitsvalidierung und Abnahme erforderlich.

## Technische Daten

| Merkmal | Konfiguration |
| --- | --- |
| TIA-Portal-Projekt | `01_Safety_EV1oo2D_260917` |
| Engineering | TIA Portal V17 Update 6 / STEP 7 Safety V17 Update 6 |
| Steuerung | SIMATIC S7-1500F, CPU 1516F-3 PN/DP |
| CPU-Artikelnummer | `6ES7 516-3FN01-0AB0` |
| CPU-Firmware | V2.9 |
| Programmiersprache der Sicherheitsbausteine | FUP |
| Sicherheitsablaufgruppe | `ALG1` mit `FOB_RTG1 [OB123]` |
| Aufrufintervall des F-OB | 100 ms |
| Default-F-Überwachungszeit | 150 ms |
| F-Gesamtsignatur des dokumentierten Stands | `B2E044F4` |

### Eingesetzte Sicherheitsmodule

| Modul | Artikelnummer | Steckplatz | Projektierte Prozessabbild-Bereiche |
| --- | --- | --- | --- |
| F-DI 16×24 V DC | `6ES7 526-1BH00-0AB0` | 6 | Eingang ab `E20`, F-Status-/Ausgangsbereich ab `A20` |
| F-DQ 8×24 V DC / 2 A PPM | `6ES7 526-2BF00-0AB0` | 7 | Ausgang ab `A29`, Eingangs-/Statusbereich ab `E29` |

Zusätzlich sind Standard-DI/-DQ- und Analogbaugruppen projektiert. Die F-Peripherie verwendet **PROFIsafe V2**; im dokumentierten Stand sind die F-Zieladressen `65534` (F-DI) und `65533` (F-DQ) sowie eine Überwachungszeit von jeweils 150 ms hinterlegt.

## Aufbau des Sicherheitsprogramms

```text
PLC_1 [CPU 1516F-3 PN/DP]
└── Programmbausteine
    ├── Main [OB1]
    ├── FOB_RTG1 [OB123]              # fehlersicherer Weckalarm-OB
    ├── Main_Safety_RTG1 [FB1]       # Haupt-Safety-Baustein
    │   └── Main_Safety_RTG1_DB [DB1]
    ├── 01_Sicherheitsfunktionen [FB2]
    ├── 02_LSafeEStop [FB3]
    └── LSafe_EStop [FB30]           # verwendeter Siemens-Bibliotheksbaustein
```

Die F-Ablaufgruppe `ALG1` ruft `Main_Safety_RTG1 [FB1]` über den fehlersicheren `FOB_RTG1 [OB123]` auf. In `Main_Safety_RTG1` werden unter anderem die Bausteine `01_Sicherheitsfunktionen` und `02_LSafeEStop` verwendet.

## Funktionsbeschreibung

### 1. Zweikanalige Auswertung mit `EV1oo2DI`

**Schwerpunkt dieses Projekts** ist das Netzwerk 7 des Bausteins `01_Sicherheitsfunktionen [FB2]`:

| Parameter | Projektwert / Zuordnung |
| --- | --- |
| `IN1` | `EF_Türkontakt1` – `%E20.2` |
| `IN2` | `EF_Türkontakt2` – `%E21.2` |
| `DISCTIME` | `T#5S` |
| `ACK_NEC` | `FALSE` |
| `ACK` | `FALSE` |
| `Q` | `s_TürschalterDiskrepanzIO` |
| `ACK_REQ`, `DISC_FLT`, `DIAG` | Im dargestellten Netzwerk nicht auf separate Diagnosevariablen weitergeführt |

`EV1oo2DI` vergleicht die beiden Eingangssignale und berücksichtigt die eingestellte Diskrepanzzeit. Das Freigabesignal `s_TürschalterDiskrepanzIO` wird in der weiteren Sicherheitslogik berücksichtigt.

**Projektierungsdetail:** Die F-DI-Kanäle 2 und 10 sind im Hardwareausdruck jeweils als **1oo1-Auswertung** konfiguriert. Die zweikanalige Überwachung dieser beiden Signale erfolgt hier zusätzlich auf Programmebene mit `EV1oo2DI`. Hardwareparametrierung und Softwareauswertung dürfen nicht miteinander verwechselt werden.

### 2. Not-Halt mit `ESTOP1`

In Netzwerk 1 wird `ESTOP1` verwendet:

- Not-Halt-Signal: `EF_NotHalt1_1_2` (`%E20.0`)
- Quittierung: `E_Quit` (`%E0.7`)
- Quittierung erforderlich: `ACK_NEC = TRUE`
- Eingestellte Zeitverzögerung: `TIME_DEL = T#5S`
- Freigabestatus: `S_NotHalt1_IO`

Der Freigabestatus wird als eine Bedingung für die Schützansteuerung genutzt.

### 3. Schutztürüberwachung mit `SFDOOR`

In Netzwerk 3 verarbeitet `SFDOOR` die beiden Kontakte derselben Schutztür:

| Eingang / Ausgang | Belegung |
| --- | --- |
| `IN1` | `EF_Türkontakt1` (`%E20.2`) |
| `IN2` | `EF_Türkontakt2` (`%E21.2`) |
| `QBAD_IN1` | `E_VS_Türkontakt1` (`%E22.2`) |
| `QBAD_IN2` | `E_VS_Türkontakt2` (`%E23.2`) |
| `OPEN_NEC` | `FALSE` |
| `ACK_NEC` | `FALSE` |
| `ACK` | `E_Quit` (`%E0.7`) |
| `Q` | `S_Tür1_IO` |

`S_Tür1_IO` wird gemeinsam mit dem Ergebnis von `EV1oo2DI` für die nachfolgende Freigabelogik verwendet.

### 4. Rückführkreisüberwachung und Freigabe mit `FDBACK`

In Netzwerk 2 wird die Freigabe des Schützes `AF_Schütz1` über einen `FDBACK`-Baustein realisiert. Am Eingang `ON` sind im dargestellten Programm folgende Bedingungen mit **UND** verknüpft:

```text
S_NotHalt1_IO
    UND s_TürschalterDiskrepanzIO
    UND S_Tür1_IO
    UND TWO_H_EN_Instance.Q
              |
              v
         FDBACK.ON
              |
              v
      AF_Schütz1 (%A29.0)
```

Weitere Anschlüsse:

| Anschluss | Belegung |
| --- | --- |
| `FEEDBACK` | `E_Schütz1` (`%E0.6`) |
| `QBAD_FIO` | `A_WertstatusKanal0` (`%E29.0`) |
| `ACK_NEC` | `TRUE` |
| `ACK` | `E_Quit` (`%E0.7`) |
| `FDB_TIME` | `T#10S` |
| `Q` | `AF_Schütz1` (`%A29.0`) |

Die Rückführkreisüberwachung dient der Erkennung von Abweichungen zwischen dem Ansteuerbefehl und der Rückmeldung des Schützes. Die eingestellte Rückmeldezeit ist projektspezifisch zu bewerten.

### 5. Zweihandbedienung mit `TWO_H_EN`

In Netzwerk 5 werden zwei Taster über `TWO_H_EN` überwacht:

- `IN1`: `EF_Zweihandtaster1` (`%E20.3`)
- `IN2`: `EF_Zweihandtaster2` (`%E21.3`)
- `ENABLE`: `S_NotHalt1_IO`
- `DISCTIME`: `T#500MS`

Die interne Freigabe `TWO_H_EN_Instance.Q` ist im Rückführkreis-Netzwerk Teil der Einschaltbedingung.

### 6. Globale Quittierung mit `ACK_GL`

In Netzwerk 4 wird `E_Quit` (`%E0.7`) mit `ACK_GL.ACK_GLOB` verbunden. Der Baustein dient der Quittierung für die Wiedereingliederung der F-Peripherie.

### 7. Muting mit `MUT_P`

Netzwerk 6 enthält ein Beispiel für paralleles Muting mit vier Sensorsignalen:

| Signal | Adresse |
| --- | --- |
| `MS_11` – `EF_MS11` | `%E20.4` |
| `MS_12` – `EF_MS12` | `%E21.4` |
| `MS_21` – `EF_MS21` | `%E20.5` |
| `MS_22` – `EF_MS22` | `%E21.5` |
| `STOP` – `E_Stop` | `%E1.2` |
| `FREE` – `E_Free` | `%E1.3` |
| `QBAD_MUT` – `A_WertstatusKanal2` | `%E29.2` |
| `MUTING` – `AF_MutingLampe` | `%A29.2` |

Projektierte Zeitparameter: `DISCTIM1 = T#3S`, `DISCTIM2 = T#3S` und `TIME_MAX = T#1M`. `ENABLE` ist mit `S_NotHalt1_IO` verbunden. Das Freigabesignal von `MUT_P` wird als `T_Freigabe` geführt; im gezeigten `FDBACK.ON`-Netzwerk ist **kein direkter MUT_P-Freigabekontakt** enthalten.

## Prüf- und Testszenarien

Die folgenden Punkte sind **empfohlene Tests**, keine im beigefügten Bericht nachgewiesenen Abnahmeergebnisse:

1. **Normalzustand:** Beide Türkontakte liefern den zulässigen Zustand. Freigabebedingungen und Quittierungszustand überprüfen.
2. **Schutztür öffnen:** Prüfen, dass `SFDOOR.Q`, `EV1oo2DI.Q` und die zugehörige Schützfreigabe entsprechend der projektierten Logik reagieren.
3. **Diskrepanz erzeugen:** Einen Türkontakt gezielt abweichend schalten, Reaktion und Ablauf der `T#5S`-Diskrepanzzeit prüfen.
4. **Not-Halt betätigen:** Reaktion von `ESTOP1`, `FDBACK` und dem sicheren Ausgang kontrollieren.
5. **Zweihandbedienung:** Gleichzeitige und zeitversetzte Betätigung der beiden Taster einschließlich der projektierten `500 ms` prüfen.
6. **Rückführkreisfehler:** Fehlende bzw. falsche Schützrückmeldung innerhalb der konfigurierten `10 s` untersuchen.
7. **Muting:** Mutingsensoren, Zeitbedingungen, Lampenausgang und Fehlerfälle getrennt validieren.

Für reale Tests an einer Maschine sind geeignete Schutzmaßnahmen sowie eine abgestimmte Prüf- und Freigabeprozedur erforderlich.

## Projektstatus und wichtige Hinweise

Der **Sicherheitsausdruck vom 17.09.2026** meldet:

| Prüfaspekt | Dokumentierter Stand |
| --- | --- |
| Offline-Sicherheitsprogramm | **Konsistent** |
| F-Gesamtsignatur | `B2E044F4` |
| Übersetzung | 17.09.2026, 09:23:14 (UTC+2) |
| Passwortschutz des Sicherheitsprogramms | Nicht vergeben |
| F-CPU-Zugriffsschutz | Vollzugriff inkl. Failsafe (kein Schutz) |
| Dokumentierte Sicherheitsabnahme | Im bereitgestellten Sicherheitsausdruck nicht nachgewiesen |

**Abgrenzung:** „Konsistent“ bestätigt den Zustand des übersetzten Offline-Sicherheitsprogramms zum dokumentierten Zeitpunkt. Daraus folgen weder ein erfolgreich durchgeführter Funktionstest an der Anlage noch ein Nachweis eines bestimmten Performance Levels (PL) oder Safety Integrity Levels (SIL).

Zu beachten sind insbesondere die gewählten Zeiten (`EV1oo2DI.DISCTIME = T#5S`, `FDBACK.FDB_TIME = T#10S`), die Deaktivierung der automatischen Quittieranforderung bei `SFDOOR` und `EV1oo2DI` sowie die fehlende Weiterführung einzelner Diagnoseausgänge. Die Zulässigkeit der Parameter ist anhand der konkreten Gefährdungen zu prüfen.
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

*Dokumentationsgrundlage: TIA-Portal-Projektarchiv und Projektausdruck `01_Safety_EV1oo2D_260917.pdf`, Stand 17.09.2026.*
