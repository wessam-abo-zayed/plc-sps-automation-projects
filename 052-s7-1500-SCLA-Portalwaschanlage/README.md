# 🚗 Projekt 052 – Automatisierte Portalwaschanlage (S7-1500 / SCLA)

**Ablaufsteuerung einer Portalwaschanlage mit Siemens TIA Portal, Automatik-, Hand- und Tippbetrieb**

## 📌 Projektübersicht

Dieses Projekt beschäftigt sich mit der **automatisierten Steuerung einer Portal-Autowaschanlage**. Während das Fahrzeug steht, bewegt sich die Waschgruppe mit den rotierenden Bürsten vor und zurück. Je nach Programmwahl wird das Fahrzeug zusätzlich mit **Reinigungsflüssigkeit** behandelt und/oder anschließend mit einem **Gebläse getrocknet**.

Die Ablaufsteuerung berücksichtigt die Fahrzeugposition, die Endschalter der Waschgruppe, zeitgesteuerte Waschschritte und die Betriebsarten **Automatik**, **Handbetrieb** und **Tippbetrieb**.

Das bereitgestellte TIA-Portal-Archiv enthält eine projektierte **SIMATIC S7-1500 CPU 1516F-3 PN/DP** sowie Schrittkettenobjekte. Grundlage der nachfolgenden Funktions- und E/A-Beschreibung ist die Aufgabenstellung **„Portal-Autowaschanlage“**.

> **Wichtig zum Projektstand:** Die Prozessfolge und die E/A-Liste sind Anforderungen aus der Aufgabenstellung. Im TIA-Projektarchiv sind unter anderem die Namen `Schrittkette_Waschanlage`, `Schrittkette_Portawaschanlage`, `Transitionsbearbeitung` und `Schrittkette_Waschanlage_DB` erkennbar. Ohne ein Öffnen, Übersetzen und Testen des Projekts in TIA Portal ist nicht bestätigt, dass sämtliche beschriebenen Funktionen bereits fehlerfrei implementiert sind.

---

## ⚙️ Hardware und Software

| Komponente | Beschreibung |
|---|---|
| SPS | **Siemens SIMATIC S7-1500, CPU 1516F-3 PN/DP** (im Projektarchiv identifiziert) |
| Engineering | **Siemens TIA Portal V17** (Projektformat `.ap17` im Archiv) |
| Steuerungskonzept | Ablaufkette / Schrittkettenprogrammierung mit Transitionsbedingungen |
| Steuerungsaufgaben | Bürsten, Fahrantrieb, Ventile, Gebläse, Signalleuchten |
| Prozesssensoren | 2 Endschalter und 2 Lichtschranken |
| Bedienung | Schalter und Taster für Programmwahl und Betriebsarten |
| Projektarchiv | `SCLA_Tag_10_Uebung_Portalwaschanlage_20261103_1147.zap17` |

Die **CPU 1516F-3 PN/DP** ist eine fehlersichere CPU-Variante. Daraus folgt jedoch nicht, dass die hier beschriebene Anwendung eine nachgewiesene fehlersichere NOT-HALT-Funktion besitzt.

---

## 🎯 Projektziele

- Erkennung eines korrekt positionierten Fahrzeugs über eine Lichtschranke.
- Steuerung der Rot-/Grün-Ampel und der Anzeige **„Fahrzeug in Waschposition“**.
- Automatischer Waschablauf mit Wasserzufuhr und rotierenden Bürsten.
- Optionaler Vorwaschgang mit **Reinigungsflüssigkeit**.
- Optionaler Trocknungsvorgang mit **Gebläse**.
- Zeitgesteuerte Bewegungen und Wartezeiten mit **3 s** und **5 s**.
- Umschaltung zwischen **Automatik-, Hand- und Tippbetrieb**.
- Rücksetzen auf eine sichere Ausgangslage nach einem NOT-HALT (als Anforderung der Übung).
- Verriegelung widersprüchlicher Fahrbefehle und unzulässiger Betriebszustände.

---

## 🔁 Funktionsbeschreibung – Automatikbetrieb

### 1. Anlagenfreigabe und Fahrzeugpositionierung

1. Die Anlage wird über **S1** eingeschaltet.
2. Das Fahrzeug fährt ein, bis **B3** (Lichtschranke „Fahrzeug in Waschposition“) unterbrochen wird.
3. Die Ampel schaltet von **Grün auf Rot**.
4. **P2** signalisiert „Fahrzeug in Waschposition“.
5. Das Fahrzeug wird angehalten. Der Fahrer verlässt das Fahrzeug und wählt das gewünschte Waschprogramm.
6. Nach Betätigung von **S2 (Start)** beginnt der Waschvorgang.

### 2. Optionale Vorreinigung

Ist **S3 – Mit Reinigung** aktiviert, wird das Ventil **M4** für Reinigungsflüssigkeit verwendet:

- Die Waschgruppe fährt mit Reinigungsflüssigkeit **einmal vor**.
- Nach dem Erreichen der Endlage und einer **Wartezeit von 3 Sekunden** fährt sie zurück.
- Danach geht die Anlage in den normalen Waschvorgang über.

Ist S3 nicht gewählt, wird diese Phase übersprungen.

### 3. Hauptwäsche

1. Das **Wasserventil M3** wird geöffnet.
2. Nach **5 Sekunden** wird der **Bürstenantrieb M1** eingeschaltet.
3. Die Waschgruppe fährt mit rotierenden Bürsten **einmal vor**.
4. Nach Erreichen der hinteren Endlage wartet die Anlage **3 Sekunden** und fährt anschließend zurück.
5. Nach Abschluss der Waschbewegung werden **Bürstenantrieb M1** und **Wasserventil M3** abgeschaltet.

### 4. Optionale Trocknung

Ist **S4 – Mit Trocknung** gewählt:

- Das **Gebläse M5** wird aktiviert.
- Die Waschgruppe fährt erneut **vor**.
- Nach der angegebenen **Wartezeit von 3 Sekunden** erfolgt die Rückfahrt.
- Das Gebläse wird nach Abschluss des Trocknungsgangs ausgeschaltet.

Die Aufgabenstellung gibt außerdem eine **Verweilzeit von 5 Sekunden in der vorderen Position** vor. Dieser zeitliche Ablauf ist in der programmierten Schrittkette eindeutig abzubilden und zu testen.

### 5. Waschende und Ausfahrt

- Der Waschvorgang wird beendet; die Ampel wechselt zurück auf **Grün**.
- Das Fahrzeug verlässt die Waschanlage.
- Nach Passieren der Lichtschranke **B4** wird die Anlage wieder für den nächsten Waschzyklus freigegeben.

---

## 🔀 Betriebsarten

| Betriebsart | Funktion | Bedienung |
|---|---|---|
| **Automatik** | Vollständige Ablaufkette mit automatischer Weiterschaltung bei erfüllten Bedingungen | `S5` |
| **Handbetrieb** | Einzelne Aktoren über die jeweiligen Bedienelemente steuern | `S6`, `S9–S14` |
| **Tippbetrieb** | Ablaufkette für Serviceaufgaben schrittweise weiterschalten | `S7`, `S8` |

Für alle Betriebsarten sind **gegenseitige Verriegelungen** erforderlich. Insbesondere dürfen `M2 vor` und `M2 zurück` nicht gleichzeitig angesteuert werden. Ebenso dürfen Fahrbewegungen über die Endlagen hinaus oder ungewollte Starts ohne Fahrzeugpositionierung nicht zugelassen werden.

### Verhalten nach NOT-HALT

Bei Betätigung des **S0 (NOT-HALT, Öffner)** soll die Anlage gemäß Aufgabenstellung stehen bleiben. Danach ist die **manuelle Rückführung in die Ausgangslage** vorgesehen, bevor der automatische Ablauf erneut freigegeben wird.

> **Sicherheitshinweis:** Diese Projektbeschreibung ist ein Lern- und Simulationskonzept. Eine reale sicherheitsgerichtete Abschaltung kann nicht allein durch normale SPS-Software, einen Eingang „NOT-HALT“ oder eine fehlersichere CPU garantiert werden. Für den Einsatz an einer echten Anlage sind Risikobeurteilung, geeignete Sicherheitskomponenten und eine Funktionsvalidierung notwendig.

---

## 🧱 SPS-Programmstruktur

Im bereitgestellten TIA-Archiv sind unter anderem folgende Bezeichnungen vorhanden:

| Im Archiv erkennbare Bezeichnung | Einordnung |
|---|---|
| `Schrittkette_Waschanlage` | Schrittketten-/GRAPH-bezogenes Programmelement |
| `Schrittkette_Portawaschanlage` | Weiteres Programmelement; Schreibweise im Archiv beibehalten |
| `Transitionsbearbeitung` | Bearbeitung von Ablaufübergängen |
| `Schrittkette_Waschanlage_DB` | Zur Schrittkette gehörender Datenbaustein |
| `Main / OB1` | Zyklischer Organisationsbaustein |

**Hinweis:** Die interne Aufrufhierarchie, Bausteinnummern, die Zuordnung aller Aktionen und eine eventuell vorhandene HMI-Projektierung wurden aus dem Projektarchiv **nicht vollständig verifiziert**. Diese Angaben müssen nach dem Dearchivieren in TIA Portal kontrolliert werden.

### Vereinfachter Ablauf als Funktionsmodell

```mermaid
flowchart TD
    A[Grundstellung] --> B{Anlage EIN und Fahrzeug bei B3?}
    B -- Nein --> B
    B -- Ja --> C[Position bestätigen / Ampel Rot]
    C --> D{S2 Start}
    D -- Nein --> D
    D -- Ja --> E{Reinigungsflüssigkeit gewählt?}
    E -- Ja --> F[Vorreinigung / Vor- und Rückfahrt]
    E -- Nein --> G[Wasser EIN]
    F --> G
    G --> H[5 s warten / Bürsten EIN]
    H --> I[Waschfahrt und Rückfahrt]
    I --> J[Bürsten und Wasser AUS]
    J --> K{Trocknung gewählt?}
    K -- Ja --> L[Gebläse EIN / Trocknungsfahrt]
    K -- Nein --> M[Waschende / Ampel Grün]
    L --> M
    M --> N{Fahrzeug hat B4 passiert?}
    N -- Nein --> N
    N -- Ja --> A
```

Das Diagramm ist eine **vereinfachte Darstellung der Aufgabenstellung** und kein automatisch generierter Export der realen SPS-Schrittkette.

---

## 🔌 E/A-Signalübersicht

Die folgenden Adressen entsprechen **der bereitgestellten Aufgabenstellung**. Die tatsächliche Variablentabelle des TIA-Projekts muss vor einer Inbetriebnahme mit dieser Zuordnung abgeglichen werden.

### Digitale Ausgänge

| Bezeichnung | PLC-Adresse | Beschreibung |
|---|---|---|
| `M1` | `%A0.0` | Bürstenantrieb |
| `M2 vor` | `%A0.1` | Waschgruppe vorwärts |
| `M2 zurück` | `%A0.2` | Waschgruppe rückwärts |
| `M3` | `%A0.3` | Wasserventil |
| `M4` | `%A0.4` | Ventil für Reinigungsflüssigkeit |
| `M5` | `%A0.5` | Gebläse |
| `P1` | `%A0.6` | Anzeige „Anlage Ein“ |
| `P2` | `%A0.7` | Anzeige „Fahrzeug in Waschposition“ |
| `P3` | `%A1.0` | Ampel Rot |
| `P4` | `%A1.1` | Ampel Grün |
| `P5` | `%A1.2` | Anzeige Automatikbetrieb |
| `P6` | `%A1.3` | Anzeige Tippbetrieb |

### Digitale Eingänge

| Bezeichnung | PLC-Adresse | Beschreibung |
|---|---|---|
| `B1` | `%E0.0` | Endschalter vorn |
| `B2` | `%E0.1` | Endschalter hinten (Einfahrt) |
| `B3` | `%E0.2` | Lichtschranke „Fahrzeug in Waschposition“ |
| `B4` | `%E0.3` | Lichtschranke „Fahrzeug ausgefahren“ |
| `S1` | `%E0.4` | Anlage ein |
| `S2` | `%E0.5` | Start Waschprogramm |
| `S3` | `%E0.6` | Programmoption „Mit Reinigung“ |
| `S4` | `%E0.7` | Programmoption „Mit Trocknung“ |
| `S5` | `%E1.0` | Wahlschalter Automatik |
| `S6` | `%E1.1` | Wahlschalter Handbetrieb |
| `S7` | `%E1.2` | Wahlschalter Tippbetrieb |
| `S8` | `%E1.3` | Weiterschalten im Tippbetrieb |
| `S9` | `%E2.0` | Bürste ein – Handbetrieb |
| `S10` | `%E2.1` | Waschgruppe vor – Handbetrieb |
| `S11` | `%E2.2` | Waschgruppe zurück – Handbetrieb |
| `S12` | `%E2.3` | Wasser ein – Handbetrieb |
| `S13` | `%E2.4` | Reinigungsflüssigkeit ein – Handbetrieb |
| `S14` | `%E2.5` | Gebläse ein – Handbetrieb |
| `S0` | `%E2.6` | NOT-HALT (Öffner) |

