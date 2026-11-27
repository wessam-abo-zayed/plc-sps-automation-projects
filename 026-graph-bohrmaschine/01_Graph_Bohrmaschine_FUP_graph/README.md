# 🚀 Bohrmaschinensteuerung mit FUP und S7-GRAPH – Siemens S7-1500

**Version 01 · `01_Graph_Bohrmaschine_FUP_graph`**  
**Hauptprojekt:** `026-graph-bohrmaschine`

## 📌 Projektübersicht

Dieses Projekt zeigt die Umsetzung einer **automatisierten Bohrmaschinensteuerung** mit einer **Siemens SIMATIC S7-1500 (CPU 1516F-3 PN/DP)** in **TIA Portal V17**. Der Bohrvorgang wird als schrittweise Ablaufsteuerung beschrieben und anhand zweier Programmieransätze dokumentiert:

- **FUP (Funktionsplan):** Ablauf mit Schrittmerkern, Setz-/Rücksetzgliedern, logischen Verknüpfungen und einem IEC-Zeitglied.
- **S7-GRAPH:** Grafische Schrittkette mit Schritten, Transitionen und einer Alternativverzweigung für die Kühlmittelversorgung.

Die Bohrmaschine spannt ein eingelegtes Werkstück, startet den Bohrmotor, schaltet bei Bedarf die Kühlmittelpumpe zu, fährt den Bohrer nach unten und anschließend wieder nach oben. Danach werden Motor und Pumpe ausgeschaltet und das Werkstück entspannt.

> **Versionsumfang:** Diese erste Version konzentriert sich auf den Grundablauf in FUP und GRAPH. Erweiterte Betriebsarten, Handbedienung, Interlock-/Supervision-Funktionen und ein eigenes Meldesystem werden in den weiteren Projektversionen separat behandelt. Für diese Version ist keine sicherheitsgerichtete Maschinenfreigabe nachgewiesen.

---

## 🎯 Projektziele

- Automatischen Bohrzyklus in überschaubare Schritte zerlegen.
- Signale von Endschaltern, Drucksensorik und Motor-Rückmeldungen verarbeiten.
- **Optionale Kühlmittelzuschaltung** abhängig von der Vorwahl realisieren.
- Schrittwechsel ausschließlich anhand definierter Übergangsbedingungen auslösen.
- Den Bohrvorgang mit einer **Wartezeit von 5 Sekunden** in der unteren Position abbilden.
- Die gleiche Aufgabenstellung strukturiert in **FUP und S7-GRAPH** dokumentieren.
- Einen Rücksetzpfad zur Grundstellung über `Reset_Schrittkette` vorsehen.

## ⚙️ Hardware und Software

| Komponente | Projektkonfiguration |
|---|---|
| SPS | Siemens **SIMATIC S7-1500 – CPU 1516F-3 PN/DP** |
| CPU-Firmware laut FUP-Dokumentation | V2.9 |
| Engineering | **TIA Portal V17** (Projektarchiv `.zap17`) |
| SPS-Programmiersprachen | FUP und S7-GRAPH |
| Digital-Eingänge | DI 32×24 VDC HF |
| Digital-Ausgänge | DQ 32×24 VDC / 0,5 A ST |
| Weitere projektierte Baugruppen | AI 8×U/I/RTD/TC ST; AQ 4×U/I ST |
| Prozesskomponenten | Bohrmotor, Spannvorrichtung, Vorschub, Kühlmittelpumpe, Endschalter und Rückmeldungen |

Die Baugruppenbezeichnungen stammen aus der TIA-Portal-FUP-Projektdokumentation. Die Dokumente belegen die Projektierung, jedoch **keine erfolgreiche reale Inbetriebnahme**.

## 🏗️ Aufbau der Bohrmaschine

![Anlagenschema mit Bohrmotor, Vorschub und Spannvorrichtung](docs/images/05-anlagen-schema.png)

Die Anlage umfasst einen Bohrmotor, eine Werkstückspannvorrichtung, einen vertikalen Vorschub mit oberen und unteren Endschaltern sowie eine optional zuschaltbare Kühlmittelpumpe. Die erforderlichen Rückmeldungen dienen als Übergangsbedingungen der Ablaufkette.

### Grundstellung

- Bohrmotor und Kühlmittelpumpe stehen.
- Der Bohrer befindet sich in seiner **oberen Endlage**.
- Die Werkstückspannung ist gelöst.
- Der Bediener kann ein Werkstück einlegen und anschließend den Starttaster betätigen.

