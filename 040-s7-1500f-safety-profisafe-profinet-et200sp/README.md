# 040 – S7-1500F: PROFIsafe über PROFINET mit ET 200SP

**Sicherheitsgerichtete SPS-Programmierung mit Siemens TIA Portal V17, STEP 7 Safety und dezentraler F-Peripherie**

## Projektübersicht

In diesem Lern- und Automatisierungsprojekt wird eine **fehlersichere SIMATIC S7-1500F (CPU 1516F-3 PN/DP)** mit einer **dezentralen SIMATIC ET 200SP** über **PROFINET IO** verbunden. Die sicherheitsgerichtete Kommunikation zwischen der F-CPU und den F-Ein-/Ausgangsmodulen erfolgt über **PROFIsafe**.

Das Projekt behandelt am Beispiel einer **Sortieranlage** die Überwachung einer zweikanalig angeschlossenen **NOT-HALT-Einrichtung**, die Überwachung zweier **Schutztürkontakte**, die sicherheitsgerichtete Abschaltung von Hauptschützen sowie die **Rückführkreisüberwachung** und **Quittierung**. Parallel dazu enthält die Steuerung ein Standardprogramm zur Bandmotorsteuerung und -überwachung.

**Grundlage:** Siemens SCE, *TIA Portal Modul 072-100 – PROFIsafe und PROFINET mit ET 200SP und SIMATIC S7-1500*. Die nachfolgend angegebenen Adressen, Bausteine und Parameter stammen aus dem beigefügten **TIA-Portal-Projektausdruck** und können daher von einzelnen Bildschirmbeispielen der SCE-Unterlage abweichen.

## Projektziele

- Eine F-CPU als **PROFINET IO-Controller** konfigurieren und die ET 200SP als **IO-Device** anbinden.
- Fehlersichere Ein- und Ausgabemodule (F-DI und F-DQ) parametrieren.
- Die Kommunikation über **PROFIsafe** einschließlich F-Adressen und Überwachungszeiten verstehen.
- Die Sicherheitsfunktionen `SFDOOR`, `ESTOP1`, `FDBACK` und `ACK_GL` im F-Programm einsetzen.
- Das Sicherheitsprogramm mit dem Standardprogramm einer Sortieranlage verknüpfen.
- Signale, F-Peripherie-Status und Quittieranforderungen diagnostizieren.

## Software und Hardware

### Entwicklungsumgebung

| Komponente | Verwendung |
|---|---|
| Siemens TIA Portal V17 | Hardwarekonfiguration und Programmierung |
| STEP 7 Professional V17 | Standard-Anwenderprogramm |
| STEP 7 Safety V17 | Fehlersicheres Anwenderprogramm in FUP |
| SIMATIC S7-PLCSIM V17 | Simulationsumgebung; separates PLCSIM-Archiv beigefügt |

### Im Projekt konfigurierte Stationen

| Gerät / Modul | Typ / Funktion | Artikelnummer (soweit im Projektausdruck ersichtlich) |
|---|---|---|
| `CPU_1516F` | CPU 1516F-3 PN/DP, Firmware V2.1 | `6ES7 516-3FN01-0AB0` |
| Zentrale Stromversorgung | PM 190 W, 120/230 V AC | – |
| Zentrales DI-Modul | DI 32x24VDC HF | – |
| Zentrales DQ-Modul | DQ 32x24VDC/0.5A HF | – |
| Zentrales AI-Modul | AI 8xU/I/RTD/TC ST | – |
| Zentrales AQ-Modul | AQ 4xU/I ST | – |
| `IO-Safety` | ET 200SP, Interface `IM 155-6 PN HF` | `6ES7 155-6AU00-0CN0` |
| ET 200SP, Steckplatz 1 | F-DI 8x24VDC HF | `6ES7 136-6BA00-0CA0` |
| ET 200SP, Steckplatz 2 | F-DQ 4x24VDC/2A PM HF | `6ES7 136-6DB00-0CA0` |
| ET 200SP, Steckplatz 3 | DI 8x24VDC HF (Standard-Eingänge) | – |

Außerdem sind in der Übungsaufgabe NOT-HALT, Schutztürkontakte, ein Quittiertaster und zwei Hauptschütze mit Rückführkreis vorgesehen.

## Netzwerkkonfiguration

Die F-CPU ist mit der dezentralen ET 200SP über PROFINET verbunden. **PROFINET** übernimmt die Kommunikation im Ethernet-Netz; **PROFIsafe** ergänzt die sicherheitsgerichtete Übertragung für die F-Signale.

```text
Engineering-PC / TIA Portal V17
              |
              | Ethernet / PROFINET
              |
CPU_1516F – S7-1516F-3 PN/DP (IO-Controller)
IP: 172.16.0.1 / 255.255.255.0
              |
              | PROFINET IO + PROFIsafe
              |
IO-Safety – ET 200SP / IM 155-6 PN HF (IO-Device)
IP: 172.16.0.2 / 255.255.255.0
              |
              +-- F-DI: NOT-HALT / Schutztürkontakte
              +-- F-DQ: sicherheitsgerichtete Schützfreigabe
              +-- DI:  Quittiertaster / Rückführkreis
```

| Einstellung | Projektwert |
|---|---|
| CPU, PROFINET-Schnittstelle X1 | `172.16.0.1` |
| ET 200SP / `IO-Safety` | `172.16.0.2` |
| Subnetzmaske | `255.255.255.0` |
| Zentrale F-Quelladresse | `1` |
| F-DI, F-Zieladresse | `65534` |
| F-DQ, F-Zieladresse | `65533` |
| F-Überwachungszeit der F-Peripherie | `150 ms` |

> Die Siemens-SCE-Lernunterlage verwendet teilweise andere **Beispiel-IP-Adressen**. Maßgeblich für dieses Repository sind die oben aufgeführten Werte aus dem exportierten Projekt.

## Sicherheitsfunktionen

### 1. Schutztürüberwachung – `SFDOOR`

Die Schutztür wird über zwei getrennte Kontakte überwacht:

- Eingang 1: `%E200.1` – erster Schutztürkontakt
- Eingang 2: `%E200.5` – zweiter Schutztürkontakt
- Kanal-Wertstatus: `%E201.1` und `%E201.5`

Der F-Baustein `SFDOOR` wertet die Türkontakte aus und bildet die Freigabe `Freigabe_Schutztür`. Im dokumentierten F-Programm sind `OPEN_NEC` und `ACK_NEC` auf `TRUE` gesetzt. Die Quittierung erfolgt über `%E20.0`.

### 2. NOT-HALT – `ESTOP1`

Ein zweikanaliges NOT-HALT-Signal wird über `%E200.0` ausgewertet. Die beiden physischen Kanäle **0 und 4** sind im F-DI-Modul als **1oo2 (2v2), äquivalent** konfiguriert und werden im Programm als gemeinsames sicherheitsgerichtetes Eingangssignal verwendet.

Der Baustein `ESTOP1` erzeugt die Freigabe `Freigabe_Sicherheitskreis`. Im Projektausdruck steht `TIME_DEL` auf `0`, eine Quittierung ist konfiguriert (`ACK_NEC = TRUE`).

### 3. Schütz- und Rückführkreisüberwachung – `FDBACK`

Der Baustein `FDBACK` überwacht die korrekte Rückmeldung der Hauptschütze. Seine Einschaltbedingung enthält die Verknüpfung aus:

- `Freigabe_Sicherheitskreis`
- `Freigabe_Schutztür`
- Freigabesignal `%E0.1` (`-K0`)

Der Rückführkreis liegt an `%E20.1`. Der sichere Schaltausgang für die Schütze ist `%A210.0`. Die konfigurierte Rückführzeit `FDB_TIME` beträgt **`T#5s`**. Ein erkannter Rückführfehler verhindert die Freigabe beziehungsweise erfordert nach Fehlerbehebung eine Quittierung.

### 4. Wiedereingliederung der F-Peripherie – `ACK_GL`

Im vierten Netzwerk des Sicherheitsbausteins wird `ACK_GL` aufgerufen. Der Quittiertaster `%E20.0` ist mit `ACK_GLOB` verbunden. Damit können passivierte F-Kanäle nach Behebung und Rückmeldung des Fehlers wieder eingegliedert werden, soweit die erforderlichen Bedingungen erfüllt sind.

## Projektbezogene F-Peripherieparameter

