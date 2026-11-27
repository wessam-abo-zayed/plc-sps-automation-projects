# 🚀 S7-GRAPH – Interlock und Supervision (Siemens S7-1500)

## 📌 Projektübersicht

Dieses Projekt demonstriert die **Überwachung einer Ablaufkette mit S7-GRAPH** in **TIA Portal V17**. Eine Siemens **S7-1500 (CPU 1516F-3 PN/DP)** führt eine Schrittkette aus, in der **Interlock-Bedingungen (Schrittfreigaben)** und **Supervision-Bedingungen (Schrittüberwachung)** untersucht werden.

Neben den normalen Schritt- und Transitionsbedingungen werden Störungen erkannt, quittiert und über einen Sammelfehler ausgegeben. Die Dokumentation zeigt außerdem, wie Interlock- und Supervision-Ereignisse mit GRAPH-Aktionen und einem zeitabhängigen Überwachungskriterium kombiniert werden.

> **Projektbezeichnung in TIA Portal:** `06-Demo_Interlock_Supervision_260902`  
> **Ziel:** Demonstration von S7-GRAPH-Fehlerüberwachung und Fehlerbehandlung, nicht die Implementierung einer zertifizierten Sicherheitsfunktion.

---

## 🎯 Projektziele

- Aufbau und Analyse einer **sechsstufigen GRAPH-Ablaufkette**
- Auswertung von **Interlock**-Bedingungen zur Freigabe von Schrittaktionen
- Überwachung von Schritten mit **Supervision** und zeitabhängigen Bedingungen
- Fehleranzeige über einen **Sammelfehlerausgang**
- Fehlerquittierung und Rücksetzen der Schrittkette über SPS-Eingänge
- Untersuchung der GRAPH-Aktionskennungen bei Interlock-Ereignissen
- Diagnose der Ablaufkette und ihrer Statusinformationen im TIA Portal

## ⚙️ Hardware und Software

| Komponente | Beschreibung |
|---|---|
| SPS | Siemens SIMATIC S7-1500, **CPU 1516F-3 PN/DP** |
| Engineering | **TIA Portal V17** |
| Programmiersprachen | **FUP** (`OB1`) und **S7-GRAPH** (`FB1`) |
| GRAPH-Bausteinversion | **V6.0** (laut Projektdokumentation) |
| GRAPH-Datenhaltung | Instanzdatenbaustein **DB1** |
| Ein-/Ausgänge | Digitale SPS-Signale (siehe Signalübersicht) |

Die F-CPU wird in diesem Projekt für ein **normales GRAPH-Demonstrationsprogramm** verwendet. Daraus lässt sich **keine funktionale Sicherheitszertifizierung** oder ein getesteter sicherheitsgerichteter Abschaltpfad ableiten.

---

## 🧱 SPS-Programmstruktur

| Baustein | Typ / Sprache | Aufgabe |
|---|---|---|
| `Main [OB1]` | OB / FUP | Zyklischer Programmablauf und Aufruf des GRAPH-Funktionsbausteins |
| `Demo_Interlock_Supervision [FB1]` | FB / GRAPH | Schrittfolge, Transitionen, Interlock, Supervision und GRAPH-Aktionen |
| `Demo_Interlock_Supervision_DB [DB1]` | Instanz-DB | Interne GRAPH-Zustände und Daten des FB1 |

In `OB1` sind die externen Eingänge **`INIT_SQ`** und **`ACK_EF`** mit dem GRAPH-Baustein verbunden. Der Ausgang **`ERR_FLT`** wird auf die Fehleranzeige übertragen.

![FB1-Aufruf im OB1](docs/images/03-ob1-graph-aufruf.png)

## 📊 Signalübersicht

Die folgenden Adressen und Bezeichnungen stammen aus dem dokumentierten Projekt.

| Adresse / Symbol | Datentyp | Funktion |
|---|---|---|
| `%E0.7` – `Reset_Schrittkette` | BOOL | Initialisierung bzw. Rücksetzen der GRAPH-Kette über `INIT_SQ` |
| `%E1.3` – `ACK_Fehler` | BOOL | Fehlerquittierung über `ACK_EF` |
| `%E1.0` – `Weiterschalten` | BOOL | Transitionsbedingung für das Weiterschalten der Schritte |
| `%E1.1` – `Interlockbedingung` | BOOL | Eingang für die Interlock-Auswertung |
| `%E1.2` – `Supervisionbedingung` | BOOL | Eingang für die Supervision-Auswertung |
| `%A0.7` – `Fehleranzeige` | BOOL | Sammelfehlerausgabe über `ERR_FLT` |

**Wichtige FB-Schnittstellensignale:**

| Signal | Richtung | Beschreibung |
|---|---|---|
| `INIT_SQ` | Eingang | GRAPH-Schrittkette in den Initialzustand versetzen |
| `ACK_EF` | Eingang | Fehler und Störungen quittieren |
| `ERR_FLT` | Ausgang | Sammelfehler für Interlock- oder Supervision-Ereignisse |

![Schnittstelle des GRAPH-Funktionsbausteins](docs/images/02-fb-schnittstelle-graph.png)

---

## 🔄 GRAPH-Ablaufkette

Die projektierte Kette besteht aus **sechs Schritten (S1 bis S6)** mit anschließender Rückführung zum Anfang.

| Schritt | Bezeichnung | Dokumentierte Funktion |
|---|---|---|
| `S1` | `Step1` | Initialschritt |
| `S2` | `Interlock` | Prüfung der Interlock-Bedingung `%E1.1` und Ausführung entsprechender Aktionen |
| `S3` | `Step3` | Zwischenschritt in der Ablaufkette |
| `S4` | `Supervision` | Zeitabhängige Schrittüberwachung mit Supervision-Bedingung `%E1.2` |
| `S5` | `Step5` | Kombinierte Fehlerbetrachtung: Supervision-Zustand wird für die Interlock-Auswertung herangezogen |
| `S6` | `Step6` | Rücksetzen bzw. Setzen projektierter Operanden abhängig vom Interlock-Ereignis |

Die Transitionen `T1` bis `T6` verwenden laut Bericht die Bedingung **`%E1.0` (`Weiterschalten`)**. Ein Übergang wird bei erfüllter Transition und unter Berücksichtigung des GRAPH-Betriebszustands ausgewertet.

![GRAPH-Schrittkette mit sechs Schritten](docs/images/04-graph-schrittkette.png)

## 🔒 Interlock – Aktionsfreigabe

Eine **Interlock-Bedingung** dient in GRAPH zur **Freigabe bzw. Sperrung von überwachten Schrittaktionen**. Im Projekt wird sie insbesondere in `S2` über `%E1.1` (`Interlockbedingung`) ausgewertet.

- Ist die projektierte Interlock-Bedingung erfüllt, können die davon abhängigen Aktionen entsprechend ihrer Kennung bearbeitet werden.
- Ist sie nicht erfüllt, greift die Interlock-Sperre; ein entsprechender Fehler- bzw. Diagnosestatus kann entstehen.
- Im Schritt `S2` sind Aktionen für `A_1_0`, `A_1_1` und `A_1_2` mit unterschiedlichen Aktionskennungen dokumentiert.

![Interlock-Bedingung und Aktionen im Schritt S2](docs/images/05-interlock-schritt-s2.png)

**Hinweis:** Die genaue Wirkung einer Aktion hängt von ihrer GRAPH-Kennung (z. B. `N`, `S`, `R` sowie interlockbezogene Varianten) und vom aktuellen Fehlerzustand ab; ein Interlock ist **kein Ersatz für eine hardwarebasierte Sicherheitsverriegelung**.

## ⏱️ Supervision – Schrittüberwachung

Mit **Supervision** kann die Plausibilität eines aktiven Schritts überwacht werden. Im Beispiel ist für die Schritte `S4` und `S5` eine Überwachung mit Zeitvergleich und der Bedingung `%E1.2` (`Supervisionbedingung`) dokumentiert.

Im TIA-Portal-Ausdruck wird eine Zeitgrenze von **`T#30s`** verwendet. Der Supervision-Zustand wird somit im Zusammenhang mit der **Schrittaktivierungsdauer** und einem zusätzlichen Eingangssignal ausgewertet.

In `S5` wird zudem der Status **`Step5.VA`** im Interlock-Ausdruck berücksichtigt. Der Projektkommentar beschreibt, dass **ein Supervisionfehler einen Interlockfehler auslösen kann**.

![Supervision in S4 und S5](docs/images/06-supervision-schritte-s4-s5.png)

In `S6` sind weitere Aktionen auf die Operanden `A_1_2` und `A_1_6` mit Ereigniskennungen wie `L0` und `L1` projektiert.

![Fehlerabhängige Aktionen in S6](docs/images/07-fehleraktionen-schritt-s6.png)

---

## 🛠️ GRAPH-Einstellungen

Der bereitgestellte Screenshot zeigt unter **Einstellungen → PLC-Programmierung → GRAPH** folgende Werte:

| Einstellung | Wert / Status |
|---|---|
| Aktivierungszeit des Schritts (`T`) | `1000 ms` |
| Maximale Schrittaktivierungszeit (`T_MAX`) | `10000 ms` |
| Warnungszeit (`T_WARN`) | `7000 ms` |
| Sprache in Netzwerken | `FUP` |
| Quittierpflicht bei Supervisionsfehlern | **Aktiviert** |
| ENO automatisch setzen | **Aktiviert** |
| Schritte überspringen | Deaktiviert |
| Meldungen aktivieren | Deaktiviert |
| Synchronisation | Vorhergehende Transition erfüllt |

Die Werte `T`, `T_MAX` und `T_WARN` sind die **im Dialog gezeigten GRAPH-Voreinstellungen**. Sie dürfen nicht mit der separat programmierten **`T#30s`-Supervision** gleichgesetzt werden.

![GRAPH-Projekteinstellungen](docs/images/01-graph-projekteinstellungen.png)

## 🧪 Test und Diagnose

Eine sinnvolle Prüfreihenfolge in TIA Portal:

1. Projekt in **TIA Portal V17** öffnen und SPS-Konfiguration sowie Bausteine übersetzen.
2. `OB1` und `FB1` einschließlich Instanz-DB in die passende Testumgebung laden.
3. Mit `%E0.7` den Initialzustand der Schrittkette anfordern.
4. Über `%E1.0` die Transitionen bzw. die Schrittfolge testen.
5. Mit `%E1.1` eine Interlock-Freigabe bzw. -Sperre in `S2` nachstellen.
6. Mit `%E1.2` und der Schrittaktivierungsdauer die Supervision-Bedingungen in `S4` und `S5` überprüfen.
7. `ERR_FLT` bzw. `%A0.7`, die GRAPH-Diagnose und den Quittierzustand beobachten.
8. Mit `%E1.3` die Fehlerquittierung prüfen und das Verhalten der Kette erneut beobachten.

**Prüfstatus:** Die PDF-Dokumentation und die TIA-Portal-Projektdatei liegen vor. Aus ihnen allein ergibt sich **kein Nachweis eines erfolgreich durchgeführten Online- oder Hardwaretests**.

---

## 👨‍💻 Autor

<div align="center">

### **Wessam Abo Zayed**

**Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst**

</div>

## 📬 Kontakt

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

*Technische Basis: TIA-Portal-Projektarchiv, Projektdokumentation (26 Seiten) und die bereitgestellten TIA-Portal-Screenshots. Vor der öffentlichen Veröffentlichung sollten die Nutzungsrechte an den Projektdateien geprüft werden.*
