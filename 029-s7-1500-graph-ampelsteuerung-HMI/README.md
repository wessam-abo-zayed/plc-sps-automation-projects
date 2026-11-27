# 029 – S7-1500 Ampelsteuerung mit S7-GRAPH und WinCC HMI

## Projektübersicht

Dieses SPS-Projekt bildet die **Ablaufsteuerung einer Straßenkreuzung mit Hauptstraße, Seitenstraße und Fußgängerampeln** ab. Die Steuerung wurde im **Siemens TIA Portal V17** mit **S7-GRAPH** projektiert und durch eine Visualisierung in **WinCC Runtime Advanced** ergänzt.

Im Mittelpunkt stehen eine zeitabhängige Ampelschaltfolge, die **bedarfsabhängige Fußgängerfreigabe**, eine Verzweigung innerhalb der GRAPH-Schrittkette und die Beobachtung bzw. Bedienung des Anlagenzustands über ein HMI.

![WinCC-HMI der Ampelanlage](docs/images/hmi-ampel.jpg)

> **Hinweis:** Es handelt sich um ein Lern- und Demonstrationsprojekt, nicht um eine für den öffentlichen Straßenverkehr zugelassene Ampelsteuerung.

## Eingesetzte Technik

| Komponente | Beschreibung |
|---|---|
| Engineering | Siemens TIA Portal V17 |
| SPS | SIMATIC S7-1500, projektiert mit CPU 1516F-3 PN/DP |
| Ablaufprogrammierung | S7-GRAPH; ergänzende Logik in FUP |
| HMI | SIMATIC PC Station mit WinCC Runtime Advanced V17 |
| HMI-Bild | `Ampel`, Auflösung 800 × 600 Pixel |
| Kommunikation | S7-1500-Verbindung über Industrial Ethernet / PROFINET |
| Projektarchiv | `A04_Graph_Ampel_HMI_20260901.zap17` |

Die eingesetzte F-CPU wird hier als SPS-Plattform beschrieben. Aus den vorliegenden Projektunterlagen lässt sich **keine sicherheitsgerichtete Anwendung** oder Safety-Abnahme ableiten.

## Funktionsbeschreibung

Nach dem Einschalten bzw. Starten der Anlage folgt zunächst eine **gelb blinkende Anlaufphase**. Danach wird die Kreuzung auf Rot geschaltet und der reguläre Verkehrszyklus beginnt. Hauptstraße und Seitenstraße erhalten zeitlich getrennte Freigabephasen. Eine Grünanforderung für Fußgänger aktiviert einen alternativen Ablaufzweig.

### GRAPH-Schrittkette

Die dokumentierte Schrittkette besteht aus **11 Schritten (`S1` bis `S11`) und 12 Transitionen (`T1` bis `T12`)**. Die Verzweigung liegt nach Schritt `S3`; nach `S4` bzw. `S11` laufen die Zweige wieder bei `S5` zusammen.

![S7-GRAPH-Schrittkette](docs/images/graph-schrittkette.png)

| GRAPH-Schritt | Phase / Aktion | Zeit |
|---|---|---:|
| `S1` | Anlauf: Gelb blinken | 5 s |
| `S2` | Alle Fahrzeugampeln Rot; Fußgänger Rot | 4 s |
| `S3` | Hauptstraße Rot/Gelb; Seitenstraße und Fußgänger Rot | 2 s |
| `S4` | Hauptstraße Grün **ohne Fußgängeranforderung** | 10 s |
| `S10` | Hauptstraße Grün **mit Fußgänger-Grün** | 6 s |
| `S11` | Hauptstraße bleibt Grün; Fußgänger wieder Rot | 4 s |
| `S5` | Hauptstraße Gelb | 2 s |
| `S6` | Räumphase: alle Fahrzeugampeln Rot | 4 s |
| `S7` | Seitenstraße Rot/Gelb | 2 s |
| `S8` | Seitenstraße Grün | 8 s |
| `S9` | Seitenstraße Gelb | 2 s |

**Verzweigung:** Nach `S3` wird abhängig von `FG_Anforderung` entweder `S4` (keine Anforderung) oder die Folge `S10 → S11` (Anforderung vorhanden) ausgeführt. Beide Wege führen anschließend zu `S5`.

**Zyklus:** Nach `S9` kehrt die Schrittkette zur Rotphase `S2` zurück. Die Anlauf-Blinkphase `S1` wird dabei nicht bei jedem regulären Umlauf wiederholt.

Die Gelb-Blinkfunktion nutzt im dokumentierten Programm unter anderem einen Blinkmerker sowie einen Taktmerker (`Clock_2Hz`). Die konkreten GRAPH-Aktionen und Zeitbedingungen sind in der PDF-Projektdokumentation nachvollziehbar.

## Fußgängeranforderung

- Eine Grünanforderung wird über `FG_Anforderung` erfasst bzw. über das HMI ausgelöst.
- Der GRAPH-Ablauf berücksichtigt die Anforderung bei der Verzweigung nach Schritt `S3`.
- Im Fußgängerzweig `S10` werden die Fußgängerampeln für **6 Sekunden** auf Grün geschaltet, während die Hauptstraße ebenfalls Grün erhält.
- In `S11` werden die Fußgänger wieder auf Rot geschaltet; die Hauptstraße bleibt für weitere **4 Sekunden** Grün.
- Die Anforderung wird im dokumentierten Fußgängerzweig zurückgesetzt.

Damit bleibt die Grünphase der Hauptstraße in beiden Zweigen insgesamt **10 Sekunden** lang.

## Ein- und Ausgangssignale

