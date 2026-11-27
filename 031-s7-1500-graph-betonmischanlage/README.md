# 🏗️ Betonabfüllanlage mit S7-GRAPH – Siemens S7-1500

**Automatisierte Betonabfüllung mit parallelen Ablaufzweigen, Silofüllungszähler, Betriebsartenwahl sowie Interlock- und Supervision-Funktionen**

![GRAPH-Ablaufkette der Betonabfüllanlage](docs/images/s7-graph-ablaufkette.png)

## 📌 Projektübersicht

Dieses SPS-Projekt steuert den modellhaften **Abfüllprozess von Beton in einen LKW**. Nach dem Erreichen der Ladeposition werden das Rüttelwerk, zwei Förderbänder, eine Siloklappe und ein Füllventil in einer festgelegten Reihenfolge angesteuert. Ein Zähler begrenzt die Befüllung auf **drei Silofüllungen**. Nach Abschluss der Förderung wird die Beladung über eine Meldeleuchte signalisiert.

Die Steuerung wurde mit **Siemens TIA Portal V17** für eine **SIMATIC S7-1500 (CPU 1516F-3 PN/DP)** erstellt. Der Ablauf ist als **S7-GRAPH-Funktionsbaustein** programmiert. Weitere Funktionen, insbesondere die Ausgangszuordnung im Automatik- und Handbetrieb, sind als **permanente FUP-Anweisungen** ausgeführt.

> **Projektbezeichnung in TIA Portal:** `Graph_Betonmischanlage_20260728_1033`  
> **Prozessbezeichnung der Übung:** `Betonabfüllanlage`  
> Die Dokumentation beschreibt die im Projekt behandelte **Abfüllsteuerung**; ein separater Mischprozess ist in den ausgewerteten Unterlagen nicht nachgewiesen.

## ⚙️ Funktionen

- Automatischer Start nach Anlagen- und LKW-Freigabe
- **Parallele Ablaufzweige** für Förderbänder und Silobefüllung
- Zeitabhängiges Ein- und Ausschalten der Förderbänder und des Rüttelwerks
- Steuerung der Siloklappe über Auf-/Zu-Signale und Endschalter
- Befüllung über ein Ventil mit den Füllstandssignalen `Silo_leer` und `Silo_voll`
- Zähler `Durchlaeufe` für **drei Füllzyklen**
- Start, Stop und Reset sowie Fehlerquittierung
- Wahl zwischen Automatik- und Handbedienung
- Schrittabhängige **Interlock- und Supervision-Bedingungen**
- Statusanzeige über `H1_Automatik`, `H2_Stop` und `H3_Fertig`

## 🧱 Hardware und Software

| Komponente | Ausführung |
| --- | --- |
| SPS | Siemens SIMATIC **S7-1500 CPU 1516F-3 PN/DP** |
| Engineering | **TIA Portal V17** / STEP 7 |
| Ablaufprogrammierung | **S7-GRAPH** |
| Logische Verknüpfungen | **FUP** (u. a. permanente Anweisungen) |
| Digitale Eingänge | `DI 32x24VDC HF` |
| Digitale Ausgänge | `DQ 32x24VDC/0.5A HF` |
| Zusätzlich projektierte Module | `AI 8xU/I/RTD/TC ST`, `AQ 4xU/I ST` |
| Übungsmodell | Betonabfüllanlage mit Silo, Klappe, Förderbändern, Rüttelwerk und LKW-Simulation |
| TIA-Projektarchiv | `Graph_Betonmischanlage_20260728_1033_20261020_1500.zap17` |

![Betonabfüllanlage – Trainingsmodell aus der Aufgabenstellung](docs/images/betonabfuellanlage-lernmodell.png)

## 🧩 SPS-Programmstruktur

| Baustein | Typ | Funktion |
| --- | --- | --- |
| `CYCL_EXC (OB1)` | Organisationsbaustein, FUP | Zyklischer Aufruf der Ablaufsteuerung |
| `Betonabfüllen (FB2)` | Funktionsbaustein, GRAPH | Automatischer Abfüllablauf einschließlich Schrittaktionen und Transitionen |
| `DB2` | Instanz-DB | Zustände und Daten des GRAPH-Funktionsbausteins |
| Permanente Anweisungen in `FB2` | FUP | Auswahl zwischen Automatik-/Handanforderungen und Zuordnung der Ausgänge |

