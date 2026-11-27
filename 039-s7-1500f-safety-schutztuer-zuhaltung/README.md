# 039 – S7-1500F: Schutztürüberwachung mit federkraftbetätigter Zuhaltung

**TIA Portal V17 | STEP 7 Safety | SIMATIC S7-1500F | ET 200SP | FUP | PROFIsafe**

## Projektübersicht

In diesem SPS-/Safety-Projekt wird die Überwachung einer **Schutztür mit Zuhaltung durch Federkraft** an einer fehlersicheren **SIMATIC S7-1500F** betrachtet. Die Schutztür schützt einen Gefahrenbereich, in dem nach dem Abschalten der Maschine noch gefährliche Nachlaufbewegungen auftreten können.

Das Sicherheitsprogramm überwacht die Türstellung mit zwei Positionsschaltern, steuert die elektromechanische Zuhaltung an und kontrolliert die Abschaltung der Maschine über Schütze mit Rückführkreisüberwachung. Die Umsetzung basiert auf dem Siemens-Anwendungsbeispiel **„Schutztür mit Zuhaltung durch Federkraft an einer S7-1500“ (Beitrags-ID 21063946)** und wurde im TIA Portal V17 bearbeitet.

> **Wichtiger Projektstatus:** Der vorliegende TIA-Portal-Sicherheitsausdruck vom **16.09.2026** meldet: **„Das Offline-Sicherheitsprogramm ist inkonsistent.“** F-Gesamtsignatur und Übersetzungszeitpunkt sind nicht verfügbar. Das Projekt wird hier als **Lern- und Engineering-Projekt** dokumentiert, **nicht** als fertig abgenommene Sicherheitslösung.

## Ziel und Sicherheitskonzept

Die Übungsaufgabe behandelt zwei unterschiedliche Sicherheitsfunktionen:

| Funktion | Beschreibung | Zielniveau des Siemens-Anwendungsbeispiels |
|---|---|---|
| **SF1 – Schutztürüberwachung** | Bei geöffneter Schutztür wird die gefährliche Maschinenbewegung sicher abgeschaltet bzw. ein Start verhindert. | PL e / SIL 3 |
| **SF2 – Zuhaltung** | Die Schutztür bleibt nach dem Abschalten bis zum sicheren Stillstand der Maschine verriegelt. | PL d / SIL 2 |

Die angegebenen PL-/SIL-Werte stammen aus der **Bewertung des Siemens-Referenzbeispiels**. Sie sind **kein Nachweis** für das hier archivierte Projekt oder eine konkrete Maschine.

### Prinzip der Federkraftzuhaltung

Der verwendete Schalter arbeitet nach dem **Ruhestromprinzip**:

- **Magnet spannungslos:** Die Schutztür wird durch Federkraft zugehalten.
- **Magnet angesteuert:** Die Zuhaltung kann entriegelt werden.
- Eine Freigabe zur Entriegelung erfolgt erst nach Abschalten des Aktors und Ablauf der parametrierten Nachlaufzeit.
- Die mechanische Verriegelung und die Reaktion der Schütze werden durch Rückmeldesignale überwacht.

Die im Projekt eingestellte Verzögerung beträgt **`T#5s`**. Dieser Wert ist ein Projektparameter und muss bei einer realen Anlage anhand der tatsächlichen Nachlauf- und Gefährdungszeit validiert werden.

## Hardware und Kommunikation

Die folgende Konfiguration ist dem **konkreten TIA-Portal-Projektausdruck** entnommen; sie unterscheidet sich bei der Peripherie vom beiliegenden Siemens-Referenzdokument.

| Komponente | Konfiguration im Projekt |
|---|---|
| F-CPU | SIMATIC **CPU 1516F-3 PN/DP**, 6ES7 516-3FN00-0AB0, Firmware V1.7 |
| Dezentrale Peripherie | **ET 200SP**, `IO device_1`, IM 155-6 PN ST |
| Standard-Eingänge | DI 8x24VDC ST |
| Fehlersichere Eingänge | F-DI 8x24VDC HF, 6ES7 136-6BA00-0CA0 |
| Fehlersichere Ausgänge | F-DQ 4x24VDC/2A PM HF, 6ES7 136-6DB00-0CA0 |
| Kommunikation | PROFINET / PROFIsafe |
| Projektierte CPU-IP (X1) | `192.168.0.1` / `255.255.255.0` |
| F-Überwachungszeit der Peripherie | 150 ms |