## 🧭 Ablaufplan und Funktionsbeschreibung

![Ablaufplan der Bohrmaschinensteuerung mit optionaler Kühlmittelzuschaltung](docs/images/01-ablaufplan-bohrmaschine.png)

Die dargestellte Ablaufstruktur umfasst **neun Schrittkennungen**. `S9` bildet den optionalen Zweig für die Kühlmittelversorgung; die übrigen Schritte beschreiben den regulären Bohrzyklus.

| Schritt | Bezeichnung | Funktion / Übergangsbedingung |
|---|---|---|
| `S1` | Grundstellung | Auf eingelegtes Werkstück und Starttaster warten; Grundstellung prüfen. |
| `S2` | Spannen | Spannvorrichtung aktivieren; auf `Spanndruck_OK` warten. |
| `S3` | Bohrmotor_Ein | Bohrmotor einschalten; auf Rückmeldung `Bohrmotor_läuft` warten. |
| `S9` | Kühlmittel_Ein | **Optionaler Zweig:** Bei Kühlmittelvorwahl Pumpe einschalten; auf `Kühldruck_OK` warten. |
| `S4` | Senken | Bohrer absenken, bis `Bohrer_unten` erreicht ist. |
| `S5` | Warten | **5 Sekunden** in der unteren Endlage warten. |
| `S6` | Heben | Bohrer anheben, bis `Bohrer_oben` erreicht ist. |
| `S7` | Motoren_Aus | Bohrmotor und Kühlmittelpumpe abschalten; Stillstand und Druckabbau berücksichtigen. |
| `S8` | Entspannen | Werkstückspannung lösen und zur Grundstellung zurückkehren. |

**Ablauf in Kurzform:**

```text
Grundstellung → Spannen → Bohrmotor einschalten
                             ├── ohne Kühlmittel ──────┐
                             └── mit Kühlmittel → Pumpe EIN
                                                      ↓
                  Senken → 5 s warten → Heben
                            ↓
                Motoren AUS → Entspannen
                            ↓
                       Grundstellung
```

## 🧱 SPS-Programmstruktur

### FUP-Variante

| Baustein | Name | Aufgabe |
|---|---|---|
| `OB1` | `Main` | Zyklischer Aufruf des Ablaufbausteins. |
| `FB1` | `Ablaufkette_Bohrmaschine` | Schrittmerker, Übergänge, Ausgänge und Zeitfunktion in FUP. |
| `DB1` | `Ablaufkette_Bohrmaschine_DB` | Instanzdaten von `FB1` mit Schrittzuständen und Timer. |

`OB1` ruft `FB1` mit `DB1` auf. Der Eingang `INT_SQ` wird durch die PLC-Variable **`Reset_Schrittkette` (`%E1.0`)** angesteuert. Im FUP-Funktionsbaustein werden die Zustände `S1_Grundstellung` bis `S9_Kühlmitte_Ein` als statische BOOL-Schrittmerker geführt.

Die FUP-Realisierung verwendet unter anderem:

- **SR-Glieder** zur Speicherung und Rücksetzung der Schrittzustände.
- **UND-/ODER-Verknüpfungen** für die Übergangsbedingungen.
- `Kettenstartimpuls` und `Sperre_KSI` zur einmaligen Initialisierung des Starts.
- `IEC_Timer_S5_Warten` als **TON-Zeitglied** mit `PT = T#5s`.
- Setz-/Rücksetzoperationen für die Motor- und Pumpenausgänge.

![Auszug aus dem FUP-Programm mit Schrittsteuerung und Kühlmittelverzweigung](docs/images/02-fup-schrittschaltung.png)

![Auszug aus dem FUP-Programm mit TON-Zeitglied und Rückhub](docs/images/03-fup-timer-und-rueckhub.png)

### S7-GRAPH-Variante

Die GRAPH-Dokumentation zeigt die Ablaufkette mit den Schritten **`S1` bis `S9`** und den dazugehörigen Transitionen. Nach dem Einschalten des Bohrmotors wird zwischen dem direkten Vorschub und dem Zweig **Kühlmittel einschalten** unterschieden. Danach wird der Ablauf wieder zusammengeführt.

![Dokumentierte S7-GRAPH-Schrittkette](docs/images/04-s7-graph-ablaufkette.png)

In der GRAPH-Variante sind Schrittaktionen und Transitionen explizit strukturiert. Die eigentliche **Interlock-/Supervision-Erweiterung** gehört zum nachfolgenden Versionsordner und wird hier nicht als fertig implementierte Funktion behauptet.

