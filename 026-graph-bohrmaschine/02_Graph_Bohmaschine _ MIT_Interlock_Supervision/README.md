# 🚀 Bohrmaschinensteuerung mit S7-GRAPH – Interlock und Supervision

**Version 02 · `02_Graph_Bohrmaschine_MIT_Interlock_Supervision`**  
**Hauptprojekt:** `026-graph-bohrmaschine`  
**TIA-Portal-Projekt:** `A01_Graph_Bohrmaschine_MIT_Interlock_Supervision_260903`

## 📌 Projektübersicht

Diese zweite Projektversion erweitert eine **automatisierte Bohrmaschinensteuerung** um die Überwachungsfunktionen **Interlock** (Schrittverriegelung) und **Supervision** (Schrittüberwachung) in **Siemens S7-GRAPH**. Die Umsetzung erfolgt in **TIA Portal V17** für eine **SIMATIC S7-1500, CPU 1516F-3 PN/DP**.

Die Ablaufsteuerung umfasst das Einspannen des Werkstücks, das Starten des Bohrmotors, das Absenken und Anheben des Bohrers und das anschließende Lösen des Werkstücks. Der **optionale Kühlmittelbetrieb** ist als eigener Zweig der GRAPH-Schrittkette modelliert.

Im Unterschied zur Grundversion stehen hier besonders im Vordergrund:

- **Interlock-Bedingungen** zur Freigabe bzw. Verriegelung von Schrittaktionen.
- **Supervision-Bedingungen** zur Kontrolle von Zuständen und maximaler Schrittzeit.
- **Quittierung** erkannter Überwachungsfehler über `ACK_EF`.
- **Sammelfehleranzeige** über `ERR_FLT` am SPS-Ausgang `%A0.7`.
- Erweiterte Ablaufkette mit separaten Schritten für das Bohren **mit und ohne Kühlmittel**.

> **Einordnung:** Interlock und Supervision sind hier Funktionen der Ablauf- und Prozessüberwachung. Sie ersetzen keine sicherheitsgerichteten Schutzfunktionen, etwa einen normgerecht ausgelegten Not-Halt oder sichere Antriebsabschaltung.

---

## 🎯 Projektziele

- Maschinenabläufe in **S7-GRAPH-Schritte und Transitionen** zerlegen.
- Motor-, Spann- und Endlagenrückmeldungen in Übergangsbedingungen einbeziehen.
- Aktionen über **Interlock** nur bei zulässigen Prozessbedingungen ausführen.
- Über eine **Supervision** fehlerhafte Zustände und Zeitüberschreitungen erkennen.
- Erkannte Fehler sammeln, anzeigen und quittierbar machen.
- Einen Kühlmittelzweig mit eigenen Senk-, Warte- und Hebeschritten abbilden.
- Die Bedienbarkeit und Diagnosefähigkeit gegenüber Version 01 erweitern.

## ⚙️ Hardware und Software

| Komponente | Projektkonfiguration |
|---|---|
| SPS | Siemens SIMATIC **S7-1500 – CPU 1516F-3 PN/DP** |
| Engineering | **TIA Portal V17** |
| Ablaufprogramm | **S7-GRAPH** (`FB1`) |
| Zyklischer Aufruf | **FUP** (`OB1`) |
| Instanzspeicher | **DB1** |
| Prozesskomponenten | Bohrmotor, Werkstückspannung, Vorschub, Kühlmittelpumpe, Positions- und Druckrückmeldungen |
| Projektarchiv | `.zap17` |

Die Hardwarekonfiguration und das Anwenderprogramm sind im bereitgestellten Projektarchiv enthalten. Ein erfolgreicher Maschinenbetrieb ist durch die Dokumentation allein nicht nachgewiesen.

## 🧱 SPS-Programmstruktur

| Baustein | Name | Aufgabe |
|---|---|---|
| `OB1` | `Main` | Zyklischer Aufruf des GRAPH-Ablaufbausteins in FUP. |
| `FB1` | `Ablauf_Bohrmaschine` | Schrittkette, Transitionen, Interlock, Supervision und Aktionssteuerung. |
| `DB1` | `Ablauf_Bohrmaschine_DB` | Instanzdaten des GRAPH-Funktionsbausteins. |

### Bausteinschnittstelle

| Signal | Richtung | Datentyp | Beschreibung |
|---|---|---|---|
| `INT_SQ` | Eingang | `BOOL` | Ablaufkette in den Initialzustand zurücksetzen. |
| `ACK_EF` | Eingang | `BOOL` | Fehler und Störungen der GRAPH-Kette quittieren. |
| `ERR_FLT` | Ausgang | `BOOL` | Sammelfehler für Interlock-/Supervision-Fehler. |

In `OB1` sind diese Signale folgendermaßen verdrahtet:

| PLC-Adresse | Variable | Zuordnung |
|---|---|---|
| `%E1.0` | `Reset_Schrittkette` | `FB1.INT_SQ` |
| `%E1.1` | `ACK_Fehler` | `FB1.ACK_EF` |
| `%A0.7` | `Fehleranzeige` | `FB1.ERR_FLT` |

![Aufruf des GRAPH-Bausteins in OB1 mit Reset, Quittierung und Fehleranzeige](docs/images/03-ob1-graph-aufruf.png)

![GRAPH-Funktionsbaustein mit seiner Schnittstelle und Schrittaktionen](docs/images/02-fb-schnittstelle-und-aktionen.png)

## 🔄 Funktionsablauf der Bohrmaschine

Die Schrittkette besitzt die Schrittnummern `S1` bis `S12`. **S1–S8** bilden den Grundablauf; **S9–S12** bilden den separaten Kühlmittelzweig.

| Schritt | Bezeichnung | Funktion |
|---|---|---|
| `S1` | Grundstellung | Auf eingelegtes Werkstück und Startsignal warten. |
| `S2` | Spannen | Werkstück einspannen; Rückmeldung des Spanndrucks abwarten. |
| `S3` | Bohrmotor_Ein | Bohrmotor einschalten; Rückmeldung der Motordrehzahl abwarten. |
| `S4` | Senken | Vorschub **ohne Kühlmittel** bis zur unteren Endlage. |
| `S5` | Warten | **5 s** in der unteren Position warten (ohne Kühlmittel). |
| `S6` | Heben | Bohrer **ohne Kühlmittel** bis zur oberen Endlage anheben. |
| `S7` | Motoren_Aus | Bohrmotor und Kühlmittelpumpe abschalten. |
| `S8` | Entspannen | Werkstück lösen; Rückkehr zu `S1`. |
| `S9` | Kühlmittel_an | Kühlmittelpumpe zuschalten und Kühlmitteldruck prüfen. |
| `S10` | Senken_KM | Vorschub **mit Kühlmittel** bis zur unteren Endlage. |
| `S11` | Warten_KM | **5 s** in der unteren Position warten (mit Kühlmittel). |
| `S12` | Heben_KM | Bohrer **mit Kühlmittel** bis zur oberen Endlage anheben. |

### Ablaufübersicht

```text
S1 Grundstellung
      |
S2 Spannen --[Spanndruck OK]-->
      |
S3 Bohrmotor_Ein
      |
      +-- ohne Kühlmittel --> S4 Senken --> S5 Warten (5 s) --> S6 Heben --+
      |                                                                    |
      +-- mit Kühlmittel --> S9 Kühlmittel_an --> S10 Senken_KM             |
                                                     |                     |
                                                S11 Warten_KM (5 s)        |
                                                     |                     |
                                                S12 Heben_KM -------------+
                                                                          |
                                                                   S7 Motoren_Aus
                                                                          |
                                                                   S8 Entspannen
                                                                          |
                                                                    S1 Grundstellung
```

![Gesamte S7-GRAPH-Ablaufkette mit Alternativverzweigung](docs/images/04-s7-graph-ablaufkette.png)

## 🔒 Interlock – Schrittverriegelung

Ein **Interlock** ist eine Bedingung für die Ausführung der zugehörigen Schrittaktionen. In der Projektdokumentation sind beispielsweise Interlock-Verknüpfungen für die Vorschub- und Rückhubschritte vorhanden.

| Beispiel | Dokumentierte Überwachung |
|---|---|
| `S3 – Bohrmotor_Ein` | Verknüpfung mit einem internen Zustand der Motoransteuerung. |
| `S4 – Senken` | Bohrmotor-Rückmeldung und Vorschubzustand bei der Freigabe der Senkaktion. |
| `S6 – Heben` | Zustände der Motoransteuerung sowie Rückmeldung der oberen Endlage. |
| `S9 – Kühlmittel_an` | Interlock-Bedingung für die Kühlmittelpumpenaktion. |
| `S10 – Senken_KM` | Motor-, Kühlmittel- und Vorschubzustände im Kühlmittelzweig. |
| `S12 – Heben_KM` | Motor-, Kühlmitteldruck- und Endlagenbedingungen beim Rückhub. |

Die Aktionslisten zeigen unter anderem **Setz- (`S`), Rücksetz- (`R`) und nicht speichernde Aktionen (`N`)** sowie ereignisbezogene Aktionen `V0` und `V1`. Diese sind unmittelbar im GRAPH-Editor nachvollziehbar.

![Interlock-Bedingungen und Supervision im Vorschubschritt](docs/images/06-interlock-und-supervision-vorschub.png)

## ⏱️ Supervision – Schrittüberwachung

**Supervision** erkennt in dieser Projektversion unter anderem eine unzulässig lange Schrittdauer und den Verlust relevanter Freigabebedingungen.

### Zeitüberwachung

In mehreren Schritten ist ein Zeitvergleich mit **`T#30s`** in einer Supervision-Bedingung dokumentiert, darunter:

| Schritt | Überwachter Vorgang | Dokumentierter Grenzwert |
|---|---|---|
| `S2` | Werkstück spannen | `T#30s` |
| `S3` | Bohrmotor starten | `T#30s` |
| `S4` | Vorschub senken | `T#30s` |
| `S6` | Vorschub heben | `T#30s` |
| `S9` | Kühlmittel zuschalten | `T#30s` |
| `S10` | Vorschub mit Kühlmittel senken | `T#30s` |
| `S12` | Vorschub mit Kühlmittel heben | `T#30s` |

Einige Supervision-Verknüpfungen berücksichtigen zusätzlich **`Spanndruck_OK`**. Die Grenzzeit wird über einen Vergleich der Schrittzeit mit `T#30s` umgesetzt; eine verletzte Überwachungsbedingung kann als GRAPH-Fehler wirksam werden.

Die reguläre Verweilzeit in **`S5`** und **`S11`** beträgt separat **`T#5s`** und dient dem Ablauf des Bohrvorgangs, **nicht** als 30-Sekunden-Fehlergrenze.

![Supervision von Spannvorgang und Bohrmotor](docs/images/05-supervision-spannen-bohrmotor.png)

![Supervision und Aktionen im Kühlmittelzweig](docs/images/07-kuehlmittelzweig-supervision.png)

## 🚨 Fehlerquittierung und Diagnose

Im GRAPH-Funktionsbaustein sind zwei Funktionen für die Fehlerbehandlung nachweisbar:

1. **`ACK_EF`** – Quittierung erfasster Fehler und Störungen über `%E1.1` (`ACK_Fehler`).
2. **`ERR_FLT`** – Ausgabe eines Sammelfehlers an `%A0.7` (`Fehleranzeige`).

In den GRAPH-Bausteineinstellungen ist die Option **„Quittierpflicht bei Supervisionsfehlern“ aktiviert**. Damit ist die Quittierung ein bewusster Teil des vorgesehenen Fehlerbehandlungskonzepts. Eine erfolgreiche Quittierungs- oder Wiederanlaufprüfung im Online-Betrieb ist in den beigefügten Unterlagen allerdings nicht dokumentiert.

![GRAPH-Einstellungen mit aktivierter Quittierpflicht](docs/images/01-graph-bausteineinstellungen.png)

## 🔌 Relevante PLC-Signale

### Eingänge

| Adresse | Signal | Bedeutung |
|---|---|---|
| `%E0.0` | `Bohrmotor_läuft` | Rückmeldung der Motorbewegung. |
| `%E0.1` | `Bohrmotor_steht` | Rückmeldung des Motorstillstands. |
| `%E0.2` | `Bohrer_unten` | Untere Endlage des Bohrers. |
| `%E0.3` | `Bohrer_oben` | Obere Endlage des Bohrers. |
| `%E0.4` | `Spanndruck_OK` | Werkstück ist mit Solldruck eingespannt. |
| `%E0.5` | `Vorwahl_Kühlmittel` | Aktiviert den optionalen Kühlmittelzweig. |
| `%E0.6` | `Kühldruck_OK` | Rückmeldung des Kühlmitteldrucks. |
| `%E0.7` | `Starttaster` | Startanforderung durch den Bediener. |
| `%E1.0` | `Reset_Schrittkette` | GRAPH-Kette initialisieren. |
| `%E1.1` | `ACK_Fehler` | Interlock-/Supervision-Fehler quittieren. |

### Ausgänge

| Adresse | Signal | Bedeutung |
|---|---|---|
| `%A0.0` | `Bohrmotor_Ein` | Bohrmotor ansteuern. |
| `%A0.1` | `Kühlmittelpumpe_Ein` | Kühlmittelpumpe ansteuern. |
| `%A0.2` | `Bohrer_Senken` | Vorschub nach unten. |
| `%A0.3` | `Bohrer_heben` | Vorschub nach oben. |
| `%A0.4` | `Werkstück spannen` | Werkstückspannung betätigen. |
| `%A0.7` | `Fehleranzeige` | Sammelanzeige `ERR_FLT`. |

Die Ein-/Ausgangsadressen stammen aus den GRAPH-Diagrammen und dem dokumentierten `OB1`-Aufruf. Die Bezeichner können in TIA Portal abweichend groß-/kleingeschrieben sein.

## 🔁 Erweiterungen gegenüber Version 01

| Thema | Version 01 – FUP / GRAPH | Version 02 – Interlock / Supervision |
|---|---|---|
| Hauptfokus | Grundablauf und Schrittsteuerung | Ablaufüberwachung und Fehlerbehandlung |
| Kühlmittelzweig | Optionale Zuschaltung | Separate Schritte `S9–S12` |
| Zeitsteuerung | Bohr-Wartezeit `T#5s` | Wartezeit `T#5s` und Supervision `T#30s` |
| Schrittfreigaben | Übergangsbedingungen | Zusätzliche GRAPH-Interlock-Bedingungen |
| Fehlerbehandlung | Kein eigenständiger GRAPH-Sammelfehler dokumentiert | `ACK_EF` und `ERR_FLT` |
| Diagnose | Zustands-/Schrittbeobachtung | Überwachung von Schrittdauer und Freigabebedingungen |

## 🧪 Hinweise zur Prüfung

Für die Online-Inbetriebnahme und Funktionsprüfung sind besonders relevant:

1. Einmaliger Start aus der Grundstellung mit korrekt quittierten bzw. zurückgesetzten Fehlern.
2. Spannvorgang und Motorstart nur bei den vorgesehenen Rückmeldungen.
3. Vollständiger Zyklus **ohne Kühlmittel** (`S4–S6`).
4. Vollständiger Zyklus **mit Kühlmittel** (`S9–S12`).
5. Zeitablauf von `T#5s` in den Warte-Schritten.
6. Verhalten bei fehlender Endlagen- oder Druckrückmeldung und Überschreitung von `T#30s`.
7. Verhalten einer gesperrten Schrittaktion bei verletzter Interlock-Bedingung.
8. Fehleranzeige an `%A0.7`, Quittierung über `%E1.1` und kontrollierter Wiederanlauf.

**Prüfstatus:** Die Unterlagen zeigen Projektierung und Programmlogik. Ein vollständig bestandener Online-Test und die reale Maschineninbetriebnahme sind damit nicht belegt. Fehlerbehandlung und Schutzmaßnahmen müssen vor einem Einsatz an einer realen Maschine unabhängig validiert werden.

## 📷 Projektbilder

| Abbildung | Inhalt |
|---|---|
| [GRAPH-Bausteineinstellungen](docs/images/01-graph-bausteineinstellungen.png) | Optionen und Quittierpflicht. |
| [FB1-Schnittstelle](docs/images/02-fb-schnittstelle-und-aktionen.png) | Bausteinsignale und Rücksetzaktionen. |
| [OB1-Aufruf](docs/images/03-ob1-graph-aufruf.png) | Reset, Quittierung und Fehlerausgang. |
| [Ablaufkette](docs/images/04-s7-graph-ablaufkette.png) | Gesamtübersicht der Schritte und Verzweigungen. |
| [Zeitüberwachung](docs/images/05-supervision-spannen-bohrmotor.png) | Supervision für Spannen und Motorstart. |
| [Vorschubüberwachung](docs/images/06-interlock-und-supervision-vorschub.png) | Interlock und Überwachung beim Senken. |
| [Kühlmittelzweig](docs/images/07-kuehlmittelzweig-supervision.png) | Aktionen und Supervision bei Kühlmittelbetrieb. |
| [Rückhub mit Kühlmittel](docs/images/08-kuehlmittelzweig-rueckhub.png) | Freigaben für den Rückhub. |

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
