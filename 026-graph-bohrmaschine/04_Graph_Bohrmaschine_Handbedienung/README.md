# 🚀 Bohrmaschinensteuerung mit S7-GRAPH – Handbedienung und Aktorzuweisung

**Version 04:** `04_Graph_Bohrmaschine_Handbedienung`  
**Hauptprojekt:** `026-graph-bohrmaschine`  
**TIA-Portal-Projekt:** `Graph_Bohrmaschine_Handbedienung_260907`  
**Schwerpunkt:** Manuelle Einzelaktor-Bedienung, Betriebsartenumschaltung, Verriegelung und WinCC HMI

## 📌 Projektübersicht

Die vierte Projektversion erweitert die automatisierte Bohrmaschinensteuerung mit **Siemens S7-1500** um eine **separate Handbedienung der Maschinenaktoren**. Neben den bereits vorhandenen Betriebsarten der S7-GRAPH-Schrittkette können die Spannvorrichtung, der Bohrmotor, die Kühlmittelpumpe und die Bohrvorrichtung über ein eigenes HMI-Bedienfeld angesteuert werden.

Im Mittelpunkt steht die **Trennung der Anforderungssignale**: Die GRAPH-Schrittkette und die manuelle Bedienung erzeugen voneinander getrennte Befehle. Der Funktionsbaustein `Aktorzuweisung (FB85)` entscheidet, welche Befehle in der jeweiligen Betriebsart für die physischen Ausgänge berücksichtigt werden. Für die manuelle Bedienung ist `Handbedienung (FB2)` zuständig.

Die Visualisierung ist für eine **SIMATIC PC-Station mit WinCC Runtime Advanced V17** projektiert. Das Startbild enthält sowohl die GRAPH-Betriebsarten als auch ein separates Feld **„Handbedienung“** mit Schaltflächen für einzelne Aktoren.

![WinCC-Startbild mit Betriebsarten und manuellen Aktorbefehlen](docs/images/01-wincc-startbild-handbedienung.png)

> **Projektstand:** Die mitgelieferte Projektdokumentation beschreibt den programmierten Aufbau und die HMI-Konfiguration. Ein erfolgreicher Online-Test an einer realen Bohrmaschine wird damit nicht nachgewiesen.

## 🎯 Projektziele

- Die bestehende **S7-GRAPH-Schrittkette** um eine **eigenständige Maschinen-Handbedienung** erweitern.
- Die Betriebsarten **AUTO, TAP, TOP und MAN** beibehalten.
- Manuelle Befehle für **Spannen, Entspannen, Bohrmotor EIN/AUS, Kühlmittel EIN/AUS sowie Heben/Senken** bereitstellen.
- Manuelle und aus der Ablaufkette kommende Aktoranforderungen getrennt speichern.
- Die Ausgänge in einem zentralen Baustein betriebsartenabhängig zuweisen.
- Die im FUP dokumentierten Betriebsbedingungen, Endlagensignale und gegenseitigen Verriegelungen berücksichtigen.
- Bedieneingaben und Zustandsinformationen über `VISU_Austausch (DB1000)` mit WinCC austauschen.
- Beim Abschalten der separaten Handbedienung die zugehörigen Anforderungssignale zurücksetzen.

---

## ⚙️ Hardware und Software

| Komponente | Konfiguration |
|---|---|
| Steuerung | **Siemens S7-1500, CPU 1516F-3 PN/DP** (Firmware V2.9) |
| Engineering | **TIA Portal V17** |
| Ablaufprogrammierung | **S7-GRAPH**, ergänzende Logik in **FUP** |
| HMI | **WinCC Runtime Advanced V17**, SIMATIC PC-Station `Mein_PC` |
| Kommunikation | Projektierte HMI-Verbindung über Ethernet / PROFINET-Schnittstelle |
| PLC-IP | `172.16.0.1` (PN/IE X1) |
| HMI-IP | `172.16.0.241` |
| Projektarchiv | `.zap17` |

**Hinweis zur Safety:** Die CPU ist für F-Anwendungen geeignet. Die dargestellten GRAPH-Interlocks und die FUP-Verriegelungen stellen jedoch für sich allein **keinen Nachweis einer sicherheitsgerichteten Maschinenfunktion** dar.

## 🧱 SPS-Programmstruktur

| Baustein | Name | Funktion |
|---|---|---|
| `OB1` | `Main` | Zyklischer Aufruf der Steuerung in drei Netzwerken. |
| `FB1` / `DB1` | `Ablauf_Bohrmaschine` / `Ablauf_Bohrmaschine_DB` | GRAPH-Schrittkette mit Betriebsarten, Transitionen, Interlock und Supervision. |
| `FB2` / `DB2` | `Handbedienung` / `Handbedienung_DB` | Anforderung und Rückmeldung der separaten Handbedienung. |
| `FB85` / `DB85` | `Aktorzuweisung` / `Aktorzuweisung_DB` | Betriebsartenabhängige Aktorzuweisung und Ausgangsverriegelung. |
| `DB60` | `Aktoranforderung` | Getrennte Signalstrukturen `Kette` und `Manuell`. |
| `DB1000` | `VISU_Austausch` | Austausch von Bedienbefehlen und Anzeigen mit WinCC. |

