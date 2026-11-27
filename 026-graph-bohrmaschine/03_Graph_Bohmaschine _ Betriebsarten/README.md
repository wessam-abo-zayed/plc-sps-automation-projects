# 🚀 Bohrmaschinensteuerung mit S7-GRAPH – Betriebsarten und WinCC HMI

**Version 03:** `03_Graph_Bohrmaschine_Betriebsarten`  
**Hauptprojekt:** `026-graph-bohrmaschine`  
**TIA-Portal-Projekt:** `A01_03_Graph_Bohmaschine _ Betriebsarten_260903`  
**Schwerpunkt:** Betriebsartenverwaltung, S7-GRAPH-Schnittstelle und PC-basierte Visualisierung

## 📌 Projektübersicht

Diese dritte Projektversion erweitert die **automatisierte Bohrmaschinensteuerung mit Siemens S7-1500** um eine **Betriebsartenverwaltung** und eine **Bedienoberfläche mit WinCC Runtime Advanced**. Die bisherige Ablaufkette mit Werkstückspannung, Bohrmotor, Vorschubbewegung und optionaler Kühlmittelversorgung wird weiterhin mit **S7-GRAPH** gesteuert.

Die wichtigste Erweiterung gegenüber Version 02 ist die Nutzung der **Standard-Schnittstellenparameter des GRAPH-Funktionsbausteins**. Dadurch können Betriebsarten angewählt, Schritte für die Bedienung ausgewählt und Statusinformationen für eine HMI-Anzeige bereitgestellt werden.

Im Projekt sind die Betriebsarten **Automatik (AUTO)**, **TAP**, **TOP** und **Handbetrieb (MAN)** vorgesehen. Die HMI-Startseite stellt dafür die entsprechenden Bedienelemente einschließlich einer Schaltfläche **„Freigabe“** bereit.

![WinCC-Startbild für die Betriebsartenwahl](docs/images/01-wincc-startbild-betriebsarten.png)

> **Projektstand:** Die vorliegenden Bilder und die TIA-Portal-Dokumentation belegen die Projektierung, die GRAPH-Schnittstelle und die HMI-Verbindungsdefinition. Ein erfolgreicher durchgehender Runtime-Test mit realer Bohrmaschine ist damit nicht nachgewiesen.

## 🎯 Projektziele

- Die vorhandene Bohrmaschinen-Schrittkette um **GRAPH-Betriebsarten** erweitern.
- **Automatik-, halbautomatische und manuelle Bedienabläufe** unterscheiden.
- Die **Standard-Schnittstellenparameter** von S7-GRAPH für die Prozessbedienung verwenden.
- GRAPH-Eingangs- und Ausgangsparameter über einen Austausch-Datenbaustein mit der Visualisierung verbinden.
- Einen **PC mit WinCC Runtime Advanced** projektieren und mit der S7-1500 verknüpfen.
- Betriebsart und Schrittinformationen auf dem Bedienbildschirm anzeigen.
- Bereits vorhandene **Interlock- und Supervision-Funktionen** im Ablauf weiterführen.

---

## ⚙️ Hardware und Software

| Komponente | Konfiguration |
|---|---|
| Steuerung | **Siemens SIMATIC S7-1500 – CPU 1516F-3 PN/DP** |
| Engineering | **TIA Portal V17** |
| Ablaufsteuerung | **S7-GRAPH** |
| Zyklischer Programmaufruf | **FUP (OB1)** |
| HMI-System | **SIMATIC PC-Station mit WinCC Runtime Advanced V17** |
| Kommunikation | Projektierte **HMI-Verbindung** über Industrial Ethernet / PROFINET-Schnittstelle |
| PC-Kommunikationsmodul | `IE Allgemein` / `IE CP` |
| Visualisierungsdaten | `VISU_Austausch (DB1000)` |
| Projektarchiv | `.zap17` |

Die Projektierung der PC-Station und des WinCC-Systems ist in den Screenshots dokumentiert. Die vorhandene CPU ist **fehlersicherheitsfähig**, daraus folgt jedoch **nicht**, dass eine sicherheitsgerichtete F-Applikation implementiert oder geprüft wurde.

## 🧱 SPS-Programmstruktur