## 🔌 Signalübersicht

Die folgenden Adressen und symbolischen Variablennamen sind der bereitgestellten PLC-Variablentabelle entnommen.

### Eingänge

| Adresse | PLC-Variable | Funktion |
|---|---|---|
| `%E0.0` | `Bohrmotor_läuft` | Rückmeldung: Bohrmotor läuft mit Solldrehzahl. |
| `%E0.1` | `Bohrmotor_steht` | Rückmeldung: Bohrmotor steht. |
| `%E0.2` | `Bohrer_unten` | Untere Endlage erreicht. |
| `%E0.3` | `Bohrer_oben` | Obere Endlage erreicht. |
| `%E0.4` | `Spanndruck_OK` | Erforderlicher Werkstückspanndruck erreicht. |
| `%E0.5` | `Vorwahl_Kühlmittel` | Kühlmittelvorwahl durch den Bediener. |
| `%E0.6` | `Kühldruck_OK` | Kühlmitteldruck erreicht. |
| `%E0.7` | `Starttaster` | Startsignal für den Bohrzyklus. |
| `%E1.0` | `Reset_Schrittkette` | Rücksetzen der Ablaufkette auf den Startschritt. |

### Ausgänge

| Adresse | PLC-Variable | Funktion |
|---|---|---|
| `%A0.0` | `Bohrmotor_Ein` | Bohrmotor einschalten. |
| `%A0.1` | `Kühlmittelpumpe_Ein` | Kühlmittelpumpe einschalten. |
| `%A0.2` | `Bohrer_Senken` | Vorschub nach unten. |
| `%A0.3` | `Bohrer_heben` | Vorschub nach oben. |
| `%A0.4` | `Werkstück spannen` | Werkstückspannvorrichtung betätigen. |

Alle genannten Prozessvariablen sind vom Datentyp `BOOL`. Die vollständige ursprüngliche Variablentabelle steht unter [`docs/documentation/variablen-bohrmaschine.xlsx`](docs/documentation/variablen-bohrmaschine.xlsx) bereit.

## ⏱️ Zeitverhalten und Unterschied zur Aufgabenstellung

In den bereitgestellten Dokumenten gibt es einen **abweichenden Zeitwert**:

| Quelle | Wartezeit |
|---|---|
| Ursprüngliche Aufgabenstellung `aufgabenstellung-bohrmaschine.pdf`, Seite 5 | **0,5 s** |
| Übergebener Ablaufplan `01-ablaufplan-bohrmaschine.png` | **5 s** |
| Dokumentierte FUP-Implementierung (`TON`, `T#5s`) | **5 s** |
| GRAPH-Dokumentation (`S5: Warten`) | **5 s** |

Diese README beschreibt die **vorliegende Implementierungsvariante mit 5 s** und ändert die ursprüngliche Aufgabenstellung nicht rückwirkend. Für einen Einsatz nach der ursprünglichen Vorgabe müsste die Wartezeit gesondert auf `T#500ms` angepasst und geprüft werden.

## 🧪 Inbetriebnahme und Testhinweise

Für eine fachliche Überprüfung sind insbesondere folgende Fälle relevant:

1. Start nur aus definierter Grundstellung; keine ungewollte Wiederholung durch gehaltenen Taster.
2. Werkstückspannung bis zur erforderlichen Druckrückmeldung.
3. Start des Vorschubs erst nach Motor-Rückmeldung und gegebenenfalls ausreichendem Kühlmitteldruck.
4. Vergleich der Abläufe **mit und ohne Kühlmittelvorwahl**.
5. Einhaltung der `T#5s` im Schritt `S5_Warten`.
6. Rückhub bis zum Signal `Bohrer_oben`.
7. Abschalten von Motor und Pumpe sowie Lösen der Werkstückspannung.
8. Rücksetzverhalten über `%E1.0` und korrekte Initialisierung der Schrittkette.

**Hinweis:** Die beigefügten Unterlagen belegen die Programmstruktur und Projektierung. Ein vollständig bestandener Online-Test auf einer realen Bohrmaschine ist nicht dokumentiert. Sicherheitsfunktionen (z. B. Not-Halt, Schutztürüberwachung, sicherer Stopp) sind nicht Bestandteil der hier nachgewiesenen Steuerung und müssen bei einer echten Maschine unabhängig sicherheitsgerichtet ausgelegt werden.

---

## 👨‍💻 Autor

**Wessam Abo Zayed**  
*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

## 📬 Kontakt

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://www.github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |
