# 038 – S7-1500F: Rückführkreisüberwachung von Schützen mit STEP 7 Safety

## Projektübersicht

Dieses TIA-Portal-Projekt behandelt die **sicherheitsgerichtete Ansteuerung und Überwachung von Schützen** für zwei getrennte Maschinenteile (**A und B**). Im Mittelpunkt stehen die Rückführkreisüberwachung (Feedback Monitoring), die Verarbeitung von **globalen und lokalen Not-Halt-Signalen** sowie der Datenaustausch zwischen Standard- und Sicherheitsprogramm.

Die Schütze werden über fehlersichere Ausgänge angesteuert. Ihre Rückmeldekontakte werden eingelesen und durch die Sicherheitslogik mit dem angeforderten Schaltzustand verglichen. So sollen Fehler wie nicht abfallende Schütze oder ausbleibende Rückmeldungen erkannt und ein erneutes Einschalten bei anstehendem Fehler verhindert werden.

**Schwerpunkte:** SIMATIC S7-1500F · STEP 7 Safety · FUP · PROFIsafe · ET 200SP · Not-Halt · `ESTOP1` · `LSafe_EStop` · `FDBACK` · `ACK_GL` · Schütz-Rückführkreis

## Aufgabenstellung und Sicherheitskonzept

Das Projekt unterscheidet drei Not-Halt-Befehlsgeräte:

- **Globaler Not-Halt:** wirkt auf die Ausgänge beider Maschinenteile A und B.
- **Lokaler Not-Halt A:** wirkt auf den Maschinenteil A.
- **Lokaler Not-Halt B:** wirkt auf den Maschinenteil B.

Jeder Maschinenteil verfügt über eine eigene Start-/Stopp-Verarbeitung und einen überwachten Schütz-Ausgang. Der globale Not-Halt wird im Sicherheitsprogramm mit `ESTOP1` ausgewertet; für die lokalen Not-Halt-Funktionen und die Rückführkreisüberwachung wird je eine Instanz des Bausteins `LSafe_EStop` verwendet. Dieser nutzt intern unter anderem die Sicherheitsanweisungen `ESTOP1` und `FDBACK`.

Im zugrunde liegenden Siemens-Anwendungsbeispiel werden die Öffner-Hilfskontakte zweier Schütze pro Maschinenteil in Reihe geschaltet und gemeinsam zurückgelesen. Das vorliegende Projekt bildet diese Art der gemeinsamen Rückmeldung mit `fdbackA` bzw. `fdBackB` ab.

## Verwendete Software und Hardware

| Komponente | Konfiguration im Projekt |
|---|---|
| Engineering | TIA Portal / STEP 7 Professional V17 Update 6 |
| Sicherheitsprogrammierung | STEP 7 Safety V17 Update 6 |
| Fehlersichere CPU | SIMATIC S7-1500, **CPU 1516F-3 PN/DP** |
| CPU-Artikelnummer | `6ES7 516-3FN00-0AB0` |
| CPU-Firmware | V1.7 (gemäß Projektausdruck) |
| Dezentrale Peripherie | ET 200SP über PROFINET/PROFIsafe |
| Fehlersichere Eingänge | `F-DI 8x24VDC HF`, `6ES7 136-6BA00-0CA0` |
| Fehlersichere Ausgänge | `F-DQ 4x24VDC/2A PM HF`, `6ES7 136-6DB00-0CA0` |
| Programmiersprache | FUP (Funktionsplan), zusätzlich systemgenerierte Bausteine |
| PROFINET X1 der CPU | `172.16.0.1/24` |

Die Angaben beschreiben die **Projektierung** und belegen für sich genommen keinen vollständig geprüften Hardwareaufbau.

## E/A-Zuordnung

Die folgenden Adressen und Variablennamen stammen aus den PLC-Variablentabellen des Projekts.

| Variable | Adresse | Funktion |
|---|---|---|
| `startButtonA` | `%E0.0` | Startanforderung Maschinenteil A |
| `stopButtonA` | `%E0.1` | Stoppanforderung Maschinenteil A |
| `startButtonB` | `%E0.2` | Startanforderung Maschinenteil B |
| `StopButtonB` | `%E0.3` | Stoppanforderung Maschinenteil B |
| `fdbackA` | `%E0.4` | Rückmeldesignal der Schütze A |
| `fdBackB` | `%E0.5` | Rückmeldesignal der Schütze B |
| `ackButton` | `%E0.7` | Quittierung |
| `GlobalEstop` | `%E1.0` | Globaler Not-Halt (F-Eingang) |
| `LokalEstopA` | `%E1.1` | Lokaler Not-Halt A (F-Eingang) |
| `LokalEstopB` | `%E1.2` | Lokaler Not-Halt B (F-Eingang) |
| `Schuetz_A` | `%A7.0` | Fehlersicherer Ausgang für Schütze A |
| `Schuetz_B` | `%A7.1` | Fehlersicherer Ausgang für Schütze B |
| `Schuetz_A_VS` | `%E7.0` | Wertstatus des F-Ausgangs A |
| `Schuetz_B_VS` | `%E7.1` | Wertstatus des F-Ausgangs B |

Die Not-Halt-Eingänge werden über die F-DI-Kanalpaare **0/4**, **1/5** und **2/6** mit äquivalenter `1oo2 (2v2)`-Auswertung verarbeitet. Die dargestellten `%E1.x`-Adressen sind die im Projekt verwendeten verarbeiteten Eingangssignale.

## Programmstruktur

```text
PLC_1 – CPU 1516F-3 PN/DP
├── Standard-Anwenderprogramm
│   ├── OB1 [OB1]
│   ├── FB_StartStop [FB3]
│   ├── IDB_StartStopA [DB6]
│   ├── IDB_StartStopB [DB2]
│   ├── DataToSafety [DB1]
│   └── DataFromSafety [DB5]
└── Sicherheitsprogramm / F-Ablaufgruppe ALG1
    ├── FOB_1 [OB123]
    ├── MainSafety [FB2]
    ├── InstMainSafety [DB4]
    ├── LSafe_EStop [FB30] – je eine Instanz für A und B
    └── STEP 7 Safety-Systembausteine
```

**Standardprogramm:** `OB1` ruft `FB_StartStop` für A und B separat auf. Der Baustein verarbeitet die positive Startflanke und setzt die Startanforderung bei Stopp oder einem gemeldeten Fehler zurück.

**Schnittstelle Standard → Safety:** `DataToSafety.startSignal_A` und `DataToSafety.startSignal_B` stellen die Startanforderungen zur Verfügung.

**Schnittstelle Safety → Standard:** `DataFromSafety.fault_A` und `DataFromSafety.fault_B` melden sicherheitsrelevante Fehlerzustände zurück.

**Sicherheitsprogramm:** `MainSafety [FB2]` enthält die globale `ESTOP1`-Instanz, zwei Instanzen von `LSafe_EStop`, die Fehlerauswertung für A und B, die Verknüpfung mit der globalen Not-Halt-Freigabe und `ACK_GL` zur Wiedereingliederung passivierter F-Peripherie.

## Funktionsprinzip der Rückführkreisüberwachung

1. Eine Startanforderung wird vom Standardprogramm bereitgestellt.
2. Die lokale Not-Halt-Funktion und die Rückmeldung der Schütze werden durch `LSafe_EStop` ausgewertet.
3. Das Sicherheitsprogramm verknüpft die jeweilige Aktorfreigabe zusätzlich mit der Freigabe des globalen Not-Halts.
4. Bei einem Schaltbefehl muss sich die Rückmeldung innerhalb der parametrierten Rückführzeit ändern. Die Überwachung soll Fehler beim Anziehen und Abfallen der Schütze erkennen.
5. Bei einer erkannten Störung wird die betroffene Freigabe zurückgenommen; die Störungsinformation wird an `DataFromSafety` übergeben. Nach Fehlerbehebung ist eine geeignete Quittierung erforderlich.

Im Projekt wird für die `LSafe_EStop`-Instanzen die Rückführzeit **`T#5s`** verwendet. Dieser Wert muss für die tatsächlich eingesetzten Schütze und die geforderte Sicherheitsfunktion überprüft werden.

## Relevante Safety-Parameter

| Einstellung | Projektwert |
|---|---|
| F-Ablaufgruppe | `ALG1` |
| F-Organisationsbaustein | `FOB_1 [OB123]` |
| F-OB-Zykluszeit | `100000 µs` (100 ms) |
| Warnschwelle F-Ablaufgruppe | `110000 µs` |
| Maximale Zykluszeit F-Ablaufgruppe | `120000 µs` |
| F-Überwachungszeit F-Peripherie | `150 ms` |
| F-DI-Kanalpaare 0/4, 1/5, 2/6 | `1oo2`, äquivalent |
| F-DI-Diskrepanzzeit | `5 ms` |
| F-DI-Eingangsverzögerung | `3,2 ms` |
| Aktive F-DQ-Kanäle | 0 und 1 |
| F-DQ-Rücklesezeit Dunkeltest | `1,0 ms` |
| F-DQ-Rücklesezeit Einschalttest | `2,0 ms` |
| Rückführzeit der LSafe-EStop-Instanzen | `T#5s` |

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

**Projektart:** SPS-/Safety-Programmierung und technische Dokumentation · **Projektstand:** 14.09.2026
