# 🚀 Projekt 027 – Barcode-Stempeleinrichtung mit FUP und S7-GRAPH (S7-1500)

**Automatisierte Stempeleinrichtung für Schraubdeckel – zwei SPS-Implementierungen in TIA Portal V17**

![Technologieschema der Barcode-Stempeleinrichtung](docs/images/01-technologieschema.png)

## 📌 Projektübersicht

Dieses Projekt behandelt die **Ablaufsteuerung einer Barcode-Stempeleinrichtung** am Beginn einer Konserven-Produktionsstraße. Schraubdeckel werden aus einem Magazin bereitgestellt, durch einen pneumatischen Vorschubzylinder positioniert, von einem Stempel mit einem Barcode versehen und anschließend über einen motorgetriebenen Förderabschnitt zu einer Rollenbahn transportiert.

Die identische Aufgabenstellung wurde mit einer **Siemens SIMATIC S7-1500 (CPU 1516F-3 PN/DP)** in zwei Varianten programmiert:

1. **FUP (Funktionsplan):** schrittweise Ablaufsteuerung mit Speicherbits, Set-/Reset-Logik und einem IEC-Timer.
2. **S7-GRAPH:** grafische Ablaufkette mit Schritten, Transitionen und schrittbezogenen Aktionen.

Die beiden Implementierungen sind in getrennten TIA-Portal-Projektarchiven gespeichert und können miteinander verglichen werden.

---

## ⚙️ Hardware und Software

| Komponente | Beschreibung |
|---|---|
| SPS | Siemens SIMATIC S7-1500, **CPU 1516F-3 PN/DP** |
| Engineering-Software | **TIA Portal V17 / STEP 7 Professional** |
| Programmiersprachen | **FUP** und **S7-GRAPH** |
| Zylinder **1A** | Vorschieben des Schraubdeckels aus dem Magazin |
| Zylinder **2A** | Barcode-Stempel, Bewegung abwärts/aufwärts |
| Zylinder **3A** | Absenken und Anheben des Anschlags |
| Sensorik | Sechs Zylinder-Endlagensignale, Materialsensor **B1**, Lichtschranke **L1** |
| Antrieb | Fördermotor **M**, geschaltet über **Q1** |
| Bedienung | Schlüsselschalter **S1** und Reset-Taster |

Die projektierten S7-1500-Stationen besitzen digitale Ein- und Ausgangsmodule; auch analoge Module sind in der Hardwarekonfiguration enthalten. Die hier beschriebene Stempelsteuerung nutzt die nachfolgend aufgeführten digitalen Signale. Die fehlersichere Bezeichnung der CPU ist **kein Nachweis für ein implementiertes F-Sicherheitsprogramm**.

---

## 🎯 Projektziele

- Automatische und wiederholbare Bearbeitung der Schraubdeckel
- Abfolge der Pneumatikbewegungen anhand der Endlagensensoren
- Freigabe des Produktionszyklus durch Materialerkennung, freie Lichtschranke und Schlüsselschalter
- **2 Sekunden Haltezeit** des Barcode-Stempels in der ausgefahrenen Position
- Geregeltes Weiterschalten zum Fördermotor und Rückkehr in die Grundstellung
- Rücksetzen der Ablaufkette über den Reset-Taster
- Praktischer Vergleich von **FUP** und **S7-GRAPH** für dieselbe Automatisierungsaufgabe

---

## 🔄 Funktionsablauf

| GRAPH-Schritt | FUP-Zustand | Aktion / Funktion | Übergang zur nächsten Phase |
|---|---|---|---|
| **S1** – Grundstellung | `Startschritt` | Ausgangszustand überprüfen, Aktoren zurücksetzen, auf Freigabe warten | Endlagen in Grundstellung, `B1`, freie Lichtschranke `L1`, `S1` |
| **S2** – Deckel vorschieben | `Schritt_1` | `1Y1` setzen: Zylinder **1A** schiebt Schraubdeckel vor | `1S2` meldet vorgeschobene Position |
| **S3** – Stempel runter | `Schritt_2` | `2Y1` setzen: Zylinder **2A** fährt zum Stempeln aus | `2S2` meldet ausgefahrenen Stempel |
| **S4** – Stempel halten | `Schritt_3` | Stempel bleibt **2 s** in Stempelposition | Haltezeit `T#2s` abgelaufen |
| **S5** – Stempel hoch | `Schritt_4` | `2Y1` rücksetzen: Stempel wird eingefahren | `2S1` meldet eingefahrenen Stempel |
| **S6** – Anschlag runter | `Schritt_5` | `3Y1` setzen: Anschlag absenken | Endlagensignal des Anschlagzylinders |
| **S7** – Deckel weiter | `Schritt_6` | `Q1` einschalten: Fördermotor transportiert den Deckel | Lichtschranke registriert den Deckel |
| **S8** – Anschlag frei | `Schritt_7` | Passieren des Deckels abwarten | Lichtschranke meldet freien Weg |
| **S9** – Rückstellung | `Schritt_8` | `Q1`, `1Y1` und `3Y1` rücksetzen | Grundstellung bzw. Rückkehr zu **S1** |

Die Zuordnung basiert auf den TIA-Portal-Dokumentationen und der ausgefüllten Schritttabelle. **Die exakten Polaritäten aller Endlagensignale** sind im TIA-Portal-Projekt bzw. bei der Inbetriebnahme zu prüfen. Insbesondere der letzte GRAPH-Übergang `T9` ist im vorliegenden Bericht nicht vollständig mit einer Bedingung dokumentiert.

### Vereinfachter Ablauf

```mermaid
flowchart TD
    A[Grundstellung und Freigabe] --> B[Deckel mit Zylinder 1A vorschieben]
    B --> C[Barcode-Stempel 2A ausfahren]
    C --> D[2 Sekunden halten]
    D --> E[Stempel 2A einfahren]
    E --> F[Anschlag 3A absenken]
    F --> G[Fördermotor Q1 einschalten]
    G --> H[Deckel passiert Lichtschranke]
    H --> I[Motor aus, Anschlag und Vorschub zurücksetzen]
    I --> A
```

---

## 🧱 SPS-Programmstruktur und Versionsvergleich

| Merkmal | **01 – FUP** | **02 – S7-GRAPH** |
|---|---|---|
| Hauptprogramm | `Main (OB1)` | `Main (OB1)` |
| Steuerungsbaustein | `Ablauf_Stempel (FB1)` | `Stempel_GRAPH (FB1)` |
| Instanz-DB | `Ablauf_Stempel_DB (DB1)` | `Stempel_GRAPH_DB (DB1)` |
| Ausführung | Zyklischer FB-Aufruf | Zyklischer GRAPH-FB-Aufruf |
| Ablaufverwaltung | `Startschritt`, `Schritt_1` bis `Schritt_8`, SR-Glieder | `S1` bis `S9` mit `T1` bis `T9` |
| Haltezeit | IEC-Timer `TON`, `T#2s` | Vergleich der Schrittaktivierungszeit mit `T#2s` |
| Reset | FB-Eingang `Reset` | FB-Eingang `INIT_SQ` |
| Besonderheit | Netzwerke für jede Phase, explizites Setzen/Rücksetzen | Ablaufdarstellung als grafische Schrittkette |

### Version 01 – FUP

In `OB1` wird der Baustein **`Ablauf_Stempel (FB1)`** mit dem Instanzdatenbaustein **`DB1`** aufgerufen. Die einzelnen Prozessschritte sind durch `BOOL`-Schrittspeicher und Set-/Reset-Verknüpfungen realisiert. Der Baustein enthält auch eine Logik für den automatischen Startschritt und für das Zurücksetzen der Kette. Die Stempel-Haltezeit wird durch einen `TON` realisiert.

![FUP-Ablaufnetzwerke](docs/images/02-fup-ablauf.png)

➡️ [Zur Version 01 – FUP](01_FUP/README.md)

### Version 02 – S7-GRAPH

In `OB1` wird **`Stempel_GRAPH (FB1)`** mit **`Stempel_GRAPH_DB (DB1)`** ausgeführt. Die Schrittkette enthält **neun Schritte (inklusive Initialschritt)** und **neun Transitionen**. Schrittabhängige Aktionen setzen oder rücksetzen die Ausgänge. Für die Stempelhaltezeit wird die aktive Schrittzeit mit `T#2s` verglichen.

![S7-GRAPH-Ablaufkette](docs/images/03-s7-graph-ablauf-detail.png)

