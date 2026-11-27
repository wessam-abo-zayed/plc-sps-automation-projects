# S7-1500F – Schutztürüberwachung mit SFDOOR (TIA Portal V17)

**Projekt:** `03_Safety_SFDOOR_260916`  
**Schwerpunkt:** Fehlersichere Schutztürüberwachung mit `SFDOOR` sowie ergänzende Not-Halt- und Schützüberwachung  
**Engineering:** Siemens TIA Portal V17 / STEP 7 Professional und STEP 7 Safety  
**Steuerung:** SIMATIC S7-1500, CPU 1516F-3 PN/DP (Firmware V2.9)  
**Projektstand:** 16.09.2026

> **Status des dokumentierten Projektstands:** Der Sicherheitsausdruck meldet **„Das Offline-Sicherheitsprogramm ist inkonsistent“**. Das Projekt ist ein Lern- und Demonstrationsprojekt und **keine geprüfte oder für eine reale Maschine freigegebene Sicherheitslösung**.

## 1. Projektbeschreibung

In diesem Projekt wird die Überwachung einer Schutztür mit dem Siemens-Sicherheitsbaustein **`SFDOOR`** in einem fehlersicheren SPS-Programm umgesetzt. Zwei Türkontaktsignale werden über die F-Digitaleingänge erfasst und zusammen mit den zugehörigen Statussignalen an `SFDOOR` übergeben. Der Baustein stellt einen Freigabestatus bereit und unterstützt eine quittierungspflichtige Wiederfreigabe.

Zusätzlich enthält das Projekt bereits angelegte Sicherheitsfunktionen zur **Not-Halt-Auswertung (`ESTOP1`)**, zur **Schütz-Rückführkreisüberwachung (`FDBACK`)** und eine weitere Not-Halt-Lösung auf Basis des Siemens-Bibliotheksbausteins **`LSafe_EStop`**.

### Lernziele

- Projektierung einer fehlersicheren **S7-1500F** mit F-DI- und F-DQ-Modulen.
- Nutzung von `SFDOOR` zur Auswertung zweier Schutztürkontakte.
- Verständnis der Bausteinparameter `OPEN_NEC`, `ACK_NEC`, `ACK` und der Statusausgänge.
- Umgang mit Kanal-/Wertstatus und der PROFIsafe-Adressierung.
- Strukturierung eines Sicherheitsprogramms mit F-Ablaufgruppe, F-OB und F-FBs.
- Unterscheidung zwischen **logischer Türüberwachung** und einer **wirksamen sicherheitsgerichteten Abschaltung**.

## 2. Hardware und Software

### Steuerung und Module

| Komponente | Typ / Artikelnummer | Steckplatz |
| --- | --- | ---: |
| F-CPU | CPU 1516F-3 PN/DP, `6ES7 516-3FN01-0AB0` | 1 |
| Digitaleingänge | DI 32x24VDC HF | 2 |
| Digitalausgänge | DQ 32x24VDC/0.5A HF | 3 |
| Analogeingänge | AI 8xU/I/RTD/TC ST | 4 |
| Analogausgänge | AQ 4xU/I ST | 5 |
| Fehlersichere Digitaleingänge | F-DI 16x24V DC, `6ES7 526-1BH00-0AB0` | 6 |
| Fehlersichere Digitalausgänge | F-DQ 8x24V DC/2A PPM, `6ES7 526-2BF00-0AB0` | 7 |

**Software:** TIA Portal V17 Update 6, STEP 7 Professional V17 und STEP 7 Safety V17.

### PROFIsafe-Konfiguration

| Parameter | F-DI | F-DQ |
| --- | --- | --- |
| Prozessdaten-Anfangsadresse | `%E20` | `%A29` (Eingangs-Statusdaten ab `%E29`) |
| F-Zieladresse | `65534` | `65533` |
| F-Quelladresse | `1` | `1` |
| F-Überwachungszeit | `150 ms` | `150 ms` |
| PROFIsafe | V2-Modus / Expanded Protocol | V2-Modus / Expanded Protocol |