**Hinweis zum Referenzmaterial:** Das Siemens-Dokument `21063946_ProtDoor-Interlocking_ET200MP_DOC_V5_1_TIAP_V17_de.pdf` zeigt ein Anwendungsbeispiel mit **ET 200MP**. Im hier dokumentierten **A03-Projekt** ist hingegen **ET 200SP** projektiert. Hardwaredaten, Adressen und Schaltungsdetails dürfen daher nicht ungeprüft aus dem Referenzdokument übernommen werden.

## Programmstruktur

Die wichtigsten im Projektbericht enthaltenen Bausteine sind:

| Baustein | Aufgabe |
|---|---|
| `Main [OB1]` | Zyklischer Aufruf des Standardprogramms |
| `StartStop [FB4]` | Operatives Start-/Stopp-Signal unter Berücksichtigung der Verriegelung und eines Fehlers |
| `InstStartStop [DB7]` | Instanz-DB von `StartStop` |
| `FOB_1 [OB123]` | Fehlersicherer Weckalarm-Organisationsbaustein |
| `MainSafety [FB1]` | Aufruf und Verschaltung der Safety-Funktionen |
| `InstMainSafety [DB1]` | Instanz-DB von `MainSafety` |
| `ProtDoorWithInterlocking [FB2]` | Überwachung von Tür, Zuhaltung und Schützen |
| `InstProtDoorWithInterlocking [DB2]` | Instanz-DB von `ProtDoorWithInterlocking` |
| `ACK_GL` | Wiedereingliederung passivierter F-Peripherie/-Kanäle nach Fehlerbehebung |
| `DataToSafety` / `DataFromSafety` | Signalübergabe zwischen Standard- und Safety-Programm |

In `ProtDoorWithInterlocking [FB2]` werden unter anderem folgende Safety-Anweisungen verwendet:

- **`SFDOOR`**: Überwachung der beiden Türpositionsschalter und Erkennung von Diskrepanzen.
- **`FDBACK`**: Dynamische Überwachung der Zuhaltung und des Schütz-Rückführkreises.
- **`TON`**: Zeitverzögerung vor der Entriegelungsfreigabe.

Der F-OB `FOB_1 [OB123]` ist im Projekt mit **100 ms Zykluszeit**, **Priorität 12**, **110 ms Warngrenze** und **120 ms maximaler F-Ablaufgruppen-Zykluszeit** parametriert.

### Signalaustausch

```text
Standardprogramm (OB1)
  └── StartStop [FB4]
        ├── startButton / stopButton
        ├── Rückmeldung „Tür verriegelt“
        ├── DataFromSafety.fault
        └── DataToSafety.operativeOn

Sicherheitsprogramm (FOB_1 / MainSafety)
  ├── ProtDoorWithInterlocking [FB2]
  │     ├── Positionsschalter + Wertstatus
  │     ├── Rückführung der Zuhaltung
  │     ├── Rückführung der Schütze
  │     ├── DataToSafety.operativeOn
  │     ├── contactors / interlocking (F-DQ)
  │     └── DataFromSafety.fault / ackReq
  └── ACK_GL (globale F-Quittierung)
```

## Ein- und Ausgangsbelegung

Die folgenden symbolischen Adressen entsprechen der **PLC-Variablentabelle im A03-Projektbericht**.

| Signal | Adresse | Funktion |
|---|---|---|
| `startButton` | `%E0.0` | Starttaster |
| `stopButton` | `%E0.1` | Stopptaster |
| `ackButton` | `%E0.2` | Quittiertaster |
| `unlockButton` | `%E0.3` | Entriegelungsanforderung |
| `fdbackInterlocking` | `%E0.4` | Rückmeldung der Zuhaltung |
| `fdbackContactors` | `%E0.5` | Rückmeldung der Schütze |
| `sepActSwitch` | `%E1.0` | Türpositionsschalter mit getrenntem Betätiger |
| `rotarySwitch` | `%E1.4` | Türpositionsschalter mit Schwenkhebel |
| `sepActSwitchVS` | `%E2.0` | Wertstatus des ersten Positionsschalters |
| `rotarySwitchVS` | `%E2.4` | Wertstatus des zweiten Positionsschalters |
| `contactorsVS` | `%E7.0` | Wertstatus des F-Ausgangs der Schütze |
| `interlockingVS` | `%E7.1` | Wertstatus des F-Ausgangs der Zuhaltung |
| `contactors` | `%A7.0` | Fehlersicherer Ausgang zur Schützansteuerung |
| `interlocking` | `%A7.1` | Fehlersicherer Ausgang zur Entriegelung |

### Wichtige Parameter

| Parameter | Projektwert | Bedeutung |
|---|---|---|
| `unlockTime` | `T#5s` | Zeit bis zur möglichen Entriegelung nach Abschalten |
| `FDB_TIME` (Zuhaltung) | `T#10s` | Rückführüberwachungszeit der Zuhaltung |
| `FDB_TIME` (Schütze) | `T#10s` | Rückführüberwachungszeit der Schütze |
| F-Überwachungszeit | `150 ms` | Überwachung der PROFIsafe-Peripherie |

**Besonderheit der Türsensorik:** Die im Bericht gezeigten F-DI-Kanäle sind für die Positionsschalter auf **1oo1-Auswertung** parametriert. Die Diskrepanzüberwachung der beiden Türsignale erfolgt **im Safety-Baustein `SFDOOR`** und nicht durch eine 1oo2-Zusammenfassung im F-DI-Modul.

## Funktionsablauf

1. **Schutztür schließen:** Beide Positionsschalter müssen den erwarteten geschlossenen Zustand melden.
2. **Schutztür verriegeln:** Die Zuhaltung wird mechanisch durch Federkraft hergestellt; ihre Rückmeldung wird geprüft.
3. **Start freigeben:** Nur bei geschlossener und verriegelter Tür, fehlerfreien Sicherheitsfunktionen und gültiger Startanforderung können die Schütze eingeschaltet werden.
4. **Maschine stoppen:** Nach dem Stoppbefehl werden die Schütze abgeschaltet und ihr Rückführkreis überwacht.
5. **Nachlaufzeit abwarten:** Die im Projekt eingestellte Zeit `T#5s` muss abgelaufen sein, bevor die Entriegelung freigegeben wird.
6. **Tür entriegeln:** Eine Entriegelungsanforderung steuert den Magneten an; die Rückmeldung wird über `FDBACK` kontrolliert.
7. **Fehler behandeln:** Bei einer erkannten Abweichung wird die Ansteuerung gesperrt bzw. abgeschaltet. Nach Behebung des Fehlers erfolgt eine erforderliche Quittierung; ein erneuter Start muss gesondert angefordert werden.

## Diagnose und empfohlene Tests

Für die Prüfung der Funktionsweise sind insbesondere diese Szenarien relevant:

| Testszenario | Erwartetes Verhalten |
|---|---|
| Tür geöffnet, Start angefordert | Keine Freigabe der gefährlichen Bewegung |
| Tür geschlossen, aber nicht verriegelt | Kein Einschalten der Schütze |
| Stopp mit noch laufender Nachlaufzeit | Entriegelung noch nicht freigegeben |
| Entriegelungsanforderung nach Ablauf der Nachlaufzeit | Zuhaltung wird bei gültigen Voraussetzungen freigegeben |
| Unterschiedliche Türpositionssignale | `SFDOOR` erkennt die relevante Diskrepanz; sichere Reaktion prüfen |
| Fehlerhafter Schütz-Rückführkreis | `FDBACK` erkennt eine unzulässige Abweichung; Wiederanlauf verhindern |
| Fehlerhafte Rückmeldung der Zuhaltung | Fehlerdiagnose und Reaktion auf die Zuhaltung prüfen |
| Passivierte F-Peripherie | Fehlerursache beseitigen und anschließend Wiedereingliederung über `ACK_GL` prüfen |

Diese Tabelle enthält **Prüfziele**, keine bestätigten Testergebnisse. Eine dokumentierte erfolgreiche Hardware-Abnahme oder ein vollständiger Testnachweis ist den bereitgestellten Projektunterlagen nicht zu entnehmen.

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
