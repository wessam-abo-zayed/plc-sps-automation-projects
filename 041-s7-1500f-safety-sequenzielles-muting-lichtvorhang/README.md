# 041 – S7-1500F: Sequenzielles Muting eines Sicherheits-Lichtvorhangs

**Siemens TIA Portal V17 · STEP 7 Safety · CPU 1516F-3 PN/DP · ET 200SP · PROFINET / PROFIsafe · FUP · S7-PLCSIM**

## Projektübersicht

Dieses Projekt beschäftigt sich mit der **sicherheitsgerichteten Überwachung eines Zugangs zu einer Montagezelle**. Werkstücke werden über ein Förderband durch einen Sicherheits-Lichtvorhang transportiert. Damit der reguläre Materialtransport die Anlage nicht unnötig stoppt, wird der Lichtvorhang unter genau definierten Bedingungen vorübergehend überbrückt (**Muting**).

Als Grundlage dient das Siemens-Anwendungsbeispiel **„Sequenzielles Muting eines Lichtvorhangs über S7-1500“ (Beitrags-ID 58793869, Dokumentation V2.1)**. Die zugehörige TIA-Portal-Projektdatei wurde in **TIA Portal V17** bearbeitet und dokumentiert.

**Ziel:** Die Maschine und das Förderband sollen bei einer unzulässigen Schutzfeldunterbrechung sicher abgeschaltet werden, während ein erkanntes Werkstück den Lichtvorhang bei korrekter Sensorfolge passieren darf.

> **Sicherheitshinweis:** Dies ist die Dokumentation eines Lern- und Demonstrationsprojekts. Eine erfolgreiche Übersetzung oder Simulation ist **kein Nachweis der funktionalen Sicherheit**. Vor einem realen Einsatz sind unter anderem Risikobeurteilung, geeignete Schutzeinrichtungen, Validierung, Inbetriebnahmeprüfungen und Abnahme durch qualifiziertes Fachpersonal erforderlich. Insbesondere muss durch Anordnung und Auswertung der Muting-Sensoren verhindert werden, dass Personen die zulässige Werkstück-Sequenz auslösen können.

## Verwendete Hard- und Software

| Komponente | Ausführung / Verwendung |
| --- | --- |
| Engineering | Siemens TIA Portal **V17 Update 6**, STEP 7 Professional und STEP 7 Safety |
| Fehlersichere SPS | **SIMATIC S7-1500, CPU 1516F-3 PN/DP** (`6ES7 516-3FN00-0AB0`), im Projekt mit Firmware **V1.8** |
| Dezentrale Peripherie | **SIMATIC ET 200SP**, Interface-Modul **IM 155-6 PN ST** |
| Standard-Eingänge | DI 8x24VDC ST für Taster und Muting-Sensoren |
| Standard-Ausgänge | DQ 8x24VDC/0,5A HF für Diagnoseleuchten |
| Sichere Eingänge | F-DI 8x24VDC HF für die OSSD-Signale des Lichtvorhangs |
| Sichere Ausgänge | F-DQ 4x24VDC/2A PM HF für Förderband, Maschine und Muting-Anzeige im Demonstrationsaufbau |
| Sicherheits-Lichtvorhang | SICK **C4000 Eco**, Sender und Empfänger (Siemens-Referenzaufbau) |
| Muting-Sensoren | Vier Reflexions-Lichtschranken **SICK WL27-3**, M11, M12, M21 und M22 (Siemens-Referenzaufbau) |
| Simulation | **S7-PLCSIM V17**; ein zugehöriges Simulationsarchiv liegt vor |

**Hinweis zur Hardware:** Die genannten SICK-Geräte und Leuchtmelder stammen aus dem Siemens-Referenzaufbau. Das bereitgestellte Material belegt die Projektkonfiguration und eine gespeicherte Simulation, aber **keinen durchgeführten Funktionstest an der realen Anlage**. Im Referenzbeispiel werden Förderband und Maschine durch Leuchtmelder dargestellt.

## Funktionsprinzip

### 1. Normalbetrieb

Bei freiem Schutzfeld und vorhandener Sicherheitsfreigabe können Förderband und Maschine mit dem Starttaster eingeschaltet werden. Eine Unterbrechung des Lichtvorhangs **ohne zulässiges Muting** führt zur sicherheitsgerichteten Abschaltung. Nach einer entsprechenden Störung ist vor dem Neustart eine Quittierung erforderlich.