**Abgrenzung:** Diese Liste beschreibt den Sollzustand aus dem Arbeitsblatt. In der TIA-Projektdatei sind teilweise weitere Signale vorhanden, etwa eine Anzeige für den Handbetrieb. Für eine verbindliche Verdrahtungsübersicht gilt die online beziehungsweise im TIA-Projekt geprüfte E/A-Tabelle.

---

## ⏱️ Zeitbedingungen

| Prozessschritt | Zeit laut Aufgabenstellung |
|---|---|
| Rückfahrt der Waschgruppe nach der Vorreinigung | **3 s** nach Erreichen der Endlage |
| Einschalten der Bürsten nach Wasserfreigabe | **5 s** |
| Rückfahrt nach der Hauptwäsche | **3 s** nach Erreichen der hinteren Endlage |
| Trocknungsgang – Rückfahrt | **3 s** nach Erreichen der vorgesehenen Endlage |
| Verweilzeit in vorderer Position | **5 s** |

Die genauen Ein- und Ausschaltzeitpunkte müssen im Step-/Transition-Programm aufeinander abgestimmt sein. Die Aufgabenstellung enthält keinen vollständigen Zeitplan aller Ausgänge.

---

## 🧪 Testplan und Prüfung

| Test | Prüfung | Erwartetes Sollverhalten |
|---|---|---|
| T01 | Anlage einschalten, Fahrzeug bei B3 | Rote Ampel und Positionsanzeige aktiv |
| T02 | START ohne korrekte Fahrzeugposition | Kein unzulässiger Waschstart |
| T03 | Programm **ohne** Reinigungsflüssigkeit | Vorreinigung wird übersprungen |
| T04 | Programm **mit** Reinigungsflüssigkeit | Vorreinigungsfahrt und 3-s-Wartezeit |
| T05 | Hauptwäsche | Wasser ein; Bürsten nach 5 s; kontrollierte Vor-/Rückfahrt |
| T06 | Programm **mit** Trocknung | Gebläse und zusätzliche Trocknungsfahrt |
| T07 | Programm **ohne** Trocknung | Trocknungsgang wird übersprungen |
| T08 | Handbetrieb | Aktoren einzeln und nur unter zulässigen Bedingungen schalten |
| T09 | Tippbetrieb | Weiterschalten nur über `S8` und bei erfüllter Transition |
| T10 | NOT-HALT | Bewegungen stoppen; keine automatische Wiederaufnahme |
| T11 | Fahrzeug verlässt Anlage und passiert B4 | Anlage wieder bereit für nächsten Waschzyklus |
| T12 | Gleichzeitiger Vor-/Rückfahrbefehl | Gegenseitige Verriegelung verhindert widersprüchliche Bewegung |

Diese Tabelle dokumentiert die **empfohlenen Abnahmetests**, nicht bereits nachgewiesene Ergebnisse.

---

## 🧠 Lernziele

`SIMATIC S7-1500` · `TIA Portal V17` · `SPS-Ablaufsteuerung` · `Schrittketten` · `Transitionen` · `S7-GRAPH` · `Automatikbetrieb` · `Handbetrieb` · `Tippbetrieb` · `Timer` · `Sensorik` · `Aktorverriegelung` · `Fehler- und Wiederanlaufverhalten`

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

*Lernprojekt zur Ablaufsteuerung einer Portalwaschanlage. Die Funktions- und E/A-Beschreibung beruht auf dem Arbeitsblatt; der Programmstand ist vor der praktischen Inbetriebnahme zu überprüfen.*