Die Projektdokumentation weist für den GRAPH-Baustein **15 Schritte**, **15 Transitionen**, **5 Verzweigungen**, **3 Interlocks** und **2 Supervisions** aus. Dabei sind die im Diagramm dargestellten Schrittbezeichnungen teils funktionsbezogen (`Klappezu`, `Band2ein`, `Zaehlen`), teils generisch (`Step1`, `Step3`).

### Aufruf in OB1

Der Funktionsbaustein `Betonabfüllen (FB2)` wird mit seinem Instanzdatenbaustein `DB2` aufgerufen. Zu den dokumentierten Schnittstellen gehören:

| Parameter | Anbindung im OB1 | Bedeutung |
| --- | --- | --- |
| `INIT_SQ` | `Taster_S3` (`%E0.7`) | Kette in den Initialzustand versetzen |
| `ACK_EF` | `Fehler_Quit` (`%E0.6`) | Fehler quittieren |
| `SW_AUTO` | `Schalter_S4` (`%E1.2`) | Anforderung der Betriebsart Automatik |
| `SW_MAN` | `Schalter_S4` (`%E1.2`) | Anforderung der Betriebsart Hand, laut exportiertem Aufruf |
| `S_NO` | `Tag_1` (`%MW12000`) | Ausgegebene Schrittnummer |

**Prüfpunkt:** Der dokumentierte OB1-Aufruf zeigt `SW_AUTO` **und** `SW_MAN` mit derselben Variable `Schalter_S4` verbunden. Vor einer Inbetriebnahme muss geprüft werden, ob die Betriebsarten so tatsächlich korrekt und eindeutig umgeschaltet werden; in der Regel ist eine gegenseitig ausschließende Anwahl erforderlich.

## 🔄 Ablaufbeschreibung

### 1. Grundzustand und Start

1. Ein LKW erreicht die Ladeposition (`Laster_ja`).
2. Die Anlage wird eingeschaltet (`Anlage_ein`); der Silo-Leerzustand und die erforderlichen Freigaben werden geprüft.
3. Über `Taster_S1` wird der Automatikablauf gestartet.
4. Das Rüttelwerk wird angefordert und der Zähler auf **3 Füllzyklen** vorbereitet.
5. Nach **3 Sekunden** verzweigt die Ablaufkette in zwei parallel ausgeführte Teilabläufe.

### 2. Paralleler Teilablauf A – Förderbänder

- `Band2ein` startet das zweite Förderband.
- Nach **5 Sekunden** aktiviert `Band1ein` das erste Förderband.
- Die Förderbänder laufen während des Silofüllprozesses weiter und werden am Ende nacheinander abgeschaltet.

### 3. Paralleler Teilablauf B – Silo

- `Klappezu`: Die Siloklappe schließen und den geschlossenen Zustand prüfen.
- `Ventilauf`: Ventil öffnen und auf `Silo_voll` warten.
- `Ventilzu`: Ventil schließen.
- `Klappeauf`: Die Klappe öffnen und die geöffnete Endlage prüfen.
- `Step16`: Den Entleerungszustand `Silo_leer` abwarten.
- `Zaehlen`: Einen erfolgten Füllzyklus über `Durchlaeufe` zählen.
- Den Befüllvorgang nach der Zähler-/Stop-Logik wiederholen oder abschließen.

Nach Erreichen der vorgegebenen Anzahl erfolgt `Z1Reset`; daran schließt eine **Wartezeit von 5 Sekunden** an.

### 4. Ausschaltfolge und Abschluss

1. `Band1aus`: Förderband 1 abschalten; **5 Sekunden** warten.
2. `Band2aus`: Förderband 2 abschalten; **5 Sekunden** warten.
3. `M4aus`: Rüttelwerk abschalten; **5 Sekunden** warten.
4. Über `H3_Fertig` wird der abgeschlossene Beladevorgang angezeigt.
5. Die Rückkehr in den Ausgangszustand ist an die LKW-Erkennung geknüpft.

**Stop-Funktion laut Aufgabenstellung:** Wird während des Betriebs `S2` betätigt, soll der aktuell begonnene Vorgang zu Ende geführt, ein weiterer Befüllzyklus aber nicht mehr gestartet werden. Der GRAPH-Baustein verwendet dazu `Merker_Stopp` und verzweigte Zählerbedingungen. Die konkrete Wirkung ist vor Ort im Online-Test zu prüfen.

### Ablaufübersicht