Für das Paar **Kanal 2 / Kanal 10** ist in der F-DI-Parametrierung **`1oo1 (1v1)`** hinterlegt. Die beiden Schutztürsignale werden dem Baustein `SFDOOR` als getrennte Eingänge zugeführt; die Hardware ist für dieses Paar im dokumentierten Stand **nicht** auf `1oo2 (2v2)` eingestellt.

## 3. Schutztürüberwachung mit SFDOOR

Der Baustein `SFDOOR` wird in **`01_Sicherheitesfunktionen [FB2]`, Netzwerk 3**, aufgerufen.

### Signalzuordnung

| Bausteinanschluss | SPS-Variable | Adresse | Bedeutung |
| --- | --- | --- | --- |
| `IN1` | `EF_Türkontakt1` | `%E20.2` | Erstes Türkontaktsignal |
| `IN2` | `EF_Türkontakt2` | `%E21.2` | Zweites Türkontaktsignal |
| `QBAD_IN1` | `E_VS_Türkontakt1` | `%E22.2` | Zugeordnete Statusinformation für Eingang 1 |
| `QBAD_IN2` | `E_VS_Türkontakt2` | `%E23.2` | Zugeordnete Statusinformation für Eingang 2 |
| `OPEN_NEC` | `TRUE` | – | Öffnen der Tür beim Anlauf erforderlich |
| `ACK_NEC` | `TRUE` | – | Quittierung ist erforderlich |
| `ACK` | `E_Quit` | `%E0.7` | Quittiersignal |
| `Q` | `S_Tür1_IO` | intern | Freigabestatus der Schutztürüberwachung |
| `ACK_REQ` | nicht weitergeführt | – | Bausteinausgang für Quittieranforderung |
| `DIAG` | nicht weitergeführt | – | Diagnosebyte |

**Funktionsprinzip:** Die Türkontakte werden mit `SFDOOR` ausgewertet. Bei erfüllten Sicherheitsbedingungen kann `Q` eine Freigabe signalisieren. Mit `OPEN_NEC = TRUE` ist eine Öffnen-/Schließen-Sequenz beim Anlauf vorgesehen; `ACK_NEC = TRUE` verlangt außerdem eine Quittierung. Das Verhalten ist bei der Inbetriebnahme anhand der Siemens-Bausteindokumentation zu verifizieren.

**Wichtig:** Die Variablennamen `E_VS_Türkontakt1/2` deuten auf *Wertstatussignale* hin; diese sind an die **`QBAD_IN1/2`**-Anschlüsse angeschlossen. Die erforderliche Signalpolarität muss geprüft werden: `QBAD` steht für einen ungültigen/passivierten Kanal, während ein Wertstatus typischerweise den gültigen Kanal kennzeichnet. Eine direkte Zuordnung ohne korrekte Polarität wäre sicherheitsrelevant.

## 4. Weitere Sicherheitsbausteine

### `ESTOP1` – Not-Halt

In `01_Sicherheitesfunktionen [FB2]`, Netzwerk 1, wird ein Not-Halt-Signal über `%E20.0` verarbeitet. Die Quittierung erfolgt über `E_Quit` (`%E0.7`). Der im Projekt dokumentierte Wert `TIME_DEL` beträgt `T#5s`; der Ausgang `Q` wird in `S_NotHalt1_IO` gespeichert.

### `FDBACK` – Rückführkreisüberwachung

In Netzwerk 2 wird `FDBACK` für die Schützansteuerung verwendet:

| Signal | Variable / Wert |
| --- | --- |
| `ON` | `S_NotHalt1_IO` UND `E_Startschalter` (`%E0.5`) |
| `FEEDBACK` | `E_Schütz1` (`%E0.6`) |
| `QBAD_FIO` | `A_WertstatusKanal0` (`%E29.0`) |
| `ACK` | `E_Quit` (`%E0.7`) |
| `FDB_TIME` | `T#10s` |
| `Q` | `AF_Schütz1` (`%A29.0`) |

Außerdem sind `02_LSafeEStop [FB3]` und `LSafe_EStop [FB30]` als ergänzende Sicherheitsbausteine vorhanden. Der Ausgang des zugehörigen Bibliotheksbausteins ist auf `AF_Schütz2` (`%A29.1`) geführt.

## 5. Programmstruktur

