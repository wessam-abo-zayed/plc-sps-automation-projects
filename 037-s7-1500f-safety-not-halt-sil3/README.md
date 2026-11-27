# S7-1500F – Not-Halt mit Rückführkreisüberwachung (STEP 7 Safety)

**TIA-Portal-Projekt zur sicherheitsgerichteten Not-Halt-Funktion mit fehlersicherer S7-1500F, dezentraler ET-200SP-F-Peripherie und Überwachung der Schütze.**

> **Wichtiger Hinweis:** `SIL3` ist Bestandteil des ursprünglichen Projektnamens. Aus dem vorliegenden TIA-Portal-Ausdruck geht **kein Nachweis einer erreichten SIL-3-Einstufung** hervor. Die dokumentierte Konsistenz des Offline-Sicherheitsprogramms ersetzt weder eine Risikobeurteilung noch eine Validierung bzw. Abnahme der Sicherheitsfunktion. Das Projekt dient der technischen Dokumentation und dem Lernen.

## 1. Projektübersicht

| Merkmal | Beschreibung |
|---|---|
| Originalprojekt | `A01_Saftey_Not-Halt__SIL3_260914` |
| Steuerung | Siemens SIMATIC S7-1500F, CPU 1516F-3 PN/DP |
| Entwicklungsumgebung | TIA Portal V17 Update 6, STEP 7 Professional und STEP 7 Safety |
| Programmiersprachen | FUP (Funktionsplan), fehlersicherer Weckalarm-OB |
| Kommunikation | PROFINET / PROFIsafe |
| Safety-Funktionen | `ESTOP1`, `FDBACK`, `ACK_GL` |
| Projektarchiv | `A01_Saftey_Not-Halt__SIL3_260914_20260914_1516.zap17` |
| Projektdokumentation | `A01_Saftey_Not-Halt__SIL3_260914.pdf` |

Ziel ist die Umsetzung einer Start-/Stopp-Funktion im Standardprogramm, deren tatsächliche Aktorfreigabe zusätzlich von einer fehlersicheren Not-Halt-Auswertung und einer Rückführkreisüberwachung abhängt. Nach Betätigung des Not-Halts oder einem erkannten Rückführfehler wird die Freigabe entzogen. Für die Wiederinbetriebnahme ist eine Quittierung vorgesehen.

## 2. Hardwarekonfiguration

| Komponente | Konfiguration / Artikelnummer | Funktion |
|---|---|---|
| F-CPU | **CPU 1516F-3 PN/DP**, `6ES7 516-3FN00-0AB0`, Firmware V1.7 | Standard- und Sicherheitsprogramm |
| Dezentrale Peripherie | **ET 200SP / IM 155-6 PN ST** (`IO device_1`) | Anbindung der Ein- und Ausgänge über PROFINET |
| Standard-DI | `DI 8x24VDC ST` | Start-, Stopp-, Quittiertaster und Rückmeldesignal |
| F-DI | `F-DI 8x24VDC HF`, `6ES7 136-6BA00-0CA0` | Fehlersichere Eingänge, darunter Not-Halt |
| F-DQ | `F-DQ 4x24VDC/2A PM HF`, `6ES7 136-6DB00-0CA0` | Fehlersichere Schützansteuerung |

**Kommunikation laut Projektierung:**

- CPU, PROFINET X1: `172.16.0.1 / 255.255.255.0`, Netz `PN/IE_1`.
- CPU, PROFINET X2: `192.168.1.1 / 255.255.255.0`; diese Schnittstelle ist im Projekt nicht vernetzt.
- Dezentrale F-Peripherie: F-Überwachungszeit jeweils **150 ms**.
- PROFIsafe-F-Zieladresse: **65534** für F-DI und **65533** für F-DQ.

**Hinweis zur Eingangsauswertung:** Die Kanalpaare `0/4`, `1/5`, `2/6` und `3/7` des F-DI-Moduls sind im Ausdruck auf **1oo1-Auswertung** parametriert. Aktiviert sind die Kanäle **0 und 4**. Eine zweikanalige 1oo2-Architektur oder die Erfüllung von SIL 3 darf daraus nicht abgeleitet werden.

## 3. Programmstruktur

```text
PLC_1 [CPU 1516F-3 PN/DP]
|
+-- Standardprogramm
|   +-- OB1 [OB1]                     Zyklischer Programmaufruf
|   +-- StartStop [FB3]              Start-/Stopp-Speicher mit Flankenerkennung
|   +-- InstStartStop [DB6]          Instanz-DB
|   +-- DataToSafety [DB1]           Startanforderung an das Sicherheitsprogramm
|   +-- DataFromSafety [DB5]         Fehlermeldung an das Standardprogramm
|
+-- Sicherheitsprogramm (F-Ablaufgruppe ALG1)
    +-- FOB_1 [OB123]                Fehlersicherer Weckalarm-OB
    +-- MainSafety [FB2]             Sicherheitslogik in FUP
    +-- InstMainSafety [DB4]         Instanz-DB des MainSafety
    +-- ESTOP1                        Not-Halt-Auswertung
    +-- FDBACK                        Rückführkreisüberwachung
    +-- ACK_GL                        Globale F-Peripherie-Quittierung
```

Zusätzlich sind STEP-7-Safety-Systembausteine und F-Peripherie-Datenbausteine vorhanden. Eine `TP`-Instanz wird in der Schnittstelle von `MainSafety` aufgeführt; eine aktive Verwendung ist in den vier dokumentierten Netzwerken von `MainSafety` nicht zu erkennen.

### F-Ablaufgruppe

| Parameter | Projektwert |
|---|---|
| Ablaufgruppe | `ALG1` |
| F-Organisationsbaustein | `FOB_1 [OB123]` |
| Ereignisart | Weckalarm-OB |
| Aufrufintervall | **100 ms** (`100000 µs`) |
| Priorität | **12** |
| Warngrenze für F-Zykluszeit | **110 ms** |
| Maximal zulässige F-Zykluszeit | **120 ms** |
| Main-Safety-Baustein | `MainSafety [FB2]` |
| Instanzdatenbaustein | `InstMainSafety [DB4]` |

Die **100 ms sind das projektierte Aufrufintervall**, nicht die nachgewiesene Gesamtreaktionszeit einer Not-Halt-Funktion.

## 4. Wichtige Signale und Adressen

| Symbol im Projekt | Adresse / DB | Bedeutung |
|---|---|---|
| `startButton` | `%E0.0` | Starttaster im Standardprogramm |
| `stopButton` | `%E0.1` | Stopptaster im Standardprogramm |
| `ackButton` | `%E0.2` | Quittierung |
| `fdbackContactors` | `%E0.3` | Rückführkontakt der Schütze |
| `estopButton` | `%E1.0` | Not-Halt-Eingang am F-DI-Modul |
| `contactorsVS` | `%E7.0` | Wertstatus des F-DQ-Ausgangs |
| `contactors` | `%A7.0` | Fehlersichere Schützansteuerung |
| `DataToSafety.startSignal` | `DB1` | Startanforderung vom Standard- an das Safety-Programm |
| `DataFromSafety.fault` | `DB5` | Fehlersignal vom Safety- an das Standardprogramm |

Die Bezeichnungen und Adressen entsprechen dem TIA-Portal-Ausdruck. Die tatsächliche Verdrahtung und Signalpolarität müssen bei einem Hardwareaufbau separat überprüft werden.

## 5. Funktionsbeschreibung

### 5.1 Start-/Stopp-Steuerung im Standardprogramm

Der Baustein **`StartStop [FB3]`** wird aus `OB1` aufgerufen. Eine **positive Flanke** am Starttaster setzt ein SR-Speicherglied. Der Stopptaster oder die Rückmeldung `DataFromSafety.fault` setzen es zurück. Der Zustand wird in `DataToSafety.startSignal` bereitgestellt.

### 5.2 Not-Halt-Auswertung mit `ESTOP1`

In `MainSafety`, Netzwerk 1, wird `ESTOP1` mit folgenden Parametern aufgerufen:

- `E_STOP`: `estopButton` (`%E1.0`)
- `ACK_NEC`: `TRUE` – manuelle Quittierung erforderlich
- `ACK`: `ackButton` (`%E0.2`)
- `TIME_DEL`: `T#5s`
- `Q`: internes Freigabesignal `tempEstopQ`
- `ACK_REQ`: internes Signal `tempEstopAckReq`

Der in dieser Schaltung verwendete Freigabeausgang ist **`Q`**; `Q_DELAY` ist nicht als Aktoransteuerung verwendet. Die Parametrierung von `TIME_DEL` allein bedeutet daher **keine nachgewiesene verzögerte Abschaltung der Schütze**.

### 5.3 Schützüberwachung mit `FDBACK`