**Hinweis:** Die im GRAPH-FB angezeigten standardmäßigen Interlock-/Supervision-Schnittstellen bedeuten nicht automatisch, dass eine ausgearbeitete Fehlerschutzlogik vorliegt. Im exportierten Bericht steht `Meldungen aktivieren = False`.

➡️ [Zur Version 02 – S7-GRAPH](02_S7_GRAPH/README.md)

---

## 📊 Signalübersicht – tatsächlich projektierte SPS-Adressen

Die folgenden Adressen stammen aus den **TIA-Portal-Variablentabellen** der beiden Versionen. Sie weichen von der älteren Adresszuordnung im Übungsblatt ab.

### Digitale Eingänge

| Variable | Adresse | Funktion |
|---|---|---|
| `Endlage_1S1` | `%E0.0` | Zylinder 1 eingefahren |
| `Endlage_1S2` | `%E0.1` | Zylinder 1 ausgefahren |
| `Endlage_2S1` | `%E0.2` | Zylinder 2 eingefahren |
| `Endlage_2S2` | `%E0.3` | Zylinder 2 ausgefahren |
| `Endlage_3S1` | `%E0.4` | Zylinder 3 eingefahren |
| `Endlage_3S2` | `%E0.5` | Zylinder 3 ausgefahren |
| `Materialsensor_B1` | `%E0.6` | Schraubdeckel vorhanden |
| `Lichtschranke_L1` | `%E0.7` | Lichtschranke; im Projekt als „1 wenn Weg frei“ beschrieben |
| `Einschalter_S1` | `%E1.0` | Freigabe des Stempelvorgangs |
| `Reset_Schrittkette` | `%E1.1` | Schrittkette zurücksetzen / initialisieren |

### Digitale Ausgänge

| Variable | Adresse | Funktion |
|---|---|---|
| `Zylnder_1Y1` | `%A0.0` | Magnetventil für Vorschubzylinder 1 |
| `Zylnder_2Y1` | `%A0.1` | Magnetventil für Stempelzylinder 2 |
| `Zylnder_3Y1` | `%A0.2` | Magnetventil für Anschlagzylinder 3 |
| `Motorschütz_Q1` | `%A0.3` | Schütz für den Fördermotor |

*Die Schreibweise `Zylnder_…` wird wie in den Originalprojekten übernommen.*

---

## 🧪 Inbetriebnahme und Prüfung

Für eine Funktionsprüfung sind insbesondere die Grundstellung aller Zylinder, die Erkennung von Material durch `B1`, die Zustände der Lichtschranke `L1`, die Schrittfolge, die **Haltezeit von zwei Sekunden**, die Ausgangsabschaltungen und das Verhalten nach einem Reset zu testen.

**Wichtig:** Die Unterlagen und Projektarchive dokumentieren die Projektierung. Ein vollständig erfolgreicher Online-Test an der realen Anlage ist dadurch nicht nachgewiesen. Vor einer realen Inbetriebnahme sind außerdem die erforderlichen Schutzmaßnahmen und die sichere Abschaltung der bewegten Komponenten separat umzusetzen bzw. nachzuweisen.

### Unterschiede zwischen Aufgabenblatt und Implementierung

- Die Lernaufgabe verwendet eine andere E/A-Belegung (u. a. `S1 = E0.1`, `1Y1 = A0.1`); in den TIA-Portal-Projekten sind `S1 = %E1.0` und `1Y1 = %A0.0` dokumentiert.
- Die GRAPH-Dokumentation enthält zusätzlich zur GRAPH-CPU auch eine FUP-Station; der Vergleich konzentriert sich auf die separat dokumentierten Bausteine `Ablauf_Stempel` und `Stempel_GRAPH`.
- Die beiden bereitgestellten Projektarchive sind ZIP-basierte TIA-Portal-Archive, deren ursprüngliche Dateien auf `.sec` endeten. Für dieses Repository wurden unveränderte Kopien mit der gängigen Endung `.zap17` abgelegt. **Das Öffnen in TIA Portal V17 wurde hier nicht getestet.**
- Im GRAPH-Bericht wird die letzte Transition `T9` nicht mit einer vollständig lesbaren Bedingung gezeigt; vor der Verwendung ist die Rückkehr zum Initialschritt zu überprüfen.

---

## 👨‍💻 Autor

**Wessam Abo Zayed**  
Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst

## 📬 Kontakt

| Kontakt | Link |
|---|---|
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |
