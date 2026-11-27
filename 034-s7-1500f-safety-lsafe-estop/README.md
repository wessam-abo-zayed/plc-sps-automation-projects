# 034 – S7-1500F Safety: LSafe_EStop und PROFIsafe-Adressierung

## Projektübersicht

Dieses Lern- und Dokumentationsprojekt zeigt die Projektierung grundlegender Sicherheitsfunktionen mit einer **SIMATIC S7-1500F (CPU 1516F-3 PN/DP)** in **TIA Portal V17 / STEP 7 Safety**. Im Mittelpunkt stehen die Konfiguration fehlersicherer Ein- und Ausgänge, die PROFIsafe-Adressierung und die Umsetzung einer Not-Halt-Funktion mit dem Siemens-Bibliotheksbaustein **`LSafe_EStop`**.

Dabei werden Start, Stopp und Quittierung, die Ansteuerung eines Schützes sowie die Überwachung seiner Rückmeldung betrachtet. Das vorhandene Projekt enthält außerdem einen weiteren Übungsbaustein (`01_Sicherheitesfunktionen`) mit den STEP-7-Safety-Anweisungen `ESTOP1` und `FDBACK`.

> **Wichtig:** Dies ist ein Schulungs- und Portfolio-Projekt. Die dokumentierte Offline-Konsistenz des Sicherheitsprogramms ist **kein** Nachweis einer sicherheitstechnischen Abnahme oder einer validierten Sicherheitsfunktion an einer realen Maschine.

## Verwendete Hard- und Software

| Komponente | Ausführung |
| --- | --- |
| Engineering | Siemens TIA Portal V17, STEP 7 Professional / STEP 7 Safety V17 Update 6 |
| F-CPU | SIMATIC S7-1500, **CPU 1516F-3 PN/DP** |
| CPU-Artikelnummer | `6ES7 516-3FN01-0AB0` |
| CPU-Firmware | V2.9 |
| Fehlersichere Eingänge | **F-DI 16x24V DC**, `6ES7 526-1BH00-0AB0` |
| Fehlersichere Ausgänge | **F-DQ 8x24V DC/2A PPM**, `6ES7 526-2BF00-0AB0` |
| Zusätzlich projektierte Baugruppen | DI 32x24VDC HF, DQ 32x24VDC/0.5A HF, AI 8xU/I/RTD/TC ST, AQ 4xU/I ST |
| Programmiersprache | FUP (F-FBs), weitere Organisationsbausteine in KOP/SCL |
| Ursprünglicher TIA-Projektname | `A02_Safety_LSafe_EStop` |

## Hardware-Konfiguration und E/A-Adressen

![Hardware-Konfiguration der S7-1500F mit F-DI/F-DQ und Not-Halt-Adressen](docs/images/01_s7_1500f_hardware_fdi_adressen.png)

Die F-DI liegt auf **Steckplatz 6**, die F-DQ auf **Steckplatz 7**. Die folgende Zuordnung ist im Projekt bzw. im zugehörigen Screenshot dokumentiert:

| Signal | Adresse | Bedeutung |
| --- | --- | --- |
| `EF_NotHaalt1_1_2` | `%E20.0` | Not-Halt 1, erster Kanal |
| `EF_NotHalt1_2_2` | `%E21.0` | Not-Halt 1, zweiter Kanal |
| `EF_NotHaalt2_1_2` | `%E20.1` | Not-Halt 2, erster Kanal |
| `EF_NotHalt2_2_2` | `%E21.1` | Not-Halt 2, zweiter Kanal |
| `AF_Schütz2` | `%A29.1` | Fehlersicherer Ausgang für Schütz 2 |
| `A_WertstatusKanal1` | `%E29.1` | Wertstatus des F-DQ-Kanals 1 |

Die zweikanalige Auswertung ist in der F-DI-Hardwareparametrierung als **`1oo2 (2v2), äquivalent`** ausgeführt. Für die Kanalpaare sind im Sicherheitsausdruck **5 ms Diskrepanzzeit** und **3,2 ms Eingangsverzögerung** dokumentiert. Diese Werte sind projektspezifische Einstellungen, keine allgemeine Empfehlung für reale Not-Halt-Geräte.

## PROFIsafe-Konfiguration

| Parameter | Projektwert |
| --- | --- |
| F-Fähigkeit der CPU | Aktiviert |
| Zentrale F-Quelladresse | `1` |
| F-Zieladresse der F-DI | `65534` |
| F-Zieladresse der F-DQ | `65533` |
| F-Überwachungszeit der F-Peripherie | `150 ms` |
| PROFIsafe-Modus der F-Peripherie | V2-mode (Expanded Protocol) |

**Hinweis:** Die hier aufgeführten F-Zieladressen gehören zur **zentralen F-Peripherie**. Im Projektbericht ist weder eine sicherheitsgerichtete CPU-CPU-Kommunikation noch eine Flexible-F-Link-Kommunikation konfiguriert. Die PROFIsafe-Parameter allein belegen also kein zusätzlich aufgebautes externes Safety-Netzwerk.

## Sicherheitsprogramm und Bausteinstruktur

| Baustein | Funktion |
| --- | --- |
| `FOB_RTG1 [OB123]` | Fehlersicherer Weckalarm-Organisationsbaustein |
| `Main_Safety_RTG1 [FB1]` | Hauptbaustein des Sicherheitsprogramms |
| `Main_Safety_RTG1_DB [DB1]` | Instanz-DB des Haupt-Safety-Bausteins |
| `01_Sicherheitesfunktionen [FB2]` | Weitere Übungsfunktionen mit `ESTOP1` und `FDBACK` |
| `01_Sicherheitesfunktionen_DB [DB2]` | Instanz-DB des vorherigen Übungsbausteins |
| `02_LSafeEStop [FB3]` | Projektbaustein zum Aufruf von `LSafe_EStop` |
| `LSafe_EStop [FB30]` | Siemens-LSafe-Bibliotheksbaustein für Not-Halt und Aktorüberwachung |
| `RTG1SysInfo [DB30000]` | Diagnoseinformationen der F-Ablaufgruppe |

Die **F-Ablaufgruppe `ALG1`** ist wie folgt eingestellt:

- Weckalarm-OB: `FOB_RTG1 [OB123]`
- Aufrufzyklus: **100 ms** (`100000 µs`)
- Priorität: **12**
- Warngrenze für die Zykluszeit: **110 ms**
- Maximal zulässige Zykluszeit: **120 ms**

Diese Werte beschreiben die konfigurierte F-Ablaufgruppe. Die tatsächliche Reaktionszeit einer Sicherheitsfunktion muss separat ermittelt und geprüft werden.

## Funktionsweise von `LSafe_EStop`

Der im Projekt verwendete Baustein `LSafe_EStop [FB30]` aus der Siemens-LSafe-Bibliothek (Version 1.0) kombiniert eine Not-Halt-Funktion mit Start-/Stopp-Steuerung und einer Rückführkreisüberwachung. Intern werden dafür unter anderem die Anweisungen **`ESTOP1`** und **`FDBACK`** verwendet.

Im Projektbaustein `02_LSafeEStop [FB3]` ist folgende Verbindung umgesetzt:

| Bausteineingang | Zugeordnetes Signal | Adresse / Wert |
| --- | --- | --- |
| `acknowledge` | `E_Quit` | `%E0.7` |
| `start` | `E_Starttaster` | `%E0.4` |
| `stop` | `E_Stoptaster` | `%E1.0` |
| `feedback1` | `E_Feedback1` | `%E1.1` |
| `feedback2` | `E_Feedback1` | `%E1.1` |
| `eStop` | `EF_NotHaalt2_1_2` | `%E20.1` |
| `actuatorVS` | `A_WertstatusKanal1` | `%E29.1` |
| `feedbackTime` | – | `T#10s` |
| **`actuator` (Ausgang)** | `AF_Schütz2` | **`%A29.1`** |

Weitere Ausgänge des Bausteins sind `eStopReleased` (Not-Halt entriegelt und quittiert), `acknowledgeReqestedEStop` (Quittierung erforderlich) und `errorFeedback` (Rückmeldefehler). Im gezeigten Aufruf werden diese drei Ausgänge auf die lokale temporäre Variable `T_Info` geführt; sie sind nicht als separate, dauerhaft verfügbare Diagnoseausgänge verdrahtet.