```text
LKW vorhanden + Anlage ein + Start
                 │
             Rüttelwerk EIN
                 │
               3 s
                 │
        ┌────────┴────────┐
        │                 │
  Band 2 EIN        Klappe schließen
        │                 │
       5 s           Ventil öffnen
        │                 │
  Band 1 EIN        Silo voll?
        │                 │
        │           Ventil schließen
        │                 │
        │           Klappe öffnen
        │                 │
        │           Silo leer? → zählen
        │                 │
        │           < 3 Füllungen?
        │                 ├── Ja → wiederholen
        │                 └── Nein → 5 s
        └────────┬────────┘
                 │
           Band 1 AUS → 5 s
                 │
           Band 2 AUS → 5 s
                 │
           Rüttelwerk AUS → 5 s
                 │
            Beladung fertig
```

*Die Skizze zeigt den vorgesehenen Funktionsablauf in vereinfachter Form. Das vollständige GRAPH-Diagramm steht oben und in der [TIA-Portal-Dokumentation](docs/Graph_Betonmischanlage_20260728_1033.pdf).*

## 🔌 Signalübersicht der projektierten S7-1500

Die folgende Tabelle basiert auf der **PLC-Variablentabelle** des TIA-Portal-Exports und nicht auf den abweichenden E/A-Adressen des älteren S7-300-Übungsblatts.

### Digitale Eingänge

| Symbol | Adresse | Bedeutung |
| --- | --- | --- |
| `Taster_S1` | `%E1.0` | Start |
| `Taster_S2` | `%E1.1` | Stop |
| `Schalter_S4` | `%E1.2` | Betriebsartenwahlschalter |
| `Taster_S5` | `%E1.3` | Hand: Ventil auf/zu |
| `Taster_S6` | `%E1.4` | Hand: Klappe schließen |
| `Taster_S7` | `%E1.5` | Hand: Klappe öffnen |
| `Taster_S8` | `%E1.6` | Hand: Förderband 1 |
| `Taster_S9` | `%E1.7` | Hand: Förderband 2 |
| `Taster_S10` | `%E0.0` | Hand: Rüttelwerk |
| `Taster_S0_NOT-AUS` | `%E0.5` | NOT-AUS-Taster (Öffner), projektiertes Signal |
| `Fehler_Quit` | `%E0.6` | Überwachungsfehler quittieren |
| `Taster_S3` | `%E0.7` | Reset |
| `Silo_voll` | `%E2.0` | Oberer Füllstandssensor |
| `Silo_leer` | `%E2.1` | Unterer Füllstandssensor |
| `Klappe_zu` | `%E2.2` | Endschalter Klappe geschlossen |
| `Klappe_auf` | `%E2.3` | Endschalter Klappe offen |
| `Laster_ja` | `%E2.4` | LKW in Ladeposition |
| `Anlage_ein` | `%E2.5` | Anlagenfreigabe |

### Digitale Ausgänge

| Symbol | Adresse | Bedeutung |
| --- | --- | --- |
| `H0_NOT-AUS` | `%A1.0` | NOT-AUS-Anzeige |
| `H1_Automatik` | `%A1.1` | Automatik-Anzeige |
| `H2_Stop` | `%A1.2` | Anzeige Ladeposition |
| `H3_Fertig` | `%A1.3` | Anzeige Beladung fertig |
| `LED_1` … `LED_8` | `%A2.0` … `%A2.7` | Simulierte Füllstandsanzeige |
| `LED_9`, `LED_10` | `%A3.0`, `%A3.1` | Simulierte Füllstandsanzeige |
| `Ventil _auf` | `%A3.2` | Ventil öffnen |
| `Motor3_auf` | `%A3.3` | Klappe öffnen |
| `Motor3_zu` | `%A3.4` | Klappe schließen |
| `Motor1_ein` | `%A3.5` | Förderband 1 |
| `Motor2_ein` | `%A3.6` | Förderband 2 |
| `Motor4_ein` | `%A3.7` | Rüttelwerk |

### Interne Variablen

| Symbol | Adresse | Verwendung |
| --- | --- | --- |
| `Merker_Ventil` | `%M20.0` | Automatik-Anforderung Ventil |
| `Merker_M3auf` | `%M20.1` | Automatik-Anforderung Klappe öffnen |
| `Merker_M3zu` | `%M20.2` | Automatik-Anforderung Klappe schließen |
| `Merker_M1` | `%M20.3` | Förderband 1 |
| `Merker_M2` | `%M20.4` | Förderband 2 |
| `Merker_M4` | `%M20.5` | Rüttelwerk |
| `Merker_Stopp` | `%M21.1` | Merker zum Beenden der Befüllwiederholung |
| `Durchlaeufe` | `%Z1` | Zähler für Silofüllungen |

