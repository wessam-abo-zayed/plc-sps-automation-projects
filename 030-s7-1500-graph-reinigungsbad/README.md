# 🧼 Reinigungsbad einer Galvanikanlage – Ablaufsteuerung mit S7-GRAPH (S7-1500)

**Projekt 030 · Siemens TIA Portal V17 · SIMATIC S7-1500 · S7-GRAPH · Pneumatik · Ablaufketten · Zähler · Zeitsteuerung**

## 📌 Projektübersicht

Dieses Projekt behandelt die Steuerung eines **automatisierten Reinigungsbads in einer Galvanikanlage**. Metallteile werden vor dem Galvanisieren in einem Korb von Öl und Schmutz gereinigt. Ein Greifer nimmt den Korb auf, ein Hubzylinder senkt ihn wiederholt in das Reinigungsbad und ein Spindelantrieb transportiert ihn zwischen den Positionen der Anlage.

Die gewünschte **Anzahl der Tauchvorgänge wird über einen einstelligen Zifferneinsteller (`EB2`) vorgegeben**. Zur übersichtlichen Programmierung wurde die Steuerung in drei S7-GRAPH-Ketten unterteilt: Bewegungsablauf, Tauchkette und Herstellung der Grundstellung.

> **Dokumentationsstand:** Die Beschreibung stützt sich auf die beigefügte Aufgabenstellung und die TIA-Portal-Projektdokumentation. Die Dokumente belegen die Projektierung; ein erfolgreicher realer Anlagen- oder Online-Funktionstest wird hier nicht behauptet.

## ⚙️ Hardware und Software

| Komponente | Beschreibung |
|---|---|
| SPS | Siemens **SIMATIC S7-1500, CPU 1516F-3 PN/DP** |
| Engineering | **TIA Portal V17** |
| Programmiersprache | **S7-GRAPH**; ergänzende logische Verknüpfungen in FUP |
| GRAPH-Baustein | `Galvanikanlage (FB1)` |
| Antriebe | Zwei pneumatische Zylinder (`1A`, `2A`) und Spindelmotor `M` |
| Ventile | Zwei **5/2-Wegeventile** mit beidseitiger elektromagnetischer Betätigung |
| Eingaben | Starttaster `S1`, RESET-Taster, einstelliger Zifferneinsteller `EB2` |
| Sensoren | `B1`–`B4` sowie Zylinder-Endlagensensoren `1S1` / `1S2`, `2S1` / `2S2` |

## 🏭 Technologieschema

![Technologieschema des Reinigungsbades](docs/images/technologieschema.png)

*Originales Technologieschema aus der Aufgabenstellung: Transportspindel, Greifer, Hubzylinder, Reinigungsbad, Positions- und Endlagensensoren.*

## 🎯 Funktionen und Projektziele

- Start nur bei vorgesehener Grundstellung der Zylinder und bereitstehendem Korb (`B1`).
- Automatische Korbaufnahme durch den Greiferzylinder `1A`.
- Anheben und Absenken des Korbs durch den Hubzylinder `2A`.
- Positionierung über dem Bad (`B3`) und Weitertransport zur Abgabeposition (`B4`).
- Wiederholtes Eintauchen entsprechend der vorgegebenen Anzahl in `EB2`.
- Zeitgesteuertes Eintauchen und Warten zwischen zwei Tauchvorgängen.
- Rückkehr in die Grundstellung über eine eigene Ablaufkette nach RESET; ein mitgeführter Korb soll an der rechten Seite abgelegt werden.
- Ansteuerung der physischen Ausgänge über Merker in **nachgeschalteten permanenten Anweisungen**, wie in der Aufgabe gefordert.

## 🔄 Ablauf des Reinigungsprozesses