| Einstellung | F-DI | F-DQ |
|---|---|---|
| ET 200SP Steckplatz | `1` | `2` |
| Startadresse | `%E200` / `%A200` (inkl. Statusdaten) | `%E210` / `%A210` |
| PROFIsafe F-Zieladresse | `65534` | `65533` |
| F-Überwachungszeit | `150 ms` | `150 ms` |
| Verhalten bei Kanalfehler | Kanal passivieren | Kanal passivieren |
| Genutzte Kanalgruppe/-kanal | `0/4` für NOT-HALT; `1` und `5` für Tür | Kanal `0` |
| Eingangsauswertung | `0/4`: 1oo2 äquivalent; `1/5`: 1oo1 | – |
| Diskrepanzzeit NOT-HALT `0/4` | `150 ms` | – |
| Eingangsverzögerung (aktive DI-Kanäle) | `3,2 ms` | – |

Die projektierte F-DI verwendet für die benutzten Geberversorgungen 0, 1, 4 und 5 Kurzschlusstests. Die konkreten Einstellungen sind vor einem realen Aufbau mit den tatsächlich verwendeten Sensoren und der Risikobeurteilung abzugleichen.

## Wichtige Ein- und Ausgänge

### Sicherheitsrelevante und zugehörige Signale

| Adresse | Symbol im TIA-Projekt | Funktion |
|---|---|---|
| `%E200.0` | `-S10_NOT-HALT` | Zweikanaliger NOT-HALT (zusammengefasster F-DI-Wert) |
| `%E200.1` | `-S11.1_TUERKONTAKT_1` | Erster Schutztürkontakt |
| `%E200.5` | `-S11.2_TUERKANTAKT_2` | Zweiter Schutztürkontakt (Schreibweise aus Projekt) |
| `%E201.1` | `-S11.1_TUERKONTAKT_1_VS` | Wertstatus Kanal 1 |
| `%E201.5` | `-S11.2_TUERKONTAKT_2_VS` | Wertstatus Kanal 5 |
| `%E20.0` | `-S12_Quittieren` | Quittiertaster (Standard-DI) |
| `%E20.1` | `-K20_RUEKKFUERKREIS` | Rückführkreis der Hauptschütze |
| `%E210.0` | `-K20_SCHUETZ_VERBRAUCER_VS` | Wertstatus des F-DQ-Ausgangs |
| `%A210.0` | `-K20_SCHUETZ_VERBRAUCHER` | Fehlersichere Schützansteuerung |
| `%E0.1` | `-K0` | Anlagenfreigabe im Standardprogramm |
| `%A1.0` | `-P4` | Anzeige „NOTHALT aktiviert“ |
| `%A1.4` | `-P8` | Anzeige „Quittieren angefordert“ |

**Hinweis:** `VS` bezeichnet den **Wertstatus** der F-Peripherie. Seine Auswertung ist insbesondere bei Passivierung wichtig. Die tatsächliche Signalpolarität und Lampenbeschriftung müssen im Online-Test geprüft werden; ein Symbolname allein belegt noch keine korrekte Anzeige.

### Ergänzende Standardsignale der Sortieranlage (Auswahl)

| Adresse | Symbol | Funktion |
|---|---|---|
| `%E0.2` | `-S0` | Hand-/Automatik-Wahlschalter |
| `%E0.3` | `-S1` | Automatik-Start |
| `%E0.4` | `-S2` | Automatik-Stopp |
| `%E1.0` | `-B4` | Sensor „Rutsche belegt“ |
| `%E1.3` | `-B7` | Sensor „Bandende“ |
| `%EW64` | `-B8` | Drehzahlistwert des Bandmotors |
| `%AW64` | `-U1` | Analoger Drehzahlstellwert |
| `%A0.2` | `-Q3` | Bandmotor mit variabler Drehzahl |

## Programmstruktur

Im Projekt sind **Standard- und Sicherheitsprogramm auf derselben F-CPU** vorhanden.

```text
CPU_1516F
|
+-- Standardprogramm
|   +-- Main [OB1]
|   +-- MOTOR_AUTO [FB1] / MOTOR_AUTO_DB1 [DB1]
|   +-- MOTOR_DREHZAHLSTEUERUNG [FC10]
|   +-- MOTOR_DREHZAHLUEBERWACHUNG [FC11]
|   +-- Safety_Diagnose [FC1]
|   +-- Weitere Standard-Datenbausteine / Variablentabellen
|
+-- Sicherheitsprogramm (F-Ablaufgruppe ALG1)
    +-- FOB_RTG1 [OB123]
    +-- Main_Safety_RTG1 [FB0]
    |   +-- Netzwerk 1: Freigabe Schutztür (SFDOOR)
    |   +-- Netzwerk 2: NOT-HALT / Sicherheitskreis (ESTOP1)
    |   +-- Netzwerk 3: Rückführkreisüberwachung (FDBACK)
    |   +-- Netzwerk 4: Depassivierung (ACK_GL)
    +-- Main_Safety_RTG1_DB [DB4]
    +-- Automatisch generierte F-System-/F-Peripheriebausteine
```

### F-Ablaufgruppe `ALG1`

| Parameter | Im Sicherheitsausdruck dokumentiert |
|---|---|
| Fehlersicherer Organisationsbaustein | `FOB_RTG1 [OB123]` |
| Aufruf des Safety-Hauptbausteins | `Main_Safety_RTG1 [FB0]` |
| Instanz-DB | `Main_Safety_RTG1_DB [DB4]` |
| Aufrufintervall F-OB | `100000 µs` (100 ms) |
| Warngrenze Ablaufgruppendauer | `110000 µs` |
| Maximale Ablaufgruppendauer | `120000 µs` |
| F-Ablaufgruppen-Informations-DB | `RTG1SysInfo` |

### Standardprogramm

Das Standardprogramm ergänzt die Safety-Funktion um die **Steuerung des Sortierbandes**. Im `Main [OB1]` werden unter anderem die analoge Drehzahlvorgabe, die Istwertüberwachung sowie der Automatikbetrieb aufgerufen. `MOTOR_AUTO [FB1]` enthält beispielsweise eine Bandende-Nachlaufzeit von **2 Sekunden** und einen Werkstückzähler. `Safety_Diagnose [FC1]` verarbeitet Signale des Sicherheitsprogramms zur Zustandsanzeige.

Das Standardprogramm ersetzt **nicht** das Sicherheitsprogramm. Die endgültige Ansteuerung des sicherheitsrelevanten Schützausgangs erfolgt im F-Programm.

## Funktionsablauf (vereinfacht)

1. Die F-CPU kommuniziert über PROFINET/PROFIsafe mit der ET 200SP.
2. Die beiden Schutztürkontakte und der NOT-HALT werden ausgewertet.
3. Liegen die notwendigen Freigaben vor, wird die Ansteuerung über `FDBACK` und den Rückführkreis überprüft.
4. Bei zulässigem Zustand kann der fehlersichere Ausgang `%A210.0` die Hauptschütze freigeben.
5. Bei einem sicherheitsrelevanten Ereignis wird die Freigabe zurückgenommen; der Ausgang muss den definierten sicheren Zustand einnehmen.
6. Nach Fehlerbehebung und unter den geforderten Bedingungen kann über `%E20.0` quittiert werden. Ein anschließender automatischer Wiederanlauf ist nicht als zulässig vorauszusetzen.

## Diagnose und Prüfung

Das Projekt bietet die Möglichkeit, folgende Fälle gezielt zu untersuchen:

- NOT-HALT betätigt und anschließend entriegelt
- Ein oder beide Schutztürkontakte geöffnet
- Diskrepanz oder Leitungsfehler an den F-Eingängen
- Gestörter Rückführkreis der Hauptschütze
- Unterbrochene PROFINET-/PROFIsafe-Verbindung
- Passivierung und Wiedereingliederung der F-Peripherie
- Quittieranforderung und Anzeigezustände
- Abgleich der Offline- und Online-F-Signaturen

**Projektstatus laut beigefügtem Sicherheitsausdruck:** Das Offline-Sicherheitsprogramm ist als **konsistent** dokumentiert (Übersetzung am **16.09.2026**, F-Gesamtsignatur `D402CA60`). Zugleich ist darin festgehalten, dass **kein Passwort vergeben** wurde und das Sicherheitsprogramm **nicht geschützt** ist. Daraus folgt **keine** Aussage über eine abgeschlossene Hardware-Inbetriebnahme, sicherheitstechnische Validierung oder bestandene Abnahme.

> **Sicherheitshinweis:** Dieses Repository dient der Ausbildung und technischen Dokumentation. Eine vollständige Risikobeurteilung, Prüfung der Sicherheitsfunktionen und Reaktionszeiten, kontrollierte Inbetriebnahme sowie dokumentierte Validierung/Abnahme durch qualifiziertes Personal sind erforderlich, bevor eine reale Maschine damit betrieben wird. Sicherheitsparameter und Verdrahtung dürfen nicht ungeprüft aus einem Lernbeispiel übernommen werden.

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