### Aufrufreihenfolge in OB1

1. **Netzwerk 1:** `Ablauf_Bohrmaschine (FB1)` ausführen und GRAPH-Parameter mit dem Visualisierungs-DB verschalten.
2. **Netzwerk 2:** `Handbedienung (FB2)` anhand der Betriebsarten und der HMI-Anforderung aufrufen.
3. **Netzwerk 3:** `Aktorzuweisung (FB85)` aufrufen, um die Aktoranforderungen den Ausgängen zuzuordnen.

![Bausteinaufrufe im Hauptprogramm OB1 – PDF-Seite 13](docs/images/02-ob1-programmstruktur.png)

## 🔀 S7-GRAPH-Ablaufkette

Die GRAPH-Steuerung enthält weiterhin **12 Schritte und 13 Transitionen**. Der Bohrvorgang kann – je nach Kühlmittelvorwahl – mit oder ohne Kühlmittel durchlaufen werden.

| Schritt | Bezeichnung | Prozessfunktion |
|---|---|---|
| `S1` | `Grundstellung` | Werkstückeinlage und Start abwarten. |
| `S2` | `Spannen` | Werkstück einspannen und Spanndruck prüfen. |
| `S3` | `Bohrmotor_Ein` | Bohrmotor einschalten. |
| `S4` | `Senken` | Bohreinrichtung ohne Kühlmittel absenken. |
| `S5` | `Warten` | Bearbeitungsposition für **5 s** halten. |
| `S6` | `Heben` | Bohreinrichtung anheben. |
| `S7` | `Motoren_Aus` | Motor und gegebenenfalls Kühlmittelpumpe abschalten. |
| `S8` | `Entspannen` | Werkstück freigeben. |
| `S9` | `Kühlmittel_an` | Kühlmittelanforderung einschalten und Kühldruck prüfen. |
| `S10` | `Senken_KM` | Bohreinrichtung mit Kühlmittel absenken. |
| `S11` | `Warten_KM` | Bearbeitungsposition für **5 s** halten. |
| `S12` | `Heben_KM` | Bohreinrichtung mit Kühlmittel anheben. |

**Ablauf:** `S1 → S2 → S3 → (S4 → S5 → S6 | S9 → S10 → S11 → S12) → S7 → S8 → S1`

![S7-GRAPH-Schrittkette – PDF-Seite 32](docs/images/03-graph-ablaufkette.png)

## 🎛️ GRAPH-Betriebsarten und separate Handbedienung

Der GRAPH-Baustein stellt weiterhin die folgenden Steuerungsarten bereit:

| GRAPH-Betriebsart | Eingang | Rückmeldung | Verhalten |
|---|---|---|---|
| **AUTO** | `SW_AUTO` | `AUTO_ON` | Automatische Schritte gemäß Transitionen. |
| **TAP** | `SW_TAP` | `TAP_ON` | Halbautomatische Schritte mit Transitionsprüfung und Bedienfreigabe. |
| **TOP** | `SW_TOP` | `TOP_ON` | Halbautomatische Schrittschaltung ohne Transitionsprüfung beim Weiterschalten. |
| **MAN** | `SW_MAN` | `MAN_ON` | Gezielte GRAPH-Schrittbedienung. |

**Wichtig:** Die **GRAPH-Betriebsart `MAN`** und die in Version 04 ergänzte **Maschinen-Handbedienung über `FB2`** sind im Programm getrennte Konzepte. Die Maschinen-Handbedienung erzeugt individuelle Aktorbefehle; der GRAPH-MAN-Modus betrifft die Schrittsteuerung der Ablaufkette.

### Handbedienung (FB2)

| Parameter | Typ | Funktion |
|---|---|---|
| `SW_Hand` | `BOOL` | Separate Handbedienung einschalten. |
| `SW_Kette` | `BOOL` | Handbedienung abschalten bzw. zur Kettenbedienung zurückkehren. |
| `Hand_ON` | `BOOL` | Rückmeldung: Handbedienung aktiv. |

In **Netzwerk 1** ermittelt `FB2` die Freigabe. **Netzwerke 2–9** werten die Bedienbefehle und Bedingungen für die Aktoren aus. **Netzwerk 11** setzt die manuellen Anforderungen zurück, wenn die Handbedienung nicht aktiv ist. Das dazwischenliegende `RET` verhindert im aktiven Handmodus die Ausführung des Rücksetznetzwerks.