### Beispielhafter Betriebsablauf gemäß Bibliotheksdokumentation

1. **Freigabe:** Es liegen keine erkannten Fehler vor und der Not-Halt-Taster ist entriegelt. Nach der erforderlichen Quittierung kann ein Start erfolgen.
2. **Start:** Eine Startanforderung schaltet den Aktorausgang bei erfüllten Freigabebedingungen ein.
3. **Normaler Stopp:** Die Stoppanforderung schaltet den Aktorausgang aus.
4. **Not-Halt:** Beim Betätigen des Not-Halt-Tasters wird die Freigabe aufgehoben und der Aktorausgang abgeschaltet.
5. **Wiederanlauf:** Das Entriegeln des Not-Halt-Tasters allein startet den Aktor **nicht** erneut. Zunächst sind Quittierung und anschließend eine neue Startanforderung erforderlich.
6. **Rückmeldefehler:** Wenn die erwartete Rückmeldung eines Schützes nicht eintrifft, meldet die Überwachung einen Fehler; vor einem erneuten Start ist die Ursache zu beheben und die erforderliche Quittierung durchzuführen.

## Prüf- und Verbesserungshinweise

Bei der weiteren Bearbeitung dieses Übungsprojekts sind besonders folgende Punkte zu beachten:

- **Getrennte Rückmeldekontakte:** `feedback1` und `feedback2` sind im Projekt beide mit **`%E1.1`** verbunden. Das sind **keine zwei unabhängig ausgewerteten Schützrückmeldungen**. Bei zwei realen Schützen sind die Rückmeldekreise und die beabsichtigte Überwachungsarchitektur entsprechend der Risikobeurteilung umzusetzen.
- **Rückmeldezeit:** Im Aufruf ist `T#10s` eingestellt. Dieser Wert muss für die tatsächlich verwendeten Aktoren und die geforderte Reaktionszeit technisch begründet werden; er darf nicht ungeprüft übernommen werden.
- **Diskrepanzzeit:** Die projektierten **5 ms** sind anhand des realen Not-Halt-Tasters, der Verdrahtung und der F-DI-Parametrierung auf Eignung zu überprüfen.
- **Signale und Diagnose:** Die Belegung der Hilfsvariable `T_Info` an mehreren Ausgängen ersetzt keine eindeutige Diagnoseauswertung für eine reale Anlage.
- **Zugriffsschutz:** Laut Sicherheitsausdruck ist das Offline-Sicherheitsprogramm **nicht passwortgeschützt**; die F-CPU hat Vollzugriff inklusive Failsafe. Für einen produktiven Einsatz ist das Schutzkonzept zu prüfen.
- **Validierung:** Sicherheitsfunktion, Verdrahtung, Fehlerreaktionen, Wiederanlaufverhalten sowie die erforderliche SIL-/PL-Bewertung müssen vor realem Einsatz durch qualifiziertes Fachpersonal geprüft und dokumentiert werden.

## Status des Projekts

Im Sicherheitsausdruck vom **11.09.2026** wird das **Offline-Sicherheitsprogramm als konsistent** ausgewiesen.

| Prüfmerkmal | Dokumentierter Wert |
| --- | --- |
| Übersetzung | 11.09.2026, 15:08:56 (UTC+2) |
| F-Gesamtsignatur | `8EF64FA9` |
| F-SW-Gesamtsignatur | `EA48952E` |
| F-HW-Gesamtsignatur | `A4ADBA7B` |
| Status | Offline konsistent; kein Passwort vergeben |

**Nicht dokumentiert** sind eine abgeschlossene Hardware-Inbetriebnahme, eine vollständige Sicherheitsvalidierung oder ein Testprotokoll an einer realen Anlage. Aus der Konsistenzprüfung darf keine Betriebsfreigabe abgeleitet werden.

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

**Autor:** Wessam Abo Zayed  
**Bereich:** Automatisierungstechnik · SPS-Programmierung · Funktionale Sicherheit  
**Projektart:** Schulungsprojekt / SPS-Portfolio