### 2. Sequenzielles Muting mit vier Sensoren

Die Muting-Funktion bewertet **zwei Sensorpaare** auf beiden Seiten des Lichtvorhangs. Der Materialtransport ist in beiden Richtungen vorgesehen.

| Transportrichtung | Erwartete Aktivierungsreihenfolge |
| --- | --- |
| Vorwärts – in die Montagezelle | `M11 → M12 → M21 → M22` |
| Rückwärts – aus der Montagezelle | `M22 → M21 → M12 → M11` |

Für eine zulässige Überbrückung müssen die Schaltfolge und die parametrierten Zeitbedingungen eingehalten werden. Beim Verlassen des überwachten Bereichs werden die Sensoren in der entsprechenden Reihenfolge wieder frei. Eine fehlerhafte Reihenfolge oder eine Zeitüberschreitung führt zur Störungsreaktion und zur Abschaltung von Maschine und Förderband.

Während Muting aktiv ist, zeigt eine **Muting-Leuchte** den überbrückten Schutzbereich an. Der relevante F-DQ-Kanal wird auf Drahtbruch überwacht; ein entsprechender Fehler verhindert die weitere Muting-Freigabe.

### 3. Freifahrfunktion

Bleibt ein Werkstück nach einer Störung zwischen den Muting-Sensoren stehen, kann es mit der vorgesehenen **Freifahrfunktion** aus dem Bereich transportiert werden. Nach Siemens-Referenzablauf wird der Quittiertaster **zweimal innerhalb von vier Sekunden** betätigt und anschließend gehalten.

Die Freifahrfunktion endet beispielsweise beim Loslassen des Tasters, nach dem Freifahren aus dem überwachten Bereich oder beim Überschreiten der zulässigen Zeit. Anschließend muss der Fehler beseitigt und quittiert werden. Diese Funktion ist **kein Ersatz für eine sichere Betriebsart oder eine anlagenspezifische Risikobeurteilung**.

## Parametrierung der Muting-Funktion

Im Datenbaustein **`ParamMuting [DB2]`** sind im bereitgestellten TIA-Projekt folgende Startwerte dokumentiert:

| Parameter | Startwert | Bedeutung |
| --- | --- | --- |
| `enable` | `TRUE` | Aktivierung der Muting-Funktion |
| `discTime1` | `T#3s` | Maximale Diskrepanzzeit für M11/M12 |
| `discTime2` | `T#3s` | Maximale Diskrepanzzeit für M21/M22 |
| `mutTimeMax` | `T#2m` | Maximale Dauer der aktiven Muting-Funktion |

Die Werte sind **Projektparameter**, keine pauschalen Empfehlungen für andere Maschinen. Sie sind in einer realen Anwendung entsprechend der Risikobeurteilung und dem Transportprozess festzulegen.

## Programmstruktur

Das Anwenderprogramm besteht aus einem Standardprogramm sowie einem getrennten fehlersicheren Programm.

| Programmbaustein | Aufgabe |
| --- | --- |
| `Main [OB1]` | Aufruf der Standard-Diagnose |
| `DiagSafetyProgram [FB2]` | Aufbereitung der Sicherheitsdiagnose für Leuchtmelder |
| `InstDiagSafetyProgram [DB7]` | Instanzdaten der Diagnose |
| `DataFromSafety [DB4]` | Datenaustausch und Diagnoseinformationen aus dem Safety-Programm |
| `ParamMuting [DB2]` | Konfigurierbare Zeitparameter und Muting-Freigabe |
| `FOB_RTG1 [OB123]` | Zyklischer Aufruf der F-Ablaufgruppe |
| `MainSafety [FB1]` | Hauptbaustein des Sicherheitsprogramms, Ansteuerung von Maschine und Förderband sowie `ACK_GL` |
| `InstMainSafety [DB1]` | Instanzdaten von `MainSafety` |
| `LMutS_Main [FB4]` | Zentrale Muting-Funktion und Fehlerauswertung |
| `LMutS_DiscMutSensors [FB3]` | Überwachung der beiden Sensorpaare auf Diskrepanz |
| `LMutS_SensorSequence [FB5]` | Überwachung der Sensorfolge mit einem Zustandsautomaten |
| `LMutS_DefState [FC1]` | Setzen und Rücksetzen von Zuständen im Ablaufautomaten |
| `LMutS_FreeFunction [FB6]` | Logik für das kontrollierte Freifahren nach einer Störung |
| `LMutS_typeDiag` | Strukturierte Auswertung von Muting-Diagnosebits |

Die F-Ablaufgruppe **ALG1** ist im Projekt mit `FOB_RTG1 [OB123]` auf **100 ms** Zykluszeit konfiguriert. Die dokumentierte Warngrenze liegt bei **110 ms**, die maximale F-Ablaufgruppen-Zykluszeit bei **120 ms**.

## E/A-Belegung im bereitgestellten Projekt

### Eingänge

| Symbol | Adresse | Funktion |
| --- | --- | --- |
| `startButton` | `%E0.0` | Starttaster |
| `stopButton` | `%E0.1` | Stopptaster |
| `ackButton` | `%E0.2` | Quittiertaster |
| `mutSensM11` | `%E0.4` | Muting-Sensor M11 |
| `mutSensM12` | `%E0.5` | Muting-Sensor M12 |
| `mutSensM21` | `%E0.6` | Muting-Sensor M21 |
| `mutSensM22` | `%E0.7` | Muting-Sensor M22 |
| `lightCurtain` | `%E1.0` | Sicher ausgewertetes Lichtvorhangsignal (OSSD) |
| `indMutingVS` | `%E7.2` | Wertstatus der sicheren Muting-Anzeige |

### Ausgänge

| Symbol | Adresse | Funktion |
| --- | --- | --- |
| `actConveyor` | `%A7.0` | Sicherheitsgerichtete Ansteuerung Förderband (Demonstrationsaufbau) |
| `actMachine` | `%A7.1` | Sicherheitsgerichtete Ansteuerung Maschine (Demonstrationsaufbau) |
| `indMuting` | `%A7.2` | Muting-Leuchtmelder über F-DQ |
| `indAckReq` | `%A0.0` | Quittierung erforderlich |
| `indFault` | `%A0.1` | Störung im Sicherheitsprogramm |

Die E/A-Adressen wurden aus der **PLC-Variablentabelle des TIA-Projektexports** übernommen. Sie können von anderen Versionen des Siemens-Beispiels abweichen.

## PROFINET- und PROFIsafe-Konfiguration

| Eigenschaft | Projektwert |
| --- | --- |
| SPS als PROFINET IO-Controller | `PLC_1`, Schnittstelle X1 |
| IP-Adresse SPS | `192.168.0.1` |
| ET 200SP als IO-Device | `IO Device_1` |
| IP-Adresse ET 200SP | `192.168.0.2` |
| Subnetzmaske | `255.255.255.0` |
| Zentrale F-Quelladresse | `100` |
| F-DI 8x24VDC HF | E/A-Basisadresse `1`, F-Zieladresse `65533` |
| F-DQ 4x24VDC/2A PM HF | E/A-Basisadresse `7`, F-Zieladresse `65534` |
| F-Überwachungszeit | `150 ms` |

Der Lichtvorhang ist im Projekt auf dem **Kanalpaar 0/4** des F-DI-Moduls mit **äquivalenter 1oo2-Auswertung** konfiguriert. Die projektierte Diskrepanzzeit beträgt **5 ms**. Bei Kanalfehlern ist die **Passivierung des betroffenen Kanals** vorgesehen. Diese Einstellungen gehören zur konkreten Projektkonfiguration und dürfen nicht unbesehen übernommen werden.

## Diagnose und Fehlerbehandlung

Das Projekt stellt über `LMutS_Main` und `DiagSafetyProgram` verschiedene Zustands- und Fehlerinformationen bereit, unter anderem:

- `Q` – Freigabe der Sicherheitsfunktion
- `mutingIsActive` – Muting ist aktiv
- `freeIsActive` – Freifahren ist aktiv
- `fault` – erkannter Fehler
- `freeReq` – Werkstück muss freigefahren werden
- `ackReq` – manuelle Quittierung erforderlich
- `diag` – Diagnoseinformationen als `WORD`

Typische Fehlerursachen sind eine unplausible Sensorfolge, die Überschreitung von `discTime1`/`discTime2` oder `mutTimeMax` sowie erkannte Hardwarefehler. Für die Wiedereingliederung passivierter F-Peripherie wird die Safety-Anweisung **`ACK_GL`** verwendet. Zuerst ist die Ursache zu beseitigen; die Quittierung erfolgt danach.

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