| Baustein | Name | Aufgabe |
|---|---|---|
| `OB1` | `Main` | Zyklischer Aufruf des GRAPH-Funktionsbausteins und Anbindung der Bedienparameter. |
| `FB1` | `Ablauf_Bohrmaschine` | GRAPH-Ablaufkette mit Schritten, Transitionen, Verriegelungen, Überwachung und Betriebsarten-Schnittstelle. |
| `DB1` | `Ablauf_Bohrmaschine_DB` | Instanzdaten des GRAPH-Bausteins. |
| `DB1000` | `VISU_Austausch` | Bereitstellung von Bedien- und Statussignalen für die Visualisierung. |

**Programmprinzip:** Die GRAPH-Kette liegt im `FB1`. Im `OB1` wird die Schnittstelle mit Signalen aus `VISU_Austausch` verschaltet; Statuswerte werden für die HMI bereitgestellt.

![S7-GRAPH-Ablaufkette mit Betriebsarten-Schnittstelle](docs/images/03-graph-ablaufkette-betriebsarten.png)

## 🔀 S7-GRAPH-Ablaufkette

Die Schrittkette enthält **12 Schritte** mit einem alternativen Pfad für den Kühlmittelbetrieb. Beide Bearbeitungszweige münden vor der gemeinsamen Abschalt- und Entspannphase wieder zusammen.

| Schritt | Bezeichnung | Funktion |
|---|---|---|
| `S1` | Grundstellung | Auf eingelegtes Werkstück und Startfreigabe warten. |
| `S2` | Spannen | Werkstück einspannen und Spanndruck prüfen. |
| `S3` | Bohrmotor_Ein | Bohrmotor einschalten und Laufmeldung auswerten. |
| `S4` | Senken | Bohrvorschub **ohne Kühlmittel** absenken. |
| `S5` | Warten | Bohrposition für die projektierte Wartezeit halten (**5 s**). |
| `S6` | Heben | Bohrvorrichtung wieder anheben. |
| `S7` | Motoren_Aus | Bohrmotor und gegebenenfalls Kühlmittelpumpe abschalten. |
| `S8` | Entspannen | Werkstückspannung lösen und zur Grundstellung zurückkehren. |
| `S9` | Kühlmittel_an | Kühlmittelzweig aktivieren und Freigabebedingungen auswerten. |
| `S10` | Senken_KM | Bohrvorschub **mit Kühlmittel** absenken. |
| `S11` | Warten_KM | Wartephase für den Kühlmittelzweig (**5 s**). |
| `S12` | Heben_KM | Bohrvorrichtung im Kühlmittelzweig anheben. |

**Ablauf:** `S1 → S2 → S3 → (S4 → S5 → S6 | S9 → S10 → S11 → S12) → S7 → S8 → S1`

Die Transitionen berücksichtigen unter anderem Motorzustand, Bohrerendlagen, Spann- und Kühlmitteldruck sowie die Kühlmittelvorwahl. Interlock und Supervision setzen die in Version 02 hinzugefügte Prozessüberwachung fort.

---

## 🎛️ Betriebsarten des GRAPH-Bausteins

Die GRAPH-Standard-Schnittstelle stellt die folgenden Betriebsarten bereit:

| Betriebsart | Eingang | Rückmeldung | Bedeutung |
|---|---|---|---|
| **Automatik** | `SW_AUTO` | `AUTO_ON` | Automatisches Weiterschalten beim Erfüllen der Transitionen. |
| **TAP** | `SW_TAP` | `TAP_ON` | Halbautomatischer Betrieb: Weiterschalten mit Transitionsbedingung und zusätzlicher Bedienfreigabe. |
| **TOP** | `SW_TOP` | `TOP_ON` | Halbautomatischer Betrieb: Manuelles Weiterschalten, wobei die Transition beim Schaltvorgang ignoriert wird. |
| **MAN** | `SW_MAN` | `MAN_ON` | Handbetrieb mit gezielter Anwahl/Aktivierung bzw. Deaktivierung von Schritten. |

**Wichtig:** `TOP` darf nicht als sicherheitsgerichtete Überbrückung verstanden werden. Für einen Maschinenbetrieb sind separat geprüfte Freigaben und Schutzfunktionen erforderlich.

### Weitere Bedienparameter

| Parameter | Typ | Funktion |
|---|---|---|
| `OFF_SQ` | `BOOL` | GRAPH-Kette ausschalten. |
| `INIT_SQ` | `BOOL` | Kette in den Initialzustand versetzen. |
| `ACK_EF` | `BOOL` | GRAPH-Fehler und Überwachungsstörungen quittieren. |
| `S_PREV` | `BOOL` | Vorherige Schrittnummer für die Auswahl anzeigen. |
| `S_NEXT` | `BOOL` | Nächste Schrittnummer für die Auswahl anzeigen. |
| `S_SEL` | `INT` | Auswahl einer Schrittnummer. |
| `S_ON` | `BOOL` | Ausgewählten Schritt aktivieren. |
| `S_OFF` | `BOOL` | Ausgewählten Schritt deaktivieren. |
| `T_PUSH` | `BOOL` | Schaltfreigabe beim halbautomatischen Betrieb auslösen. |

Das TIA-Portal-Projekt führt diese Schnittstellenparameter im `FB1` und verschaltet sie im `OB1` mit dem Austausch-Datenbaustein.

![Auswahl der Standard-Schnittstellenparameter in TIA Portal](docs/images/02-graph-einstellungen-standard-schnittstelle.png)

![GRAPH-Parameter und Freigabe der HMI-Sichtbarkeit](docs/images/07-graph-parameter-hmi-zugriff.png)

## 📊 Rückmeldungen und Diagnose

| Ausgang | Datentyp | Bedeutung |
|---|---|---|
| `S_NO` | `INT` | Ausgewählte/angezeigte Schrittnummer. |
| `S_MORE` | `BOOL` | Weitere Schritte können für die Auswahl angezeigt werden. |
| `S_ACTIVE` | `BOOL` | Angezeigter Schritt ist aktiv. |
| `ERR_FLT` | `BOOL` | Sammelfehler aus Interlock oder Supervision. |
| `AUTO_ON` | `BOOL` | Betriebsart Automatik aktiv. |
| `TAP_ON` | `BOOL` | Betriebsart TAP aktiv. |
| `TOP_ON` | `BOOL` | Betriebsart TOP aktiv. |
| `MAN_ON` | `BOOL` | Betriebsart Handbetrieb aktiv. |

Das Programm behält die Eingänge `INIT_SQ` und `ACK_EF` für Initialisierung und Fehlerquittierung sowie die Diagnose über `ERR_FLT` bei. In `OB1` ist die Fehleranzeige auf `%A0.7` projektiert.

### GRAPH-Projekteinstellungen

Aus dem Screenshot zur GRAPH-Konfiguration:

| Einstellung | Wert |
|---|---:|
| Aktivierungszeit des Schritts ohne Störungen (`U`) | `1000 ms` |
| Schrittaktivierungszeit (`T`) | `1000 ms` |
| Maximale Schrittaktivierungszeit (`T_MAX`) | `10000 ms` |
| Warnungszeit (`T_WARN`) | `7000 ms` |
| Schnittstellenparameter | **Standard** |
| Quittierpflicht bei Supervisionsfehlern | **Aktiviert** |
| ENO automatisch setzen | **Aktiviert** |
| Kette vor Laden des DB ausschalten | **Aktiviert** |

Die globalen GRAPH-Zeitvorgaben sind von den **schrittbezogenen Prozesszeiten** und deren Supervision-Bedingungen zu unterscheiden.

---

## 🖥️ Visualisierung mit WinCC Runtime Advanced

In TIA Portal wurde eine **SIMATIC PC-Station** projektiert und eine **WinCC Runtime Advanced V17**-Applikation hinzugefügt. Das HMI-Startbild zeigt die Betriebsarten und ein Bedienelement zur Freigabe.

| HMI-Element | Zweck |
|---|---|
| `Automatik` | Auswahl des Automatikbetriebs. |
| `TAP` | Auswahl des halbautomatischen Betriebs mit Transitionsprüfung. |
| `Freigabe` | Bedienfreigabe zum Weiterschalten; GRAPH-seitig ist hierfür `T_PUSH` vorgesehen. |
| `TOP` | Auswahl des halbautomatischen Betriebs ohne Transitionsprüfung beim Weiterschalten. |
| `MAN` | Auswahl des Handbetriebs. |
| Anzeigefelder | Platz für die Darstellung von Bedien- und Betriebszuständen. |

**Abgrenzung:** Das Startbild belegt die projektierten Bedienelemente. Ob sämtliche HMI-Ereignisse/Tags bereits vollständig verdrahtet sind und online korrekt schalten, ist anhand der Bilder allein nicht überprüfbar.

![WinCC Runtime Advanced für die SIMATIC PC-Station auswählen](docs/images/04-wincc-runtime-advanced-konfiguration.png)

### PC-Netzwerkkonfiguration

| Merkmal | Dokumentierter Wert |
|---|---|
| PC-Station | `PC-System_1` |
| HMI Runtime | `HMI_RT_1` |
| Kommunikationsschnittstelle | `IE Allgemein` |
| IPv4-Adresse des projektierten PC-Adapters | `172.16.0.241` |
| Subnetzmaske | `255.255.255.0` |
| Verbindungsbezeichnung | `HMI_Verbindung_1` |
| Partner | S7-1500 `Bohrmaschine_GRAPH` |

Die Screenshots zeigen zunächst die Schnittstellenkonfiguration und anschließend die angelegte Verbindung. **Eine sichtbare Verbindungslinie in der Netzsicht ist kein Nachweis eines erfolgreichen Online-Datenaustauschs.**

![PC-Station mit Ethernet-Adapter und IPv4-Parametern](docs/images/05-pc-station-ethernet-ip-adresse.png)

![Konfiguration der HMI-Verbindung zwischen S7-1500 und PC-Station](docs/images/06-hmi-verbindung-s7-1500.png)

## 🔄 Signalfluss zwischen HMI und SPS

```text
WinCC Runtime Advanced (HMI_RT_1)
             |
             | Betriebsartenwahl, Freigabe,
             | Schrittbedienung
             v
VISU_Austausch (DB1000)
             |
             | SW_AUTO / SW_TAP / SW_TOP / SW_MAN
             | T_PUSH / S_SEL / S_ON / S_OFF / ACK_EF
             v
OB1  -->  Ablauf_Bohrmaschine (FB1 / S7-GRAPH)
                         |
                         | S_NO / S_ACTIVE / ERR_FLT
                         | AUTO_ON / TAP_ON / TOP_ON / MAN_ON
                         v
                 VISU_Austausch (DB1000)
                         |
                         v
               WinCC-Betriebsanzeige
```

Die Darstellung zeigt das **projektierte logische Schnittstellenkonzept**. Der konkrete Online-Test der Signalübertragung ist separat durchzuführen.

## 🧪 Prüfung und Inbetriebnahme

Für eine nachvollziehbare Inbetriebnahme sollten insbesondere diese Punkte geprüft und dokumentiert werden:

1. **Projekt übersetzen** und Hardware-/Software-Diagnosemeldungen auswerten.
2. **Erreichbarkeit der PC-Station und SPS** im vorgesehenen Netzwerk prüfen.
3. **HMI-Verbindung** prüfen und die in `VISU_Austausch` verschalteten Variablen online beobachten.
4. Zwischen **AUTO, TAP, TOP und MAN** wechseln und die Rückmeldungen `*_ON` kontrollieren.
5. In **TAP** die zusätzliche Freigabe über `T_PUSH` und die Transitionsbedingung überprüfen.
6. In **MAN** die Schrittauswahl und die Signale `S_SEL`, `S_ON`, `S_OFF` unter geeigneten Testbedingungen überprüfen.
7. Die Ablaufpfade **mit und ohne Kühlmittel**, Endlagen sowie die Wartezeit testen.
8. **Interlock-/Supervision-Fehler** gezielt in einer sicheren Testumgebung simulieren und `ERR_FLT`/`ACK_EF` überprüfen.

**Teststatus:** Die Unterlagen enthalten Projektierungs- und Programmbilder, aber keinen vollständigen protokollierten End-to-End-Test mit realem Antrieb.

## 🆚 Entwicklung von Version 01 bis 03

| Version | Schwerpunkt | Ergänzung |
|---|---|---|
| [01 – FUP / GRAPH](../01_Graph_Bohrmaschine_FUP_graph/README.md) | Grundablauf der Bohrmaschine | Grundstellung, Spannen, Bohren, Kühlmitteloption, Rückhub. |
| [02 – Interlock / Supervision](../02_Graph_Bohrmaschine_MIT_Interlock_Supervision/README.md) | Ablaufüberwachung | Schrittverriegelung, Fehlerüberwachung und Quittierung. |
| **03 – Betriebsarten / HMI** | Bedienung und Visualisierung | Betriebsarten-Schnittstelle, `VISU_Austausch`, WinCC Runtime Advanced und HMI-Verbindung. |

---

## 👨‍💻 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

## 📬 Kontakt

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

*Hinweis: Dieses Repository beschreibt ein Lern- und Demonstrationsprojekt. GRAPH-Interlocks und Prozessüberwachungen sind kein Ersatz für eine separat ausgelegte und validierte Maschinensicherheitsfunktion.*