![Freigabe und Bedienanforderungen in FB2 – PDF-Seite 61](docs/images/07-handbedienung-fb2-teil1.png)

![Handbedienung für Motor, Kühlmittel und Bohrbewegung – PDF-Seite 62](docs/images/08-handbedienung-fb2-teil2.png)

![Rücksetzen der manuellen Befehle in FB2 – PDF-Seite 63](docs/images/09-handbedienung-fb2-reset.png)

## 🕹️ Manuelle Bedienfunktionen

Die HMI stellt einzelne Befehle zur Verfügung. Im Programm werden die folgenden Funktionen behandelt:

| Bedienung | Anforderung in `VISU_Austausch.Hand.Bedienung` | Projektierte Logik |
|---|---|---|
| Werkstück spannen | `Werkstück_spannen` | Spannvorrichtung anfordern. |
| Werkstück freigeben | `Werkstück_freigeben` | Freigabe mit Prüfung von oberer Endlage und stillstehendem Bohrmotor. |
| Bohrmotor einschalten | `Bohrmotor_Ein` | Einschaltanforderung unter Berücksichtigung des Spanndrucks. |
| Bohrmotor ausschalten | `Bohrmotor_Aus` | Ausschaltanforderung. |
| Kühlmittelpumpe einschalten | `Kühlmittelpumpe_Ein` | Einschaltanforderung bei entsprechender Kühlmittelvorwahl. |
| Kühlmittelpumpe ausschalten | `Kühlmittelpumpe_Aus` | Ausschaltanforderung. |
| Bohrvorrichtung heben | `Bohrvorrichtung_heben` | Berücksichtigung von Endlage, Motor-/Spanndruck-Signalen und Gegenrichtung. |
| Bohrvorrichtung senken | `Bohrvorrichtung_senken` | Berücksichtigung von Endlage, Motor-/Spanndruck-Signalen, Gegenrichtung und Kühlmittelbedingungen. |

Die Tabelle beschreibt **die in den FUP-Netzwerken erkennbaren Bedingungen**, nicht den Nachweis einer vollständigen sicherheitsgerichteten Verriegelung.

## 🔄 Aktorzuweisung (FB85)

`FB85` führt die Anforderungssignale abhängig von der Betriebsart zusammen:

- **Kettenbetrieb:** Befehle aus `Aktoranforderung.Kette` werden in den Betriebsarten AUTO, TAP und TOP berücksichtigt.
- **Handbedienung:** Befehle aus `Aktoranforderung.Manuell` werden bei aktiver Handbedienung verarbeitet.
- **Ausgangsbildung:** Für Motor, Pumpe und Spannvorrichtung kommen **SR-Speicher** zum Einsatz; Heben und Senken werden mit weiteren Bedingungen verschaltet.
- **Verriegelung:** Das Programm berücksichtigt unter anderem die gegenseitige Sperre für Aufwärts- und Abwärtsfahrt sowie Zustandsrückmeldungen.

| Physischer Ausgang | Signal | Funktion |
|---|---|---|
| `%A0.0` | `Bohrmotor_Ein` | Bohrmotor schalten. |
| `%A0.1` | `Kühlmittelpumpe_Ein` | Kühlmittelpumpe schalten. |
| `%A0.2` | `Bohrer_Senken` | Bohrvorrichtung nach unten bewegen. |
| `%A0.3` | `Bohrer_heben` | Bohrvorrichtung nach oben bewegen. |
| `%A0.4` | `Werkstück_spannen` | Werkstückspannvorrichtung schalten. |

![Betriebsartenabhängige Aktorzuweisung und Werkstückspannung – PDF-Seite 57](docs/images/04-aktorzuweisung-fb85-teil1.png)

![Motor, Pumpe und Senken in FB85 – PDF-Seite 58](docs/images/05-aktorzuweisung-fb85-teil2.png)

![Heben in FB85 – PDF-Seite 59](docs/images/06-aktorzuweisung-fb85-teil3.png)

### Beispiele verwendeter Eingangssignale

| Eingang | Symbol | Bedeutung |
|---|---|---|
| `%E0.0` | `Bohrmotor_läuft` | Rückmeldung laufender Bohrmotor. |
| `%E0.1` | `Bohrmotor_steht` | Stillstandsmeldung. |
| `%E0.2` | `Bohrer_unten` | Untere Endlage. |
| `%E0.3` | `Bohrer_oben` | Obere Endlage. |
| `%E0.4` | `Spanndruck_OK` | Erforderlicher Spannzustand vorhanden. |
| `%E0.5` | `Vorwahl_Kühlmittel` | Kühlmittelbetrieb gewählt. |
| `%E0.6` | `Kühldruck_OK` | Kühlmitteldruck freigegeben. |

## 🖥️ WinCC Runtime Advanced

Für die Bedienung wurde eine PC-basierte HMI-Anwendung mit `HMI_RT_1` projektiert. Das **Startbild** kombiniert die Betriebsartenwahl und Schrittanzeige mit manuellen Schaltflächen.

| Visualisierungselement | Funktion |
|---|---|
| `Automatik`, `TAP`, `TOP`, `MAN` | GRAPH-Betriebsarten anwählen. |
| `Freigabe Schritt` | Schrittschaltung freigeben. |
| `Handbedienung` | Separate Handbedienung anfordern. |
| `Spannen` / `Entspannen` | Spannvorrichtung bedienen. |
| `Bohrmotor EIN` / `Bohrmotor AUS` | Motoranforderungen auslösen. |
| `Kühlmittel EIN` / `Kühlmittel AUS` | Kühlmittelanforderungen auslösen. |
| `Bohrvorrichtung heben` / `Senken` | Vorschubbewegung manuell anfordern. |
| Schrittinformationen | GRAPH-Schritt und Schrittnummer darstellen bzw. anwählen. |

**HMI-Verbindung:** `HMI_Mein_Pc` – SIMATIC-S7-1500-Treiber, PC-Adapter `172.16.0.241`, SPS `172.16.0.1`.

### Visualisierungs-Datenbaustein DB1000

`VISU_Austausch` enthält unter anderem:

| Struktur / Variable | Aufgabe |
|---|---|
| `Anwahl_AUTO`, `Anwahl_TAP`, `Anwahl_TOP`, `Anwahl_MAN` | Betriebsartenanforderung. |
| `Anzeige_AUTO`, `Anzeige_TAP`, `Anzeige_TOP`, `Anzeige_MAN` | Aktive Betriebsart anzeigen. |
| `Freigabe_Schritt` | Übergabe der Freigabe für den nächsten Schritt. |
| `gewünschte_Schrittnummer`, `aktuelle_Schrittnummer` | Schrittauswahl und Anzeige. |
| `Schritt_aktivieren`, `Schritt_deaktivieren` | GRAPH-Schritte gezielt bedienen. |
| `Hand.Anforderung_Handbedienung` | Separate Handbedienung anfordern. |
| `Hand.Anzeige_Handbedienung` | Zustand der Handbedienung anzeigen. |
| `Hand.Bedienung` | Manuelle Befehle für die acht Aktorfunktionen. |

## 🛠️ Diagnose und Testhinweise

Zur praktischen Prüfung empfiehlt sich die folgende Reihenfolge:

1. TIA-Portal-Archiv öffnen und CPU, GRAPH-Bausteine sowie HMI übersetzen.
2. HMI- und SPS-Verbindung konfigurieren; die IP-Adressen und den tatsächlichen Netzwerkadapter prüfen.
3. GRAPH-Ablauf im AUTO-Betrieb mit beiden Kühlmittelzweigen simulieren.
4. Umschaltung auf separate Handbedienung testen und `Hand_ON` beobachten.
5. Einzelne manuelle Anforderungssignale im DB1000 und DB60 verfolgen.
6. Kontrolle der Ausgangszuweisung und der gegenseitigen Verriegelung in `FB85`.
7. Handbedienung abschalten und prüfen, ob die manuellen Anforderungen wie in `FB2`, Netzwerk 11, zurückgesetzt werden.
8. Interlock-, Supervision- und Quittierfunktionen separat prüfen.

**Sicherheit:** Vor einem Einsatz an einer realen Bohrmaschine müssen Risikobeurteilung, unabhängige Sicherheitsfunktionen, Stopp-/Not-Halt-Verhalten und der Zustand beim Betriebsartenwechsel entsprechend der Anlage umgesetzt und geprüft werden.

## 🆕 Weiterentwicklung gegenüber Version 03

| Version 03 – Betriebsarten | Version 04 – Handbedienung |
|---|---|
| Auswahl der GRAPH-Betriebsarten und HMI-Verbindung. | **Zusätzliche separate Handbedienung mit FB2.** |
| GRAPH-Schritte werden über Standard-Schnittstellenparameter bedient. | **Einzelne Aktoren erhalten manuelle Bedienbefehle.** |
| `VISU_Austausch (DB1000)` für Betriebsart und Schrittinformationen. | **Erweiterte Struktur `Hand.Bedienung` im DB1000.** |
| Direkte Ausgabe der Kettenaktionen steht im Fokus. | **Zentrale Trennung der Ketten- und Handbefehle mit DB60 und FB85.** |
| Bestehende Interlock-/Supervision-Logik. | **Ergänzende Bedienbedingungen und Rücksetzung der Handsignale.** |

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