| Phase | Funktion | Weiterschaltbedingung / Hinweis |
|---|---|---|
| 1. Grundstellung | Auf Start warten; Zylinder in Ausgangslage und Korb am Anschlag | Starttaster `S1`, Korbsignal `B1` und erforderliche Endlagen |
| 2. Korb aufnehmen | Greiferzylinder `1A` fährt ein und hängt den Korb ein | Rückmeldung der Zylinder-Endlage |
| 3. Korb anheben | Hubzylinder `2A` fährt ein | Obere Endlage bestätigt |
| 4. Zum Reinigungsbad fahren | Spindelmotor transportiert den Korb über das Bad | Position `B3` |
| 5. Eintauchen | `2A` fährt aus und taucht den Korb ein | **5 Sekunden** im Bad |
| 6. Anheben / Wartephase | `2A` fährt wieder ein; der Korb bleibt über dem Bad | **9 Sekunden** Wartezeit zwischen Tauchvorgängen |
| 7. Wiederholen | Zählerstand mit Sollanzahl abgleichen | Bis die über `EB2` vorgegebene Anzahl erreicht ist |
| 8. Abgabeposition | Transport zum zweiten Rollenband | Position `B4` |
| 9. Abstellen / Freigeben | Korb absetzen und Greifer lösen | Endlagenrückmeldungen |
| 10. Rückfahrt | Spindelantrieb fährt in die Ausgangsposition | Ausgangsposition / Grundstellung erreicht |

Die genannten Zeiten und die mechanische Reihenfolge entsprechen der **Aufgabenstellung**. Die exakten logischen Transitionen, Merker und Aktionskennungen sind dem TIA-Portal-Projekt bzw. dem Programmbericht zu entnehmen.

## 🧱 Programmstruktur

Die beigefügte Projektdokumentation zeigt den GRAPH-Funktionsbaustein **`Galvanikanlage (FB1)`** mit **drei Ketten**. Die Struktur verteilt die Schrittnummern auf unterschiedliche Teilabläufe:

| GRAPH-Kette | Schritte im dokumentierten Projekt | Aufgabe |
|---|---|---|
| `1: Bewegungsablauf` | `S1–S5`, `S12–S17` | Korb übernehmen, verfahren, Reinigungszyklus anstoßen und weitertransportieren |
| `2: Tauchkette` | `S6–S11` | Wiederholtes Tauchen mit Zeitsteuerung und Zählerprüfung |
| `3: Herstellung Grundstellung` | `S18–S27` | Rückführ- und Resetablauf zur Grundstellung |

Die Aufteilung erleichtert es, den normalen Fertigungsablauf von den Bewegungen zur Wiederherstellung der Ausgangslage zu trennen.

### 1. Bewegungsablauf

![S7-GRAPH Bewegungsablauf](docs/images/graph-bewegungsablauf.png)

### 2. Tauchkette

![S7-GRAPH Tauchkette](docs/images/graph-tauchkette.png)

### 3. Herstellung der Grundstellung

![S7-GRAPH Herstellung der Grundstellung](docs/images/graph-grundstellung.png)

## 🔢 Tauchzähler und Zeitfunktionen

Die Anzahl der Reinigungszyklen wird durch den Zifferneinsteller `EB2` vorgegeben. Für die Auswertung verwendet das GRAPH-Programm Zählerlogik; im Dokumentationsauszug sind unter anderem ein Zählerbaustein (`ZV`) und das Signal `Zaehler_Tauch` zu erkennen.

**Zeitvorgaben laut Aufgabenblatt:**

| Operation | Vorgabe |
|---|---:|
| Korb im Reinigungsbad halten | **5 s** |
| Pause über dem Reinigungsbad | **9 s** |
| Anzahl der Tauchvorgänge | Über `EB2` einstellbar |

Die korrekte Zählerinitialisierung beim Start und die Rücksetzung nach RESET sollten bei der Inbetriebnahme gezielt geprüft werden.

## 🔌 Signalübersicht

Die folgenden **symbolischen Bezeichnungen** stammen aus der Aufgabenstellung. Die Tabelle ersetzt **keine verifizierte vollständige Adressliste aus der PLC-Variablentabelle**.

### Eingänge und Rückmeldungen

| Signal | Funktion |
|---|---|
| `S1` | Starttaster für den Reinigungsvorgang |
| `RESET` | Rückkehr in die Grundstellung anfordern |
| `EB2` | Vorgabe der Anzahl der Tauchvorgänge |
| `B1` | Korb am Anschlag / bereit zur Aufnahme |
| `B2` | Position im linken Bereich / Ausgangsbereich |
| `B3` | Position über dem Reinigungsbad |
| `B4` | Position am zweiten Rollenband |
| `1S1`, `1S2` | Endlagen des Greiferzylinders `1A` |
| `2S1`, `2S2` | Endlagen des Hubzylinders `2A` |

### Aktoren und Ausgänge

| Signal | Funktion |
|---|---|
| `1A` | Pneumatischer Greiferzylinder |
| `2A` | Pneumatischer Hubzylinder |
| `M` | Spindelmotor für den horizontalen Korbtransport |
| `Q1` | Motoransteuerung **vorwärts** |
| `Q2` | Motoransteuerung **rückwärts** |

> **Hinweis zu Adressen und Namensgleichheit:** Der Starttaster heißt im Aufgabenblatt `S1`; in S7-GRAPH bezeichnet `S1` zugleich eine Schrittnummer. In der Steuerungssoftware werden physische Eingangsadressen, Merker und Aktorzuweisungen separat geführt. Die exakte Verdrahtung ist im Originalprojekt zu prüfen.

## 🔁 RESET und Rückführung in die Grundstellung

Die Aufgabenstellung verlangt, dass sich die Anlage nach RESET **automatisch wieder in eine definierte Grundstellung** bewegt. Dabei gilt als Prozessziel:

1. Vorliegende Bewegungen geordnet beenden bzw. stoppen.
2. Einen noch eingehängten Korb gegebenenfalls zur rechten Abgabeseite transportieren und abstellen.
3. Greifer und Hubvorrichtung in die erforderlichen Endlagen zurückführen.
4. Zur Ausgangsposition verfahren und den Grundzustand wiederherstellen.

Hierfür enthält `Galvanikanlage (FB1)` die eigene Kette **`3: Herstellung Grundstellung` (`S18–S27`)**. Welche Bewegungen unter welchen Voraussetzungen zulässig sind, muss vor einer realen Inbetriebnahme anhand der Schrittaktionen und Endlagensensoren geprüft werden.

## 🧩 Permanente Anweisungen und Ausgangszuordnung

Gemäß Aufgabe sollen die physischen Ausgänge nicht ausschließlich direkt aus einzelnen GRAPH-Schritten angesteuert werden, sondern über **Merker und nachgeschaltete permanente Anweisungen**. Dies reduziert die Kopplung zwischen den Teilketten und der tatsächlichen Aktorbelegung.

![Nachgeschaltete permanente Anweisungen im GRAPH-Baustein](docs/images/permanente-anweisungen.png)

Die Abbildung zeigt den entsprechenden Bereich des TIA-Portal-Programmauszugs. Im Projekt sollten insbesondere gegensätzliche Ansteuerungen wie `Q1` / `Q2` und die Magnetspulen der 5/2-Wegeventile gegenseitig verriegelt sein.

## 🧪 Inbetriebnahme und Testfälle

| Testfall | Erwartetes Verhalten |
|---|---|
| Start ohne Korb (`B1 = 0`) | Keine Aufnahme des Reinigungsablaufs |
| Start in gültiger Grundstellung | Korb greifen, anheben und zur Badposition fahren |
| Vorgabe eines Tauchvorgangs | Genau ein vollständiger Tauchzyklus |
| Vorgabe mehrerer Tauchvorgänge | Wiederholung bis zur vorgegebenen Anzahl |
| Zeitprüfung | 5 s Tauchzeit und 9 s Wartezeit entsprechend der Aufgabenstellung |
| RESET bei leerem Greifer | Rückführung zur Ausgangslage |
| RESET mit eingehängtem Korb | Geordnete Ablage auf der rechten Seite und Rückführung |
| Sensorfehler / fehlende Endlage | Keine unkontrollierte Folgeschaltung; Diagnose und Fehlerbehandlung prüfen |

**Status:** Die Tests sind als Prüfpunkte dokumentiert. Ein erfolgreicher Test auf realer Hardware ist durch die bereitgestellten Dateien nicht nachgewiesen.

**Sicherheitshinweis:** Dieses Lern- und Demonstrationsprojekt ist keine geprüfte sicherheitsgerichtete Steuerung. Funktionen wie Not-Halt, Schutztürüberwachung, Pneumatik-Druckabbau und sichere Motorabschaltung müssen für eine reale Anlage separat ausgelegt und validiert werden.

---

## 👤 Autor

<div align="center">

**Wessam Abo Zayed**

*Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst*

</div>

## 📬 Kontakt

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |
