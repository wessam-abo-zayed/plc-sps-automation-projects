# 032 – S7-1500 Portalwaschanlage mit S7-GRAPH

**Automatisierte Portal-Autowaschanlage mit Siemens S7-1500, Betriebsartensteuerung, Interlocks und optionalen Waschprogrammen**

## 1. Projektübersicht

In diesem SPS-Projekt wird eine **Portal-Autowaschanlage** mit einer **SIMATIC S7-1500** in **TIA Portal V17** gesteuert. Die Anlage reinigt ein stehendes Fahrzeug, während sich das Waschportal mit Sprühventilen, Bürsten und optionalem Gebläse vor- und zurückbewegt.

Der Hauptablauf ist als **S7-GRAPH-Schrittkette** realisiert. Abhängig von der Programmauswahl kann eine Vorbehandlung mit Reinigungsflüssigkeit sowie eine anschließende Trocknung stattfinden. Zusätzlich sind **Automatikbetrieb, Handbetrieb und Tippbetrieb** vorgesehen.

> **Projektstatus:** Dokumentiertes SPS-Übungsprojekt. Die vorhandenen Unterlagen belegen die Projektierung und Programmstruktur; ein erfolgreich abgeschlossener Test an einer realen Waschanlage ist damit nicht nachgewiesen.

## 2. Technologien und Hardware

| Komponente | Ausführung |
|---|---|
| Engineering | Siemens TIA Portal V17 |
| SPS | SIMATIC **CPU 1516F-3 PN/DP** (6ES7 516-3FN01-0AB0) |
| Programmiersprachen | **S7-GRAPH**, **FUP** |
| Hauptprogramm | `OB1 [OB1]` |
| Ablaufbaustein | `Schrittkette_Waschanlage [FB1]` |
| Instanzdatenbaustein | `Schrittkette_Waschanlage_DB [DB1]` |
| Digitale Ein-/Ausgänge | DI 32x24VDC HF / DQ 32x24VDC/0.5A HF |
| Weitere konfigurierte Module | AI 8xU/I/RTD/TC ST / AQ 4xU/I ST |
| Netzwerkschnittstellen | PROFINET (X1/X2), PROFIBUS DP (X3) |

Die verwendete CPU ist *fehlersicherheitsfähig*, im exportierten Projekt ist ihre **F-Fähigkeit jedoch nicht aktiviert**. Daraus darf keine implementierte F-Sicherheitsfunktion abgeleitet werden.

## 3. Funktionsbeschreibung

Das Fahrzeug fährt in die Waschanlage und wird mit der Lichtschranke `B3_Position` erkannt. Die Verkehrsampel wechselt auf **Rot**. Der Fahrer hält an, verlässt das Fahrzeug, wählt die Zusatzprogramme und startet den Waschvorgang mit `S2_Start`.

Der Ablauf sieht folgende Phasen vor:

1. **Bereitschaft und Fahrzeugerkennung:** Waschportal in Ausgangsposition; Fahrzeug wird erkannt und die Ampel auf Rot geschaltet.
2. **Startfreigabe:** Start durch den Bediener.
3. **Optionale Vorreinigung:** Wenn `S3_mit_Reinigung` gewählt wurde, bewegt sich das Portal mit eingeschaltetem Reinigungsmittelventil über das Fahrzeug. Am Ende erfolgt die Rückfahrt nach einer Wartezeit von **3 s**.
4. **Wasservorbehandlung:** Das Fahrzeug wird mit Wasser besprüht; das Portal bewegt sich vor und zurück.
5. **Bürstenwäsche:** Nach einer Wartezeit von **5 s** wird der Bürstenantrieb zugeschaltet. Wasser und Bürsten sind während des Waschdurchgangs aktiv. Nach dem Erreichen der Endlage erfolgt die verzögerte Rückfahrt (**3 s**).
6. **Optionale Trocknung:** Wenn `S4_mit_Trocknung` gewählt wurde, wird das Gebläse für einen weiteren Portal-Durchgang aktiviert. Für die Verweilzeit in der vorderen Position sieht die Aufgabenstellung **5 s** vor.
7. **Waschende und Ausfahrt:** Waschmotoren und Ventile werden abgeschaltet; die Ampel schaltet auf Grün. Nach Erkennung des ausgefahrenen Fahrzeugs über `B4_Raus` wird der nächste Zyklus vorbereitet.

**Wichtig:** Diese Beschreibung fasst die Aufgabenstellung und die wesentlichen Programmpfade zusammen. Die konkreten Verknüpfungen, Schaltbedingungen und Aktionsqualifizierer stehen im TIA-Projekt und im PDF-Export.

## 4. Umsetzung mit S7-GRAPH

Die dokumentierte GRAPH-Schrittkette `Schrittkette_Waschanlage (FB1)` umfasst:

- **18 Schritte**
- **21 Transitionen**
- **5 Verzweigungsstrukturen** (interne GRAPH-Zählung)
- **8 Interlocks**
- **0 konfigurierte Supervisionsbedingungen**

Die Schrittkette verwendet **alternative Verzweigungen**, um zwischen den Waschprogrammvarianten mit bzw. ohne Reinigungsmittel und mit bzw. ohne Trocknung zu wählen. Aktoren werden durch GRAPH-Aktionen und zugehörige Merker angesteuert. Für verzögerte Aktionen kommen unter anderem **`D ... T#3S`** und zeitabhängige Transitionen mit **`T#5S`** zum Einsatz.

![Originalansicht der GRAPH-Ablaufkette aus dem Projektexport](docs/images/graph-ablaufkette.png)

*Originalansicht der dokumentierten Schrittkette aus dem TIA-Portal-Projektexport.*

### Aufbau der Programmbausteine

| Baustein | Aufgabe |
|---|---|
| `OB1` | Zyklischer Aufruf des GRAPH-FB, Zuordnung der Betriebsarten und Hilfssignale |
| `FB1 – Schrittkette_Waschanlage` | Ablaufkette, Transitionen, Aktionen und Interlocks |
| `DB1 – Schrittkette_Waschanlage_DB` | Instanzdaten der GRAPH-Ablaufsteuerung |
| `MK_M1_Bürste`, `MK_M2_Vor`, ... | Interne Merker zur Kopplung zwischen GRAPH-Aktionen und physikalischen Ausgängen |

## 5. Betriebsarten

**Automatik (`S5_Auto`, `%E1.0`)**  
Die Schrittkette durchläuft den Waschzyklus entsprechend den Transitionen und der gewählten Zusatzausstattung.

**Handbetrieb (`S6_Hand`, `%E1.1`)**  
Bürsten, Portalbewegungen, Wasser, Reinigungsflüssigkeit und Gebläse können über eigene Bedienelemente einzeln angesteuert werden. Gegenseitige Verriegelungen und die Not-Aus-Freigabe werden in der Ausgangsverknüpfung berücksichtigt.

**Tippbetrieb (`S7_Tipp`, `%E1.2`)**  
Der GRAPH-Baustein unterstützt die Betriebsart `TAP`; die Weiterschaltung ist im OB1 mit `S8_Weiter` am Eingang `T_PUSH` verbunden. Sie dient der schrittweisen Bearbeitung zu Service- und Testzwecken.

Die Ausgänge `AUTO_ON`, `TAP_ON` und `MAN_ON` werden im OB1 auf die Anzeigen `P5_Auto`, `P6_Tipp` und `P7_Hand` geführt. **`P7_Hand` (`%A1.4`) ist eine zusätzliche Anzeige gegenüber der ursprünglichen Aufgabenstellung.**

## 6. Ein- und Ausgangsbelegung

Die folgenden Adressen entsprechen der im Projektexport enthaltenen PLC-Variablentabelle und sind mit der Zuordnung der Aufgabenstellung abgeglichen.

### Digitale Eingänge

| Symbol | Adresse | Bedeutung |
|---|---|---|
| `B1_Vorn` | `%E0.0` | Endschalter vorne |
| `B2_Hinten` | `%E0.1` | Endschalter hinten |
| `B3_Position` | `%E0.2` | Fahrzeug in Waschposition |
| `B4_Raus` | `%E0.3` | Fahrzeug ausgefahren |
| `S1_Ein` | `%E0.4` | Anlage Ein/Aus |
| `S2_Start` | `%E0.5` | Start Waschprogramm |
| `S3_mit_Reinigung` | `%E0.6` | Zusatzprogramm Reinigungsflüssigkeit |
| `S4_mit_Trocknung` | `%E0.7` | Zusatzprogramm Trocknung |
| `S5_Auto` | `%E1.0` | Automatikbetrieb |
| `S6_Hand` | `%E1.1` | Handbetrieb |
| `S7_Tipp` | `%E1.2` | Tippbetrieb |
| `S8_Weiter` | `%E1.3` | GRAPH-Weiterschaltung |
| `S9_Bürste` | `%E2.0` | Bürstenantrieb Hand |
| `S10_Portal_vor` | `%E2.1` | Portal vor Hand |
| `S11_Portal_zurück` | `%E2.2` | Portal zurück Hand |
| `S12_Wasser` | `%E2.3` | Wasser Hand |
| `S13_Reiniger` | `%E2.4` | Reinigungsmittel Hand |
| `S14_Gebläse` | `%E2.5` | Gebläse Hand |
| `S0_NOT-AUS` | `%E2.6` | Not-Aus (Öffnerkontakt laut Aufgabenstellung) |

### Digitale Ausgänge

| Symbol | Adresse | Bedeutung |
|---|---|---|
| `M1_Bürste` | `%A0.0` | Bürstenantrieb |
| `M2_Vor` | `%A0.1` | Portal vor |
| `M2_zurück` | `%A0.2` | Portal zurück |
| `M3_Wasser` | `%A0.3` | Wasserventil |
| `M4_Reiniger` | `%A0.4` | Reinigungsmittelventil |
| `M5_Gebläse` | `%A0.5` | Gebläse |
| `P1_Anlage_Ein` | `%A0.6` | Anzeige Anlage Ein (deklariert) |
| `P2_Position` | `%A0.7` | Anzeige Fahrzeug in Waschposition (deklariert) |
| `P3_Rot` | `%A1.0` | Ampel Rot |
| `P4_Gruen` | `%A1.1` | Ampel Grün |
| `P5_Auto` | `%A1.2` | Anzeige Automatik |
| `P6_Tipp` | `%A1.3` | Anzeige Tippbetrieb |
| `P7_Hand` | `%A1.4` | Anzeige Handbetrieb (Projekterweiterung) |

Die Ausgänge `P1_Anlage_Ein` und `P2_Position` sind in der Variablentabelle vorhanden; in den dokumentierten GRAPH- und OB1-Netzwerken ist für diese beiden Anzeigen **keine explizite Ansteuerung ersichtlich**. Dieser Punkt sollte beim Funktionstest geprüft werden.

## 7. Verriegelungen und Not-Aus

Zum Schutz vor widersprüchlichen Schaltbefehlen werden in der Projektlogik Verriegelungen eingesetzt, insbesondere für die Portalbewegung:

- Gleichzeitige Ansteuerung von `M2_Vor` und `M2_zurück` vermeiden.
- Endschalter `B1_Vorn` und `B2_Hinten` in den Bewegungsablauf einbeziehen.
- GRAPH-Interlocks zur Freigabe bzw. Unterdrückung schrittbezogener Aktionen verwenden.
- Die Aktorausgänge in der FUP-Nachverarbeitung zusätzlich mit `S0_NOT-AUS` verknüpfen.

**Sicherheitshinweis:** Die dokumentierte Not-Aus-Verknüpfung ist eine SPS-Programmbedingung und **kein Nachweis einer normgerechten, sicherheitsgerichteten Not-Halt-Funktion**. Die Aufgabenstellung fordert, dass die Anlage bei Not-Aus stehen bleibt und anschließend über Handbedienung in die Ausgangslage zurückgeführt wird. Für einen realen Anlagenbetrieb sind eine unabhängige Sicherheitsbewertung und passende Sicherheits-Hardware/-Software erforderlich.

---

## 08. Sinnvolle Testfälle

| Testfall | Erwartetes Verhalten |
|---|---|
| Grundstellung / kein Fahrzeug | Anlage wartet auf Fahrzeug und Startfreigabe |
| Fahrzeug erkannt (`B3`) | Ampel Rot, Waschposition erkennbar |
| Waschstart ohne Zusatzprogramme | Ablauf ohne Reinigungsmittelvorbehandlung und ohne Gebläsetrocknung |
| Reinigung ausgewählt | Zusätzliches Einschalten des Reinigungsmittelventils während der Vorreinigung |
| Trocknung ausgewählt | Zusätzlicher Durchgang mit Gebläse |
| Handbetrieb | Einzelansteuerung der Aktoren bei Einhaltung der Verriegelungen |
| Tippbetrieb | Schrittweise Fortsetzung über `S8_Weiter` |
| Endschalter erreicht | Portalbewegung wird passend zum Fahrweg umgeschaltet bzw. beendet |
| Not-Aus betätigt | Geforderter Stillstand; Rückführung in Grundstellung nur kontrolliert |
| Fahrzeug ausgefahren (`B4`) | Freigabe für einen neuen Waschzyklus |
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

*Praxis- und Lernprojekt im Bereich SPS-Programmierung / Automatisierungstechnik mit Siemens TIA Portal.*