In Netzwerk 2 verknüpft das Sicherheitsprogramm die Startanforderung mit der Not-Halt-Freigabe und übergibt das Ergebnis an `FDBACK.ON`. Der Baustein prüft den Rückführkontakt der Schütze:

| Parameter | Signal / Einstellung |
|---|---|
| `ON` | `tempEstopQ` UND `DataToSafety.startSignal` |
| `FEEDBACK` | `fdbackContactors` (`%E0.3`) |
| `QBAD_FIO` | `contactorsVS` (`%E7.0`) |
| `ACK_NEC` | `TRUE` |
| `ACK` | `ackButton` (`%E0.2`) |
| `FDB_TIME` | **`T#5s`** |
| `Q` | `contactors` (`%A7.0`) |
| `ERROR` | `tempFdbackError` |
| `ACK_REQ` | `tempFdbackAckReq` |

Innerhalb des parametrierten Zeitfensters muss das Rückführsignal passend zum Ausgangszustand umschalten (laut Projektdokumentation **invers zu `Q`**). Erkennt der Baustein einen Rückführfehler, wird die Schützfreigabe zurückgenommen; eine erneute Quittierung ist vorgesehen.

### 5.4 Fehlerweitergabe und globale Quittierung

- **Netzwerk 3:** Bildet `DataFromSafety.fault` aus dem Rückführfehler und der fehlenden Not-Halt-Freigabe (`NOT tempEstopQ`). Das Standardprogramm nutzt dieses Signal zum Rücksetzen des Startspeichers.
- **Netzwerk 4:** Übergibt `ackButton` an `ACK_GL.ACK_GLOB`, um nach behobenen F-Peripherie- bzw. Kommunikationsfehlern eine globale Wiedereingliederung anzufordern.

## 6. Vorgeschlagene Funktionstests

Die folgenden Punkte beschreiben eine **Prüfliste**; im bereitgestellten PDF sind keine ausgeführten Prüfergebnisse oder Messprotokolle dokumentiert.

| Testfall | Erwartetes Verhalten |
|---|---|
| Start bei freigegebener Sicherheitsfunktion | Startanforderung wird gespeichert und FDBACK kann die Schütze freigeben |
| Normaler Stopp | Startspeicher wird zurückgesetzt, Schützfreigabe fällt ab |
| Not-Halt während des Betriebs | Schützfreigabe wird entzogen; neuer Start bleibt bis zur erforderlichen Quittierung gesperrt |
| Not-Halt entriegeln ohne Quittieren | Keine automatische Wiederanlauf-Freigabe |
| Rückführkontakt bleibt unplausibel | FDBACK meldet nach der parametrierten Überwachungszeit einen Fehler |
| Quittieren nach Fehlerbehebung | Wiederfreigabe nur unter den im Programm vorgesehenen Bedingungen |
| F-Peripherie-/PROFINET-Störung | Passivierung und Wiedereingliederung gemäß F-Peripherie-Parametrierung prüfen |

Ein realer Sicherheitstest erfordert eine gesicherte Anlage, qualifiziertes Personal und eine projektspezifische Prüf- und Abnahmedokumentation.

## 7. Projektstand laut Sicherheitsausdruck

Der beigelegte TIA-Portal-Sicherheitsausdruck enthält folgende Angaben:

| Merkmal | Stand |
|---|---|
| Offline-Sicherheitsprogramm | **Konsistent** |
| F-Gesamtsignatur | `89FB0BF5` |
| F-Software-Signatur | `454960A9` |
| F-Hardware-Signatur | `44B1AB4C` |
| Übersetzung des Sicherheitsprogramms | **10.05.2024**, 11:32:35 (UTC+2) |
| Letzte im Projektausdruck angegebene Änderung | **14.09.2026** |
| Zugriffsschutz | **Kein Passwort für das Sicherheitsprogramm** |
| F-CPU-Schutz | Vollzugriff inkl. Failsafe (kein Schutz) |

**Einordnung:** „Konsistent“ bezieht sich auf den im Dokument beschriebenen Offline-Übersetzungsstand. Dies bestätigt **weder** erfolgreiche Hardwaretests **noch** eine SIL-3-Zertifizierung, die Einhaltung der erforderlichen Reaktionszeit oder die sichere Inbetriebnahme.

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

*Dokumentationsgrundlage: beigefügtes Projektarchiv (`.zap17`) und TIA-Portal-Projektausdruck (`.pdf`).*