## 🧠 Automatik- und Handbetrieb

Die permanente Ausgangszuweisung verknüpft die **Automatik-Anforderungen** aus den GRAPH-Schrittaktionen mit den **Handtastern**. Die Ein-/Ausgänge der Handsteuerung werden insbesondere für Ventil, Klappenmotor, Förderbänder und Rüttelwerk verwendet.

![FUP – nachgeschaltete permanente Anweisungen](docs/images/fup-permanente-anweisungen.png)

Die zugehörigen GRAPH-Parameter (`SW_AUTO`, `SW_MAN`, `AUTO_ON`, `MAN_ON`) stellen die Betriebsarteninformationen bereit. Vor einer echten Inbetriebnahme sind Betriebsartenverriegelung, widerspruchsfreie Klappenbefehle und die Wirkung der Endschalter zu testen.

## 🛡️ Interlock, Supervision und Diagnose

In `Betonabfüllen (FB2)` sind **Interlock-** und **Supervision-Prüfungen** dokumentiert, unter anderem für das Öffnen und Schließen der Klappe.

- **Interlock:** Schrittabhängige Verriegelungen, beispielsweise im Zusammenhang mit der jeweiligen Klappenendlage.
- **Supervision:** Zeitüberwachung des Klappenhubs; für `Klappezu` und `Klappeauf` ist eine Prüfzeit von `T#1M` im GRAPH-Ausdruck erkennbar.
- **Fehlerquittierung:** Am Schnittstellenparameter `ACK_EF` ist `Fehler_Quit` angeschlossen.

**Sicherheitshinweis:** GRAPH-Interlocks, Supervision und ein normales SPS-Signal mit der Bezeichnung `NOT-AUS` sind kein Nachweis einer normgerecht ausgeführten Sicherheitsfunktion. Die Absicherung einer realen Anlage erfordert eine separate Gefährdungsbeurteilung und geeignete sicherheitsgerichtete Maßnahmen.

## 🧪 Inbetriebnahme und Prüfhinweise

Für einen nachvollziehbaren Test sollten mindestens folgende Funktionen geprüft werden:

1. **Startfreigabe:** Start nur bei gültiger Anlagenfreigabe und LKW-Erkennung.
2. **Ablaufkette:** Paralleler Start der Förderbänder- und Silofüllzweige.
3. **Zeitverhalten:** 3-s-Startverzögerung sowie die dokumentierten 5-s-Wartezeiten.
4. **Zählfunktion:** Genau drei Befüllungen und danach korrekte Rücksetzung von `%Z1`.
5. **Stop während der Befüllung:** Laufenden Zyklus abschließen, ohne eine ungewollte neue Füllung zu beginnen.
6. **Reset:** Rücksetzen der GRAPH-Kette und der relevanten Speicher-/Zählerzustände.
7. **Handsteuerung:** Keine gleichzeitigen gegensätzlichen Klappenbewegungen, eindeutige Betriebsartenwahl.
8. **Fehlerdiagnose:** Interlock, Supervision und Quittierverhalten prüfen.
9. **LKW-Freigabe:** Rückkehr zum Startzustand erst bei der tatsächlich vorgesehenen Sensorbedingung.

> **Status:** Die Implementierung ist anhand des TIA-Portal-Projekts und der PDF-Dokumentation beschrieben. Ein erfolgreicher Download, eine PLCSIM-Simulation oder ein Hardware-Online-Test wurde im Rahmen dieser README-Erstellung **nicht bestätigt**.


---

## 👨‍💻 Autor

<div align="center">

**Wessam Abo Zayed**

**Automatisierungstechnik | SPS-/PLC-Programmierung | Data Analyst**

</div>

## 📬 Kontakt

| Kontakt | Link |
| --- | --- |
| **E-Mail** | [abozayed.wessam@gmail.com](mailto:abozayed.wessam@gmail.com) |
| **LinkedIn** | [linkedin.com/in/wessam-abozayed](https://www.linkedin.com/in/wessam-abozayed/) |
| **GitHub** | [github.com/wessam-abo-zayed](https://github.com/wessam-abo-zayed) |
| **Tableau Public** | [public.tableau.com/app/profile/wessam3726](https://public.tableau.com/app/profile/wessam3726) |

---

*Dieses Repository dient der technischen Dokumentation und dem SPS-Portfolio. Es ersetzt keine Anlagenabnahme oder Sicherheitsprüfung.*
