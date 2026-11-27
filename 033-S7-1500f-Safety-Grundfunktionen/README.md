# S7-1500 Safety – Grundfunktionen mit Not-Halt und Rückführkreisüberwachung

**TIA-Portal-Projekt zur Projektierung und Programmierung grundlegender Sicherheitsfunktionen mit einer SIMATIC S7-1500F.**

Im Mittelpunkt stehen die Aktivierung und Verwaltung eines fehlersicheren Steuerungsprogramms, die zweikanalige Auswertung eines Not-Halt-Tasters über ein F-DI-Modul sowie die Ansteuerung und Rückführkreisüberwachung eines Schützes über F-DQ und die STEP-7-Safety-Bausteine `ESTOP1` und `FDBACK`.

> **Hinweis:** Dieses Repository dokumentiert ein SPS-/Safety-Lernprojekt. Eine erfolgreich übersetzte F-Applikation oder eine gültige F-Signatur ist **kein Nachweis** für eine sicherheitstechnisch abgenommene Maschine. Vor einem realen Einsatz sind Risikobeurteilung, Verdrahtungsprüfung, Sicherheitsvalidierung und dokumentierte Funktionstests erforderlich.

## Projektübersicht

| Merkmal | Ausführung |
| --- | --- |
| Ursprünglicher Projektname | `01_SafetyGrundfunktionen` |
| Steuerung | Siemens SIMATIC **CPU 1516F-3 PN/DP** |
| CPU-Bestellnummer | `6ES7 516-3FN01-0AB0` |
| CPU-Firmware | V2.9 |
| Engineering | **TIA Portal V17** / **STEP 7 Safety V17 Update 6** |
| Programmiersprachen | FUP (Sicherheitsbausteine), KOP (`OB1`) |
| Sicherheitsperipherie | F-DI 16×24 V DC, F-DQ 8×24 V DC / 2 A PPM |
| Safety-Funktionen | Not-Halt (`ESTOP1`), Rückführkreisüberwachung (`FDBACK`) |
| F-Ablaufgruppe | `ALG1`, zyklischer F-OB `FOB_RTG1 [OB123]` |
| Projektstand laut Dokumentation | 10.09.2026 |

## Lernziele und umgesetzte Themen

- F-Fähigkeit einer S7-1500F aktivieren und die Safety Administration kennenlernen.
- Fehlersichere Ein- und Ausgabebaugruppen in der Gerätekonfiguration einrichten.
- Zweikanalige Not-Halt-Signale auf einem F-DI-Modul konfigurieren.
- `ESTOP1` zur Verarbeitung des Not-Halt-Signals mit Quittierungsanforderung verwenden.
- `FDBACK` für die Überwachung eines Schützes mit Rückmeldekontakt einsetzen.
- Safety-Ablaufgruppe und zyklischen Aufruf des F-Programms konfigurieren.
- F-Signaturen und Zykluszeiten als Diagnose- und Änderungsinformationen auswerten.

## Hardware-Konfiguration

Die CPU ist zusammen mit Standard-I/O, Analogbaugruppen und fehlersicherer Peripherie auf einem zentralen Baugruppenträger projektiert.

| Steckplatz | Baugruppe | Funktion / Adressbereich |
| ---: | --- | --- |
| 0 | PM 190 W, 120/230 V AC | Stromversorgung |
| 1 | CPU 1516F-3 PN/DP | Fehlersichere Steuerung |
| 2 | DI 32×24 V DC HF | Standardeingänge `E0 … E3` |
| 3 | DQ 32×24 V DC / 0,5 A HF | Standardausgänge `A0 … A3` |
| 4 | AI 8×U/I/RTD/TC ST | Analogeingänge `E4 … E19` |
| 5 | AQ 4×U/I ST | Analogausgänge `A4 … A11` |
| 6 | **F-DI 16×24 V DC** | F-Eingänge ab `E20`, Status-/Ausgangsbereich ab `A20` |
| 7 | **F-DQ 8×24 V DC / 2 A PPM** | F-Ausgänge ab `A29`, Status-/Eingangsbereich ab `E29` |

Verwendete F-Module:

- **F-DI:** `6ES7 526-1BH00-0AB0`, F-Zieladresse `65534`
- **F-DQ:** `6ES7 526-2BF00-0AB0`, F-Zieladresse `65533`
- **F-Überwachungszeit:** jeweils `150 ms`

![Gerätekonfiguration mit F-DI und F-DQ](docs/images/03-hardware-konfiguration.png)

## Sicherheitsprogramm und Bausteinstruktur

```text
PLC_1 [CPU 1516F-3 PN/DP]
├── Main [OB1]                         (Standardprogramm)
├── FOB_RTG1 [OB123]                   (F-Weckalarm-OB)
├── Main_Safety_RTG1 [FB1]             (Main-Safety-Block, FUP)
│   └── Main_Safety_RTG1_DB [DB1]
├── 01_Sicherheitesfunktionen [FB2]   (ESTOP1 + FDBACK, FUP)
│   └── 01_Sicherheitesfunktionen_DB [DB2]
└── Systembausteine / STEP 7 Safety   (automatisch generiert)
    ├── RTG1SysInfo [DB30000]
    └── weitere F-System-/Compilerbausteine
```

### F-Ablaufgruppe `ALG1`

| Parameter | Konfigurierter Wert |
| --- | --- |
| F-OB | `FOB_RTG1 [OB123]` |
| Ereignis | Zyklischer Weckalarm |
| Aufrufzyklus | `100000 µs` = **100 ms** |
| Priorität | `12` |
| Main-Safety-Block | `Main_Safety_RTG1 [FB1]` |
| Instanz-DB | `Main_Safety_RTG1_DB [DB1]` |
| Warnschwelle der Ablaufgruppen-Zykluszeit | `110000 µs` = **110 ms** |
| Maximale Ablaufgruppen-Zykluszeit | `120000 µs` = **120 ms** |
| Diagnose-DB | `RTG1SysInfo [DB30000]` |

![F-Ablaufgruppe in der Safety Administration](docs/images/02-f-ablaufgruppe.png)

### `Main_Safety_RTG1 [FB1]`

Dieser Baustein enthält im exportierten Projekt:

1. Eine einfache Logik mit `P_TRIG`, `SR` und Hilfsmerkern (`S_HM_1`, `S_FM_1`).
2. Eine Ansteuerung des Standardausgangs `Tag_3` (`%A0.0`) über den Hilfsmerker.
3. Den Aufruf von `01_Sicherheitesfunktionen [FB2]`.

Die zusätzliche Standardlogik dient als separates Beispiel für Signalverarbeitung; die eigentlichen projektierten Safety-Funktionen sind in `FB2` enthalten.

## Sicherheitsfunktion 1 – Zweikanaliger Not-Halt

Der Not-Halt-Taster ist für eine zweikanalige Auswertung am fehlersicheren Eingangsmodul vorgesehen. In der Konfiguration wird das Kanalpaar **0 und 8** verwendet.

**F-DI-Parametrierung (Kanalpaar 0/8):**

| Parameter | Wert |
| --- | --- |
| Auswertung der Geber | `1oo2 (2v2)-Auswertung, äquivalent` |
| Diskrepanzverhalten | `0-Wert bereitstellen` |
| Diskrepanzzeit | `5 ms` |
| Eingangsverzögerung der Kanäle | `3,2 ms` |
| Kanalfehler-Quittierung | `Manuell` |
| Wiedereingliederung nach Diskrepanzfehler | Test-0-Signal nicht erforderlich |

![Zweikanalige F-DI-Parametrierung](docs/images/04-f-di-1oo2-konfiguration.png)

Im Baustein `01_Sicherheitesfunktionen [FB2]` ist die Safety-Anweisung **`ESTOP1`** wie folgt verschaltet:

| `ESTOP1`-Anschluss | Projektierte Belegung |
| --- | --- |
| `E_STOP` | `EF_NotHaalt1_1_2` (`%E20.0`) |
| `ACK_NEC` | `TRUE` (Quittierung erforderlich) |
| `ACK` | `E_Quit` (`%E0.7`) |
| `TIME_DEL` | `T#5s` |
| `Q` | `S_NotHalt1_IO` (internes Freigabesignal) |
| `ACK_REQ` | `S_Quit_NotHalt1` |

**Wichtig:** `TIME_DEL = T#5s` ist im Projekt parametriert. Der im gezeigten Netzwerk weiterverwendete Ausgang ist jedoch `Q`, nicht `Q_DELAY`. Daraus darf **keine verzögerte Abschaltung des Schützes** abgeleitet werden. Die konkrete Stopp-Kategorie und das zeitliche Abschaltverhalten müssen anhand der tatsächlichen Wirkungskette geprüft werden.

## Sicherheitsfunktion 2 – Schützansteuerung und Rückführkreisüberwachung

Über den STEP-7-Safety-Baustein **`FDBACK`** wird eine Schützansteuerung mit Rückmeldung abgebildet.

| `FDBACK`-Anschluss | Projektierte Belegung |
| --- | --- |
| `ON` | `S_NotHalt1_IO` **UND** `E_Startschalter` (`%E0.5`) |
| `FEEDBACK` | `E_Schütz1` (`%E0.6`) |
| `QBAD_FIO` | `A_WertstatusKanal0` (`%E29.0`) |
| `ACK_NEC` | `TRUE` |
| `ACK` | `E_Quit` (`%E0.7`) |
| `FDB_TIME` | `T#10s` |
| `Q` | `AF_Schütz1` (`%A29.0`) |
| `ACK_REQ` | `S_Quit_Schütz1` |

Mit `FDBACK` kann geprüft werden, ob die Rückmeldung des Schützes zum angeforderten Schaltzustand passt. Die projektierte Rückmeldeüberwachungszeit beträgt **10 Sekunden**.

**Signalherkunft:** `E_Startschalter`, `E_Schütz1` und `E_Quit` liegen laut Projektdokumentation auf **Standardeingängen** (`%E0.5` bis `%E0.7`). Diese Signale sind nicht allein durch ihre Verarbeitung im F-Programm fehlersicher. Für eine reale Sicherheitsfunktion müssen ihre Eignung und die erforderliche Diagnoseabdeckung separat bewertet werden.

> **Prüfhinweis zur Hardware:** In der Programmdokumentation wird `A_WertstatusKanal0` (`%E29.0`) an `QBAD_FIO` übergeben. Vor einer Inbetriebnahme ist zwingend zu verifizieren, ob die verwendete Variable in dieser Konfiguration tatsächlich die erwartete **QBAD-Fehlersemantik** besitzt. Ein Wertstatussignal darf nicht ungeprüft mit einem QBAD-Signal gleichgesetzt werden. Ebenso muss die Rückmeldung von `E_Schütz1` einschließlich Kontaktart, Verdrahtung und Fehlerverhalten überprüft werden.

## Relevante Ein- und Ausgangssignale

| Signal im Projekt | Adresse | Bedeutung |
| --- | --- | --- |
| `EF_NotHaalt1_1_2` | `%E20.0` | Ausgewertetes Not-Halt-Signal des F-DI-Moduls |
| Zweiter Not-Halt-Kanal (Kanal 8) | `%E21.0` | Zugeordneter zweiter Kanal, durch F-DI-Konfiguration gemeinsam ausgewertet |
| `E_Startschalter` | `%E0.5` | Startanforderung für die Schützansteuerung |
| `E_Schütz1` | `%E0.6` | Rückmeldung des Schützes |
| `E_Quit` | `%E0.7` | Quittierung |
| `AF_Schütz1` | `%A29.0` | Sicherheitsgerichtet angesteuerter F-DQ-Kanal 0 |
| `A_WertstatusKanal0` | `%E29.0` | Im Projekt an `QBAD_FIO` angeschlossenes Statussignal; Semantik prüfen |
| `Tag_1`, `Tag_2`, `Tag_4`, `Tag_6` | `%E0.0`–`%E0.3` | Zusätzliche Beispielsignale in `FB1` |
| `Tag_3` | `%A0.0` | Beispielausgang in `FB1` |

![Zuordnung des F-Eingangs und F-Ausgangs](docs/images/05-f-ein-ausgangsadressen.png)

## Safety Administration, Diagnose und Signaturen

Das Projekt behandelt außerdem die Bedienoberflächen der Safety Administration:

- Aktivierung der F-Fähigkeit und Einrichtung der F-Ablaufgruppe
- Zugriffsschutz für das Offline-Sicherheitsprogramm
- Überblick über F-Bausteine und ihre Offline-/Online-Signaturen
- Diagnose mit `RTG1SysInfo [DB30000]`

Der Diagnose-DB stellt unter anderem `MODE`, `TCYC_CURR`, `TCYC_LONG`, `TRTG_CURR`, `TRTG_LONG`, `F_PROG_SIG` und `F_RTG_SIG` bereit. Die Screenshots dokumentieren beispielhaft die Anzeige und Überwachung der Zykluszeiten sowie den Signaturvergleich.

![Diagnose der F-Ablaufgruppe](docs/images/06-f-zykluszeiten.png)

![F-Bausteine und Signaturvergleich](docs/images/07-f-signaturen.png)

**Stand des exportierten Sicherheitsausdrucks vom 10.09.2026:**

- Status: **Offline-Sicherheitsprogramm konsistent**
- F-Gesamtsignatur: `20D8C799`
- F-SW-Gesamtsignatur: `7C2B0D1E`
- F-HW-Gesamtsignatur: `A4ADBA7B`
- Im Sicherheitsausdruck ist **kein Passwort vergeben**; der F-CPU-Zugriffsschutz steht auf **Vollzugriff**.

Die Signaturen beziehen sich ausschließlich auf diesen dokumentierten Projektstand. Nach einer Änderung und erneuten Generierung können sich die Signaturen ändern. Screenshots aus anderen Bearbeitungsschritten müssen nicht dieselben Werte zeigen.

## Projekt öffnen

1. **TIA Portal V17** mit **STEP 7 Safety V17** und den benötigten Hardware-Supportpaketen installieren bzw. bereitstellen.
2. In TIA Portal die Funktion zum **Dearchivieren** eines Projekts wählen.
3. Das Projektarchiv [`01_SafetyGrundfunktionen_20260910_1419.zap17`](tia-project/01_SafetyGrundfunktionen_20260910_1419.zap17) auswählen.
4. Hardwarekonfiguration, F-Peripherie-Parameter, Sicherheitsbausteine und die F-Ablaufgruppe überprüfen.
5. Die F-Applikation nur in einer geeigneten, autorisierten Testumgebung übersetzen und die Ergebnisse prüfen.

Die ausführliche technische Dokumentation ist unter [`docs/01_SafetyGrundfunktionen.pdf`](docs/01_SafetyGrundfunktionen.pdf) hinterlegt.

## Prüf- und Sicherheitsaspekte

Die Dokumentation weist eine konsistente Offline-Übersetzung aus. Sie enthält jedoch **keinen vollständigen Nachweis** über einen abgenommenen Sicherheitskreis oder einen durchgeführten realen Funktionstest. Vor dem Betrieb an einer Maschine sind insbesondere folgende Punkte zu bearbeiten:

- Verdrahtung und Kanalzuordnung des zweikanaligen Not-Halt-Tasters prüfen.
- Die erforderliche Abschaltreaktion inklusive Stopp-Kategorie und Zeitverhalten festlegen und messen.
- Schütz, zwangsgeführte Rückmeldekontakte und Freigabebedingungen prüfen.
- Die Zuordnung und Polarität des an `QBAD_FIO` verwendeten Statussignals verifizieren.
- Diskrepanzfehler, Leitungsfehler, Quittierung, Passivierung und Wiedereingliederung gezielt testen.
- Rückführkreisfehler sowie Ausfall der F-Peripherie mit dokumentierten Testfällen abdecken.
- Die abschließende Risiko- und Sicherheitsbewertung einschließlich erforderlicher PL-/SIL-Nachweise getrennt durchführen.

---

## Verwendete Technologien

`Siemens TIA Portal V17` · `STEP 7 Safety` · `SIMATIC S7-1500F` · `FUP` · `KOP` · `PROFIsafe` · `F-DI` · `F-DQ` · `ESTOP1` · `FDBACK`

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


**Projektart:** Ausbildungs- und Portfolio-Projekt zur fehlersicheren SPS-Programmierung.  
**Projekt-/Reportstand:** September 2026.