| Baustein | Typ | Funktion |
| --- | --- | --- |
| `Main [OB1]` | OB | Zyklisches Standardprogramm |
| `FOB_RTG1 [OB123]` | F-OB / Weckalarm | Zyklischer Aufruf der F-Ablaufgruppe |
| `Main_Safety_RTG1 [FB1]` | F-FB | Haupt-Sicherheitsbaustein |
| `Main_Safety_RTG1_DB [DB1]` | F-IDB | Instanzdaten des Haupt-Sicherheitsbausteins |
| `01_Sicherheitesfunktionen [FB2]` | F-FB | `ESTOP1`, `FDBACK`, `SFDOOR` |
| `01_Sicherheitesfunktionen_DB [DB2]` | F-IDB | Instanzdaten von FB2 |
| `02_LSafeEStop [FB3]` | F-FB | Aufruf des `LSafe_EStop`-Bausteins |
| `LSafe_EStop [FB30]` | F-FB | Siemens-Bibliotheksbaustein für Not-Halt |

### F-Ablaufgruppe `ALG1`

| Parameter | Projektwert |
| --- | --- |
| F-Organisationsbaustein | `FOB_RTG1 [OB123]` |
| Zykluszeit | `100 ms` |
| Priorität | `12` |
| Hauptbaustein | `Main_Safety_RTG1 [FB1]` |
| Warngrenze für die Laufzeit | `110 ms` |
| Maximale Laufzeit | `120 ms` |
| Informations-DB | `RTG1SysInfo` |

## 6. Projektstatus und sicherheitsrelevante Hinweise

**Der veröffentlichte Stand ist nicht als betriebsbereite Safety-Applikation anzusehen.** Der TIA-Sicherheitsausdruck vom 16.09.2026 weist explizit ein **inkonsistentes Offline-Sicherheitsprogramm** aus; es gibt keine gültige F-Gesamtsignatur für diesen dokumentierten Stand. Außerdem ist kein Schutzkennwort für das Sicherheitsprogramm gesetzt.

Bei der Durchsicht der im PDF dargestellten Netzwerke sind insbesondere folgende Punkte zu beachten:

1. **Schutztür noch nicht in die Schützfreigabe integriert:** `SFDOOR.Q` wird auf `S_Tür1_IO` geführt. Der dargestellte `FDBACK.ON`-Pfad zu `AF_Schütz1` verwendet dagegen nur `S_NotHalt1_IO` und `E_Startschalter`. Eine unmittelbare Verriegelung des Schützausgangs durch den Türstatus ist dort nicht erkennbar.
2. **Statussignal-Polarität prüfen:** Die an `SFDOOR.QBAD_IN1/2` angeschlossenen `E_VS_...`-Signale müssen auf ihre tatsächliche Bedeutung und notwendige Negierung geprüft werden.
3. **Rückführkreis von `LSafe_EStop` prüfen:** Im Aufruf von `02_LSafeEStop [FB3]` sind `feedback1` und `feedback2` beide mit `E_Feedback1` (`%E1.1`) verbunden. Dies ist keine unabhängige Erfassung zweier Schützhilfskontakte.
4. **Wiederanlauf sicher gestalten:** Quittierung darf nicht automatisch eine gefährliche Bewegung auslösen. Die erforderliche Start-/Wiederanlaufsperre muss anhand des Sicherheitskonzepts geprüft werden.
5. **Zeitparameter und Sicherheitsfunktion validieren:** F-Zyklus, Überwachungszeiten, Diskrepanzverhalten, Reaktionszeit, Schütz-Rückmeldung und die geforderte Sicherheitsintegrität sind applikationsspezifisch zu bewerten.

Eine Sicherheitsabnahme, ein validierter Performance Level (PL), SIL-Nachweis oder eine erfolgreiche Prüfung an einer realen Maschine sind **in den bereitgestellten Unterlagen nicht nachgewiesen**.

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

**Hinweis:** Ausschließlich zu Lern-, Schulungs- und Dokumentationszwecken. Änderungen und der Einsatz an realen Anlagen erfordern eine geeignete Risikobeurteilung, fachgerechte Sicherheitsprojektierung und dokumentierte Validierung.