Die Aufgabe für das physische Ampelmodell nennt die Ausgangsadressen `A124.x`/`A125.x` und die Fußgängertaster `E125.5`/`E125.6`. Die zusätzlich bereitgestellte Excel-Variablentabelle verwendet dagegen die Beispiel- bzw. Projektadressen `%A2.x`/`%A3.x` sowie `%E3.5`/`%E3.6`.

**Wichtig:** Die folgende Gegenüberstellung zeigt die funktional entsprechenden Signale der beiden Unterlagen. Sie belegt **keine automatische Umadressierung** innerhalb des TIA-Projekts. Vor dem Betrieb mit realer Hardware ist die tatsächliche Adresszuordnung zu prüfen.

| Funktion | Ampelmodell / Aufgabenblatt | Excel-Variablentabelle |
|---|---|---|
| Hauptstraße 1 – Grün | `A124.0` | `%A2.0` (`A2.0_HS1_Grün`) |
| Hauptstraße 1 – Gelb | `A124.1` | `%A2.1` (`A2.1_HS1_Gelb`) |
| Hauptstraße 1 – Rot | `A124.2` | `%A2.2` (`A2.2_HS1_ROT`) |
| Seitenstraße – Grün | `A124.3` | `%A2.3` (`A2.3_NS_Grün`) |
| Seitenstraße – Gelb | `A124.4` | `%A2.4` (`A2.4_NS_Gelb`) |
| Seitenstraße – Rot | `A124.5` | `%A2.5` (`A2.5_NS_ROT`) |
| Hauptstraße 2 – Grün | `A124.6` | `%A2.6` (`A2.6_HS2_Grün`) |
| Hauptstraße 2 – Gelb | `A124.7` | `%A2.7` (`A2.7_HS2_Gelb`) |
| Hauptstraße 2 – Rot | `A125.0` | `%A3.0` (`A3.0_HS2_Rot`) |
| Fußgänger rechts – Grün | `A125.1` | `%A3.1` (`A3.1_FG1_Grün`) |
| Fußgänger rechts – Rot | `A125.2` | `%A3.2` (`A3.2_FG1_Rot`) |
| Fußgänger links – Grün | `A125.3` | `%A3.3` (`A3.3_FG2_Grün`) |
| Fußgänger links – Rot | `A125.4` | `%A3.4` (`A3.4_FG2_Rot`) |
| Fußgängertaster 1 | `E125.5` | `%E3.5` (`S_FG1`) |
| Fußgängertaster 2 | `E125.6` | `%E3.6` (`S_FG2`) |

![Belegung des Ampelmodells](docs/images/ampel-io-diagramm.png)

Die Referenz-Variablentabelle enthält außerdem freie Einträge für `%A3.5` bis `%A3.7`.

## SPS-Programmstruktur

- **`Main [OB1]`:** Zyklischer Programmaufruf und Einbindung der Ampelsteuerung.
- **`Ampelsteuerung [FB1]`:** Ablaufsteuerung in S7-GRAPH mit zeitgesteuerten Transitionen, Verzweigung und Schrittaktionen.
- **`Ampelsteuerung_DB`:** Instanzdaten der GRAPH-Steuerung; unter anderem wird `S_NO` für die HMI-GRAPH-Übersicht verwendet.
- **Permanente Anweisungen:** Ausgabe der gelben Blinksignale über Taktmerker und Merkerbits.

Für die Ausgänge kommen sowohl Schrittaktionen als auch nachgeschaltete permanente Anweisungen zum Einsatz. Die konkrete Programmlogik ist im Projektarchiv und in der GRAPH-Dokumentation enthalten.

## WinCC-HMI-Visualisierung

Die HMI-Seite `Ampel` visualisiert eine Straßenkreuzung mit den Ampeln für Hauptstraße, Seitenstraße und beide Fußgängerübergänge. Die Leuchten werden über HMI-Variablen in Abhängigkeit vom jeweiligen Signalzustand farblich dargestellt.

Zusätzlich enthält die Oberfläche:

- eine **GRAPH-Übersicht** zur Anzeige des Ablaufs (Anbindung an `Ampelsteuerung_DB.S_NO`),
- eine Bedienmöglichkeit zum **Starten/Stoppen** über `Ampel_ein_aus`,
- einen Schalter zur **Fußgängeranforderung** über `FG_Anforderung`,
- Zustandsanzeigen für Anlage und Fußgängeranforderung,
- eine Schaltfläche zum **Beenden der WinCC-Runtime**.

In der HMI-Projektdokumentation sind **14 PowerTags** sowie ein Erfassungszyklus von **100 ms** für die aufgelisteten HMI-Variablen dokumentiert. Das Vorhandensein der Visualisierung belegt nicht automatisch einen erfolgreich durchgeführten Online-Funktionstest.

### Kommunikationsparameter der HMI-Konfiguration

| Teilnehmer | Projektierte IPv4-Adresse |
|---|---|
| SIMATIC S7-1500 (`1500_STN`) | `172.16.0.1` |
| SIMATIC PC Station / HMI | `172.16.0.241` |
| Zugangspunkt der HMI-Verbindung | `S7ONLINE` |

Die IP-Adressen und die verwendete PG/PC-Schnittstelle müssen zur jeweiligen Netzwerk- bzw. Simulationsumgebung passen.

---

## Lernziele

- Sequentielle Ablaufsteuerung mit **S7-GRAPH** erstellen und nachvollziehen.
- Zeitabhängige **Schritte und Transitionen** projektieren.
- **Alternativverzweigungen** anhand einer externen Anforderung nutzen.
- Signale mit **FUP** und Merkern ergänzen.
- PLC-Signale und GRAPH-Zustände in **WinCC Runtime Advanced** visualisieren.
- Die SPS-HMI-Kommunikation konfigurieren und diagnostizieren.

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